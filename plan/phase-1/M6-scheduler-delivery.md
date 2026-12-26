# M6 — Scheduler & Delivery (`apps/worker`)
> **Status:** draft · **Depends on:** M2, M3, M5, 07 approved · **Last change:** 2026-12-26 (review R2, R8–R10, O2, O15, O17, O25)
> **Open questions:** rest-day default (from 07)

## Goal
Check-ins and digest jobs fire at each user's local time, reliably and without duplicates, within Telegram limits. Days finalize automatically 72 h after they end.

## Tasks
1. Worker app skeleton: config, logger, BullMQ connection, graceful shutdown, metrics (`/metrics` on an internal port), heartbeat.
2. `tick` job scheduler (every 60 s) implementing [07 §3](../07-scheduling-delivery.md):
   - **A. day-open:** `snapshots.openDay` for users with `next_day_start_utc ≤ now()`
   - **B. due reminders** (`reminder_times`): a `FOR UPDATE SKIP LOCKED` batch. The filter is `bot_blocked_at`; fires with `local_date < last_local_date` are skipped
     - enqueue `deliver` with `jobId = checkin-{user}-{local_date}-{HHmm}` (no `:`) plus 0–90 s jitter, fixed per user
     - digests use a 20 min lookahead and enqueue `render` (`render` itself lands in M7; until then a stub that enqueues `deliver` with a text-only digest)
     - recompute `next_fire_at` (M2 `nextFireAt`)
   - **C. day-close:** scan `daily_snapshots` through the partial index, and enqueue `close-{user}-{date}`
   - all queues: `removeOnComplete: { age: 345600 }`, `removeOnFail: { age: 604800 }`
3. `deliver` processor:
   - global limiter `{ max: 25, duration: 1000 }`, plus the shared Redis bucket with the server (interactive edits have priority)
   - check-in: `sessions.openOrGet`, then `sessions.claimSend` (`sent_at` CAS; zero rows → skip), then send the first step (reusing the M5 renderer) and store `chat_message_id`
   - digest: send the photo from the render result (M7)
   - error mapping from [07 §4](../07-scheduling-delivery.md):
     - 429 → `await worker.rateLimit(ms)` and throw `RateLimitError` (no grammY auto-retry for 429 in the worker)
     - 5xx → backoff
     - 403 / chat not found → `users.markBlocked`, with **reminder settings untouched**
   - a startup check asserts Redis `maxmemory-policy = noeviction`, otherwise the worker refuses to start
3a. Back-off ([07 §4a](../07-scheduling-delivery.md)): the tick keeps only the last check-in of the day when `quiet_days ≥ 3` and the digest when `quiet_days ≥ 7`; the first back-off check-in carries the "Turn reminders off?" prompt.
4. `day-close` processor ([07 §5](../07-scheduling-delivery.md)): lock the snapshot, expire sessions, finalize, update the streak incrementally, bump `graph_rev`. Missing rows are neutral and never created here.
5. `nightly` processor: retry the purge for every user who still has `deleted_at` set (the first attempt runs right after confirmation), render-cache GC (M7), and a placeholder for retention stats (Phase 2).
6. Timezone-change hook (called from the M5 settings handler): recompute all reminder times and `next_day_start_utc` for the user, and extend today's `day_end_utc` (M2 `extendWindowOnTzChange`).
7. The shared `TelegramSender` and token bucket (`packages/telegram`, created in M5) are used by both `server` and `worker`, so tests can inject a mock.

## Tests
Use Testcontainers Postgres and Redis, a fake clock, and a mock Bot API.
- A user in America/New_York with a 09:00 reminder across the March DST jump: exactly one send per day at 09:00 local.
- A user in Europe/Berlin with a 02:30 reminder on the spring-forward day fires at 03:30. On the fall-back day it fires once.
- A double tick or worker restart mid-batch: no duplicate sends (`jobId` plus the `sent_at` CAS).
- A completed job removed from Redis, then the same reminder re-enqueued: still no second send (`sent_at`).
- A mock 429 with `retry_after = 3`: the queue pauses for about 3 s, all jobs still deliver, and no job attempt is consumed.
- A mock 403: the user is marked blocked, reminder settings are **unchanged**, and the next tick skips them. Unblock → sends resume.
- Day-open: a user in Asia/Kathmandu gets exactly one snapshot row per local date across 3 days; a day with no eligible subscription gets no row.
- West travel (Asia/Tehran → America/New_York in the evening): no check-in for the past local date. Date-line west (Pacific/Auckland → Pacific/Honolulu): today's `day_end_utc` is extended.
- Back-off: 3 quiet days → only the last check-in of the day, with the "Turn reminders off?" prompt once; 7 → no digest; one answer → full schedule again, with settings unchanged.
- Digest: render runs about 20 min before the fire time, and delivery lands at the fire time.
- Day-close at `day_end_utc + 72h` finalizes, and a later answer attempt returns `DAY_CLOSED`.
- Load: 10k due reminders against a mock API with a 30/s cap give zero 429s, and drain in about 400 s.

## Files it will create
```
apps/worker/src/{main,config,queues,metrics,heartbeat}.ts
apps/worker/src/jobs/{tick,dayOpen,deliver,render.stub,dayClose,nightly,purge}.ts
apps/worker/src/telegram/errors.ts   (maps Bot API errors to actions)
apps/worker/test/**/*.test.ts        (Testcontainers Postgres and Redis, fake clock, mock Bot API)
scripts/load-deliver.ts              (10k-send load test)
```

## Acceptance checks
- [ ] All tests are green.
- [ ] Manually in dev: setting a reminder 2 minutes ahead delivers the check-in on time.
- [ ] The Grafana-less check `curl worker:9100/metrics` shows the queue metrics.

## Open questions
1. Manual rest days, confirmed? (from 07)
