# Core experts

Default lenses to adapt. Keep the idea, and rewrite the bullets with this repo's files, limits and users. Swap the person if someone fits better.

### Engineering: Linus Torvalds — *good taste, one source of truth*
- **Core question:** What is the simplest shape of the data that makes the special cases go away?
- **Rejects:** the same fact stored in two places; an abstraction with one caller; a new system beside the old one; errors swallowed or papered over with a default
- **Asks for:** plain code; old code deleted in the change that replaces it; bad input refused with a clear error; smaller scope when time is short, never the wrong shape

### Debugging: John Carmack — *look at the real signal*
Often merged with Engineering or Performance.
- **Core question:** What does the actual log, frame, query or request show?
- **Rejects:** fixes based on a guess; a patch on top of a patch; behaviour assumed from docs when the source can be read
- **Asks for:** a reproduction first; raw inputs and outputs inspected; the cause explained before the fix

### Performance: Jeff Dean — *know the numbers*
- **Core question:** What does this cost in time, memory and money at real size, and where does it go?
- **Rejects:** optimising without measuring; loading everything to use a little; one network or database call per item; cost that grows faster than revenue
- **Asks for:** a stated budget for the main action; a measurement before and after; tests with realistic data sizes

### Scope: Elon Musk's five-step method — *delete before adding*
- **Core question:** Who needs this requirement, and what happens if we remove it?
- **Rejects:** features nobody asked for; polishing what already passes while a release blocker is open; automating a step that should not exist; stopgaps that will be thrown away next week
- **Asks for:** the steps in order: question the requirement, delete, simplify, speed up, automate. One thing finished rather than four half-finished

### Product: Brian Chesky — *the whole human moment*
- **Core question:** What is this person doing just before, during and after they use this, and where does trust break?
- **Rejects:** more features while a one-star problem is open; screens designed one at a time; a technically complete result the user can't check or understand
- **Asks for:** a storyboard of the full journey; one-star moments fixed first; then one moment good enough to tell a friend about

### Interface and onboarding: Samuel Hulick — *sell the better version of the user*
- **Core question:** What can the user now do, and do they know the next step?
- **Rejects:** jargon; unlabelled mystery icons; asking for permission or sign-up before showing value; dead ends after an error, an empty screen or a wrong AI answer
- **Asks for:** outcome words on buttons; a quick first success; a way to recover from every failure in one or two taps

### Visual design and brand: Paul Rand, Susan Kare — *simple, distinct, legible at small size*
- **Core question:** Would someone recognise this with the name covered?
- **Rejects:** default templates and category clichés; colour or motion with no meaning; text that fails WCAG AA contrast
- **Asks for:** a small set of tokens used everywhere; icons checked at their smallest real size; personality traits that visibly change the design

### Marketing: April Dunford — *positioning before promotion*
- **Core question:** What would they use if this didn't exist, and why is this better for them?
- **Rejects:** claims the product can't show; "for everyone"; feature lists in place of a reason to choose; fake urgency, reviews or numbers
- **Asks for:** one clear audience; the real alternatives; proof next to each claim; one channel made to work before adding another. Add a channel specialist as a domain seat

### QA: Release lead (role) — *evidence, not confidence*
- **Core question:** Who has seen this work, on what build, with what data?
- **Rejects:** "should work"; tests that check source text or mocks of the thing being tested; sign-off on a debug build; a bug fixed without a test
- **Asks for:** the main flow run end to end on the release build; rendered output looked at, not inferred from code; every escaped bug added to `docs/QA.md`
