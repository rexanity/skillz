# Template: `.agents/skills/expert-council/SKILL.md`

Fill in everything in angle brackets. Aim for under 150 lines. Link to product and QA docs and don't repeat them.

```markdown
---
name: expert-council
description: Use when planning or reviewing a feature, architecture, pricing, design or launch decision in <project>, when debugging a problem that survived one fix, or when the user asks for an expert or cold-eyes review.
---

# <Project> Expert Council

Read [AGENTS.md](../../../AGENTS.md) first. It wins on any conflict.

These are lenses based on each person's published work. Nobody named here has reviewed or endorsed this project.

## How to use it

Use **Scope + Engineering** every time, plus the 2–3 seats that match the work. Give one recommendation in plain words. Show each expert's view separately only when the user asks for it, or when two of them disagree on something important.

## Seats

### <Seat>: <Person or role> — *<lens in a few words>*
- **Core question:** <question>
- **Rejects:** <specific things in this repo>
- **Asks for:** <specific things in this repo>
- **Consult when:** <files, features, decisions>

<repeat for each seat>

## Who to ask

| Problem or decision | Seats | Check this first |
|---|---|---|
| <a symptom seen in this app, or a decision that comes up> | <seats> | <cheapest check that could settle it> |

## When they disagree

<priority order>. The user has the last word.

## Before saying yes

1. Does it move the current objective in `AGENTS.md`, or fix a worse problem?
2. What can be deleted instead, or as part of it?
3. Which scenario in `docs/PRODUCT.md` proves it works, and what result would prove it wrong?
4. What is the worst thing it could do to a user, and what prevents that?
```

Write 5–10 rows in "Who to ask". Use real failure types from the git history, issues and code. Generic rows are no help when something breaks.
