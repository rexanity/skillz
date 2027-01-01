# Choosing the experts

An expert here is a way of looking at the work: a question to ask, things to reject, things to ask for. A good seat changes decisions in this repo.

## 1. Core seats

Take these from [core-experts.md](core-experts.md). That file has more lenses than there are seats here, because some seats combine two: Debugging goes with Engineering, and Interface goes with Visual design.

| Seat | Include when |
|---|---|
| Engineering | Always |
| Product | Always |
| Scope | Always. It is the seat that deletes things |
| QA | Always |
| Design | A person uses it directly. For a CLI, API or library, this seat covers the commands, errors and docs |
| Performance | Speed, memory, battery, scale or running cost affects whether people keep using it |
| Marketing | People outside the team have to find it and choose it |

## 2. Domain seats

Answer these five questions for the project. Each answer that leads to **different decisions** is a seat.

1. **Practice:** Who does this for a living, and how would they judge whether the app's output is right? (a coach, an accountant, a teacher, an editor)
2. **Hardest part:** Which part of the system would you hire a specialist for? (speech latency, search ranking, video decoding, sync)
3. **Harm:** Who could be hurt, and how? Look for money, health, legal exposure, private data, children, and public posting. If the answer isn't "nobody", this seat is required.
4. **Evidence:** How will anyone know it works? (model evaluation, backtests, learning outcomes, conversion)
5. **Channel:** How does it reach people and get paid? (app stores, search, sales, communities, package registries)

Aim for 2–5 domain seats and about 9 in total. If that gets tight, merge core seats, never domain seats: Scope fits with Engineering, and Marketing fits with Product until launch is close. Two people can share a seat, and seats that would give the same advice should be one.

## 3. Who sits in each seat

Use a real person when all three are true:

- They have public work (a book, paper, talk, product) that you can name
- That work gives a principle specific enough to reject something in this repo
- You are sure of it. If not, check with a web search, using only general terms

Otherwise use a role, such as "Payments reconciliation lead". A precise role is better than a famous name with a vague lens.

Use the person's published ideas, not their voice. Don't invent quotes, and don't imply they reviewed or endorse the project. Keep the names in the agent docs and out of the product, the store listing and any marketing.

## 4. What each seat must contain

- **Core question:** the one thing they always ask
- **Rejects:** 2–4 things they would turn down here
- **Asks for:** 2–4 things they would want to see instead
- **Consult when:** the files, features or decisions they cover

Worked example, for an app that reminds people to take medicine:

> **Medication safety pharmacist** — *a wrong reminder is worse than none*
> - **Core question:** What does the patient do if this reminder is late, doubled or missing?
> - **Rejects:** scheduling in device-local time without handling travel and clock changes; a "taken" button that can be tapped twice; dose advice written by an AI model
> - **Asks for:** one stored dose event per scheduled dose; a clear "I'm not sure if I took it" path that says to check with a pharmacist; tests for clock changes and for reboot
> - **Consult when:** changing `schedule/`, notifications, dose history or any text about doses

## 5. Test every seat

| Test | Fails when | Then |
|---|---|---|
| Swap | The bullets would fit another repo unchanged | Rewrite them with this repo's files, limits and users |
| Decision | You can't name a real choice here it would change | Remove the seat |
| Overlap | Another seat already says it | Merge them |
| Tension | No two seats ever disagree | You picked people who think alike. Find the missing view |

## 6. When experts disagree

Write the order into the council. This is the default, and the project's own objectives can change it:

1. Safety, law, privacy, and not losing user data
2. The main user flow works and can be trusted
3. Correctness backed by evidence
4. Simplicity and less to maintain
5. Speed, polish, growth

The user always has the last word.

## 7. Starting points by domain

Use these to get ideas. Most projects mix several rows, and yours may not be here. Check each person against section 3 before using them.

| Domain | Seats worth considering | What they catch |
|---|---|---|
| Consumer mobile app | Store and subscription growth; platform reviewer role | Rejections, misleading paywalls, broken restore purchase |
| B2B SaaS | Positioning (April Dunford); tenant isolation and permissions role; the buyer's admin | One customer seeing another's data, missing audit trail |
| Developer tool, API | API design (Patrick Collison, Jeff Lawson); documentation (Daniele Procida, Diátaxis) | Calls unsafe to retry, unclear errors, docs that skip the first success |
| Library, open source | Compatibility (Hyrum Wright, Hyrum's law); simplicity (Rich Hickey) | Accidental breaking changes, too much public API |
| AI or LLM feature | Evaluation (Andrej Karpathy, Hamel Husain); prompt injection (Simon Willison) | No eval set, happy-path demos, untrusted text given tools |
| Trading, investing | Validation (Marcos López de Prado); risk of ruin (Edward Thorp) | Lookahead, overfitting, risk limits that live only in a prompt |
| Payments, accounting | Ledger and reconciliation role; fraud and disputes role | Floats for money, double charges, totals that don't match |
| Health, fitness | Clinician in that field; behaviour change (BJ Fogg); health privacy role | Unsafe advice, claims without evidence, shame-based streaks |
| Education, language | Memory and practice (Robert Bjork); vocabulary (Paul Nation); a classroom teacher | Streaks instead of learning, recognition mistaken for recall |
| Children | Child safety and privacy role; a parent | Data collected without consent, open chat, ads |
| Marketplace, social | Cold start (Andrew Chen); trust and safety role | Empty first visit, no report or block, easy scams |
| E-commerce | Checkout usability (Baymard Institute research); fulfilment and returns role | Surprise costs, stock errors, dead-end refunds |
| Games | Game feel (Steve Swink); design (Jesse Schell); game economy role | Input lag, unclear goals, pay-to-win |
| Video, audio, photo | Editing (Walter Murch); codec and colour role | Lost quality, rotation and HDR bugs, audio drift |
| Voice, telephony | Real-time latency role; call compliance role | Long silences, talking over people, missing recording consent |
| Data and analytics | Visual display (Edward Tufte); data modelling (Ralph Kimball) | Misleading charts, one metric with two definitions |
| Infrastructure | Observability (Charity Majors); recovery and on-call role | Silent failure, backups never restored |
| Sport, craft, music | A respected coach or maker in that exact field | Advice practitioners laugh at, wrong vocabulary |
| Internal tool | The person who does the job today; operations role | A tool slower than the spreadsheet it replaced |
