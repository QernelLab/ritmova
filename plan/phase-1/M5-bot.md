# M5 — Bot (`apps/server`, bot part)
> **Status:** draft · **Depends on:** M2, M3, M4, 05, 08 approved · **Last change:** 2026-12-26 (review R1, R5, R9, O4, O10, O11, O13, O17, O27)
> **Open questions:** starter Set content, defaults

## Goal
A working Telegram bot in dev (long polling): onboarding, the check-in stepper with skip, skip rest and edit-last, answering earlier days that are still open, rest days, settings, and stop / archive, all backed by M3 repositories and M2 rules.

## Tasks
1. Fastify app skeleton in `apps/server`: config, pino logger with redaction, `/healthz` and `/readyz`, graceful shutdown.
2. grammY bot:
   - long polling in dev
   - a webhook route `POST /tg/webhook` with the secret-header check plus the two-key `update_id` dedupe from [05 §2](../05-api-and-bot.md): busy before handling, done after success (prod, wired in M8)
   - `auto-retry` plugin with `maxDelaySeconds: 5`
   - edits go through the shared Redis send bucket ([07 §4](../07-scheduling-delivery.md))
3. Middlewares, in order: update dedupe → user upsert (`users.upsertFromTelegram`) → i18n (`ctx.t`) → error boundary (toast plus log).
4. **Onboarding** state machine using `users.onboarding_step`, following [05 §7](../05-api-and-bot.md) and [08 §2](../08-product-flows.md):
   - language → timezone (location via tz lookup, or city list) → Set (or `pack_<code>` payload) → reminder times → done
   - creates subscriptions and `user_slots`, then `reminders.rebuild`
5. **Check-in stepper** ([05 §6](../05-api-and-bot.md)):
   - `sessions.openOrGet(user, today, remindTime)` freezes `poll_ids` (unanswered polls with that reminder time, by slot and position)
   - render step: header, progress, title, option keyboard (≤3 per row; ordinal 5–7 options use one row of numbers or emoji)
   - callback handler parses `c:<sid11>:<step>:<opt>` (`opt` = base64url option id, or `s`/`r`/`b`), checks that the session belongs to `from.id`, calls `answers.record` (step CAS inside), then `editMessageText`
   - stale step, closed day, and stopped or archived subscription handling
   - the Done message shows the **provisional** streak (M2 `computeStreak`)
6. **Earlier open days:**
   - `/checkin` shows all pending polls, soonest to expire first, with the date when it is not today ("Yesterday")
   - an answer for an earlier day has `source = backfill`
7. **Rest day:** `/settings → Rest day` lists eligible days (today, or a day not closed yet) and remaining allowance. It inserts into `streak_freezes` and sets `frozen` on the snapshot.
8. **Settings:** language, timezone (recomputes reminders; monotonic today), default reminder times, calendar, week start, digits, and skip policy per subscription (list the Pulses, then 3 choices).
9. **Stop / restart / archive:** `/settings → My Pulses`. The same screen sets each poll's slot, reminder time (buttons in 30-minute steps inside the slot), reminder on/off, and answer window. One switch turns all reminders off. There is no pause and no poll delete.
9a. **Delete my account:** `/settings → Delete my account` asks twice, saying that it can't be undone and that published polls stay without the user's name. It then hides the user and enqueues the purge at once.
9b. **`my_chat_member`:** kicked → `markBlocked`; member → `markUnblocked`, which also recomputes `next_fire_at`.
10. **Soft cap:** when subscribing beyond `SOFT_CAP`, show a gentle warning message. It never blocks.
11. **Starter Sets:** 3 Sets × 3–4 polls, with EN/FA/RU texts in `db:seed` (proposal below).
12. `/start` clears `bot_blocked_at`.
13. Onboarding creates today's snapshot on demand (`snapshots.ensureToday`) and sets `users.next_day_start_utc`.

## Starter Set proposal (edit freely)
| Set | Poll | Type | Options |
|---|---|---|---|
| Wellbeing | Slept 7h+? | binary | Yes ✓ / No |
| | Energy today | ordinal | 1–5 |
| | Moved my body 20 min? | binary | Yes ✓ / No |
| Productivity | Did my most important task? | binary | Yes ✓ / No |
| | Focus quality | ordinal | Scattered / Okay / Deep |
| | Main area today | categorical | Work / Study / Family / Health / Other |
| Mindful | Mood | ordinal | 😞 / 😕 / 😐 / 🙂 / 😄 |
| | Practiced gratitude? | binary | Yes ✓ / No |
| | Screen time felt | ordinal | Too much / Okay / Little |

## Tests
Use grammY with a mocked Bot API transport and Testcontainers.
- A full onboarding run in each of EN, FA and RU (asserting the outgoing message texts and keyboards).
- A stepper run of 5 polls in 5 taps, ending with snapshot counters correct and the polls locked.
- Skip under each skip policy updates the correct counters.
- Edit-last overwrites the answer and the counters stay consistent.
- A stale callback (an old message) gets a toast and nothing changes.
- A tap on an expired poll gets the "Missed" toast, records nothing, and moves to the next open step.
- An answer for an earlier day after a timezone change lands on the original `local_date`.
- `callback_data` stays at 64 bytes or less for all cases (39 bytes worst case).
- A double tap (two identical callbacks in parallel) advances once and counts once.
- A callback from a different Telegram user than the session owner is rejected as stale.
- Stop → no new check-in for that poll; restart → it returns with the same history.
- With reminders off, polls still appear in `/checkin`.
- Block (`my_chat_member` kicked) → unblock restores reminders.
- Delete my account → nothing happens before the second confirmation. After it, no more messages are sent and the purge (M6) erases everything.
- An all-day poll answered early with `/checkin` gets no reminder later.
- A midday poll with a 14:00 reminder and an all-day poll with a 14:00 reminder arrive in one message.
- A tap on the open message of a stopped poll is stored and changes nothing visible.
- Webhook: a handler crash followed by Telegram's retry of the same `update_id` is processed, not dropped.

## Files it will create
```
apps/server/src/{main,app,config}.ts
apps/server/src/http/{health,webhook}.ts
apps/server/src/bot/{bot,middleware}.ts
apps/server/src/bot/onboarding/{machine,steps}.ts
apps/server/src/bot/checkin/{render,callback,codec}.ts   (codec = callback_data encode/decode with a 64-byte assert)
apps/server/src/bot/{settings,subscriptions,queue,restday,delete,chatMember}.ts
packages/telegram/src/{sender,bucket}.ts   (shared TelegramSender plus the Redis token bucket, used by M6)
apps/server/test/**/*.test.ts   (mock Bot API transport)
```

## Acceptance checks
- [ ] Onboarding takes 5 taps on the happy path and 6 or fewer worst case, in each language (scripted test).
- [ ] 5 polls take 5 taps or fewer.
- [ ] Manually in dev: a real Telegram client completes onboarding and a check-in in FA (RTL text displays correctly).

## Open questions
1. Approve or edit the starter Sets above (names and polls).
2. Default reminder times: 09:00 / 14:00 / 21:00, digest 08:00? [default: yes, plus a per-user ±15 min offset (07 §7)]
3. Should "Skip rest" ask for confirmation? [default: no, but "Edit last" can undo]
