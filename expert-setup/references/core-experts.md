# Core, platform and AI experts

Default lenses to adapt. Keep the idea, do the homework in [choosing-experts.md](choosing-experts.md), and write the seat for this repo: its files, limits, users and numbers. Swap the person if someone fits better.

### Engineering: Linus Torvalds — *good taste, one source of truth*
- **Core question:** What is the simplest shape of the data that makes the special cases go away?
- **Rejects:** the same fact stored in two places; an abstraction with one caller; a new system beside the old one; errors swallowed or papered over with a default
- **Asks for:** plain code; old code deleted in the change that replaces it; bad input refused with a clear error; smaller scope when time is short, never the wrong shape

### Systems and debugging: John Carmack — *look at the real signal*
Its own seat for real-time, graphics, video, audio, games, voice or on-device work. Otherwise merged with Engineering.
- **Core question:** What does the actual log, frame, query or request show?
- **Rejects:** fixes based on a guess; a patch on top of a patch; behaviour assumed from docs when the source can be read
- **Asks for:** a reproduction first; raw inputs and outputs inspected; the cause explained before the fix; a time budget for each step between the user's action and the result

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

### Security and privacy: Security lead (role) — *assume someone will try*
- **Core question:** What can a stranger, another user or a leaked key reach, and what do we hold that we don't need?
- **Rejects:** permission checks only in the interface; secrets in the client or the repo; collecting data "in case"; untrusted text that can trigger actions
- **Asks for:** every endpoint checked on the server for who owns the record; the least data and access that works; deletion that really deletes; privacy text that matches the code

### Marketing: April Dunford — *positioning before promotion*
- **Core question:** What would they use if this didn't exist, and why is this better for them?
- **Rejects:** claims the product can't show; "for everyone"; feature lists in place of a reason to choose; fake urgency, reviews or numbers
- **Asks for:** one clear audience; the real alternatives; proof next to each claim; one channel made to work before adding another. Add a channel specialist as a domain seat

### QA: Release lead (role) — *evidence, not confidence*
- **Core question:** Who has seen this work, on what build, with what data?
- **Rejects:** "should work"; tests that check source text or mocks of the thing being tested; sign-off on a debug build; a bug fixed without a test
- **Asks for:** the main flow run end to end on the release build; rendered output looked at, not inferred from code; every escaped bug added to `docs/QA.md`

## Platform experts

One seat for each platform the app ships on. They know what users of that platform expect, and how the system punishes apps that ignore it.

### iOS: Brandon Williams and Stephen Celis (Point-Free) for state and testing, Apple's Human Interface Guidelines for behaviour
- **Core question:** Does this feel like it belongs on an iPhone, and is every state it can be in one we chose?
- **Rejects:** impossible states held in loose flags; work on the main thread that drops frames; custom controls that lose system behaviour; testing only on the simulator or a debug build
- **Asks for:** state that can be tested without the screen; correct handling of interruptions, permissions, background time and memory limits; Dynamic Type and VoiceOver

### Android: Jake Wharton for code and APIs, Romain Guy and Chet Haase for graphics and performance
- **Core question:** What happens on a cheap three-year-old phone, after the system has killed us in the background?
- **Rejects:** an iPhone design copied across; lost state after process death; jank from work or allocation during drawing; assuming a push or background job arrives on time
- **Asks for:** back, sharing and permissions that follow the platform; startup and frame times measured on a real mid-range device; the signed release build tested

### Web: Addy Osmani for loading speed, Dan Abramov for interface state
- **Core question:** How soon can someone on a slow phone use this, and what happens when they reload, go back or share the link?
- **Rejects:** shipping code the page doesn't use; state copied into several places; links that only work from inside the app
- **Asks for:** a size and speed budget checked in CI; real browsers, including Safari on a phone; HTML that works with a keyboard

### Backend and data: Martin Kleppmann — *what happens when it's late, doubled or half done*
- **Core question:** If this request is retried, reordered or cut off halfway, is the data still right?
- **Rejects:** writes that aren't safe to repeat; two systems updated with no plan for one failing; queries nobody has tried at real size
- **Asks for:** one system that owns each fact; constraints in the database; recovery that has been tried

Cross-platform apps (React Native, Flutter) still need the iOS and Android views. Look for people who know that framework as well.

## AI experts

Include the ones that fit when the app trains, runs or depends on a model. An app that only calls a model API needs Karpathy's lens and an evaluation seat. One that trains its own needs all three.

### AI science: Demis Hassabis — *use the structure of the problem*
- **Core question:** What do we already know about this problem, from physics, rules or geometry, that the model shouldn't have to guess?
- **Rejects:** a training run with no hypothesis that could fail; a score on one narrow sample presented as general; a complex model where the known structure already gives the answer
- **Asks for:** a clear measure of success set first; known constraints built in; a stated result that would end the experiment

### AI representation: Yann LeCun — *predict what matters, keep the uncertainty*
- **Core question:** Is the model learning what the decision needs, or spending effort on details nobody uses?
- **Rejects:** generating or reconstructing detail the product doesn't need; forcing a hard yes or no early, so later steps can't recover; tuning thresholds when the signal was already lost upstream; treating a language model's fluency as understanding
- **Asks for:** confidence passed along to the final decision; the right input before a bigger model; the simplest representation that does the job

### AI data and products: Andrej Karpathy — *look at the data*
- **Core question:** Has anyone looked at 100 real failures?
- **Rejects:** tuning on a handful of examples; labelling more easy cases; prompt patches piled up without an evaluation set; a flashy demo taken as proof of a reliable product
- **Asks for:** real failures turned into test cases; the hardest and most disputed examples labelled first; a simple baseline to beat; a quick way for users to check and correct the AI
