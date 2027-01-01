# Template: `AGENTS.md`

Drop sections that don't apply and add what the domain needs. Every line should change what an agent does. If removing a line would cause no mistakes, remove it.

```markdown
# <Project> — Agent Instructions

Shared rules for every coding agent in this repo.

**Project:** <what it does, for whom, in one sentence>. **Stage:** <prototype | in use | earning>.

## Layout
- `<dir>/` — <what lives here, and what must not>

## Objectives (now)

**<The one thing that decides when this is ready.>**

1. <Outcome with a number: how good, how fast, how many>
2. <...>

**Not now:** <things an eager agent might build that we don't want yet>

## Guiding principles

- **<Seat> (<person>):** <lens, in this project's terms>
- <one line for each seat used in daily work. The details stay in the council>

Before locking a plan or after one failed fix, load `.agents/skills/expert-council/SKILL.md`.

## Hard rules
- <domain, safety, privacy, licence and data rules that must never be broken, with the check that enforces each one if there is one>
- Fail loudly. No silent fallbacks or swallowed errors.
- No secrets, customer data or large binaries in git.

## Work loop

1. Take the top open item in `docs/TODO.md`, or the user's request.
2. Read the docs for that area (table below). Consult the matching experts.
3. Write a failing test for the behaviour. Make it pass. Clean up.
4. Check the real thing: run the app, call the endpoint, open the output.
5. Meet the definition of done, then update the docs and the todo list.

Ask before: spending money, publishing, deploying, deleting data, or changing an objective.

## Definition of done
- Tests cover the behaviour and pass. A bug fix starts with a test that failed.
- Tests check what callers and users see, so a safe refactor doesn't break them.
- Lint, types and build are clean. No leftover TODOs or debug output.
- Loading, empty, error, offline and no-permission states are handled where they can happen.
- Text, colours and components follow `docs/BRAND.md`.
- The matching checks in `docs/QA.md` were done, and the result was seen, not assumed.
- "Live" means it was checked in production after the deploy.

## Commands

    <install>
    <run locally>
    <fast check, for every change>
    <full check, before a pull request>

## Documentation

| What | Where | When to read or update |
|---|---|---|
| Users, flow, scenarios, targets | `docs/PRODUCT.md` | Before changing behaviour |
| Brand and visual system | `docs/BRAND.md` | Before changing anything people see |
| Positioning, pricing | `docs/MARKETING.md` | Before changing public copy or prices |
| Release checks | `docs/QA.md` | Before a release. Add a line for every escaped bug |
| Decisions that are hard to undo | `docs/adr/NNN-<slug>.md` | When choosing X over Y |
| What we tried and learned | `docs/learnings/<area>.md` | Before proposing something similar |
| Open work | `docs/TODO.md` | Start and end of each task |

One home per fact. Link, don't copy. Delete plans once shipped.

## Git
- One branch per task. Stage only your own files.
- Don't push, merge or force-push unless the user asks.

## Database safety
- Schema changes go through migrations only. Never drop or recreate tables, or overwrite a real database, without a backup and the user's yes.
```

`CLAUDE.md` is then one line, `@AGENTS.md`, plus anything only Claude Code needs. If the repo already symlinks one file to the other, leave that alone.

Add a "Reporting results" section if the user wants reports in a set format. Add "learnings" only for projects that run experiments (ML, growth, pricing).
