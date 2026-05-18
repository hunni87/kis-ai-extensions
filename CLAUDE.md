# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

This repo is the **source of the `@koreainvestment/kis-quant-plugin` npm package**. It is not an application — it is an installer + content library. Running `bin/cli.js` (`npx @koreainvestment/kis-quant-plugin init --agent <claude|cursor|codex|gemini|all>`) inside a consuming `open-trading-api` checkout assembles per-agent layouts (`.claude/`, `.cursor/`, `.codex/`, `.gemini/` + root files like `.mcp.json`, `AGENTS.md`, `codex-local.sh`, `gemini-extension.json`).

The plugin exposes a natural-language **strategy → backtest → order** pipeline against the KIS (Korea Investment & Securities) Open API, with a backtesting MCP server at `http://127.0.0.1:3846/mcp` (`kis-backtest`).

## Commands

```bash
npm test                  # node --test test/*.test.js
npm run test:unit         # parseArgs / renderTemplate / dep-injected unit tests
npm run test:commands     # cmdInit/cmdDoctor/cmdUpdate with mocked deps
npm run smoke             # spawns bin/cli.js in tmpdir and asserts the install layout
npm run pack:check        # npm pack --dry-run
npm run prepublishOnly    # test + smoke + pack:check (runs on publish)

# Run a single test by name:
node --test --test-name-pattern '<pattern>' test/cli.commands.test.js

# Manual install dry-run against a fake project:
mkdir -p /tmp/otap/strategy_builder /tmp/otap/backtester
node bin/cli.js init --agent claude --force   # run from /tmp/otap
node bin/cli.js doctor                         # diagnose the installed layout
```

There is no linter, no TypeScript, no build step. `package.json` is `"type": "commonjs"`, Node `>=18`. Only `bin/`, `shared/`, `agents/`, `assets/KIS-logo.png`, `README.md` ship in the npm tarball — keep test/dev files out of `package.json#files`.

## Architecture

### Installer: `bin/cli.js` (single file, ~940 lines)

- **Dependency injection.** Every command takes a `deps` object (`fs`, `execSync`, `cwd`, `exit`, `env`, `isTTY`, `homedir`, `print`, `printErr`, `createReadline`). `defaultDeps` is real I/O; tests pass mocks. Do **not** import `fs`/`child_process`/etc. directly inside command bodies — go through `deps` so the unit tests in `test/cli.commands.test.js` keep working.
- **`AGENT_VARS`** (top of file) is the source of truth for per-agent identity: `AGENT_DIR`, `PROJECT_DIR_VAR` (env var name like `CLAUDE_PROJECT_DIR`), `LOG_DIR`, `BLOCK_EXIT` (1 for claude/cursor/codex, **2 for gemini**), `SCRIPTS_PATH`. These values flow into templates.
- **Template engine** is `renderTemplate(content, vars)` — a literal `replaceAll("{{KEY}}", value)` loop. Templates live in `shared/hooks/*.sh.tmpl` and `agents/gemini/settings.json.tmpl`. The smoke test asserts no `{{` survives in installed hooks.
- **`assembleAgent(agentKey, cwd, args, deps)`** is the per-agent entry point. It always installs shared scripts + shared skills (with template rendering) + AGENTS.md + a `logs/` dir, then delegates to `assembleClaude` / `assembleCursor` / `assembleCodex` / `assembleGemini` for agent-specific bits. Read this function before changing install layout.
- **`init` requires a valid `open-trading-api` checkout** (`strategy_builder/` and `backtester/` present in `cwd`). If missing and `cwd` has a valid `open-trading-api/` subdir, it `cd`s into it; otherwise it offers to `git clone` (interactive TTY only) or exits 1.

### Content layout

```
shared/                    Common content, copied to every agent
  scripts/                 Python helpers + create_settings.sh (Claude permissions)
  skills/                  5 skills (kis-strategy-builder, kis-backtester,
                           kis-order-executor, kis-team, kis-cs); rendered per agent
  commands/                Slash commands as .md (auth, kis-setup, kis-help, my-status)
  hooks/                   *.sh.tmpl hook templates with {{VAR}} placeholders

agents/<agent>/            Per-agent overrides and config
  claude/                  hooks.json, status_lines/, optional commands/ overrides
  cursor/                  hooks.json, hooks/cursor/*.sh, rules/kis-safety.mdc
  codex/                   config.toml, rules/default.rules, codex-local.sh,
                           commands/<name>/SKILL.md (directory-skills)
  gemini/                  settings.json.tmpl, commands/*.toml, extension.json
```

### Per-agent quirks that bite when refactoring

- **Claude / Cursor** use `shared/commands/*.md` with optional override files of the same name under `agents/<agent>/commands/`. `assembleAgent` checks the override path first, then falls back to shared. Both go through `installRendered`.
- **Codex** does **not** have a `commands/` directory. Each command is a *directory-skill* (`agents/codex/commands/<name>/SKILL.md`) and gets copied into `.codex/skills/<name>/`. The skill list in `agents/codex/config.toml` must enumerate every skill path explicitly because Codex does not auto-discover.
- **Gemini** commands are TOML, not Markdown, and are copied verbatim (no template rendering). Hooks come from the same `shared/hooks/*.sh.tmpl` templates but `BLOCK_EXIT=2`, so any new hook that uses `{{BLOCK_EXIT}}` must work with both 1 and 2.
- **Cursor cannot intercept tool calls pre-execution** — safety enforced via `agents/cursor/rules/kis-safety.mdc` rather than a `kis-prod-guard` hook. Don't assume parity with Claude's PreToolUse hooks.
- **`.mcp.json` is written inline** (not from a file) inside `assembleClaude` and `assembleCursor`. If you change MCP server config, update both call sites.

### MCP permission allowlist (`shared/scripts/create_settings.sh`)

The `mcp__kis-backtest__*` permission entries are tightly tested:
- `test/cli.commands.test.js` asserts there are **exactly 11** `mcp__kis-backtest__` entries.
- It also asserts the file contains **no** `mcp__plugin_` (the pre-rename prefix).
- The smoke test re-asserts the prefix in the installed copy.

Adding/removing an MCP tool means updating the count in the test in lockstep.

### Hook contract

Hooks are stdin-driven shell scripts. They read JSON `{tool_name, tool_input}` from stdin, log to `${PROJECT_DIR_VAR:-$(pwd)}/{{LOG_DIR}}/kis-hooks-YYYY-MM-DD.log`, and `exit {{BLOCK_EXIT}}` to block. Templates depend on Python 3 being on PATH for JSON parsing (no `jq`). Keep the JSON parsing inline-Python idiom consistent — the prod-guard / trade-log hooks share the same shape.

## Conventions

- **Korean is the primary user-facing language** in skills, commands, hooks, and console output (banner, summaries). Code, identifiers, errors thrown to developers, and test assertions stay in English.
- **No emoji in code or commit messages.** Console output uses `✓` (✓), `✗` (✗), `⚠` (⚠), `─` (─), `═` (═) — keep that pattern, not literal symbols.
- **Account numbers and secrets must be masked.** `appkey`, `appsecret`, access/approval tokens, and `~/KIS/config/kis_devlp.yaml` contents must never be printed or written to a file. `shared/hooks/kis-secret-guard.sh.tmpl` enforces this for Claude/Gemini; `agents/cursor/rules/kis-safety.mdc` and `agents/codex/rules/default.rules` enforce the same policy for agents without PreToolUse.
- **Real-money (`prod`) orders require explicit user confirmation** with ticker/quantity/expected amount. Signals with strength `< 0.5` are skipped. This is asserted by hooks and by skill SKILL.md instructions — preserve it in any new skill.
- **Bash hooks must be executable.** The CLI runs `chmodShellScripts` recursively over `{AGENT_DIR}/hooks/` and chmods `codex-local.sh` at project root after install. If you add new shell scripts elsewhere, mirror that.
- **Never push to a non-feature branch.** Work on the branch the task specifies; `git push` is something the user authorizes per-request, not blanket.

## Known gotchas

- `test/smoke.js` line 34 asserts `shared/agents.md` exists, and `assembleAgent` copies it to `AGENTS.md` at the project root. The file is **not currently in the tree** — `npm run smoke` will fail and `AGENTS.md` will be missing from installs until it is added. If you touch the install flow, expect to either create `shared/agents.md` or adjust the assertion.
- The `prepublishOnly` script depends on `npm run smoke` passing, so the missing `shared/agents.md` also blocks publishing.
- `.gitignore` excludes `.claude/`, `.cursor/`, `.codex/`, `.gemini/`, `.mcp.json`, `AGENTS.md`, `codex-local.sh`, `gemini-extension.json` — these are *consumer* artifacts. Don't accidentally commit them when testing the installer locally.
