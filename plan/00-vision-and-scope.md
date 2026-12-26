# 00 — Vision & Scope
> **Status:** draft · **Depends on:** — · **Last change:** 2026-12-26
> **Open questions:** see the bottom of this file

## Brand
**Ritmova** is warm, human-centered and minimalist. Its subject is personal growth through consistency, not perfection.

## Core idea
- Users subscribe to a **modular set of daily polls**, usually 3–6 a day with no fixed number. Polls come from starter Sets or the community library, or users create or fork their own.
- Each poll has **2…n options**. There are 3 poll types:
  - **Binary:** Yes/No habits
  - **Ordinal:** 3–7 ranked levels with numeric weights
  - **Categorical:** 2–n distinct categories
- The reward is visual:
  - **Profile graph** (UI: *Rhythm*): a GitHub-style mosaic of daily completion. It can be shared publicly without exposing answers.
  - **Per-poll graph** (UI: *Pulse Map*): a timeline for each poll. Private. A public option is a later idea.

## Daily loop (two moments)
1. **Check-in** in time slots (morning / midday / night, or all day). Polls with the same reminder time share one bot message, tap-only, with skip available.
2. **Morning digest**: an image of the updated graph plus a short caption (streak, rolling average or a light insight).

## Principles
- **Zero friction:** answering 5 polls takes 5 taps. No typing is needed.
- **Forgiveness:** a longer answer window per poll (up to 72 h) and monthly rest days protect streaks.
- **Fairness:** past days never change color when the user adds or removes polls.
- **Privacy by default:** answers are private. Sharing shows only an anonymous pixel mosaic.
- **Multilingual from day one:** EN, FA (RTL, Jalali calendar) and RU.

- **Everything is free for now:** no limits, watermark or locked features. You choose later what becomes Pro.

## Phases at a glance
| Phase | Goal | Main deliverables | Est. |
|---|---|---|---|
| **1 — Personal Bot MVP** | Validate the habit loop with a closed beta | Bot onboarding, check-in stepper, scheduler, digest PNG, EN/FA/RU | 3–4 wks |
| **2 — Mini App, community, sharing** | Make it visual, social and self-serve | Fullscreen TApp, interactive graphs, poll editor, Remix, library, Sets, public profile, pixel sharing | 5–6 wks |
| **3 — Intelligence & monetization** | Retention and revenue | Correlation insights, Stars Pro subscription, notes, biometric lock, creator Sets, moderation | 4–6 wks |

Detailed milestones are in [phase-1/](phase-1/). Phases 2 and 3 are outlines in [phase-2/README.md](phase-2/README.md) and [phase-3/README.md](phase-3/README.md).

## Explicitly out of scope (for now)
- Multi-select answers (decided: single-select only, see [01-key-decisions.md](01-key-decisions.md) #3)
- Editing a poll after its first answer (decided: fork instead, #1)
- Free-text answers (only Pro "notes" in Phase 3)
- Native Telegram polls (we use one interactive message instead)
- New Telegram interactive chat widgets (post-MVP, behind feature detection)
- Web app outside Telegram (only public read-only profile pages)
- Teams and groups, social feed, comments
- Payment methods other than Telegram Stars

## Success signals (closed beta)
- At least 60% of beta users answer at least 1 poll on 5 of their first 7 days.
- Median time per check-in is under 15 s.
- Fewer than 10% of beta users block the bot in the first 14 days.

## Open questions
1. Is the success-signal threshold (60% / 5 of 7 days) right for you?
2. What beta size do you expect? [default: under 500 users]
