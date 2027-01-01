---
name: expert-setup
description: Use when setting up a repo so coding agents can build the app to a high standard, when AGENTS.md or CLAUDE.md is missing, thin or outdated, when a project needs an expert council, product objectives, target users, user flow, brand or QA criteria written down, or when the user asks for an expert review of the whole codebase and a complete todo list.
license: MIT
argument-hint: "[setup | review | build]"
metadata:
  version: 1.0.0
---

# Expert Setup

When this is done, any coding agent that opens the repo knows what is being built, who it is for, what good looks like, which experts to think like, and what to work on next.

## Modes

| Argument | Run |
|---|---|
| none | Steps 1–7: set up, then review the code and write the todo list |
| `setup` | Steps 1–5 and 7 |
| `review` | Steps 6–7. If there is no expert council yet, do steps 1–5 first |
| `build` | Step 8: work through the todo list |

## What it creates

| File | Holds | Create when |
|---|---|---|
| `AGENTS.md` | Objectives, principles, commands, definition of done, doc rules | Always |
| `CLAUDE.md` | `@AGENTS.md` plus Claude-only extras | The user uses Claude Code |
| `.agents/skills/expert-council/SKILL.md` | The full expert lenses, loaded only when needed | Always |
| `docs/PRODUCT.md` | Users, user flow, scenarios, quality targets | Always |
| `docs/QA.md` | Release checks for this app | Always |
| `docs/BRAND.md` | Personality, voice, visual system | People outside the team see a UI or public pages |
| `docs/MARKETING.md` | Positioning, channels, pricing | Strangers have to find it and choose it |
| `docs/TODO.md` | Everything between the code today and the finished app | Step 6 |

If the repo already has a file for one of these jobs, under any name, use that file. Never start a second one beside it. The exception is a finished plan or an old brief: carry over what is still true, leave the original as history, and say in `AGENTS.md` which one wins.

Scale to the project. A small CLI needs a one-page `PRODUCT.md`. An internal or research tool needs no brand doc, just a line in `AGENTS.md` naming the file that holds its UI styles.

## Step 1: Read the repo

Find out the following from the code, docs and git history, and note which file each answer came from:

- What the app does, what it runs on (web, iOS, Android, CLI, API, library) and its stack
- Stage: idea, prototype, built but not launched, in use, or earning money
- The real commands for test, lint, typecheck, build and run, from package scripts, CI and Makefiles
- Where user data, money, secrets, AI models or regulated content are handled
- Every existing instruction file: `AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, `.cursor/rules`, `.github/copilot-instructions.md`, nested copies, skills, product and design docs
- Uncommitted changes, so you don't mix your edits with someone's work in progress

The README says what was planned. The code says what exists. Where they disagree, trust the code and record the gap for step 6.

## Step 2: Settle the project facts

Draft these from step 1: the one-line purpose, the main user and the situation they are in, the objective for now, what is out of scope for now, how it makes money (if it does), and the brand's personality.

Then ask the user **one round of at most four questions**, covering only what the repo can't tell you and what would change the setup. Give your best guess as the recommended answer. The main user, the current objective and the out-of-scope list are the usual ones.

If nobody is there to answer, go with your best guess, mark it `Assumption:` in the file, and list all assumptions in the final report. Don't present a guess as a fact. Anything this skill says to ask about first stays as it is, and goes under "Decisions for the owner" in `docs/TODO.md` with your recommendation.

## Step 3: Choose the experts

Follow [references/choosing-experts.md](references/choosing-experts.md). Start from [references/core-experts.md](references/core-experts.md) (engineering, product, design, marketing and others), then work out the domain seats this project needs. This is the step that matters most: generic experts produce generic rules.

## Step 4: Write or fix the setup

Write each part through the experts who own it, and build on the default guidelines in the templates:

| Part | Led by | Template |
|---|---|---|
| Expert council | All seats | [council-template.md](references/council-template.md) |
| Objectives, users, user flow, scenarios | Product + domain seats | [project-docs-templates.md](references/project-docs-templates.md) |
| Brand, marketing | Design, marketing | same file |
| QA criteria | QA + domain + risk seats | [qa-criteria.md](references/qa-criteria.md) |
| `AGENTS.md` | Engineering, after the others exist | [agents-md-template.md](references/agents-md-template.md) |

Then go round the council once. Each seat names the worst gap or mistake in the draft. Fix what holds up.

**If a setup already exists, review it and improve it in place:**

- **Keep** rules that are specific and still true, in the owner's words. Many exist because something once went wrong.
- **Fix** commands that fail, paths that moved, rules the code contradicts, and targets with no number.
- **Add** missing parts, and sharpen experts who fail the tests in `choosing-experts.md`.
- **Merge** duplicates into one place and link to it.
- **Cut** text that changes no decision.
- **Ask first** before removing or loosening a rule about safety, data, secrets, licences, privacy, deploys or git, and before changing a stated objective.

## Step 5: Check the setup

- Run every command you wrote in `AGENTS.md`, unless it deploys, spends money or touches real data. Fix or remove the ones that are wrong. If a command is right but fails, find out whether the repo or this machine is at fault. Repo problems, such as an undeclared dependency, go on the todo list; don't hide them by installing things until it passes. Machine problems go in the report.
- Every link resolves, and every path exists or is created when the app runs. No unfilled template placeholders are left. Naming patterns such as `docs/adr/NNN-<slug>.md` are fine.
- Each rule is stated in full in one file, and no two rules conflict. An expert applying a rule, a QA check for it and a scenario that tests it are not copies. A threshold or list written out twice is.
- `AGENTS.md` stays under about 200 lines, since it is loaded in every session. Move detail into the docs it links to.
- `.agents/skills/` is visible to the tools in use. For Claude Code, link `.claude/skills/expert-council` → `../../.agents/skills/expert-council`, unless `.claude/skills` already links to `.agents/skills`.

## Step 6: Review the code and write the todo list

Follow [references/review-and-todos.md](references/review-and-todos.md). Use the council, user flow and QA criteria you just wrote as the standard. The list has to cover what is **missing** as well as what is broken, so that finishing it means the app is finished.

Don't fix code during the review. The user should see the list first.

## Step 7: Report

Keep it short, in this order:

1. What state the app is in, in one or two sentences, and the top three things to do
2. The experts chosen and why each domain seat is there
3. What you created, changed or removed in an existing setup
4. Assumptions to confirm, and anything you could not check
5. Offer to start building from the top of the list

Leave the files uncommitted unless the user asked for a commit.

## Step 8: Build

Only when the user asks. Take items from `docs/TODO.md` from the top and follow the work loop in `AGENTS.md`. Finish and verify one item before starting the next. Stop and ask when an item needs a product decision, costs money, publishes something or can't be undone.

## Common mistakes

- Choosing famous names first and then looking for something for them to say
- Writing principles that would fit any repo ("write clean code", "delight users")
- Replacing a good existing `AGENTS.md` with the template
- Listing commands that were never run
- Trusting a green test run, and never trying the app as a returning user or after something went wrong
- Making a todo list of lint fixes while the main user flow is unfinished
- Putting the project's name, code or customer details into web searches
