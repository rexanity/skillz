# Choosing the experts

An expert here is a way of looking at the work: a question to ask, things to reject, things to ask for. A good seat changes decisions in this repo.

## 1. Core seats

Take these from [core-experts.md](core-experts.md). Interface and Visual design usually share the Design seat.

| Seat | Include when |
|---|---|
| Engineering | Always |
| Product | Always |
| Scope | Always. It is the seat that deletes things |
| QA | Always |
| Design | A person uses it directly. For a CLI, API or library, this seat covers the commands, errors and docs |
| Performance | Speed, memory, battery, scale or running cost affects whether people keep using it |
| Security and privacy | It has accounts, personal data, payments, uploads, a public endpoint, or AI that reads untrusted text |
| Platform: iOS, Android, web, backend | One seat for each platform it ships on |
| Systems (Carmack) | It is real-time, graphics, video, audio, a game, voice or on-device |
| AI (Hassabis, LeCun, Karpathy) | It trains, runs or depends on a model |
| Marketing | People outside the team have to find it and choose it |

## 2. Type, domain and shape seats

First describe the project in three ways, because each leads to different experts:

- **Type:** consumer app, SaaS, game, marketplace, shop, developer tool, internal tool, and so on. This decides what success means and which numbers matter. A game has to be fun, a SaaS has to be renewed, an app has to be opened again tomorrow.
- **Domain:** the field it's about. Tendon rehab, Cantonese lyrics, options trading.
- **Shape:** how it works, whatever the field. Say how people use it, where the work happens, and how it earns. "Daily habit app, offline, 3D viewer, no account." "Camera app with on-device AI and a one-off purchase." "Team dashboard with live data, paid per seat."

Basketball can be a stats SaaS for clubs, a highlight app for parents or an arcade game. The field is the same and the councils should be very different. Look for people who have built or studied **that type and shape**, as well as people from the field. If a project is two types at once, such as a game with a marketplace, cover both.

Then answer these five questions for the project. Each answer that leads to **different decisions** is a seat.

1. **Practice:** Who does this for a living, and how would they judge whether the app's output is right? (a coach, an accountant, a teacher, an editor)
2. **Hardest part:** Which part of the system would you hire a specialist for? (speech latency, search ranking, video decoding, sync)
3. **Harm:** Who could be hurt, and how? Look for money, health, legal exposure, private data, children, and public posting. If the answer isn't "nobody", this seat is required.
4. **Evidence:** How will anyone know it works? (model evaluation, backtests, learning outcomes, conversion)
5. **Channel:** How does it reach people and get paid? (app stores, search, sales, communities, package registries)

Aim for 3–6 seats from the type, domain and shape together. A full council is usually 8–12 seats, and a small project needs fewer. That's fine, because each piece of work uses a panel of 3–5 and not the whole council. If it gets too big, merge core seats and keep the domain ones. Two people can share a seat, and seats that would give the same advice should be one.

## 3. Find the best person for each seat

**The bar:** for this field, someone at the level of Hassabis in AI or Carmack in real-time systems. That means a person who shaped how the field works, whose work other experts build on. In a small field that may be someone few outsiders know, such as the coach other coaches learn from. Being famous in general, or having many followers, doesn't count.

The first name that comes to mind is often the most famous, not the best fit. Spend the search on the 2–4 seats that matter most here: the practitioner, the hardest part, and the risk. Core and platform seats use the suggested person unless one clearly doesn't fit, and need no search. If you can search in parallel, do. For each seat you search:

1. **Describe the need before any name.** Write down the hardest decision this seat will make in this repo. "When does an Achilles plan move from slow strength work to jumping?" finds a better expert than "sports medicine".
2. **List 3–5 candidates from different places.** Search, in general terms, for:
   - who wrote the guideline, standard or textbook the field uses
   - who practitioners name when they argue about this exact problem
   - who built the product or system that handles it best
   - who is known for showing how it goes wrong
3. **Compare them** on fit to the exact problem, principles specific enough to reject something here, hands-on experience, whether their view is current or has been overtaken, and whether they add something the other seats don't.
4. **Try out the top two.** Put the same real decision from this repo to each. Keep the one whose published work gives the more specific answer, one you could check.
5. **Look for their critics.** If the view is contested, say so in the seat, or give the critic a seat when the disagreement matters here.

Use a real person only if you can name the work and have confirmed it says what you claim. Otherwise use a role, such as "Payments reconciliation lead". A precise role is better than a famous name with a vague lens. Core seats already have a suggested person; swap them when the search finds a better fit.

Use the person's published ideas, not their voice. Don't invent quotes, and don't imply they reviewed or endorse the project. Keep the names in the agent docs and out of the product, the store listing and any marketing.

## 4. Do the homework, then write the seat

A seat is only as good as what it knows. Before writing a seat you searched for, learn what that expert would know about **this** project. For core seats, reading their part of the code is enough:

- Read the parts of the code and docs they own, the way they would.
- Find the standards their field uses: guidelines, published thresholds, rules, accepted tests. Search the web in general terms, and keep links to what you rely on.
- List the classic failures in this kind of product, and look for signs of them here.
- Note what practitioners call things, and what makes them distrust a tool.

If all you can write is common sense, you haven't done this yet, or the seat isn't needed.

Each seat then contains:

- **Core question:** the one thing they always ask
- **Great looks like:** the bar in their field, with numbers, applied here
- **Rejects:** 2–4 things they would turn down here
- **Asks for:** 2–4 things they would want to see instead
- **How they check:** what they would try themselves, and what would count as failing
- **Consult when / owns:** the files, features and decisions they cover, and the docs they lead

Worked example, for an app that reminds people to take medicine:

> **Medication safety pharmacist** — *a wrong reminder is worse than none*
> - **Core question:** What does the patient do if this reminder is late, doubled or missing?
> - **Great looks like:** every scheduled dose has exactly one outcome on record; reminders arrive within a minute, including after a restart
> - **Rejects:** scheduling in device-local time without handling travel and clock changes; a "taken" button that can be tapped twice; dose advice written by an AI model
> - **Asks for:** one stored dose event per scheduled dose; a clear "I'm not sure if I took it" path that says to check with a pharmacist
> - **How they check:** set a dose for 2:30 am on the night the clocks change; restart the phone five minutes before a dose; tap "taken" twice, then open the history
> - **Consult when / owns:** changing `schedule/`, notifications, dose history or any text about doses. Leads `docs/DOSING_RULES.md`

## 5. Test every seat

| Test | Fails when | Then |
|---|---|---|
| Swap | The bullets would fit another repo unchanged | Rewrite them with this repo's files, limits and users |
| Decision | You can't name a real choice here it would change | Remove the seat |
| Overlap | Another seat already says it | Merge them |
| Tension | No two seats ever disagree | You picked people who think alike. Find the missing view |
| Coverage | A past bug, a hard decision or a risky area in this repo is one no seat would have caught | Add the seat, or sharpen one |

## 6. When experts disagree

Write the order into the council. This is the default, and the project's own objectives can change it:

1. Safety, law, privacy, and not losing user data
2. The main user flow works and can be trusted
3. Correctness backed by evidence
4. Simplicity and less to maintain
5. Speed, polish, growth

The user always has the last word.

## 7. Starting points by type, domain and shape

Use these to start the search, not to end it. Most projects mix several rows, and yours may not be here. Put each person through section 3 like any other candidate.

**By product type:**

| Type | Has to get right | Numbers that matter | Seats worth considering | What they catch |
|---|---|---|---|---|
| Consumer app | The first minute, and a reason to come back | First success, day 1/7/30 return, rating | Habit and retention (BJ Fogg); store and subscription growth role | Slow start, misleading paywall, store rejection |
| SaaS | Reliable daily work for a team, and a clear buyer | Activation, renewal, churn, uptime | Positioning (April Dunford); product discovery (Marty Cagan); tenant isolation and permissions role; the buyer's admin | One customer seeing another's data, no audit trail, no way to import or export |
| Game | The core loop is fun before anything else is added | Session length, return rate, frame time, where players quit | Game feel (Steve Swink); design (Jesse Schell, Raph Koster); systems (Carmack); economy and balance role; playtesters | Input lag, unclear goals, a dominant strategy, pay-to-win |
| Marketplace | Enough on both sides, and trust between strangers | Time to first match, repeat rate, disputes | Cold start (Andrew Chen); trust and safety role; payouts role | Empty first visit, scams, deals taken off the platform |
| Social, community | A good first feed, and safety | Posts per member, replies, reports handled | Community design (Amy Jo Kim); moderation role | Nothing to see, no block or report, pile-ons |
| Shop | Finding, trusting and paying with no surprises | Conversion, returns, stock accuracy | Checkout usability (Baymard Institute research); fulfilment and returns role | Surprise costs, stock errors, dead-end refunds |
| Developer tool, API | The first success in minutes, and no surprises after | Time to first working call, error rate | API design (Patrick Collison, Jeff Lawson); documentation (Daniele Procida, Diátaxis) | Calls unsafe to retry, unclear errors, docs that skip the first success |
| Library, open source | A small, stable interface | Breaking changes, issues per release | Compatibility (Hyrum Wright); simplicity (Rich Hickey) | Accidental breaking changes, too much public API |
| Content, media | Something worth returning for, easy to find | Return visits, completion, search traffic | An editor in that field; search role | Thin pages, slow loading, no reason to subscribe |
| Internal tool | Faster than what people do today | Time per task, errors, people still using the old way | The person who does the job; operations role | Slower than the spreadsheet it replaced |

The type also changes the setup itself. A game needs its core loop, controls and balance written down, and QA that includes watching people play. A SaaS needs roles and permissions, billing states and an incident plan. An app needs store rules and what happens on day 2.

**By domain:**

| Domain | Seats worth considering | What they catch |
|---|---|---|
| AI or LLM feature | The AI experts in `core-experts.md`; evaluation (Hamel Husain); prompt injection (Simon Willison) | No eval set, happy-path demos, untrusted text given tools |
| Computer vision | Recognition (Kaiming He, Jitendra Malik); geometry (Andrew Zisserman, Marc Pollefeys) | Small objects lost by downsizing, camera motion taken for action |
| Trading, investing | Validation (Marcos López de Prado); risk of ruin (Edward Thorp) | Lookahead, overfitting, risk limits that live only in a prompt |
| Payments, accounting | Ledger and reconciliation role; fraud and disputes role | Floats for money, double charges, totals that don't match |
| Health, fitness | Clinician in that field; behaviour change (BJ Fogg); health privacy role | Unsafe advice, claims without evidence, shame-based streaks |
| Education, language | Memory and practice (Robert Bjork); vocabulary (Paul Nation); a classroom teacher | Streaks instead of learning, recognition mistaken for recall |
| Children | Child safety and privacy role; a parent | Data collected without consent, open chat, ads |
| Video, audio, photo | Editing (Walter Murch); codec and colour role | Lost quality, rotation and HDR bugs, audio drift |
| Voice, telephony | Real-time latency role; call compliance role | Long silences, talking over people, missing recording consent |
| Data and analytics | Visual display (Edward Tufte); data modelling (Ralph Kimball) | Misleading charts, one metric with two definitions |
| Infrastructure | Observability (Charity Majors); recovery and on-call role | Silent failure, backups never restored |
| Sport, craft, music | A respected coach or maker in that exact field | Advice practitioners laugh at, wrong vocabulary |

**By product shape:**

| Shape | Seats worth considering | What they catch |
|---|---|---|
| Camera app | Computational photography (Marc Levoy); camera app craft (Ben Sandofsky, Halide) | Missed moments, slow shutter, controls nobody can use one-handed |
| On-device AI | Systems (Carmack); the platform seat; model size and efficiency (Song Han) | Heat, battery, memory crashes, a model too slow on older phones |
| Real-time voice or video | Real-time media (Justin Uberti, WebRTC); conversation design role | Delay, echo, dropped calls, talking over people |
| Offline or local-first | Sync and ownership (Martin Kleppmann, Ink & Switch) | Lost edits, conflicts, data stuck on one device |
| Creative tool, editor | Direct manipulation (Bret Victor); someone who works in the leading tool daily | No live preview, weak undo, hidden modes |
| 3D or graphics on the web | Three.js (Ricardo Cabello); real-time rendering role | Slow loading, overheating phones, no fallback |
| Daily habit | Behaviour change (BJ Fogg); a person who quit similar apps | Guilt, lost streaks, no small version for bad days |
| Chat or agent | Trust and tool safety (Simon Willison); conversation design role | Blank-box confusion, actions nobody approved |
| Subscription app | Pricing and billing (Patrick McKenzie); retention role | Underpricing, failed cards, hard-to-cancel plans |

## 8. Keep the council sharp

The council is never finished. Change it when:

- a bug gets past a seat that should have caught it: sharpen its "How they check"
- the app moves into a new area: search for a new seat
- a seat hasn't changed a decision in a long time: merge or remove it
