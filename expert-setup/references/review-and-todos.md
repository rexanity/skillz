# Review the code and write the todo list

The list is the full distance between the code today and the app described in `docs/PRODUCT.md` and `docs/USER_FLOW.md`, at the standard in `docs/QA.md` and the domain docs the council wrote.

## 1. Run it

Run the tests, lint, types and build from a clean install, and record the results.

Then use the app. Before starting it, find out what starting it changes: migrations, scheduled jobs, emails, paid calls, a shared database. Point it at throwaway data, or work in a copy. Stop everything you started when you finish.

Walking the flow once as a new user finds the least. The worst bugs are usually in what happens next, where tests often don't look. So also:

- **Come back later:** load data for a user on day 2, day 10 and after a long gap. Use the app's import, a seed script or a fake clock.
- **Take the bad branch:** give the answer that should stop, warn or refuse. Then reload and go to another screen. Does the app still act on it?
- **Repeat and interrupt:** do it twice, leave halfway, go back, enter something absurd.
- **Compare words with behaviour:** for each promise on screen ("we paused your plan", "saved", "private"), find the code that makes it true.

Update each Status in the user flow. What you can't run gets reviewed from the code and marked "not run".

## 2. Review in passes

Load the council and review as those experts, one seat at a time. Look at every part of the main flow from at least three angles, since a screen that Engineering passes can still fail the practitioner or the user. Something two seats found separately is probably important. Something only one seat could see is why that seat exists. Each one does what "How they check" says, and looks for what it rejects. These passes make sure nothing is skipped:

| Pass | Seats | Standard |
|---|---|---|
| **Missing:** walk the user flow step by step and screen by screen, then the real situations listed there | Product, domain | `USER_FLOW.md` |
| **Broken or unsafe:** data loss, security, privacy, money, wrong results | Engineering, risk | Hard rules, `QA.md` |
| **Domain:** would a practitioner trust the output? | Domain | Council, domain docs |
| **Experience:** states, copy, accessibility, brand | Design | `BRAND.md`, `QA.md` |
| **Foundations:** tests on the main flow, error reporting, deploy, rollback, speed | Engineering, performance, QA | `QA.md`, quality targets |
| **Going public:** store or site, pricing, legal pages, onboarding, analytics | Marketing | `MARKETING.md` |
| **Delete:** dead code, duplicate systems, features outside the objective | Scope | `AGENTS.md` |

Skip passes that don't apply. Give passes to subagents to run in parallel if your tool has them. Hand each one the council, the product doc and its own scope, and no suspected answers. In a small repo, do them yourself.

Cover the whole main flow before going deep anywhere. If parts of the repo were not reviewed, say which.

## 3. Check every finding

Before a finding goes on the list, open the code and confirm it. Look for the caller, guard or setting that would make it wrong. Drop it if it doesn't hold. If it is likely but unproven, write the item as a check to run ("Confirm whether ..."). Merge findings with the same cause into one item.

## 4. Write `docs/TODO.md`

If the team tracks work somewhere else, such as GitHub issues, write the file first and ask before creating anything there.

```markdown
# Todo

Finished when: <the objective from AGENTS.md, and the release section of QA.md passes>.
Reviewed: <date>, commit `<sha>`. Not reviewed: <areas, or "nothing skipped">.

## P0 — Fix now
Users can lose data or money, be harmed or exposed, or can't finish the main flow.

- [ ] **<What will be true when done>** `S|M|L`
  - Why: <what happens to the user today>. <Reproduced | From the code> (`path/file.ext:line`, or the missing flow step)
  - Done when: <a check someone can run>
  - Needs: <other item or a decision, if any>

## P1 — Needed for release
## P2 — Makes it better
## Decisions for the owner
- <question> — recommend <answer>, because <reason>
```

- **Order** items so the list can be worked from top to bottom: by priority, then by what unblocks the most, then smallest first.
- **Size** is `S` (one small change), `M` (a few files), `L` (split it before starting). Don't give time estimates.
- **Done when** must be observable. "Improve error handling" is not an item. "Upload failure shows a retry button and keeps the file" is.
- **Completeness:** every flow step and screen that isn't `works`, every situation with test `none` on the main flow, and every QA line known to fail has an item, or a reason in "Not now".
- **Restraint:** leave out style preferences and rewrites with no effect on users or on the next change. If P0 has more than about ten items, check that they all belong there.
- Remove finished items. Git keeps the history.

## 5. Review the list

Three seats review the list once, then fix what they found. Product checks that finishing it finishes the app. Each domain seat looks for what's missing from its area. Engineering checks the order and that every "Done when" can be tested. Scope cuts.
