# 01 — Key Decisions (one-way doors)
> **Status:** draft · **Depends on:** 00 · **Last change:** 2026-12-26 (#4 Node 24, review ❓Q1 approved)
> **Open questions:** none

These decisions are 🔒 **expensive to change once real user data exists**. Everything else in the plan can be changed cheaply later (see the list at the bottom). Each decision is written as a small ADR. During M1 each one becomes `docs/adr/NNNN-*.md`.

---

## #1 🔒 Polls lock after the first answer — ✅ confirmed
- **Decision:**
  - A poll is editable (question, options, weights, type) until **anyone** records an answer: the owner or any subscriber.
  - From that moment the poll is **read-only forever**.
  - To change it, the user **forks** it (UI: "Remix"). The fork is a new editable poll linked by `forked_from_poll_id`.
- **Why:**
  - History can never be corrupted, because an old answer always points to the exact question and options that were shown.
  - Subscribers are never surprised by a creator's edits.
  - It removes the need for a versioning system (`poll_versions` tables, version pinning, migration prompts).
- **Consequences:**
  - The first answer insert sets `polls.locked_at` in the same transaction. A DB trigger blocks content changes after that.
  - Adding a **new translation** (a new locale) to a locked poll is still allowed. Editing existing text is not (see #8).
  - A creator can set `superseded_by_poll_id` on the old poll, so subscribers see "a newer version exists, switch?".
  - The name `poll_version` stays reserved in case versioning is ever needed.
- **Rejected:** immutable versioned definitions (more flexible, but much more complex), and free editing (corrupts history).

## #2 🔒 Skip behaviour is set per poll by the user — ✅ confirmed
- **Decision:** each subscription has `skip_policy`, which is one of:
  - `counts_as_done`: skipping still counts as showing up (default)
  - `excluded`: the poll is removed from that day's denominator
  - `counts_as_miss`: a skip counts as not done
- The policy in force is **copied onto every skip answer** when it is recorded.
- **Why:** different habits need different meaning. "Skip workout on a rest day" is fine, while "skip meditation" may be a miss.
- **Consequences:** changing the setting affects only future skips, and past days never change. `daily_snapshots` stores skip counts split by policy.

## #3 🔒 Single-select answers — ✅ confirmed
- **Decision:** one answer per poll per local day, enforced by `UNIQUE (user_id, poll_id, local_date)`.
- **Why:** a simpler schema, clearer graphs, and a true one-tap check-in.
- **Consequences:** multi-select would need a new table and a migration later, so it is out of scope.

## #4 🔒 TypeScript monorepo — ✅ confirmed
- **Decision:** Node 24 LTS (EOL 2028-04; changed from 22 on 2026-12-25 after review ❓Q1, approved) + TypeScript everywhere, in a pnpm workspace. The stack is grammY, Fastify, React + Vite, Postgres + Drizzle, Redis + BullMQ and resvg.
- **Why:** one language. The graph layout code is shared by the Mini App (interactive SVG) and the server (PNG digest).
- **Rejected:**
  - Python: duplicated graph code, and weak Persian text shaping in CairoSVG.
  - Go: duplicated graph code, and slower iteration for this product.

## #5 🔒 Boring schema, brand voice only in i18n — ✅ confirmed
- **Decision:** the DB, API, code, metrics and logs use neutral names (`poll`, `answer`, `fork`…). Brand words (Pulse, Rhythm, Remix, Rest day) exist **only** in `locales/{en,fa,ru}.json`.
- **Why:** renaming "Pulse" to "Check" must be a JSON edit with no migration and no API break.
- **Consequences:** a CI lint fails if brand words appear outside the locale files. Details in [02-terminology-i18n.md](02-terminology-i18n.md).

## #6 🔒 UTC instants + immutable local day + timezone snapshot — ✅ confirmed
- **Decision:**
  - Every event time is `TIMESTAMPTZ` (UTC). Plain `TIMESTAMP` is banned.
  - Every day-scoped row (`answers`, `daily_snapshots`, `daily_sessions`, `streak_freezes`) also stores an immutable `local_date DATE` and `tz_snapshot TEXT` (the IANA zone used to decide that day).
  - Graph cells, streaks, backfills and snapshots read `local_date` only. They **never** re-derive it from the instant using today's timezone.
  - A user's local date never moves backwards: `today = max(last_local_date, now_in_tz.date)`.
  - Jalali is display-only. Storage is always a Gregorian civil `DATE`.
- **Why:** if a user travels Tehran → Moscow → New York, past graph cells must not shift, and a backfill must land on the day it was meant for.
- **Consequences:**
  - `daily_snapshots` also stores `day_start_utc` and `day_end_utc` (DST days are 23 h or 25 h).
  - The latest possible answer is `day_end_utc + 72 h` (day-close, #14).

## #7 🔒 Daily fairness snapshot — ✅ confirmed 2026-12-26
> **In plain words:** each day keeps its own score. On Monday you have 4 polls and answer all 4, so Monday is 100%. On Thursday you add a 5th poll. Monday must stay 4 of 4, and not become 4 of 5 (80%). From Thursday, 100% means 5 of 5. So the app saves how many polls you had **on that day**.

- **Decision:** `daily_snapshots` stores `active`, `answered` and skip counts per user per local day. The color ratio is computed from it as:
  - `done = answered + skip_done`
  - `counted = active − skip_excluded`
- The row is live during the day and becomes **immutable** at `day_end_utc + 72 h` (day-close).
- **Why:** if a user adds a 6th poll today, last month's days must not become "5 of 6" (no denominator drift).
- **Rejected:** computing past ratios from the *current* subscriptions (the denominator drifts), and GitHub-style raw counts (rejected 2026-12-25 in favour of the ratio).
- **Mid-day changes** ("count once answered"): confirmed with real cases 2026-12-26, see [04](04-data-model.md) `daily_snapshots`.

## #8 🔒 Structural IDs are separate from text — ✅ confirmed 2026-12-26
- **Decision:** `poll_id` and `option_id` are UUIDs with no language. All text lives in `poll_texts(poll_id, locale, …)` and `option_texts(option_id, locale, label)`.
- **Why:** one community poll can be translated into FA and RU, and analytics stay unified per `option_id`.
- **Consequences:** a new locale can be added to a locked poll, and existing locale text is frozen.

## #9 🔒 Strict public/private split — ✅ confirmed 2026-12-26
> **In plain words:** strangers can open your public profile page only if you switch it on. They see your contribution graph and streak. They never see your answers, notes or poll names. Everything is hidden unless it is on that short list.

- **Decision:** public routes (`/u/*`) live in a **separate router** with an **allowlist serializer**. They expose only:
  - the aggregate profile graph and streak
  - nothing else for now; public graphs of single polls and other profile types are later ideas
- **Why:** retrofitting privacy later tends to leak data. A separate code path makes leaks structurally hard.
- **Consequences:** a contract test scans public payloads for forbidden fields (titles, labels, notes).

## #10 🔒 Stop, archive, delist: nothing is deleted — ✅ confirmed 2026-12-26
| Action | Who | Effect | Other users |
|---|---|---|---|
| **Stop** | any subscriber | no new queue entries or reminders for me; the poll and its history stay in my list | none |
| **Archive** | any subscriber | stop, and also hide the poll and its results from my list; its past days still count in my profile graph | none |
| **Delist** | owner of a public poll | removed from the public library; no new users | existing subscribers continue unchanged |

- Stop and archive are per user, so they live on `subscriptions`. Delist lives on `polls`.
- All three are reversible (restart, unarchive, relist).
- There is no poll "delete" (archive is the soft delete) and no "pause". Deleting the **account** is different: it erases the user's data (#13).

## #11 Poll id stays a UUID, plus a simple content hash — ✅ confirmed 2026-12-26
- **Decision:** `polls.content_hash` is a SHA-256 of type, default-locale question and ordered options. It is one column and one pure function.
- **Used for:** system-wide reports (the same poll written by many users) and blocking duplicate public polls. It is never the id.
- **Restart** needs no hash: same poll, same subscription row, so the history continues.
- **History across forks is Phase 2**, when forks arrive ([phase-2](phase-2/README.md) "Continue history"). It works per user and only on that user's own answers.

## #12 Everything is free for now — ✅ confirmed 2026-12-26
- No tier limits, no watermark, full history. The `tier` column stays unused until you choose the Pro features.

## #13 🔒 Deleting an account erases the user's data — ✅ confirmed 2026-12-26
- **Decision:** after a clear confirmation, all of the user's private data is permanently erased: profile, settings, answers, history, private polls and drafts.
- **Published polls stay for their current users.** A listed poll left without an owner leaves the library until an admin decides: make it available again, or remove it. Only the user's data is removed from them: the author's name and the user's own answers.
- **Consequences:** it starts right after the confirmation and can't be undone. The same Telegram user coming back starts with an empty account.
- **Replaces** the earlier idea of keeping anonymous answers and texts for statistics.

## #14 Missed is final; the answer window is a setting — ✅ confirmed 2026-12-26
- **Decision:** when an entry expires it is **missed**, and it can't be filled in afterwards. To get more time, the user chooses a larger window for that poll: end of slot (default), end of day, 24 h, 48 h or 72 h.
- A changed window applies from the next local day, so it never reopens a missed entry.
- **Replaces** the separate 48 h fill-in period.

## #15 Public listings need admin approval — ✅ confirmed 2026-12-26
- **Decision:** a poll enters the public library only after an admin approves it. Private polls can't be shared at all, not even by link.
- Approval **locks the poll**, as a first answer does. Otherwise the owner could change the text after approval.

## #16 Personal settings are per user; the owner's are only defaults — ✅ confirmed 2026-12-26
- Slot, reminder, answer window and skip rule belong to each user's **subscription**, never to the shared poll.
- When a poll goes public, the owner's settings are offered to new users as defaults. Each user can change them, at the start or later, without affecting anyone else.

---

## Easy to change later (not one-way doors)
| Item | Why it's cheap |
|---|---|
| Streak rule (≥1 answer / ≥67% / 100%) | `streaks` is a cache rebuilt from `daily_snapshots` |
| All UI wording and brand terms | JSON only (#5) |
| Colors, layout, digest design | Rendering code only |
| Answer window options and rest-day allowance | Config values |
| Free/Pro limits and prices | Config plus entitlement checks |
| Queue rates, jitter, replicas | Ops config |
| Jalali "year" view (calendar year vs rolling) | Display logic |

## Open questions
None. All decisions are confirmed (2026-12-26).
