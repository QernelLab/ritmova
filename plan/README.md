# Ritmova — Plan Folder

This folder is the **source of truth for planning**. No application code exists yet. Code is written only after a file here is marked `approved` in [STATUS.md](STATUS.md).

## What Ritmova is (one paragraph)
Ritmova is a multilingual (EN / FA / RU) Telegram Bot plus a Telegram Mini App for low-friction personal growth. Users subscribe to a few daily polls ("Pulses" in the UI), answer them with taps in a single check-in message, and see their consistency as GitHub-style contribution graphs. Every morning they get a digest image. It is self-hosted on a VPS with Docker and the existing Traefik.

## Reading order
| # | File | What you decide there | ~Time |
|---|---|---|---|
| 1 | [00-vision-and-scope.md](00-vision-and-scope.md) | Is the scope right? What's out? | 5 min |
| 2 | [01-key-decisions.md](01-key-decisions.md) | **The one-way doors.** Most important file. | 10 min |
| 3 | [02-terminology-i18n.md](02-terminology-i18n.md) | Brand words, EN/FA/RU terms, locale defaults | 5 min |
| 4 | [08-product-flows.md](08-product-flows.md) | How a user moves through the product | 5 min |
| 5 | [03-architecture.md](03-architecture.md) | Containers, stack, trade-offs | 5 min |
| 6 | [04-data-model.md](04-data-model.md) | Every table and constraint | 15 min |
| 7 | [05-api-and-bot.md](05-api-and-bot.md) | Endpoints, auth, check-in stepper | 10 min |
| 8 | [06-graphs-and-rendering.md](06-graphs-and-rendering.md) | Colors, formulas, fonts, PNG | 10 min |
| 9 | [07-scheduling-delivery.md](07-scheduling-delivery.md) | Reminders, rate limits, DST | 5 min |
| 10 | [09-deployment.md](09-deployment.md) | Traefik / vnet / volumes / backups | 5 min |
| 11 | [10-testing-and-risks.md](10-testing-and-risks.md) | Risks and how we test them | 5 min |
| 12 | [phase-1/](phase-1/) M1 → M8 | Concrete build steps, one milestone each | 5 min each |
| 13 | [phase-2/README.md](phase-2/README.md), [phase-3/README.md](phase-3/README.md) | Outlines only | 3 min |

## Reviews
- [review/REVIEW-2026-12-25.md](review/REVIEW-2026-12-25.md): independent review (findings by severity, sources, ❓ decisions). Read it first, then the change log in [STATUS.md](STATUS.md).

## Status legend
- `draft`: written by Claude, not yet read by you
- `in review`: you are reading it or have left changes
- `approved`: frozen and safe to implement. Changing it later requires a note in STATUS.md.

## How to leave changes
Pick whichever is easiest:
1. **Edit the file directly.** Then tell Claude "I changed 04-data-model.md" and it will propagate the change to the dependent files.
2. **Add an inline comment** anywhere: `> **REVIEW:** your note here`. Claude resolves these and removes the marker.
3. **Tell Claude in chat**, for example "in M5, onboarding should ask the timezone before the language".

When a file is good, say "approve 01" (or update STATUS.md yourself).

## Conventions in every file
- Header block: `Status`, `Depends on`, `Last change`, `Open questions`.
- Engineering names (`poll`, `answer`, `daily_snapshot`…) are used everywhere. Brand words (Pulse, Rhythm, Remix, Rest day) appear only when describing UI copy. See [02-terminology-i18n.md](02-terminology-i18n.md).
- 🔒 marks something that is **hard to change after launch**.
