# 05 — API & Bot
> **Status:** draft · **Depends on:** 04 · **Last change:** 2026-12-26 (review R1, R5, R6, O1, O10–O13, O20, O27, O28)
> **Open questions:** see the bottom of this file

## 1. Telegram Mini App auth (initData)
1. The TApp sends `Authorization: tma <raw initData>` on every `/api/*` request.
2. The server validates with the maintained **`@tma.js/init-data-node` `validate()`** rather than a hand-rolled check. The HMAC scheme it implements:
   1. Parses the query string and removes **only `hash`**. `signature` stays in the `data_check_string`; it is excluded only in the separate Ed25519 third-party scheme. Review O1: verify against the [official docs](https://core.telegram.org/bots/webapps#validating-data-received-via-the-mini-app) at M9.
   2. Builds the `data_check_string`: the `key=value` pairs sorted by key and joined with `\n`.
   3. Computes `secret = HMAC_SHA256(key = "WebAppData", msg = BOT_TOKEN)`.
   4. Computes `HMAC_SHA256(key = secret, msg = data_check_string)` and compares it to `hash` with `crypto.timingSafeEqual`.
   5. Rejects the request if `auth_date` is older than **24 h** (configurable, `401 AUTH_EXPIRED`), or more than 60 s in the future.
   6. Upserts the user from `user.id`.
   - Tests use a recorded real initData string from the dev bot as a known-good vector, plus tampered variants.
3. It is stateless, with no sessions or cookies. HMAC is cheap.
4. The Mini App domain is pinned in BotFather. Check the current Bot API rules at build time.

## 2. Bot webhook
- Endpoint: `POST /tg/webhook`.
- The header `X-Telegram-Bot-Api-Secret-Token` must equal `WEBHOOK_SECRET` (256-bit random). It is checked with `timingSafeEqual`, and it is **never logged**.
- Dedupe, in two keys so a crash never loses an update:
  - Before handling: `SET NX tg:upd:busy:<update_id> EX 60`. If the key exists, the update is a concurrent duplicate: reply `200` and ignore it.
  - After success: `SET tg:upd:done:<update_id> EX 86400`. If the done key already exists, reply `200` and skip.
  - On failure, delete the busy key and return `500`, so Telegram's retry is processed.
- `allowed_updates` = `message`, `callback_query`, `my_chat_member` (block/unblock), plus `pre_checkout_query` in Phase 3.
- The handler acknowledges fast. Any slow work (rendering) is enqueued to the worker.
- In dev the bot uses grammY long polling, so no webhook is needed.

## 3. Endpoint map

### Private API (auth: initData)
| Method & path | Purpose | Phase |
|---|---|---|
| `GET /api/me` | profile, settings, tier | 2 |
| `PATCH /api/me/settings` | locale, timezone, calendar, week_start, digits, theme, default reminder times, reminders and digest on/off | 2 |
| `GET /api/me/export` | JSON + CSV zip of all user data | 2 |
| `DELETE /api/me` | permanently erase the account; needs an explicit confirmation field ([04 §4](04-data-model.md)) | 2 |
| `GET /api/daily-sessions/:date` | today's (or an earlier open day's) polls with their state | 2 |
| `PUT /api/answers/:pollId/:date` | idempotent upsert. Rejected after the entry expired (`409 ENTRY_EXPIRED`) | 2 |
| `POST /api/streak-freezes/:date` | use a rest day | 2 |
| `POST /api/polls` | create (draft, unlocked) | 2 |
| `PATCH /api/polls/:id` | edit. Only while unlocked, otherwise `409 POLL_LOCKED` | 2 |
| `POST /api/polls/:id/fork` | fork (UI: Remix) | 2 |
| `POST /api/polls/:id/texts/:locale` | add a translation (allowed on a locked poll if the locale is new) | 2 |
| `PATCH /api/polls/:id/status` | owner only: delist / relist a public poll | 2 |
| `GET /api/queue` | all pending entries, soonest `expires_at` first ([04](04-data-model.md) "Queue") | 2 |
| `GET /api/dashboard` | profile graph, public profile link, and per-poll week cards ([06 §5a](06-graphs-and-rendering.md)) | 2 |
| `GET/POST/PATCH /api/subscriptions` | subscribe, stop, archive, restart (no delete), and set `skip_policy`, `slot`, `remind`, `remind_at`, `answer_window`. Responses carry `warnings[]` (soft cap) | 2 |
| `GET /api/library?q&lang&type&sort=retention` | community library | 2 |
| `POST /api/polls/:id/listing` | ask for a public listing; an admin approves or rejects it | 2 |
| `GET /api/polls/:id` | open one public poll from its direct link, `startapp=poll_<id>` (id as base64url). A delisted poll opens only for existing subscribers and its owner. | 2 |
| `GET /api/packs/:code` · `POST /api/packs/:code/subscribe` | Sets | 2 |
| `GET /api/graphs/profile?from&to` | profile graph layout model JSON | 2 |
| `GET /api/graphs/poll/:id?from&to` | poll graph layout model JSON | 2 |
| `POST /api/share/prepare` | render the pixel-mode image as **JPEG** (`InlineQueryResultPhoto.photo_url` must be JPEG ≤ 5 MB) and call `savePreparedInlineMessage`. Returns the prepared id plus an image URL for `shareToStory`. The URL uses an unguessable 128-bit token, expires in 24 h, and works even when `profile_public = false`. | 2 |
| `POST /api/billing/invoice` | `createInvoiceLink` (XTR, `subscription_period = 2592000`) | 3 |

In Phase 1 the bot is the only client. The same domain services (`packages/db` repositories plus `packages/domain`) back both the bot handlers and the API later.

### Public API (no auth, separate router, IP rate limit, allowlist serializer)
| Path | Returns |
|---|---|
| `GET /u/:handle` | handle, streak, completion %, profile graph layout (levels only) |
| `GET /u/:handle/profile-graph.svg` · `.png?v=<graph_rev>` | image with immutable caching |

These routes never return poll titles, option labels, notes or internal ids.
- Every request re-checks `profile_public`, even for "immutable" image URLs. A private, unknown or deleted handle returns an identical `404`.

### Ops (internal network only, not routed by Traefik)
`GET /healthz`, `GET /readyz`, `GET /metrics`.

## 4. Errors & idempotency
- Envelope: `{ "error": { "code": "POLL_LOCKED", "message_key": "error.poll_locked", "details": {…} } }`.
- Codes are neutral English constants. The client translates `message_key`.
- Code list (initial):
  - `AUTH_INVALID`, `AUTH_EXPIRED`
  - `POLL_LOCKED`, `POLL_INVALID`
  - `DAY_CLOSED` (finalized; the DB-level `DAY_FINALIZED` is internal and mapped to it), `DAY_NOT_OPEN` (a future date), `ENTRY_EXPIRED` (missed, final)
  - `NOT_SUBSCRIBED_ON_DATE`, `SESSION_STALE`
  - `FREEZE_LIMIT`, `SOFT_CAP` (a warning, not an error)
  - `VALIDATION_FAILED`, `NOT_FOUND`, `RATE_LIMITED`, `TIER_REQUIRED`, `INTERNAL`
- Idempotency:
  - Answers use a natural-key upsert on `(user_id, poll_id, local_date)`.
  - Other mutating POSTs accept an `Idempotency-Key` header, stored in Redis for 24 h, and replay the stored response.
- Rate limits (`@fastify/rate-limit`):
  - Private routes: per `tg_user_id`, 60 req/min.
  - Public routes: per IP, 30 req/min, in addition to the Traefik middleware.
  - Fastify runs with `trustProxy` restricted to the Traefik address or the `vnet` subnet. Otherwise every request appears to come from Traefik, and the per-IP limit becomes one global bucket.

## 5. Bot: commands
| Command | Action |
|---|---|
| `/start [payload]` | onboarding, or resume. The payload `pack_<code>` preselects a Set. Clears `bot_blocked_at` (also cleared by `my_chat_member` → member) and recomputes `next_fire_at`. |
| `/checkin` | open pending polls, soonest to expire first |
| `/settings` | language, timezone, default reminder times, reminders on/off, slot, reminder time and answer window per poll, stop / restart / archive a poll, calendar, week start, rest day, **delete my account** (two-step confirmation: "This can't be undone"; erased right after) |
| `/help` | short help |

Command names stay plain. Descriptions are localized per language with `setMyCommands`.

## 6. Bot: check-in stepper (one message per `daily_session`)
```
┌──────────────────────────────────────────┐
│ Morning Check-in · 2/5                   │   ← i18n: bot.checkin.header
│ How well did you sleep?                  │   ← poll_texts[locale].title
│ ▓▓▓▓░░░░░░                               │
├──────────────────────────────────────────┤
│ [ 😴 Poor ] [ 😐 Okay ] [ 😊 Great ]       │   ← options in position order (≤3 per row)
│ [ Skip ] [ Skip rest ] [ ↩ Edit last ]    │   ← action.* keys
└──────────────────────────────────────────┘
```
- `callback_data` (64-byte max, [Bot API](https://core.telegram.org/bots/api#inlinekeyboardbutton)) is `c:<sid>:<step>:<opt>`.
  - `sid` = `daily_sessions.short_id`: 8 random bytes in base64url, 11 chars.
  - `opt` = the option id as 16 bytes in base64url (22 chars), or `s` = skip, `r` = skip rest, `b` = edit last. Using the id rather than the position means an edit to a still-unlocked poll can't remap a tap.
  - Budget: `c:` 2 + sid 11 + `:` 1 + step ≤ 2 + `:` 1 + opt 22 = **39 bytes** worst case. A test asserts ≤ 64.
- On each tap:
  1. Load the session from Redis (falling back to Postgres). Verify that `session.user_id` matches the caller (`from.id`), that the entry has not expired, and that the session is open. An unknown `opt` → stale.
  2. In one transaction:
     - **compare-and-set** the step: `UPDATE daily_sessions SET step = step + 1, first_tap_at = coalesce(first_tap_at, now()) WHERE id = $1 AND step = $expected AND status = 'open'`. Zero rows → stale tap: roll back, then toast and re-render. This stops double taps from advancing twice.
     - `SELECT … FOR UPDATE` on the day's `daily_snapshots` row. Missing or finalized → `DAY_CLOSED`.
     - upsert the answer
     - lock the poll if it isn't locked yet
     - **recompute** that day's snapshot counters from its answers (never delta-update)
     - `users.graph_rev += 1`
     - on the last step, set `completed_at`
  3. `editMessageText` to the next poll. At the end, show "Done ✓ 5/5" plus a `[Open Ritmova]` web_app button (Phase 2).
  4. `answerCallbackQuery` (an empty toast or a short one).
- Stale tap (wrong step or an old message): toast `error.stale_step` and re-render the current step.
- Tap on an expired poll: toast `error.entry_expired` ("Missed"), then show the next step that is still open. If none is left, remove the keyboard.
- "Edit last" moves back one step and re-asks that poll. The upsert overwrites the answer.
- If the user's **subscription** was stopped or archived after the session opened, that step is skipped silently and the session order stays frozen. If its question is already on screen, the tap is stored but never shown ([04](04-data-model.md) "Queue").
- Delisting a poll only blocks new subscribers; existing subscribers keep answering it.
- A check-in contains the unanswered polls whose reminder time it is. The header names the slot when all of them share one, otherwise it is just "Check-in".
- Interactive edits share the bot's global send budget (see [07 §4](07-scheduling-delivery.md)). On a 429 the user gets a short "one moment" toast and the edit is retried.
- All user content (poll titles and labels) is HTML-escaped and wrapped in Unicode isolates.

## 7. Bot: onboarding (Phase 1)
1. `/start`. Language buttons: English / فارسی / Русский. The default is preselected from `language_code`. (1 tap)
2. Timezone (2 taps):
   - `[📍 Send location]` uses a reply keyboard with request_location, mapped to an IANA zone with an offline tz-lookup library. Coordinates are **never stored**; only the zone is kept.
   - Or `[Pick city]` shows a short list per locale (Tehran, Moscow, London, New York…), then "Other" asks for a typed city with fuzzy matching.
3. Pick a Set: 2–3 starter Sets shown as buttons with a preview of their polls. A `pack_<code>` payload skips this step. (1 tap)
4. Reminder times: one summary message, "Morning 09:00 · Night 21:00 · Digest 08:00", with a single `[✓ All good]` and `[Change]`. It lists only the slots the chosen Set uses. (1 tap)
   - A default time (not one the user picked) gets a deterministic per-user offset of ±15 min (e.g. 08:53), which spreads load in single-zone audiences (see [07 §7](07-scheduling-delivery.md)). The user sees the exact time.
5. "You're set." Show the first check-in now if the reminder time has passed, or say when it will arrive.

The target is under 60 s and **5 taps** on the happy path (6 or fewer worst case).

## Open questions
1. Should onboarding also ask about the soft cap and skip-policy explanation? [default: no, keep it quiet and show it later as a tip]
2. Default reminder times: 09:00 / 14:00 / 21:00 with the digest at 08:00? [default: yes]
