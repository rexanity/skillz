---
name: writing-skills
description: Use when creating a new agent skill, editing or refactoring an existing SKILL.md, or deciding whether instructions belong in a skill, AGENTS.md, CLAUDE.md, or an automated check.
---

# Writing Skills

## Core Principles

1. **Assume the model is already smart.** Only write non-obvious domain facts, exact commands/flags, file or token paths, invariants, and real failure modes the model cannot infer on its own. Cut tutorials, pep talks, and generic explanations.
2. **Single source of truth.** Never restate rules that already live in `AGENTS.md`, `CLAUDE.md`, ADRs, or CLI `--help`. Link to the canonical source (`[AGENTS.md](../../AGENTS.md)`) so two copies never drift.
3. **Verify deterministically — don't "unit-test" the LLM.** Do **not** spawn subagents with synthetic RED/GREEN roleplay or pressure scenarios to test markdown edits. Verify deterministic facts (frontmatter YAML, relative file links, scripts/CLI flags, repo guards) and refine prose when real tasks hit real friction.

## Where Instructions Belong

| Kind of rule | Put it in | Why |
|---|---|---|
| Mechanical constraint (imports, formatting, banned syntax, schema) | Linter, test, or repo guard | Deterministic code beats prose reminders |
| Always-on repo rule (applies on every turn) | `AGENTS.md` / `CLAUDE.md` | Loaded automatically at session start |
| On-demand project playbook (PR review, lab ops, audits, issue authoring) | `<repo>/.agents/skills/<name>/SKILL.md` (symlink `.claude/skills -> ../.agents/skills`) | Loaded only when that job runs |
| Cross-project personal workflow | `~/.agents/skills/<name>/SKILL.md` (symlinked into `~/.claude/skills/`) | Shared across repos and coding agents |

## Frontmatter & Discovery

Only `name` and `description` are pre-loaded at startup — `description` decides whether the agent opens `SKILL.md`.

```yaml
---
name: skill-name-with-hyphens
description: Use when [concrete triggers: tasks, user requests, commands, or error symptoms].
---
```

- **`name`:** Lowercase `a-z`, `0-9`, and `-` (max 64 chars), matching the folder name.
- **`description`:** Third-person, `<500` chars (hard cap `1024`). State **when to load** the skill using concrete triggers, user phrasing, tools, and symptoms.
- **Avoid the workflow-shortcut trap:** Do **not** compress a multi-step workflow summary into `description` — agents often follow the 1-line summary instead of reading `SKILL.md`.

```yaml
# Bad: workflow summary becomes a shortcut; agent skips reading SKILL.md
description: Reviews PRs by running pass 1 architecture check then pass 2 test check.

# Good: clear triggers without giving away a partial shortcut
description: Use when reviewing any pull request, checking PR readiness before merge, or auditing architecture and test quality on a diff.
```

Optional Claude Code frontmatter fields when needed:

| Field | Purpose |
|---|---|
| `disable-model-invocation: true` | User-invoked `/slash` command only (never auto-loaded) |
| `user-invocable: false` | Background reference only (hidden from `/` menu) |
| `argument-hint` | Autocomplete hint, e.g. `[pr-number]` |
| `allowed-tools` | Scoped tool permissions while active |
| `paths` | File globs that activate the skill |
| `context: fork` | Run inside an isolated subagent context |

## Directory Layout & Progressive Disclosure

Keep `SKILL.md` lean (**target `<200` lines**, hard ceiling **`400` lines**). Split heavy material one level deep so agents load it only when needed:

```
skill-name/
├── SKILL.md           # Overview, triggers, core workflow, links (<200 lines)
├── reference.md       # 100+ line lookup tables, rubrics, schemas, or API details
└── scripts/           # Executable helpers (run directly, not read for prose)
```

- Link sibling files with plain relative Markdown links: `[reference.md](reference.md)`.
- **Never** use `@file` imports inside skills — `@` force-loads files immediately and burns context window upfront.

## Writing the Body

Match specificity to fragility:

- **Fragile operations (low freedom):** Give exact copy-pasteable commands, environment variables, token file paths, and safety gates.
- **Judgment & design tasks (high freedom):** Give crisp decision lenses, ranked priorities, and explicit anti-patterns ("what to kill") rather than rigid scripts or 25-item checklists.
- **One real example:** One runnable example from a real task beats multi-language templates, fill-in-the-blank stubs, or dated war stories (*"In session 2025-10-03 we saw..."*).
- **Scannable structure:** Prefer Markdown tables and numbered steps over prose walls, ASCII boxes, or Graphviz `.dot` diagrams.

## Pre-Ship Check

- [ ] Frontmatter is valid YAML; `name` matches directory; `description` is third-person and trigger-focused.
- [ ] Every linked file, script path, and CLI flag exists and works.
- [ ] No duplicated rules from `AGENTS.md`, `CLAUDE.md`, or sibling skills.
- [ ] `SKILL.md` is concise (`<200–400` lines), with `100+` line reference tables or scripts split into sibling files.
- [ ] Repo guards / skill lints pass (when editing a repo skill).
