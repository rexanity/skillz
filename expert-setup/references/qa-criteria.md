# QA criteria

Source list for `docs/QA.md`. Take the sections that fit, rewrite each line with this app's real screens, commands and limits, and drop the rest. "Check that sign-in works" is useless. "Sign in with an expired magic link and see the resend button" is a check.

Each line in `docs/QA.md` needs an action and an expected result. Mark the ones that can be automated and link the test.

## Every app
- [ ] The full main flow works on a **fresh install or new account**, on the release build
- [ ] The same flow works for a returning user with old data, straight after an upgrade
- [ ] Each step is tried with: nothing, one, many, far too many, and malformed input
- [ ] Double tap, back, refresh, cancel, and closing halfway leave no duplicate or half-saved data
- [ ] Network off, slow, and lost mid-action: the user is told, keeps their work and can retry
- [ ] Every error message says what happened and what to do next
- [ ] Anything the app produces (image, video, PDF, email, export) is opened and looked at
- [ ] Dates, time zones, long names, other languages, emoji and large numbers display correctly
- [ ] Logs and errors reach someone, and contain no secrets or personal data

## Accounts, data, security
- [ ] User A can't read or change user B's data by changing an ID, on **every** endpoint
- [ ] Permissions are checked on the server, not only hidden in the interface
- [ ] Secrets are absent from the repo, the client bundle and the logs
- [ ] Input is validated on the server. Uploads are limited by size and type
- [ ] Delete and export account data work, and match the privacy policy
- [ ] A backup has actually been restored once

## Payments
- [ ] Buy, cancel, renew, refund, failed card, and restore each end in the right access
- [ ] Repeated webhooks or double submits charge once
- [ ] The price shown equals the price charged, including tax, currency and renewal terms
- [ ] Paid features lock and unlock correctly when the app is offline or relaunched

## Interface
- [ ] Smallest supported screen and largest supported text size: nothing cut off or overlapping
- [ ] Keyboard only and screen reader can complete the main flow. Focus is visible
- [ ] Contrast meets WCAG AA. Colour is never the only signal. Touch targets are at least 44 pt (48 dp on Android)
- [ ] Light and dark mode, if both are supported
- [ ] Every screen has loading, empty, error and success states

## Web
- [ ] Current Chrome, Safari and Firefox, plus Safari on a real iPhone
- [ ] Main page is usable quickly on a mid-range phone with a slow connection (set a number)
- [ ] Links work when opened directly, when signed out, and when shared (title, image)

## Mobile
- [ ] Tested on **real devices**, including the oldest supported one
- [ ] Permission denied, and permission removed later in Settings, both have a way forward
- [ ] Interruptions: call, lock screen, background, low storage, low battery, silent switch
- [ ] Store rules: privacy answers match what is collected, purchases can be restored, reviewers can use the app without special setup
- [ ] iOS and Android match, or the difference is on purpose and written down

## API, CLI, library
- [ ] The quick start works when copied exactly, on a clean machine
- [ ] Wrong input gives a useful message and the right status or exit code
- [ ] Writes are safe to retry. Limits and timeouts are documented
- [ ] Breaking changes are versioned and listed

## AI and ML
- [ ] A fixed evaluation set made of real cases, including failures, with a pass mark
- [ ] Test data was kept out of training and prompt tuning
- [ ] The user can see, correct and undo a wrong answer
- [ ] Text from users, files and the web can't trigger actions or reveal data
- [ ] Time and cost per request have a limit. A model outage has a planned behaviour
- [ ] Model, data and sample licences allow this use

## Release
- [ ] Full checks pass on the exact commit and build being shipped
- [ ] The built artifact contains the right version, assets and models
- [ ] There is a known way to roll back
- [ ] After release, the main flow is done once in production

**Keep it alive:** each bug that reaches a user adds one line here and one test.
