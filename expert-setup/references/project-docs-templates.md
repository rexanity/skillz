# Templates: product, brand and marketing docs

Write from evidence in the repo and the user's answers. Mark guesses `Assumption:`. Use numbers where there is one. When you don't know a target, propose one and mark it.

## `docs/PRODUCT.md`

```markdown
# <Project> — Product

## Purpose
For <main user> who <situation and need>, <project> <does what>, by <how>. Unlike <what they use today>, <difference we can show>.

## Users
| User | Situation | What they want done | What makes them give up |
|---|---|---|---|

Main user: <one of them>. When users' needs conflict, this one wins.

## User flow
| # | Step | User sees and does | Success | If it goes wrong | Status |
|---|---|---|---|---|---|

From first hearing of it to coming back a second time. For an internal tool, library or research repo: from having the task to trusting the result. Use one table per app if the repo holds several.

## Scenarios
| ID | Situation | Right behaviour | Test |
|---|---|---|---|

## Quality targets
| Area | Target | Now | How it is measured |
|---|---|---|---|

## Not now
- <thing> — <why, and what would change our mind>
```

**User flow.** "If it goes wrong" matters most: each step needs a way forward for the user. Status is `works`, `partial`, `missing` or `unknown`, based on the code.

**Scenarios.** This is the table that stops regressions. Give every row a stable ID, and name the test that covers it or write `none`. Cover:
- `S` normal cases, including each different kind of input
- `N` cases that look right and must be rejected or ignored
- `E` environment: slow network, old device, large or odd files, time zones, languages
- `R` recovery: what the user does when the app or the AI gets it wrong

The domain seats should supply rows a general developer would not think of.

## `docs/BRAND.md`

```markdown
# <Project> — Brand

## Personality
| Trait | So we | And never |
|---|---|---|

## Voice
- Main button: "<text>"
- Error: "<text>"
- Empty screen: "<text>"
- Words we use / avoid: <user's word> / <our internal word>

## Visual system
| Token | Value | Used for | Contrast |
|---|---|---|---|

Type, spacing, corner, icon and motion rules: <short, with the file that defines them>

## Avoid
- <clichés of this category, and things that broke before>
```

Three or four traits. A trait that changes nothing visible doesn't belong. If the code already has colours and fonts, document those and point to the file they live in, then list inconsistencies as todos. Measure contrast: 4.5:1 for text, 3:1 for large text and controls. Don't design a new logo or rebrand unless asked.

## `docs/MARKETING.md`

```markdown
# <Project> — Positioning and growth

## Alternatives
| What they use today | Good at | Falls short for our user | Source, date |
|---|---|---|---|

## Message
- One line: <...>
- Three reasons, each with proof a visitor can see: <...>
- Claims we must not make: <...>

## Channel
First channel: <one>, because <where the main user already is>. Measure: <number>.

## Price
<tiers, or "free", and why>. Price source in code: `<file>`.
```

Look up competitors and prices, and date them. Never write a competitor fact from memory.
