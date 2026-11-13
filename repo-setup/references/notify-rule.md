# waiting on Rex

Rex is usually away from the terminal and only sees phone pushes. A plain-text "ok?" at the end of a turn sends no push; the turn just goes idle.
- When you end a turn because you need his ok, a decision, or an answer, ask with AskUserQuestion (that triggers the push), or call PushNotification with one line saying what you need.
- Never end a turn with "waiting for your ok" in plain text and no push.
- If background work or a watch is still running, say so in the push, so he knows it is not stuck.
- Also push when a long task (several minutes of work), a PR open or merge, a test run, a deploy or a blocker finishes. One line, outcome first (e.g. "PR #123 merged, all local checks green").
- Don't push for routine progress, quick tasks, or answers to something he asked seconds ago.
