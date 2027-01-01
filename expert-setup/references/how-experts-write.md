# How the experts write the setup

There are no templates here on purpose. Each doc has an owner, a job and a bar. The experts decide the content, the sections and the layout. The lead holds the pen, but no doc is one expert's view: at least three seats with different angles contribute to each.

## 1. The council decides which docs are needed

Ask: what would an agent get wrong on this project without being told? Each answer belongs in a doc, led by the seat that knows it best.

These jobs nearly always need doing:

| Job | Usual home | Led by |
|---|---|---|
| Who it's for, what it must achieve, what it won't do | `docs/PRODUCT.md` | Product, with the practitioner seat |
| How people move through it | `docs/USER_FLOW.md` | Product and Design, with domain seats |
| How we know it's right | `docs/QA.md` | QA edits. **Every seat writes its own checks** |
| How agents work here | `AGENTS.md` | Engineering, written last |
| How it looks and sounds | `docs/BRAND.md`, if people outside the team see it | Design |
| Why anyone would choose it | `docs/MARKETING.md`, if strangers have to | Marketing |

Then add the docs **this** type and domain need, which are often the most valuable ones. A game needs its core loop and balance. A SaaS needs roles, permissions and billing states. A tendon app may need its loading and stop rules with sources. A trading system needs a risk policy. A language app needs its teaching method. A video app needs the list of footage it must handle. Skip or merge jobs that are small here.

## 2. Each doc goes through a review loop

Put the effort where a mistake costs most:

| Docs | Review |
|---|---|
| **User flow, QA, and domain docs with rules or safety in them** | The full loop below. These should be the longest and most detailed docs in the setup |
| Product, `AGENTS.md`, todo list | One review by three seats, then fix what they found |
| Brand, marketing | One review by two seats, then fix what they found |

**Work in parallel if your tool has subagents.** Once the council exists, give each doc's lead its own subagent with the council file, the repo facts and the bar below. Write `AGENTS.md` last. Without subagents, write the user flow first, since QA builds on it.

1. **Notes, one seat at a time.** Before drafting, each seat involved writes rough notes from its own point of view: what great looks like here, what it would refuse to ship, the cases outsiders miss, and the numbers it would hold the team to. Finish one seat before starting the next, so they don't blend into one voice. Keep the notes out of the repo.
2. **Draft.** The lead turns the notes into the doc, in whatever structure fits the material.
3. **Review.** At least three seats with different angles, including one that didn't contribute, review it separately. Use fresh eyes, such as a subagent, if the tool has them. They **use** the doc and don't just read it:
   - **User flow:** walk the running app with only the doc in hand, including the bad branches and coming back later. Every difference, dead end or missing screen is a finding.
   - **QA:** run a sample of the checks, always including the ones that block a release. Could someone else run each one and get the same answer? Then name a serious bug this list would miss.
   - **Product:** use it to decide on two features someone might really ask for.
   - **Brand:** write one new screen's text from it. Does it sound like the same app?
   - **Domain docs:** check the facts and numbers against the sources.
   - **`AGENTS.md`:** follow it as an agent new to the repo, through one small task on paper.
4. **Verdict.** Each seat says **pass**, or **must fix** with evidence: something wrong, missing, vague, untestable, or not needed.
5. **Revise and review again** until every seat passes. Seats that said "must fix" look again, along with any seat the change affects. Settle conflicts with the council's priority order, and record a close call as a decision. Most docs pass in two rounds. If one still fails after three, the disagreement is about the product: put it under "Decisions for the owner".

When all docs pass, the council reviews them **together** once: do the flow, QA checks, targets and rules agree, and does every risky step in the user flow have a QA check?

The same loop runs whenever one of these docs changes in an important way.

## 3. The bar for each doc

These say when a doc is good enough. They don't say what headings to use.

**Every doc**
- Another project could not use it after swapping the name.
- It rests on evidence: the code, the user's words, or a source you can link. Guesses are marked `Assumption:`.
- It says what is true today and what is still missing, and doesn't mix the two up.
- It uses the words of the people in that field and of the users, and has numbers where there are any.
- You can point at lines that are there because of a particular expert.

**Product.** An agent could use it to turn down a feature. One main user wins conflicts. Targets can be measured, and it's clear how.

**User flow.** An agent could rebuild any screen from it without guessing.
- It covers every screen, route, dialog, email and notification in the code, and where each action leads, with a diagram of the whole.
- It covers first use, coming back days later, leaving halfway, and every failure. Nobody is left without a next step.
- It says how the user notices and fixes it when the app or its AI is wrong.
- Real situations have fixed IDs and name the test that covers them, or `none`. Domain seats supply the ones a general developer would not think of.
- Each part is marked as working, partial or missing, from the code.
- A tool with no screens needs the same thing for install, first success, everyday use, upgrade and failure. That can be short and live in the product doc.

**QA.** See section 4.

**Brand.** Two people using it would make screens that look and sound like the same product. Each trait changes something visible. It starts from the colours, type and copy already in the code. Contrast is measured. No rebrand unless asked.

**Marketing.** It names what people use today and gives a reason to switch that a visitor can see for themselves. Competitor facts are looked up, linked and dated. It says which claims must not be made.

**`AGENTS.md`.** Every line changes what an agent does. It has the objective with numbers, what not to build, hard rules, tested commands, when a task is done, and where each doc is. It has the **build loop**, where a panel of experts plans, designs, builds and reviews each piece of work, adapted to this app. Engineering starts from [default-guidelines.md](default-guidelines.md) and adapts it. Domain seats add the hard rules of their field.

## 4. QA: each expert says how they would catch it failing

A generic checklist is the most common way this goes wrong. Ask every seat:

- What would you personally try, on what device, file, account or input?
- What exactly would you expect, as a number, a state or something you can see or hear?
- What is the failure you've seen in this kind of product that a green test run would miss?
- What must never happen, even once?

Then add:

- **This repo's own history.** Go through the bug fixes. Each kind of bug that reached someone gets a check.
- **The platform's traps.** Read [known-traps.md](known-traps.md) for the features this app has. It is there to prompt the experts, not to be copied in.
- **Every promise the app makes.** "Saved", "private", "paused", "in 2 minutes": check that it is so.

Each check needs the action, the expected result, and the reason when it isn't obvious.

| Weak | What an expert writes |
|---|---|
| Test audio playback | With the iPhone silent switch on and a podcast playing: opening the app leaves the podcast alone. Pressing Play gives sound. Closing the video resumes the podcast |
| Incoming calls work | Force-quit the app, lock the phone, call it. The full-screen call appears in under 2 s on Wi-Fi and on 5G |
| Exercises are appropriate | For every condition and stage, press "Harder" until it stops. No jumping exercise appears before the stage that allows it |
| Prices display correctly | Paywall in Japanese yen shows ¥500, not ¥500.00. In Brazilian real with large text, the price stays on one line |

Put the few checks that block a release first. Say which need a real device, which are automated and by which test, and **which checks to rerun when a given part of the code changes**. Every bug that reaches a user adds a check and a test.
