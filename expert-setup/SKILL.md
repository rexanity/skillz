---
name: expert-setup
description: Use when setting up a repo so coding agents can build the app to a high standard, when AGENTS.md or CLAUDE.md is missing, thin or outdated, when a project needs an expert council, product objectives, target users, a full user flow, brand or QA criteria written down, or when the user asks for an expert review of the whole codebase and a complete todo list.
license: MIT
argument-hint: "[setup | review | build]"
metadata:
  version: 1.1.0
---

# Expert Setup

Create the right experts for this project. Then have **them** write its objectives, user flow, brand, QA criteria and agent instructions, review the code, and say what is left to build.

The experts come first because everything else depends on them. A tendon specialist, a lyricist and a payments lead would each write a different QA doc. If the docs would look the same with other experts, the experts weren't used.

Experts do the work at every step, not just the review at the end. Every step uses **several experts with different angles**, each giving their own view before the views are combined:

| Step | Experts act as |
|---|---|
| Facts (2, again after 3) | Challengers of the objective and the main user |
| Docs (4) | Authors, then reviewers. The user flow, QA and domain rules loop until every seat passes |
| Checks (5) | QA and Engineering test the setup itself |
| Code review (6) | Reviewers, each running their own checks |
| Build (8) | A panel that plans, designs, builds and reviews, in a loop until every seat passes it |

## Modes

| Argument | Run |
|---|---|
| none | Steps 1–7: set up, then review the code and write the todo list |
| `setup` | Steps 1–5 and 7 |
| `review` | Steps 6–7. If there is no expert council yet, do steps 1–5 first |
| `build` | Step 8: work through the todo list |

## Step 1: Read the repo

Find out the following from the code, docs and git history, and note which file each answer came from:

- What it does, what type of product it is, what it runs on and its stack
- Stage: idea, prototype, built but not launched, in use, or earning money
- The real commands for test, lint, typecheck, build and run
- Where user data, money, secrets, AI models or regulated content are handled
- What has gone wrong before: bug-fix commits, reverts, issues, workaround comments
- Every existing instruction file, skill, product doc and design doc, for any agent tool
- Uncommitted changes, so you don't mix your edits with someone's work in progress

The README says what was planned. The code says what exists. Where they disagree, trust the code and record the gap for step 6.

## Step 2: Settle the basic facts

Draft the one-line purpose, the main user and their situation, the objective for now, what is out of scope, and how it makes money (if it does).

Then ask the user **one round of at most four questions**, covering only what the repo can't tell you and what would change the setup. Give your best guess as the recommended answer.

If nobody is there to answer, go with your best guess, mark it `Assumption:` in the file, and list all assumptions in the final report. Anything this skill says to ask about first stays as it is, and goes under "Decisions for the owner" in `docs/TODO.md` with your recommendation.

## Step 3: Create the experts

Follow [references/choosing-experts.md](references/choosing-experts.md). Describe the project's type (app, SaaS, game, ...), its domain **and** its shape, work out which seats they need, search for people at the top of each field, do their homework, test them, and **write the council to disk** in the format of [references/council-format.md](references/council-format.md).

Don't write any other doc until the council file exists and every seat passes its tests. If the repo already has a council, review it with the same tests and improve it.

Then go back to the step 2 facts with the council. Would the product and practitioner seats pick this main user and this objective? Correct your drafts. If they disagree with something the user said, raise it with the user and don't change it yourself.

## Step 4: The experts write the setup

Follow [references/how-experts-write.md](references/how-experts-write.md). In short: the council decides which docs this project needs, the lead experts for each doc decide what it contains and how it is laid out, and other seats review it before it is done. The user flow, QA and safety or domain rules go through a full review loop until every seat passes them.

**If docs already exist, the experts review and improve them in place.** Never start a second file for the same job. A finished plan or old brief is the exception: carry over what is still true, leave the original as history, and say in `AGENTS.md` which one wins.

- **Keep** rules that are specific and still true, in the owner's words. Many exist because something once went wrong.
- **Fix** commands that fail, paths that moved, and rules the code contradicts.
- **Add** what the experts find missing. **Merge** duplicates. **Cut** text that changes no decision.
- **Ask first** before removing or loosening a rule about safety, data, secrets, licences, privacy, deploys or git, and before changing a stated objective.

## Step 5: Check the setup

- Run every command in `AGENTS.md`, unless it deploys, spends money or touches real data. Fix or remove the ones that are wrong. If a command is right but fails, find out whether the repo or this machine is at fault. Repo problems, such as an undeclared dependency, go on the todo list; don't hide them by installing things until it passes. Machine problems go in the report.
- Every link resolves, and every path exists or is created when the app runs.
- Each rule is stated in full in one file, and no two rules conflict. An expert applying a rule and a check that tests it are not copies. A threshold written out twice is.
- `AGENTS.md` stays under about 200 lines, since it is loaded in every session.
- Agents can find the council. For Claude Code, link `.claude/skills/expert-council` → `../../.agents/skills/expert-council`, unless `.claude/skills` already links to `.agents/skills`. If the user uses Claude Code, `CLAUDE.md` imports the shared rules with `@AGENTS.md`.

## Step 6: The experts review the code and write the todo list

Follow [references/review-and-todos.md](references/review-and-todos.md). The list has to cover what is **missing** as well as what is broken, so that finishing it means the app is finished.

Don't fix code during the review. The user should see the list first.

## Step 7: Report

Keep it short, in this order:

1. What state the app is in, in one or two sentences, and the top three things to do
2. The experts chosen, why each domain seat is there, and what their reviews of the docs caught
3. What you created, changed or removed in an existing setup
4. Assumptions to confirm, and anything you could not check
5. Offer to start building from the top of the list

Leave the files uncommitted unless the user asked for a commit.

## Step 8: Build

Only when the user asks. Take items from `docs/TODO.md` from the top and run each one through the build loop in `AGENTS.md`: a panel of experts plans it, designs it, builds it and reviews it until every seat passes. Finish one item before starting the next. Stop and ask when an item needs a product decision, costs money, publishes something or can't be undone.

## Common mistakes

- Writing the docs first and adding experts' names afterwards
- Taking the first famous name instead of searching for the best fit
- Using one expert per task, or letting the same seats plan, build and approve the work
- Blending the experts into one voice, so that nobody disagrees
- Giving every project the same docs with the same headings
- Spending the effort on the council and then rushing the user flow and QA docs
- Calling a doc done after one draft, or passing it without trying to use it
- Writing principles or checks that would fit any repo ("write clean code", "test error states")
- Replacing a good existing `AGENTS.md`
- Describing the user flow as planned, when the code does something else
- Trusting a green test run, and never trying the app as a returning user or after something went wrong
- Making a todo list of lint fixes while the main user flow is unfinished
- Putting the project's name, code or customer details into web searches
