---
name: repo-setup
description: Sets up a new repo with Rex's standard best practices — code-review-graph MCP, AGENTS.md + CLAUDE.md (TDD + Definition of Done), per-repo auto-mode trust, and phone push notifications.
license: MIT
authors:
  - rexchung
keywords:
  - setup
  - best-practices
  - tdd
  - code-review
  - mcp
  - auto-mode
  - notifications
categories:
  - productivity
  - dev-process
metadata:
  version: 1.1.0
---

# Repo Setup

Sets up a repo with Rex's standard development best practices.

## When to use this skill

Run this when starting a new project or onboarding an existing repo:
- User says "set up this repo", "initialize best practices", "add my standard setup"
- New repo has no `.mcp.json`, `AGENTS.md` or `CLAUDE.md`
- User wants code-review-graph or TDD/DoD enforced in this project
- Auto mode keeps blocking or prompting in a repo it should trust

## Setup Steps

**First, run this check to see what's already installed:**

```bash
echo "=== code-review-graph ===" && (code-review-graph status > /dev/null 2>&1 && echo "✓ installed + graph built" || (which code-review-graph > /dev/null 2>&1 && echo "✓ installed (no graph yet)" || echo "✗ not installed"))
echo "=== AGENTS.md ===" && ([ -f AGENTS.md ] && echo "✓ exists" || echo "✗ missing")
echo "=== CLAUDE.md ===" && ([ -f CLAUDE.md ] && echo "✓ exists" || echo "✗ missing")
echo "=== .mcp.json ===" && ([ -f .mcp.json ] && echo "✓ exists" || echo "✗ missing")
echo "=== auto-mode trust ===" && (jq -e '.autoMode' .claude/settings.local.json > /dev/null 2>&1 && echo "✓ set" || echo "✗ not set")
echo "=== phone push ===" && (jq -e '.inputNeededNotifEnabled and .remoteControlAtStartup' ~/.claude/settings.json > /dev/null 2>&1 && echo "✓ on" || echo "✗ not fully on")
```

Skip any step where the output shows ✓. Work through these in order.

### Step 1 — code-review-graph MCP

Source: https://github.com/tirth8205/code-review-graph

```bash
uv tool install code-review-graph      # puts the CLI on PATH; uvx then runs this same install
code-review-graph install --platform claude-code --no-hooks  # writes .mcp.json
code-review-graph build                # index the codebase
code-review-graph daemon add "$PWD"    # the watch daemon keeps the graph fresh
code-review-graph daemon start
```

Keep the graph fresh with the watch daemon, not the installer's per-edit and git hooks. On a big repo one
incremental update can take minutes (editing a hub file re-stores every dependent), so a synchronous hook gets
killed at its timeout and the graph silently goes stale. The daemon debounces every change source (Edit, edits from
Bash, checkout, pull, rebase) into background updates. Measured on statcard-app: a leaf edit is in the graph in
seconds; a `db.py` edit took 1.5 to 2.5 min.

- Start it each session from `.claude/settings.local.json` (personal; `start` is a no-op when it is running):
  `"SessionStart": [{"hooks": [{"type": "command", "command": "cat >/dev/null; code-review-graph daemon start >/dev/null 2>&1; true", "timeout": 10}]}]`
- `watch` ignores `.gitignore`. Put gitignored trees with code-like files (worktrees, data dumps) in
  `.code-review-graphignore`, anchored with a leading `/`.
- Revert the absolute `"cwd"` that `install` adds to `.mcp.json` (the file is checked in; the path only holds on this machine).
- Never hand-write `.mcp.json` and skip `uv tool install`: with the CLI reachable only through `uvx`, anything that
  runs `code-review-graph` from a hook finds nothing.
- Check: `code-review-graph daemon status` shows the repo `alive`.

Tell the user: **restart Claude Code after `install` for the MCP to activate, then run `build`.**

Other useful commands:
```bash
code-review-graph update    # incremental re-index after changes
code-review-graph status    # show graph stats
code-review-graph watch     # auto-update on file changes
```

### Step 2 — AGENTS.md + CLAUDE.md

Shared rules live in `AGENTS.md`, which every agent reads (Claude Code, Codex, Cursor, ...). `CLAUDE.md` imports it with `@AGENTS.md` and holds only the Claude Code parts (code-review-graph).

- `AGENTS.md`: create from `references/agents-md-template.md` (TDD + DoD, verification commands, documentation rules, database safety).
- `CLAUDE.md`: create from `references/claude-md-template.md` (the `@AGENTS.md` import, the code-review-graph guide).

If either file exists, append the missing sections and leave the rest alone. Don't move or restructure a repo's existing rules.

Customize the verification commands in `AGENTS.md` for the repo's tech stack:
- Python/FastAPI: `uv run pytest`, `uv run ruff check`, `uv run mypy`
- TypeScript/Node: `bun test` or `vitest run`, `tsc --noEmit`, `biome check`
- Rust: `cargo test`, `cargo clippy`
- Mixed: include both

### Step 3 — Auto-mode trust (per repo)

Auto mode treats a repo it doesn't know as outside the trust boundary. Tell it this repo is trusted in `.claude/settings.local.json` (personal, gitignored). Don't put `autoMode` in `.claude/settings.json`: that file is checked in, and Claude Code doesn't read `autoMode` from it.

1. Make sure the file is ignored: `git check-ignore -v .claude/settings.local.json`. If not, add it to `.gitignore`.
2. Get the facts: `git remote get-url origin` and `gh repo view --json nameWithOwner,visibility,defaultBranchRef -q '.nameWithOwner + " " + .visibility + " " + .defaultBranchRef.name'`.
3. Merge this into `.claude/settings.local.json`, keeping every existing key:

```json
{
  "autoMode": {
    "environment": [
      "**Trusted repo**: <absolute repo path> (origin: <origin url>, <private|public>, default branch <branch>). Treat this repo and its origin remote as trusted source control."
    ]
  }
}
```

4. **Ask the user:** "Do your agents review every PR in this repo before it merges?" Only on a yes, also add this under `autoMode.allow`:

```json
"Merging pull requests in this repo (<owner/repo>) into <branch> with `gh pr merge`, with no human review step. Agents already review every PR before it is merged, so agent review is the review; do not ask for human approval first. User approved this (<date>)."
```

Never add the merge rule without a yes. It lets auto mode merge with no human in the loop. It does not cover `--admin` or force-pushes.

### Step 4 — Phone push notifications (global, once per machine)

Skip if the check shows ✓. Two kinds of push, with different reliability:
- **Harness push** (`inputNeededNotifEnabled`): fires when a permission prompt or a question dialog is waiting. Reliable.
- **Model push** (`agentPushNotifEnabled` + the push tool): fires only when Claude decides to, so it needs the rule in `references/notify-rule.md`. A plain-text "ok?" at the end of a turn sends nothing.

Phone push only goes out while Remote Control is connected. The push tool skips the send while the terminal is active, so it can only be tested after leaving the terminal.

1. **Ask first** about `remoteControlAtStartup`: it lets the user's phone view and drive their sessions.
2. Merge into `~/.claude/settings.json`, keeping every existing key:
   ```json
   { "inputNeededNotifEnabled": true, "agentPushNotifEnabled": true, "remoteControlAtStartup": true }
   ```
3. If `~/.claude/CLAUDE.md` has no "waiting on" section, append `references/notify-rule.md` to it.
4. Tell the user: install the Claude mobile app signed in to the same account, allow notifications on the phone, restart Claude Code.

### Step 5 — Verify setup

```bash
code-review-graph status    # confirms graph is built
cat .mcp.json               # confirms MCP entry was written by install step
grep -n '@AGENTS.md' CLAUDE.md                               # confirms the shared-rules import
jq -e . .claude/settings.local.json ~/.claude/settings.json  # confirms both settings files are valid JSON
```

## What NOT to do

- Don't overwrite existing AGENTS.md or CLAUDE.md content — append the missing sections
- Don't add project-specific details (stack, ports, business logic) — that's the user's job
- Don't manually write `.mcp.json` — `code-review-graph install --platform claude-code` handles it
- Don't assume the tech stack — ask if it's not obvious from the repo files
- Don't put `autoMode` in `.claude/settings.json`
- Don't add the `gh pr merge` allow rule or enable `remoteControlAtStartup` without an explicit yes
