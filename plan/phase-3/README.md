# Phase 3 — Intelligence & Monetization (outline)
> **Status:** draft (outline only) · **Depends on:** Phase 2 shipped · **Last change:** 2026-12-26
> Detailed milestone files are written after the Phase 2 review.

## Goal
Retention through insights, and revenue through a Telegram Stars Pro subscription, plus creator tools and moderation.

## Candidate milestones
| # | Milestone | Key content |
|---|---|---|
| M15 | Insight engine | Nightly job after 14 or more days of data. Pairs: ordinal↔ordinal (lagged Spearman), binary↔ordinal (difference of means). Minimum sample size and a confidence threshold. Templated i18n insight strings with a "why am I seeing this" explanation. |
| M16 | AI monthly digest (optional) | LLM summary of the month from aggregates only (no raw notes unless the user opts in). Default to the latest Claude model. Privacy review required. |
| M17 | Stars Pro subscription | `createInvoiceLink` (XTR, 30-day `subscription_period`), `pre_checkout_query` → `successful_payment` (first and recurring) → `entitlements`, cancel via `editUserStarSubscription`, refunds, nightly `getStarTransactions` reconciliation, compatible with the Stars affiliate program (standard invoices only) |
| M18 | Pro features | **You choose the list; everything is free until then.** Candidates: notes (`answers.note`), biometric lock (`BiometricManager`, degrades silently), HD export |
| M19 | Creator Sets & moderation | Creator attribution and share links, full moderation queue (hide, ban), audit log (`moderation_actions`) |

## Acceptance criteria (phase level)
- A duplicate `successful_payment` is idempotent. A missed webhook is recovered by reconciliation.
- When Pro expires, no data is lost.
- No insight below the minimum sample size, and each insight is explainable.
- Biometric lock gates the TApp on supported clients only.

## Open questions to revisit
1. Pro price in Stars per month.
2. Which features become Pro? (Everything is free for now.)
3. Is the AI digest in scope at all (privacy and cost)?

## Later ideas (not planned; keep Phase 1 simple)
- **More public profile options:** a public graph for a single poll, and other profile types (01 #9).
- **User-chosen option colors:** each user can set their own color per option. This would be a `user_option_colors(user_id, option_id, color)` table and needs no change to polls or the lock. A creator-suggested default and highlighted options for categorical polls with n > 7 are variations of the same idea.
- Further personalization (themes, graph styles) follows the same rule: presentation lives in settings, never in locked poll content.
