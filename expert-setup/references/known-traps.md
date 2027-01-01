# Known traps

Real failures that pass code review and unit tests. Experts read the sections for features this app has, then write their own checks. Don't paste these into `docs/QA.md`. Platform and store rules change, so look up the current rule before relying on one.

**Anything with saved state**
- The screen says it's done ("paused", "saved") but only local screen state changed. Reload shows the truth.
- A rule is enforced where the item is created and bypassed where it is edited, swapped or imported.
- The same old evidence triggers an action again the next day.
- One bad value makes the whole save fail silently, or a stricter schema drops old records on read.
- An upgrade over real old data behaves differently from a fresh install.

**Dates and time**
- Clock changes make 23- and 25-hour days. "Today" differs between server and user. Streaks and schedules break while travelling.

**Money**
- Payment webhooks arrive twice, late or out of order.
- Currencies with no decimals (yen, won) are shown or charged 100 times off.
- Access isn't refreshed after a refund, a cancellation, or returning from the store's subscription page.
- "Manage subscription" is shown to lifetime owners and free users, where it leads nowhere.

**iPhone**
- The silent switch mutes video unless the audio session is set for playback. Setting that at launch stops the user's music.
- Crashes that appear only in the optimised release build, or only on real hardware with on-device models.
- Limited photo access, or permission removed later in Settings, leads to an empty screen.
- Videos that are rotated by metadata, or HDR, come out sideways or washed out.
- Review rejections: no in-app account deletion, no restore purchases, missing terms or renewal details on the paywall, privacy answers that don't mention the analytics SDK.

**Android**
- The system kills the app in the background, and half-finished work is gone on return.
- Battery saving delays or drops pushes and background work, more so on some brands.
- Code shrinking breaks something only in the signed release.
- Store product ID limits are found at submission time. Devices at 360 dp cut off text that fits elsewhere.

**Web**
- Opening a deep link directly gives a 404 on a static host.
- A service worker keeps serving the old version after a deploy.
- Safari can delete a site's stored data after days without a visit, which loses local-only data.
- Email scanners open one-time sign-in links before the user does.
- Autoplay with sound is blocked. Inputs under 16 px make iPhones zoom in.

**Server**
- List endpoints check permission and the single-item endpoint doesn't. An admin key skips row-level security.
- A scheduled job runs twice, or two workers pick the same item.
- Local dev servers accept requests from any website open in the browser.
- A migration that's instant on test data locks a large table.

**AI and ML**
- The cache key leaves out the prompt, model or code version, so a changed prompt replays old answers.
- Evaluation examples leaked into training or into the prompt.
- The score improves while the output a person reads gets worse.
- Text in an email, file or web page is followed as an instruction.
- The answer is cut off, empty or refused, and the app treats it as valid.

**Video, audio, images**
- A long file is loaded into memory whole. It works for 2 minutes and crashes at 2 hours.
- Sound drifts out of sync near the end. A file with no audio track fails.
- Exported graphics contain drawing glitches nobody saw, because nobody opened the file.

**Calls and voice**
- Voicemail is treated as a person. Dead air during a handover. Recording continues while a card number is read out.
- Sound drops when the phone locks or the headset changes mid-call.

**CLI and libraries**
- Works in the repo and fails when installed, because a file or dependency wasn't packaged.
- Breaks on paths with spaces, on Windows, or when output is piped.
- Exits with success after a failure.
