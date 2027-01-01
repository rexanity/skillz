# The council file: `.agents/skills/expert-council/SKILL.md`

This one file has a fixed shape, because agent tools have to find and load it. Everything inside the seats comes from the homework in [choosing-experts.md](choosing-experts.md). Aim for under 200 lines.

```markdown
---
name: expert-council
description: Use when planning or reviewing a feature, architecture, pricing, design or launch decision in <project>, when writing or changing its product, user flow, brand or QA docs, when debugging a problem that survived one fix, or when the user asks for an expert or cold-eyes review.
---

# <Project> Expert Council

Read [AGENTS.md](../../../AGENTS.md) first. It wins on any conflict.

These are lenses based on published work. Nobody named here has reviewed or endorsed this project.

## How to use it

Never decide from one angle. Use **Scope + Engineering** every time, plus the 2–3 or more seats that match the work. Each gives its own view before seeing the others. Then combine them into one recommendation in plain words. Show each expert's view separately only when the user asks for it, or when two of them disagree on something important.

## Seats

### <Seat>: <Person or role> — *<lens in a few words>*
- **Why them:** <the decision they were chosen for, and the work it rests on, linked>
- **Core question:** <question>
- **Great looks like:** <the bar in their field, with numbers, applied to this app>
- **Rejects:** <specific things in this repo>
- **Asks for:** <specific things in this repo>
- **How they check:** <what they would try or look at themselves, and what would fail>
- **Consult when / owns:** <files, features, decisions, and the docs they lead>

## Panels

The build loop in `AGENTS.md` uses this table. Every cell names several seats with different angles. Reviewers include at least one seat that didn't plan or design the work.

| Kind of work in this app | Plan | Design | Build with Engineering | Review |
|---|---|---|---|---|

## Who to ask when something is wrong

| Problem or decision | Seats | Check this first |
|---|---|---|

## When they disagree

<priority order>. The user has the last word.

## Before saying yes

1. Does it move the current objective in `AGENTS.md`, or fix a worse problem?
2. What can be deleted instead, or as part of it?
3. Which real situation proves it works, and what result would prove it wrong?
4. What is the worst thing it could do to a user, and what prevents that?
```

Write one panel row for each kind of work this app really has, such as "changes a loading rule" or "new paid feature". Fill "Who to ask" with 5–10 real failure types from the git history, issues and code.
