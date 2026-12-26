# Plan Status
> Update this file when a plan file changes state. Code for a milestone starts only when it and its dependencies are `approved`.

| File | Status | Last change | Open questions |
|---|---|---|---|
| [00-vision-and-scope.md](00-vision-and-scope.md) | draft | 2026-12-26 | success thresholds, beta size |
| [01-key-decisions.md](01-key-decisions.md) | draft | 2026-12-26 | — |
| [02-terminology-i18n.md](02-terminology-i18n.md) | draft | 2026-12-26 | FA/RU "Check-in" wording, EN week start |
| [03-architecture.md](03-architecture.md) | draft | 2026-12-25 | — |
| [04-data-model.md](04-data-model.md) | draft | 2026-12-26 | — |
| [05-api-and-bot.md](05-api-and-bot.md) | draft | 2026-12-26 | onboarding extras, default reminder times |
| [06-graphs-and-rendering.md](06-graphs-and-rendering.md) | draft | 2026-12-26 | digest content, which strips |
| [07-scheduling-delivery.md](07-scheduling-delivery.md) | draft | 2026-12-26 | rest days manual/auto |
| [08-product-flows.md](08-product-flows.md) | draft | 2026-12-26 | starter Sets, "Done" message content |
| [09-deployment.md](09-deployment.md) | draft | 2026-12-26 | domain, Traefik entrypoint and certresolver, monitoring, off-site backup (review recommends restic) |
| [10-testing-and-risks.md](10-testing-and-risks.md) | draft | 2026-12-26 | — |
| [phase-1/M1-foundation.md](phase-1/M1-foundation.md) | draft | 2026-12-25 | git hosting, license |
| [phase-1/M2-domain-core.md](phase-1/M2-domain-core.md) | draft | 2026-12-26 | streak rule, rest-day allowance |
| [phase-1/M3-database.md](phase-1/M3-database.md) | draft | 2026-12-26 | uuid v7 generation |
| [phase-1/M4-i18n.md](phase-1/M4-i18n.md) | draft | 2026-12-26 | wording, proofreader |
| [phase-1/M5-bot.md](phase-1/M5-bot.md) | draft | 2026-12-26 | starter Sets, default reminder times, skip-rest confirm |
| [phase-1/M6-scheduler-delivery.md](phase-1/M6-scheduler-delivery.md) | draft | 2026-12-26 | rest-day default |
| [phase-1/M7-rendering.md](phase-1/M7-rendering.md) | draft | 2026-12-26 | digest layout, accent color; spike now runs in parallel with M2 |
| [phase-1/M8-deploy.md](phase-1/M8-deploy.md) | draft | 2026-12-25 | Traefik details, beta allowlist |
| [phase-2/README.md](phase-2/README.md) | draft (outline) | 2026-12-26 | navigation, handle |
| [phase-3/README.md](phase-3/README.md) | draft (outline) | 2026-12-26 | Pro price, which features are Pro, AI digest |

## Change log
| Date | File | Change |
|---|---|---|
| 2026-12-25 | all | Initial draft split from the approved master plan |
| 2026-12-25 | review/REVIEW-2026-12-25.md | Independent review: 11 🔴, 28 🟠, 10 🟡, 4 ❓. All 🔴 and 🟠 applied below; ❓ left for you |
| 2026-12-25 | 02 | Jalali formatting uses jalaali-js only (no ICU `persian`); namespaces aligned with M4 (O9) |
| 2026-12-25 | 03 | Worker gets `ritmova_egress`; `ritmova_metrics` for Prometheus; Redis `noeviction`; `packages/telegram`; resvg RTL marked unproven (R7, R11, O18) |
| 2026-12-25 | 04 | `options UNIQUE(id,poll_id)` for the composite FK; lock trigger covers option INSERT, reads the parent `FOR SHARE`, purge bypass, owner→deleted-user; lineage `ON DELETE SET NULL`; `daily_sessions.short_id`/`sent_at`/timing columns; `users.reminders_paused_at`/`next_day_start_utc`; snapshot day-open + `counted_subscription_ids` + recomputed counters + missing row = neutral; private-poll subscribe rule; indexes (R1–R5, O14, O22, O23) |
| 2026-12-25 | 05 | initData via `@tma.js/init-data-node`, keep `signature` in the HMAC string (verify); two-key webhook dedupe; error codes unified (`DAY_CLOSED`) and extended; `trustProxy`; callback `c:<sid11>:<step>:<optId22>` (39 B) with step CAS; pause flag; Phase 1 delete; onboarding 5 taps, afternoon off, ±15 min offset; share as JPEG with an unguessable URL (R1, R5, R6, O1, O10–O13, O20, O27, O28) |
| 2026-12-25 | 06 | Ordinal level = rank by weight; categorical stable `color_index` 0–6 / Other, no black; provisional streak; font fallback chain, emoji stripped, OFL note; cache key + public URL include local date, week_start, tier, RENDER_VERSION (O4–O9, O20) |
| 2026-12-25 | 07 | Tick: day-open, digest 20 min lookahead, day-close scan by index, skip past-date fires; job ids without `:` plus `removeOnComplete` 72 h plus `sent_at` CAS; 403 and pause no longer touch slots; 429 via `RateLimitError`; shared bot-wide send bucket; per-zone capacity math; tz change extends today's window (R2, R8–R10, O2, O3, O15, O16, O25) |
| 2026-12-25 | 08 | Onboarding one-tap slot confirm (5 taps), afternoon off; Phase 1 delete; provisional streak note (O4, O10, O13) |
| 2026-12-25 | 09 | Traefik: public router has its own entrypoints/tls, `period=1m`, `/u/` and `/tg/webhook` paths; Redis `noeviction`; networks egress/metrics; image tags + rollback; node-based healthcheck (R6, R7, R11, O21) |
| 2026-12-25 | 10 | Risks: edit-vs-answer race, double tap, purge, 403/pause, Redis eviction, Iran outages/filtering, Stars availability, tzdata, Jalali 1403; extra tz vectors (R1, R4, R9, O24, O26) |
| 2026-12-25 | phase-1/M1 | `packages/telegram` skeleton; M7 spike runs after M1 in parallel with M2 (O17, O18) |
| 2026-12-25 | phase-1/M2 | `dayWindow` nullable for skipped dates; `aggregateDay` recompute; provisional/neutral-aware streaks; rank-based ordinal; extra vectors; file list (R1, R2, O2–O6, O9, O17, O26) |
| 2026-12-25 | phase-1/M3 | Correct constraint order, new triggers, CAS/recompute repositories, day-open/purge repositories, setSkipPolicy fix, new race tests, file list (R1–R5, O12, O17, O19) |
| 2026-12-25 | phase-1/M4 | File list; Jalali month names in i18n (O9, O17) |
| 2026-12-25 | phase-1/M5 | New callback format and checks, pause flag, delete, `my_chat_member`, two-key dedupe, new tests, file list (R1, R5, R9, O4, O10, O11, O13, O17, O27) |
| 2026-12-25 | phase-1/M6 | Tick A/B/C, `sent_at` claim, 429/403 mapping, noeviction startup check, new tests, file list (R2, R8–R10, O2, O15, O17, O25) |
| 2026-12-25 | phase-1/M7 | Spike moved early; font chain/emoji; extended cache key; Jalali/ordinal/categorical goldens; file list (O5–O9, O17, O18) |
| 2026-12-25 | phase-1/M8 | Compose details, HTTPS rate-limit and trustProxy check, noeviction check, rollback drill, egress check, file list (R6, R7, R11, O17, O21) |
| 2026-12-25 | 01, 03, M1, M8 | Decision #4: Node 22 → Node 24 LTS (you approved review ❓Q1) |
| 2026-12-25 | 04, 07, M6 | Reminder back-off: `users.quiet_days`, evening-only after 3 quiet days, no digest after 7 (you approved review ❓Q3) |
| 2026-12-25 | 04 | Lock rule 3 allows `visibility` private → community, one way (you approved review ❓Q4) |
| 2026-12-25 | 01, 04, 06, M2 | You chose the ratio with "count once answered" (❓Q2, GitHub-style counts rejected); added a ⚠️ re-check-before-development notice |
| 2026-12-25 | 04, 06, M2, M3 | Every option has a defined `color_token` (all types); a poll graph = the color of each day's answer; the profile graph = contributions from all polls, like GitHub across repos, shaded by ratio |
| 2026-12-25 | 04, 06, M2, M3, phase-3 | Reversed the same day: option colors are **not stored or frozen**, but derived at render time (simple first steps). User-chosen colors moved to phase-3 "Later ideas" |
| 2026-12-25 | phase-2 | Share image as JPEG with an unguessable 24 h URL; initData library + verify `signature` (O1, O20) |
| 2026-12-26 | 01, 04, 05, 08, 10, M2, M3, M5 | Stop / archive (per user) and delist (owner) replace pause, end and poll archive; one subscription row per user and poll; `/pause` and `reminders_paused_at` removed (your decision) |
| 2026-12-26 | 01, 04, 10, M2, M3 | `content_hash` merges a user's history across restarts and unchanged forks; ids stay UUIDs (recommended, #11) |
| 2026-12-26 | 04, 05, 06, 08, M2, M3, M5, phase-2 | One queue across open days with answered / skipped / expired; dashboard weekly comparison; vertical full history; single-poll link |
| 2026-12-26 | 00, 02, 04, 05, 07, 08, M5, M6 | Slots renamed morning / midday / night |
| 2026-12-26 | 00, 01, 04, 06, 08, 09, M2, M7, phase-3 | Everything is free for now: no limits or watermark; you choose the Pro features later |
| 2026-12-26 | 01, 04, 05, 07, 08, 10, M3, M5, M6, phase-2 | Account deletion anonymizes instead of purging: private, delisted, identifiers erased, answers kept for statistics (your decision, #13) |
| 2026-12-26 | 00, 02, 04, 05, 07, 08, M2, M3, M5, phase-2 | Polls live in a slot or all day; an entry expires at the next slot or at day end. Replaces "expires after grace"; backfill for 48 h stays |
| 2026-12-26 | 01, 04, 06, 10, M3, phase-2 | Content hash kept simple (reports and duplicate check). Replaces merging by hash; "Continue history" for forks and spam rules moved to phase 2 |
| 2026-12-26 | 04, 05, 08, M3, M5 | Stopping clears today's entry; a late answer is stored but never shown |
| 2026-12-26 | 00, 04, 05, 07, 08, 10, M2–M6 | Slot and reminder are separate: the slot sets expiry (12:00 / 18:00 / 23:59), and each poll can have its own reminder time. New `reminder_times` table replaces per-slot sends; polls with the same time share one message (your decision) |
| 2026-12-26 | 00, 01, 04–10, M2, M3, M5, M6, phase-2 | Missed is final; each poll has an answer window (slot / day / 24 / 48 / 72 h). Replaces the 48 h fill-in; day-close is now day end + 72 h (your decision, #14) |
| 2026-12-26 | 01, 04, 05, 08, 09, 10, phase-2 | Public listings need admin approval, which locks the poll; private polls can't be shared (your decision, #15) |
| 2026-12-26 | 01, 04, 05, 10, M3, M5 | Account deletion keeps poll texts; erasing private texts is a later feature. The trigger bypass is no longer needed (your decision) |
| 2026-12-26 | 01, 04–08, 10, M3, M5, M6, phase-2, phase-3 | Account deletion is a permanent erase after confirmation; published polls stay without an author. Replaces both anonymize entries above (your decision, #13) |
| 2026-12-26 | 01, 04, 08, phase-2 | The owner's slot, reminder, answer window and skip rule become defaults for new users of a public poll (your decision, #16) |
| 2026-12-26 | 01 | #8 confirmed; #7 and #9 explained in plain words |
| 2026-12-26 | 01, 04, 08, 10, phase-2 | Listed polls whose author deleted the account are delisted and sent to an admin: make available or remove (your decision) |
| 2026-12-26 | 00, 01, 04, 05, 08, phase-2, phase-3 | #7 and #9 confirmed. The public profile shows only the graph and streak; `graph_public` and `slug` removed, public graphs per poll moved to "Later ideas" (your decision) |
| 2026-12-26 | 01, 04, 06, M2, M3 | Mid-day rule confirmed with real cases; the ⚠️ re-check is closed and the cases are required tests (your decision) |

## Confirmed decisions so far (from the planning conversation)
- Polls lock after the first answer. Changing one means a fork (UI: Remix).
- Skip behaviour is set per poll by the user and snapshotted on each skip.
- Single-select answers only.
- TypeScript monorepo stack, on Node 24 LTS (changed from 22 on 2026-12-25).
- Boring schema, with brand voice only in i18n JSON. Brand budget: Pulse, Rhythm, Remix, Rest day.
- UTC `TIMESTAMPTZ` plus immutable `local_date` and `tz_snapshot`.
- Launch locales EN / FA / RU.
- Deployment on the existing Traefik, external Docker network `vnet`.
- Reminder back-off after 3 / 7 quiet days (2026-12-25).
- Rhythm: contributions from all polls, shaded by ratio; mid-day rule "count once answered" (confirmed with real cases 2026-12-26). Each poll graph is colored by the answered option; colors are derived, not stored or frozen. Phase 1 stays simple, and personalization comes later (2026-12-25).
- Locked polls may go private → community, one way (2026-12-25).
- Stop and archive affect only me; delist blocks only new users. No pause, no poll delete (2026-12-26).
- Queue entries end as answered, skipped or expired (2026-12-26).
- Slots: morning, midday, night (2026-12-26).
- Everything is free until you choose the Pro features (2026-12-26).
- Polls live in a slot or all day, which sets their expiry; the reminder time is chosen separately per poll (2026-12-26).
- Deleting an account permanently erases the user's data after confirmation; listed polls without an author go to an admin to decide (2026-12-26).
- Poll settings are per user; the owner's are only defaults on public polls (2026-12-26).
- Content hash for system reports only, not as the id (2026-12-26).
- Missed is final; the answer window is chosen per poll, up to 72 h (2026-12-26).
- Admins approve public listings; private polls can't be shared (2026-12-26).
- The output of planning is these small files, reviewed over several rounds before any code.
