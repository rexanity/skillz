# Default engineering guidelines

Starting points for `AGENTS.md`. The Engineering seat keeps what fits, sharpens it for this stack, and drops the rest. The owner's existing rules win over these.

**Design**
- Every fact lives in one place. If two places disagree, delete one.
- Things that do the same job share one shape. Don't build a new system beside the old one.
- Simple beats clever. Three similar lines beat an early abstraction.
- When time is short, do less of the right thing. Don't do the wrong thing faster.
- Fail loudly. Refuse bad input with a clear error. No silent fallbacks or swallowed errors.
- Delete replaced code in the same change.

**Build loop.** A panel of experts works on every stage: plan, design, build and review. No stage is one expert's view.

Each panel covers the angles that matter for the work, usually 3–5 seats:

| Angle | Asks |
|---|---|
| User | Does this help the person, in their real situation? |
| Practitioner | Would someone who does this for a living trust it? |
| Technical | Is it the right shape, fast enough, and easy to change? |
| Risk | Who or what could it hurt? |
| Simplicity | What can we leave out? |

**How a panel works.** Each seat gives its own view first, without seeing the others. Then compare them: where they agree, where they conflict, and what only one of them saw. Settle conflicts with the council's priority order and write down what was decided. Don't average the views into something nobody would defend.

1. **Plan.** The panel agrees the outcome for the user, what is left out, and the risks. Every seat that will review writes its acceptance checks **now**, before any code, so the work can fail them.
2. **Design.** At least two seats each propose an approach to anything users notice or that is hard to undo. The panel takes the best of each, and attacks the result before it's built. Settle the flow, screens, states and wording, or the data shape and interface. Update the user flow doc first.
3. **Build.** Engineering writes the code, starting with a failing test. The other seats build with it: the practitioner seat supplies real cases and correct values for the tests, Design checks the first working version on screen, and the risk and performance seats look at the parts they own as soon as those exist. If the plan turns out wrong, go back to step 1 and don't patch around it.
4. **Review.** Every seat on the panel reviews, plus QA and at least one seat that didn't plan or design it. Use fresh eyes: separate subagents or sessions if the tool has them, given the change, the acceptance checks and the council, but not the builder's reasoning. Each seat does its own "How they check" on the **running app**, then says:
   - **Pass**, with what it saw
   - **Must fix**, with evidence: a failed acceptance check, a broken hard rule, or harm to a user
   - **Later**, which goes to `docs/TODO.md` and doesn't block. Taste goes here
5. **Fix and review again** until every seat passes. Seats that said "must fix" look again, along with any seat the fix affects. One pass doesn't cancel another seat's "must fix". After three rounds, stop: the plan or design is wrong. Go back to step 1, or ask the owner.
6. **Close.** Meet the definition of done. Update the docs and the todo list. If something got past the panel, sharpen the seat that should have caught it.

**Match the panel to the work.** Anything users notice, or that touches data, money, safety or a hard rule, gets the full loop. A small fix needs Engineering, the seat that owns the area, and one other angle, in a quick plan and a review. A typo just needs a check. One agent can hold several seats, as long as it finishes each view before starting the next.

After one failed fix, stop guessing and ask the council.

**Definition of done**
- Tests cover the behaviour and pass. A bug fix starts with a test that failed.
- Tests check what callers and users see. A safe refactor doesn't break them, and a broken contract does.
- Lint, types and build are clean. No leftover TODOs or debug output.
- Every seat on the review panel passed it, on the running app.
- The QA checks for the changed area were done, and the result was seen, not assumed.
- Docs changed in the same change as the behaviour.
- "Live" means it was checked in production after the deploy.

**Ask first** before spending money, publishing, deploying, deleting data, or changing an objective.

**Git.** One branch per task. Stage only your own files. Don't push, merge or force-push unless asked. No secrets, customer data or large binaries.

**Data.** Schema changes go through migrations. Never drop or recreate tables, or overwrite a real database, without a backup and the owner's yes.

**Docs.** One home per fact; link, don't copy. Record decisions that are hard to undo, and why, in `docs/adr/`. Projects that run experiments also record what was tried and the numbers, and read that before proposing the next one. Delete plans once shipped.
