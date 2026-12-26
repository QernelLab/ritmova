# 07 — Scheduling & Delivery
> **Status:** draft · **Depends on:** 04, 05 · **Last change:** 2026-12-26 (review R2, R8–R10, O2, O3, O15, O16, O25)
> **Open questions:** see the bottom of this file

## 1. Goals
- Reminders and digests arrive at the user's **local wall-clock time**, correctly across DST and timezone changes.
- Never exceed Telegram limits: ~30 msg/s globally and ~1 msg/s per chat.
- At most one scheduled message per user per reminder time per day, even after retries and restarts.
- Blocked users are detected and stop costing sends.

## 2. Queues (BullMQ, Redis)
| Queue | Producer | Job | Concurrency / limits |
|---|---|---|---|
| `tick` | job scheduler, every 60 s | open due days, scan due `reminder_times`, find due day-closes | single (one active scheduler) |
| `render` | tick (digest slot, 20 min lookahead) | build the digest PNG, then enqueue `deliver` delayed to the fire time | CPU-bound, concurrency = cores |
| `deliver` | tick, render | send a check-in or digest | **global limiter 25 jobs/s** |
| `day-close` | tick | finalize snapshots and streaks | concurrency 4 |
| `nightly` | job scheduler, 03:00 UTC | retention stats, cache GC, Stars reconciliation (P3), retry failed account purges | single |

## 3. Tick algorithm
```
every 60 s:
  -- A. day-open (see 04 daily_snapshots lifecycle)
  BEGIN
  users = SELECT … FROM users WHERE next_day_start_utc <= now() AND deleted_at IS NULL
          FOR UPDATE SKIP LOCKED LIMIT 5000
  for each user:
    today = todayFor(user, now)                       -- monotonic
    INSERT daily_snapshots(user, today, tz, window, counted_subscription_ids = eligible subs)
      ON CONFLICT DO NOTHING                           -- only if ≥ 1 eligible subscription
    users.last_local_date = today; users.next_day_start_utc = dayWindow(today + 1, tz).startUtc
  COMMIT

  -- B. due reminders
  BEGIN
  rows = SELECT … FROM reminder_times r JOIN users u …
         WHERE r.next_fire_at <= now() + CASE WHEN r.kind = 'digest' THEN interval '20 minutes'
                                              ELSE interval '60 seconds' END
           AND u.bot_blocked_at IS NULL AND u.deleted_at IS NULL
         ORDER BY r.next_fire_at
         FOR UPDATE OF r SKIP LOCKED
         LIMIT 5000
  for each row:
    local_date = date of next_fire_at in u.timezone
    if local_date < u.last_local_date: skip (west travel: never fire for a past day)
    elif r.kind = 'digest' and not u.digest_enabled, or r.kind = 'checkin' and not u.reminders_enabled: skip
    elif r.kind = 'digest': enqueue render(jobId = digest-{user}-{local_date}); render enqueues deliver delayed to next_fire_at
    else:                   enqueue deliver(jobId = checkin-{user}-{local_date}-{HHmm},
                                            delay = max(0, next_fire_at − now) + jitter(user, 0–90 s))
    r.next_fire_at = computeNext(local_time, u.timezone, after = next_fire_at)
  COMMIT

  -- C. day-close
  SELECT user_id, local_date FROM daily_snapshots
   WHERE finalized_at IS NULL AND day_end_utc + interval '72 hours' <= now() LIMIT 5000
  → enqueue day-close(jobId = close-{user}-{local_date})
```
- Enqueueing happens inside the transaction before COMMIT. If enqueueing fails, the batch rolls back. If the COMMIT fails after an enqueue, the next tick re-enqueues the same `jobId`.
- **Job ids use `-`, never `:`.** BullMQ rejects or discourages `:` in custom ids.
- **`jobId` dedupe only holds while the earlier job still exists** ([BullMQ docs](https://docs.bullmq.io/guide/jobs/job-ids)). Set `removeOnComplete: { age: 345600 }` and `removeOnFail: { age: 604800 }`, i.e. at least the longest answer window plus one day.
- **The DB is the real send guard.** `deliver` claims the send with `UPDATE daily_sessions SET sent_at = now() WHERE id = $1 AND sent_at IS NULL`; zero rows → already sent, so skip. A crash *after* Telegram accepted the message but *before* `chat_message_id` is stored can still produce one duplicate; this is accepted at-least-once behaviour.
- `computeNext` uses Luxon: `DateTime.fromObject({…next local date, hour, minute}, { zone })`.
  - **Nonexistent time** (spring-forward gap): Luxon moves it forward, e.g. 02:30 → 03:30.
  - **Ambiguous time** (fall-back overlap): Luxon picks the **earlier** offset.
- Day-close jobs are enqueued by step C, which uses the index `daily_snapshots (day_end_utc) WHERE finalized_at IS NULL`. Days without a row are neutral and need no close.

## 4. Delivery worker
1. Load the user, re-check `bot_blocked_at` and `deleted_at`, and skip if either is set.
2. **Check-in:** create or load the `daily_session(user, local_date, remind_time)`, with the unanswered polls whose reminder is at that time, then send the first step. If none are left, nothing is sent.
3. **Digest:** `sendPhoto` with the pre-rendered file, or reuse the `file_id`.
4. Error handling:

| Telegram response | Action |
|---|---|
| `429 retry_after = N` | `await worker.rateLimit(N·1000)` and then throw `RateLimitError`. This pauses the whole queue and re-queues the job without using an attempt; the worker needs `limiter` set. grammY `auto-retry` is **not** used for 429 in the worker, to avoid double handling. |
| `5xx` / network | exponential backoff 2 s → 4 s → … (5 attempts), then fail and record a metric |
| `403` blocked / deactivated | set `users.bot_blocked_at = now()`, **no retry**. Reminder settings are left unchanged; the tick filters on `bot_blocked_at`. An unblock (`my_chat_member` or `/start`) clears it and recomputes `next_fire_at`. |
| `400 message is not modified` | ignore |
| `400 chat not found` | treat like 403 |

5. **Per-chat 1 msg/s** is safe by construction, because reminder times are whole minutes, so two scheduled messages are normally a minute apart; jitter is per user, not per message, to keep that gap. Any multi-message send to the same chat is chained with a 1.1 s delay.
6. Interactive replies from the webhook (stepper edits) go out directly from `server`, but **they count against the same bot-wide limit** (~30/s, [Bot FAQ](https://core.telegram.org/bots/faq)). Both processes share a Redis token bucket of 28/s:
   - interactive edits take tokens first
   - the `deliver` queue's limiter backs off when the bucket is short
   - `server` uses `auto-retry` with `maxDelaySeconds: 5`; past that, the user gets a toast and the edit is dropped and re-rendered on the next tap
   - at peak, 5k users × 5 taps in 5 min ≈ 80 edits/s, which would otherwise produce 429s

## 4a. Reminder back-off (decided 2026-12-25, review ❓Q3)
- Day-close updates `users.quiet_days`: +1 for a day with zero answers and zero taps, and reset to 0 by any answer (also reset immediately on the next answer).
- `quiet_days ≥ 3`: only the **last** check-in of the day is sent (the others are skipped, not disabled). It carries a one-time prompt: "Turn reminders off? [Turn off] [Keep going]".
- `quiet_days ≥ 7`: the digest is not sent either.
- Any answer restores the full schedule. Settings change only if the user taps "Turn off", which sets `reminders_enabled = false` until they turn it on in `/settings`. Back-off and disabled reminders never stop polls from entering the queue.

## 5. Day-close
For `(user, local_date)` at `day_end_utc + 72 h` (the longest answer window):
1. Lock the snapshot row (`FOR UPDATE`). Day-close only runs on rows created by day-open; a missing row is neutral and is never created afterwards.
2. Mark `daily_sessions` for that date as `expired`. Optionally edit their messages to remove the keyboard (budgeted, best effort).
3. If auto rest days are enabled and allowance remains, set `frozen = true` and insert a `streak_freezes` row. Phase 1 default: rest days are **manual** only.
4. Set `finalized_at = now()`. From then on a trigger blocks updates.
5. Recompute `streaks` incrementally from the last counted date. Bot and digest messages show the **provisional** streak from M2 `computeStreak`, which covers finalized plus live days, so it is never 2 days stale.
6. Bump `graph_rev`.

## 6. Timezone change
- `users.timezone` is updated and a `user_tz_history` row is appended.
- All `reminder_times.next_fire_at` values are recomputed in the new zone, and so is `users.next_day_start_utc`.
- **Monotonic today:** `today = max(users.last_local_date, now_in_new_tz.date)`.
  - Moving west never re-opens "yesterday" as today. The tick also skips fires whose local date is before `last_local_date`.
  - Moving east may skip ahead. A skipped date gets no snapshot row and is therefore **neutral** (it never breaks a streak).
- Already-written rows keep their `local_date` and `tz_snapshot`, so nothing shifts.
- If today's snapshot already exists, it keeps its `local_date` and `tz_snapshot`. Its `day_end_utc` becomes `max(old, end of that date in the new zone)`, so crossing the date line westward can't close "today" while the user is still in it. The new zone applies from the next local day.

## 7. Capacity math
- 25 msg/s gives 1,500 msg/min, or 90,000 msg/h.
- At 3 scheduled messages per user per day by default (morning, night and digest), plus interactive edits that share the budget (§4.6).
- **Peak load is per zone, not spread across zones.** The FA audience is mostly `Asia/Tehran` with the same defaults. Without spreading, 50k digests would fall in the same minute: 50,000 / 25 per s ≈ 33 min of backlog.
- Mitigations:
  - default reminder times get a deterministic per-user offset of ±15 min (see [05 §7](05-api-and-bot.md)), which brings the peak down to ~1,700/min against a capacity of 1,500/min
  - jitter of 0–90 s
  - digests are pre-rendered 20 min ahead
- Beta (under 500 users) is negligible. Budget about 20k users in one zone before needing paid broadcast (`allow_paid_broadcast`, up to 1000 msg/s at 0.1 Star per message, [Bot API](https://core.telegram.org/bots/api)) or narrower defaults.

## 8. Metrics & alerts
- `queue_lag_seconds{queue}` above 120 s for 5 min → alert.
- `deliver_failed_total{code="429"}` rising → alert.
- `deliver_failed_total{code="403"}` per day → dashboard (churn signal).
- `day_close_pending` above 1000 → alert.

## Open questions
1. ~~Grace window~~: decided 2026-12-26, a per-poll answer window (01 #14).
2. Rest days: manual only in Phase 1, or auto-applied when allowance remains? [default: manual]
