# 04 — Data Model (PostgreSQL)
> **Status:** draft · **Depends on:** 01 (#1, #2, #3, #6, #7, #8) · **Last change:** 2026-12-26 (review R1–R5, O14, O22, O23)
> **Open questions:** see the bottom of this file

Conventions:
- `id` is `uuid` (v7, so it sorts by time). Every time column is `TIMESTAMPTZ`.
- Day-scoped tables carry `local_date DATE` plus `tz_snapshot TEXT`.
- Names are snake_case and neutral (see [02](02-terminology-i18n.md)).
- 🔒 marks something that is hard to change after launch.

## 1. Graph
```
                               ┌───────────────────────────────┐
                               │ users                         │
                               │ tg_user_id, locale, timezone, │
                               │ calendar, week_start, tier    │
                               └───┬─────────┬──────────┬──────┘
        ┌──────────────────────────┘         │          └────────────────────────────┐
        │ 1:N                                │ 1:N                                    │ 1:N
 ┌──────▼──────────┐   ┌─────────────────────▼──────┐   ┌──────────────────────────────▼──┐
 │ user_slots      │   │ subscriptions              │   │ per-day state                   │
 │ slot, remind_at │   │ slot, position, status     │   │ daily_sessions  (bot stepper)   │
 │ (default times) │   │ skip_policy, answer_window │   │ daily_snapshots (fairness, lock)│
 ├─────────────────┤   └──────┬──────────────▲──────┘   │ streak_freezes · streaks        │
 │ user_tz_history │          │ N:1          │ 1:N      └─────────────────────────────────┘
 └─────────────────┘          ▼              │
 ┌────────────────────────────────────┐      │     ┌──────────────────────────────────────┐
 │ polls                              │◄─────┼─────│ answers                              │
 │ type: binary | ordinal | categ.    │      └─────│ user_id, poll_id, subscription_id    │
 │ owner_user_id → users (or null)    │            │ local_date + tz_snapshot, kind       │
 │ locked_at  (set on first answer)   │            │ answered_at TIMESTAMPTZ (UTC)        │
 │ forked_from_poll_id → polls (self) │            │ option_id, skip_policy (snapshot)    │
 │                                    │            │ UNIQUE (user_id, poll_id, local_date)│
 └──┬───────────────┬─────────────▲───┘            └───────────────┬──────────────────────┘
    │ 1:N           │ 1:N         │                                │ N:1 (option_id)
    ▼               ▼             │                                │
 ┌──────────────┐ ┌─────────────────────────┐                      │
 │ poll_texts   │ │ options (stable id)     │◄─────────────────────┘
 │ (poll,locale)│ │ position, weight,       │
 └──────────────┘ │ is_positive             │
                  └──────────┬──────────────┘
                             │ 1:N
                     ┌───────▼────────────┐
                     │ option_texts       │
                     │ (option, locale)   │
                     └────────────────────┘

 Community:  packs ──1:N── pack_items ──N:1──► polls        poll_stats (1:1 polls)   poll_reports ──► polls
 Money:      users ──1:N── payments ──1:N── entitlements (plan, valid_until)
```
**Reading it:**
- `answers` is the core fact table. Each answer points at a locked poll and option, so its meaning never changes.
- `daily_snapshots` is the per-day summary the profile graph reads.

## 2. Enums
```
poll_type        = binary | ordinal | categorical
poll_visibility  = private | community | system
poll_status      = active | delisted | hidden   (hidden = moderation)
slot             = morning | midday | night | all_day | digest
sub_status       = active | stopped | archived
skip_policy      = counts_as_done | excluded | counts_as_miss
answer_kind      = answered | skipped
answer_source    = bot | tapp | backfill
session_status   = open | done | expired
answer_window    = slot | day | h24 | h48 | h72
listing_status   = pending | approved | rejected | cancelled
calendar         = gregorian | jalali
digits           = latin | native
theme            = auto | light | dark
tier             = free | pro
pack_kind        = starter | creator
```

## 3. Tables

### users
| Column | Type | Notes |
|---|---|---|
| id | uuid PK | Internal. Never exposed publicly. |
| tg_user_id | bigint UNIQUE NOT NULL | Telegram user id |
| chat_id | bigint NOT NULL | Private chat with the bot |
| username | text NULL | Display only. May change. |
| locale | text NOT NULL | `en` / `fa` / `ru` |
| timezone | text NOT NULL | IANA zone, validated with `Intl` |
| calendar | calendar NOT NULL | default from locale |
| week_start | smallint NOT NULL CHECK 0–6 | 0 = Sunday, 6 = Saturday |
| digits | digits NOT NULL | |
| theme | theme NOT NULL DEFAULT 'auto' | |
| public_handle | citext UNIQUE NULL | for `/u/:handle` |
| profile_public | bool NOT NULL DEFAULT false | |
| tier | tier NOT NULL DEFAULT 'free' | unused for now: everything is free (01 #12) |
| pro_until | timestamptz NULL | cache |
| bot_blocked_at | timestamptz NULL | set on a 403 or `my_chat_member` = kicked. Never touches reminder settings. |
| reminders_enabled | bool NOT NULL DEFAULT true | off = no check-in messages; polls still enter the queue |
| digest_enabled | bool NOT NULL DEFAULT true | |
| last_local_date | date NULL | monotonic "today" guard (#6) |
| quiet_days | smallint NOT NULL DEFAULT 0 | consecutive finalized days with no answer and no tap; reset by any answer (reminder back-off, [07 §4a](07-scheduling-delivery.md)) |
| next_day_start_utc | timestamptz NULL | when the tick must open the user's next local day (see `daily_snapshots` lifecycle) |
| graph_rev | int NOT NULL DEFAULT 0 | bumped on every answer write, for cache keys |
| onboarding_step | text NULL | NULL = finished |
| created_at, updated_at | timestamptz | |
| deleted_at | timestamptz NULL | deletion confirmed; the user is hidden everywhere until the purge job removes the row (§4) |

### user_slots (default reminder times)
| Column | Type | Notes |
|---|---|---|
| user_id | uuid FK users | PK (user_id, slot) |
| slot | slot | |
| remind_at | time NOT NULL | wall-clock time in the user's zone. Defaults: morning 09:00, midday 14:00, night 21:00, all_day 21:00, digest 08:00. |

### reminder_times (derived, what the tick scans)
| Column | Type | Notes |
|---|---|---|
| user_id | uuid FK users | PK (user_id, kind, local_time) |
| kind | text CHECK in (`checkin`, `digest`) | |
| local_time | time NOT NULL | |
| next_fire_at | timestamptz NOT NULL | computed with Luxon; indexed |

One row per **distinct** reminder time across the user's active polls, so polls sharing a time share one message. It is rebuilt whenever a subscription, a default time or the timezone changes.

### user_tz_history
`(id, user_id FK, timezone, effective_from_local_date date, changed_at timestamptz)`. Append-only, used for audits and debugging.

### polls 🔒
| Column | Type | Notes |
|---|---|---|
| id | uuid PK | stable `poll_id` |
| type | poll_type NOT NULL | immutable |
| owner_user_id | uuid FK users NULL | NULL = system poll, or a public poll whose author deleted their account |
| default_slot, default_remind_at, default_answer_window, default_skip_policy | NULL | Phase 2. The owner's settings, copied when they request a listing. New subscriptions start with them; each user can change their own. NULL = app default. |
| visibility | poll_visibility NOT NULL | |
| status | poll_status NOT NULL DEFAULT 'active' | owner may delist / relist, even when locked. Delisted: no new subscribers, existing ones unaffected. |
| content_hash | text NOT NULL | see "Content hash" below. Recomputed on every draft save, frozen by the lock. Indexed, **not** unique. |
| forked_from_poll_id | uuid FK polls NULL, ON DELETE SET NULL | lineage |
| root_poll_id | uuid FK polls NULL, ON DELETE SET NULL | equals `id` for originals. Nullable so a removed root never blocks anything. |
| superseded_by_poll_id | uuid FK polls NULL, ON DELETE SET NULL | "newer version exists" hint. Must share `root_poll_id` and owner (trigger). |
| default_locale | text NOT NULL | |
| locked_at | timestamptz NULL | set on the first answer |
| created_at | timestamptz | |

### options 🔒
| Column | Type | Notes |
|---|---|---|
| id | uuid PK | stable `option_id` |
| poll_id | uuid FK polls | |
| position | smallint NOT NULL | UNIQUE (poll_id, position) |
| weight | numeric NULL | required for ordinal, distinct per poll |
| is_positive | bool NOT NULL DEFAULT false | binary: exactly one true |

Constraint: `UNIQUE (id, poll_id)`, which is required as the target of the composite FK from `answers`.

**Colors are not stored** (decided 2026-12-25). An option's color is presentation: it is derived at render time from the poll type and the option's position or rank ([06 §3](06-graphs-and-rendering.md)). It is not part of the lock and can change at any time without touching history, because answers store `option_id`, never a color. Per-user or creator-chosen colors are a later feature (see [phase-3](phase-3/README.md) "Later ideas"); they would be a separate settings table, not a column on `options`.

### poll_texts / option_texts 🔒
- `poll_texts(poll_id FK, locale, title text NOT NULL, description text NULL)`. PK is (poll_id, locale).
- `option_texts(option_id FK, locale, label text NOT NULL)`. PK is (option_id, locale).

### Lock rules (trigger `trg_poll_lock`)
1. Answer insert, in the same transaction: `UPDATE polls SET locked_at = now() WHERE id = $1 AND locked_at IS NULL`. This takes the poll's row lock.
2. `BEFORE INSERT OR UPDATE OR DELETE` on `options`, and `BEFORE UPDATE OR DELETE` on `poll_texts` and `option_texts`: read the parent with `SELECT locked_at FROM polls WHERE id = … FOR SHARE` and raise `POLL_LOCKED` if it is set.
   - The `FOR SHARE` read waits for an in-flight first answer and then sees its commit. Without it, an owner edit and a first answer can both commit under READ COMMITTED.
   - Edit repositories also take `SELECT … FROM polls WHERE id = $1 FOR UPDATE` before changing content.
3. `BEFORE UPDATE` on `polls`: once locked, only `status` and `superseded_by_poll_id` may change, plus `visibility` **private → community** (one way; decided 2026-12-25, review ❓Q4), and only through an approved listing request, plus the four `default_*` columns (they never change existing subscriptions). Community → private is blocked once anyone else has subscribed; the owner **delists** instead.
4. INSERT of a **new locale** into the text tables is allowed while locked. INSERT of options is not (covered by rule 2).
5. **Listing approval** also sets `locked_at`, in the same transaction that makes the poll public. A new translation on a public poll needs approval too.
   - **Purge bypass:** the purge job runs `SET LOCAL ritmova.purge = 'on'` in its own transaction, so it can delete locked private polls and set `owner_user_id` to NULL on public ones. No other code path sets it (lint rule).
6. Validation runs on every content change (a `DEFERRABLE INITIALLY DEFERRED` constraint trigger at commit), so a poll is always valid before anyone can subscribe:
   - binary: exactly 2 options, exactly one `is_positive`
   - ordinal: 3–7 options, all with distinct weights
   - categorical: 2 or more options
   - every option has a label in `default_locale`

### Fork
- Copies the `polls` row (new id, `forked_from_poll_id` = source, the same `root_poll_id`, `locked_at` NULL), all its options (new ids) and all its texts.
- The owner becomes the requesting user, with `visibility = private`.
- It is one transaction, and the source is never modified.

### Content hash ([01 #11](01-key-decisions.md))
- `content_hash = sha256(canonical JSON of [version, type, default_locale, title, options in order [label, weight, is_positive]])`.
- Text is normalized first: NFC, trimmed, whitespace collapsed, lower-cased, and Arabic ي/ك mapped to Persian ی/ک for `fa`. Description and translations are excluded.
- It is used only for system reports and the duplicate check when a poll is made public. No user-facing query depends on it.

### packs / pack_items
- `packs(id, slug UNIQUE, kind, owner_user_id NULL, deep_link_code UNIQUE, visibility, created_at)`
- `pack_texts(pack_id, locale, title, description)`
- `pack_items(pack_id, poll_id, position, default_slot)`. PK is (pack_id, poll_id).

### poll_stats
`(poll_id PK, subscribers int, active_30d int, retention_30d numeric, fork_count int, computed_at)`, refreshed nightly.

### subscriptions
| Column | Type | Notes |
|---|---|---|
| id | uuid PK | |
| user_id | uuid FK | |
| poll_id | uuid FK | |
| slot | slot NOT NULL CHECK slot <> 'digest' | the window the poll lives in; sets its expiry ("Queue" below) |
| answer_window | answer_window NOT NULL DEFAULT 'slot' | how long an entry stays open ("Queue" below) |
| remind | bool NOT NULL DEFAULT true | reminder on or off for this poll |
| remind_at | time NULL | the user's own reminder time. NULL = the slot's default from `user_slots`. Must be inside the slot's window. |
| position | smallint NOT NULL | order inside the slot |
| status | sub_status NOT NULL | |
| skip_policy | skip_policy NOT NULL DEFAULT 'counts_as_done' | user setting (#2) |
| started_on | date NOT NULL | local date of the latest start or restart |
| stopped_on | date NULL | set by stop and archive, cleared by restart |
| created_at, updated_at | timestamptz | |

Unique: `(user_id, poll_id)`. There is one row per user and poll forever; stop, archive and restart only change `status`, so history always continues.
Unique `(id, user_id, poll_id)`, the target of the `answers` composite FK.
Indexes: `(user_id) WHERE status = 'active'` and `(poll_id)`.
Rules:
- Only the owner may subscribe to a `private` poll (repository check plus a trigger).
- A `delisted` poll accepts no **new** subscription rows. Someone who already has a row can still restart.
- `archived` hides the poll from the user's list and from their public page. Snapshots are untouched, so past days still count in the profile graph. Unarchive returns it as `stopped`.

### daily_sessions (bot stepper state)
| Column | Type | Notes |
|---|---|---|
| id | uuid PK | |
| short_id | text NOT NULL UNIQUE | 8 **random** bytes, base64url (11 chars). Goes into `callback_data`. Never derived from the UUIDv7, whose first 6 bytes are a timestamp. |
| user_id | uuid FK | |
| local_date | date | |
| tz_snapshot | text | |
| remind_time | time NULL | the reminder that opened it. NULL = opened by the user with `/checkin`. |
| chat_message_id | bigint NULL | the message being edited |
| poll_ids | uuid[] NOT NULL | frozen order for this session |
| step | smallint NOT NULL DEFAULT 0 | |
| status | session_status | |
| sent_at | timestamptz NULL | set by a conditional `UPDATE … WHERE sent_at IS NULL` before sending. This is the DB-level send dedupe (see [07](07-scheduling-delivery.md)). |
| first_tap_at, completed_at | timestamptz NULL | instrumentation for the "median check-in time" success signal |
| created_at, updated_at | timestamptz | |

Unique `(user_id, local_date, remind_time)`. Redis caches it as a hot copy (TTL 96 h). Postgres is the truth.

### answers 🔒
| Column | Type | Notes |
|---|---|---|
| id | uuid PK | |
| user_id | uuid FK | |
| subscription_id | uuid FK | |
| poll_id | uuid FK | |
| local_date | date NOT NULL | **the day answered**, not the day of the tap |
| tz_snapshot | text NOT NULL | copied from that day's snapshot |
| kind | answer_kind NOT NULL | |
| option_id | uuid FK options NULL | required when `kind = answered` |
| skip_policy | skip_policy NULL | required when `kind = skipped` (snapshot) |
| note | text NULL | Pro, Phase 3 |
| source | answer_source NOT NULL | |
| answered_at | timestamptz NOT NULL | when the tap actually happened |
| updated_at | timestamptz NOT NULL | |

Constraints and indexes:
- **UNIQUE (user_id, poll_id, local_date)**
- CHECK: (`kind = answered` AND `option_id` NOT NULL AND `skip_policy` NULL) OR (`kind = skipped` AND `option_id` NULL AND `skip_policy` NOT NULL)
- `option_id` must belong to `poll_id`. A composite FK `(option_id, poll_id) → options(id, poll_id)` enforces this, using `options UNIQUE (id, poll_id)`. With MATCH SIMPLE a NULL `option_id` (a skip) passes.
- `(subscription_id, user_id, poll_id) → subscriptions(id, user_id, poll_id)`, so an answer can't point at another user's subscription.
- Indexes: `(user_id, local_date)`, `(poll_id, local_date)` and `(subscription_id)`.
- Write order in the answer transaction:
  1. `SELECT … FROM daily_snapshots WHERE (user_id, local_date) FOR UPDATE`. Missing or finalized → `DAY_CLOSED`. A future date → `DAY_NOT_OPEN`. `now ≥` the poll's `entry_expires_at` → `ENTRY_EXPIRED` (also when changing an earlier answer).
  2. Upsert the answer.
  3. Lock the poll (rule 1).
  4. **Recompute** the counters from that day's answers.
  
  The snapshot row lock serializes concurrent taps and day-close.

### Queue (derived, no table)
A poll lives in a slot or all day. The **slot** decides when its entry appears and expires. The **reminder** is separate: it only decides when the bot sends a message.

| `subscriptions.slot` | Appears | Slot ends | Default reminder |
|---|---|---|---|
| `morning` | start of the local day | 12:00 | 09:00 |
| `midday` | 12:00 | 18:00 | 14:00 |
| `night` | 18:00 | end of the local day (23:59) | 21:00 |
| `all_day` | start of the local day | end of the local day (23:59) | 21:00 |

- The windows (12:00 and 18:00) are fixed config values, the same for everyone for now.
- Each poll can have its own reminder time inside its window. Examples: midday with a 14:00 reminder ends at 18:00; all day with a 14:00 reminder ends at 23:59.
- **Answer window** (per poll, `answer_window`) sets `expires_at`:

  | Window | `expires_at` | Midday poll on Monday |
  |---|---|---|
  | `slot` (default) | slot end | Mon 18:00 |
  | `day` | end of the local day | Mon 23:59 |
  | `h24` | slot end + 24 h | Tue 18:00 |
  | `h48` | slot end + 48 h | Wed 18:00 |
  | `h72` | slot end + 72 h | Thu 18:00 |

- `expires_at` is fixed when the day opens and stored in `daily_snapshots.entry_expires_at`. A changed slot or window applies from the next local day. A reminder change applies at once.
- An entry can be answered before its reminder. No reminder is sent for it then.

| Status | Condition | Meaning |
|---|---|---|
| `pending` | no answer, `now < expires_at` | in the queue |
| `answered` | answer row, `kind = answered` | cleared |
| `skipped` | answer row, `kind = skipped` | cleared; scored by `skip_policy`, but always shown as skipped |
| `expired` | no answer, `now ≥ expires_at` | missed, out of the queue, and final |

- Order: `expires_at`, then slot, then position. The queue covers all days not yet closed, so a poll with a long window can appear once per open day, labelled with its date.
- An answer for an earlier day is stored on that day (`source = backfill`).
- Nothing forces the user to clear the queue; leftovers expire.
- A day when the poll wasn't counted is neutral, not `expired`.
- **Stopping or archiving** a poll removes its unanswered entry from today's queue at once. If an old message or screen still sends an answer or skip for today, it is **stored but never shown**: the subscription is not in that day's `counted_subscription_ids`, and graphs draw only counted days. Restarting the poll the same day counts it again. Its open entries from earlier days also leave the queue, and count as missed when they expire.

### daily_snapshots 🔒 (fairness)
| Column | Type | Notes |
|---|---|---|
| user_id | uuid FK | PK (user_id, local_date) |
| local_date | date | |
| tz_snapshot | text NOT NULL | |
| day_start_utc | timestamptz NOT NULL | the start of the local day in that zone |
| day_end_utc | timestamptz NOT NULL | can be 23 h or 25 h after the start |
| counted_subscription_ids | uuid[] NOT NULL | the subscriptions that count on this day (the source of `active`) |
| entry_expires_at | jsonb NOT NULL | map of subscription id → `expires_at` for the day's queue entries |
| active | smallint NOT NULL | `= cardinality(counted_subscription_ids)` (CHECK) |
| answered | smallint NOT NULL DEFAULT 0 | |
| skip_done | smallint NOT NULL DEFAULT 0 | |
| skip_excluded | smallint NOT NULL DEFAULT 0 | |
| skip_miss | smallint NOT NULL DEFAULT 0 | |
| frozen | bool NOT NULL DEFAULT false | rest day used |
| finalized_at | timestamptz NULL | set by day-close at `day_end_utc + 72 h`, the longest possible window |

- Derived values: `done = answered + skip_done` and `counted = active − skip_excluded`.
- CHECK: `answered + skip_done + skip_excluded + skip_miss ≤ active`.
- Index: `(day_end_utc) WHERE finalized_at IS NULL`, for the day-close scan.
> ✅ **Mid-day rule confirmed 2026-12-26.** With 4 polls today, all answered:
> - add a 5th and answer it → 5 of 5
> - add a 5th and don't answer it → 4 of 4; it counts from tomorrow
> - stop a poll already answered → 4 of 4; the answer still counts
> - answered 3 of 4, then stop the last one → 3 of 3. Accepted: it only affects the user's own graph.
> 
> Archive works like stop. Earlier open days never change their set. The tooltip shows that day's own numbers ("4 of 5 · 80%"). These cases are required tests in M2 and M3.

- Lifecycle:
  - **Day-open.** The tick opens each user's day when `users.next_day_start_utc ≤ now()` (see [07 §3](07-scheduling-delivery.md)). It inserts the row with:
    - `counted_subscription_ids` = subscriptions with `status = 'active'` and `started_on ≤ local_date`
    - `tz_snapshot`, `day_start_utc` and `day_end_utc` from the current zone
    
    It then sets `users.last_local_date` and the next `next_day_start_utc`. Users with no eligible subscriptions get no row.
  - **Today's** row (and only today's) is also created on demand by `snapshots.ensure` when it is missing at subscribe time or session open, for example on a new user's first day. Past days are never created after the fact.
  - **Only today's row** reacts to subscription changes (review ❓Q2, default rule):
    - a subscription created or restarted today joins `counted_subscription_ids` on its first answer or skip today, only while `active` (an answer already stored today counts on restart)
    - stopping or archiving a subscription today removes it from today's set unless it already has an answer today
    - past live days (not yet closed) never change their set. An answer for a subscription not in that day's set → `NOT_SUBSCRIBED_ON_DATE`. The one exception is a late answer today to a poll stopped today, which is stored but not counted or shown.
  - **Counters** (`answered`, `skip_*`) are **recomputed** from that day's answers on every write, restricted to the counted set. They are never delta-updated, so double taps, edit-last and backfill can't drift.
  - **A missing row is neutral** (level `none`). This covers days skipped by eastward or date-line travel, and days lost to an outage. Streaks skip neutral days.
  - On a timezone change, the live today row keeps `local_date` and `tz_snapshot`, but `day_end_utc` becomes `max(old, end of that date in the new zone)`, so date-line travel westward can't close "today" early. `entry_expires_at` values are extended the same way, never shortened.
  - After `finalized_at` the row is immutable. A trigger blocks updates.

### streak_freezes / streaks
- `streak_freezes(user_id, local_date, tz_snapshot, created_at)`. PK is (user_id, local_date).
- `streaks(user_id PK, current int, longest int, last_counted_date date, updated_at)` is a **cache**. A `rebuild_streaks(user_id)` job derives it from `daily_snapshots`.

### payments / entitlements (Phase 3)
- `payments(id, user_id, tg_payment_charge_id UNIQUE, invoice_payload UNIQUE, product, amount_xtr int, is_recurring bool, is_first_recurring bool, subscription_expires_at timestamptz, status enum(paid,refunded), raw jsonb, created_at)`
- `entitlements(id, user_id, plan, valid_from, valid_until, source_payment_id FK)`

### listing_requests (Phase 2)
`(id, poll_id, kind (new | ownerless), requested_by NULL, status listing_status, reject_reason text NULL, reviewed_by NULL, created_at, reviewed_at NULL)`. At most one `pending` request per poll (partial unique). Editing the poll cancels its pending request. `ownerless` requests are created by the account purge; approve → `active`, reject → `hidden`.

### poll_reports (Phase 2) / moderation_actions (Phase 3)
- `poll_reports(id, poll_id, reporter_user_id, reason, status, created_at)`
- `moderation_actions(id, target_type, target_id, action, actor, note, created_at)`

## 4. Global rules
- **Every timestamp is `TIMESTAMPTZ`.** `scripts/migration-lint` fails on `timestamp without time zone`.
- **No brand words** in any identifier (see [02](02-terminology-i18n.md) §9).
- **Account deletion = permanent erase** ([01 #13](01-key-decisions.md)):
  1. On confirmation: set `deleted_at` (hidden everywhere, all sends stop) and enqueue the purge job at once. The nightly job retries any purge that failed.
  2. The purge, in one transaction, deletes the user's answers, snapshots, sessions, streaks, rest days, subscriptions, slots, reminders, timezone history, private polls and drafts with their texts, and finally the `users` row. Cached images and Redis keys go too.
  3. **Public polls stay** with `owner_user_id = NULL`, and existing subscribers notice nothing. In the same transaction, each **listed** one becomes `delisted` and gets an `ownerless` listing request for the admins. Already delisted ones stay delisted.
  - `poll_stats` holds only totals and is recomputed the next night.
  - Backups still contain the data until they rotate out (14 days). After restoring a backup, deletions made since then must be run again.
  - `payments` rows keep only what accounting requires, without the user link (Phase 3).
- **Other indexes:** `polls(owner_user_id)`, `polls(root_poll_id)`, `pack_items(poll_id)`, `users(next_day_start_utc) WHERE deleted_at IS NULL`.
- Users are never referenced by Telegram id in other tables. Only the internal `users.id` is used.

## Open questions
1. ~~Deleted user's community polls~~: decided 2026-12-26, delisted, and existing subscribers continue.
2. ~~`slug` on polls~~: removed 2026-12-26, because public pages for single polls are a later idea.
3. ~~Mid-day rule~~: confirmed 2026-12-26 (see `daily_snapshots`).
