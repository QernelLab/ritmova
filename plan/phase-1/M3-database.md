# M3 — Database (`packages/db`)
> **Status:** draft · **Depends on:** M1, M2, 04 approved · **Last change:** 2026-12-26 (review R1–R5, O12, O17, O19)
> **Open questions:** see the bottom of this file

## Goal
The full Phase 1 schema from [04-data-model.md](../04-data-model.md) as Drizzle schema plus SQL migrations, with the integrity triggers and typed repositories, all tested against a real Postgres.

## Scope
- **Phase 1 tables:** users, user_slots, reminder_times, user_tz_history, polls, options, poll_texts, option_texts, packs, pack_texts, pack_items, subscriptions, daily_sessions, answers, daily_snapshots, streak_freezes, streaks.
- **Deferred tables** (empty migrations later): poll_stats, payments, entitlements, listing_requests, poll_reports, moderation_actions.

## Tasks
1. Drizzle schema files per area: `schema/users.ts`, `schema/polls.ts`, `schema/packs.ts`, `schema/subscriptions.ts`, `schema/answers.ts`, `schema/snapshots.ts`.
2. Enums as Postgres enums (see [04 §2](../04-data-model.md)).
3. Constraints:
   - the `answers` CHECK, and the `daily_snapshots` CHECKs (`active = cardinality(counted_subscription_ids)`, counters ≤ `active`)
   - `options UNIQUE (id, poll_id)`, **then** the composite FK `answers(option_id, poll_id) → options(id, poll_id)`
   - `subscriptions UNIQUE (id, user_id, poll_id)`, then the FK `answers(subscription_id, user_id, poll_id)`
   - `subscriptions UNIQUE (user_id, poll_id)`
   - `UNIQUE (user_id, poll_id, local_date)`, and `daily_sessions.short_id UNIQUE`
   - lineage FKs `ON DELETE SET NULL`
   - every index from [04](../04-data-model.md)
4. Hand-written SQL migration for the triggers:
   - `trg_poll_lock`: blocks option INSERT, UPDATE and DELETE, and text UPDATE and DELETE, on locked polls. It reads the parent `FOR SHARE`, allows new-locale inserts, and honours the `ritmova.purge` bypass.
   - `trg_poll_valid`: a deferred constraint trigger that validates poll shape at commit
   - `trg_sub_private`: only the owner may subscribe to a private poll
   - `trg_snapshot_finalized`: blocks updates once `finalized_at` is set
   - an `updated_at` touch trigger
5. Repositories with explicit transactions:
   - `users.upsertFromTelegram`, `users.updateSettings`, `users.markBlocked`, `users.markUnblocked`, `users.requestDelete`
   - `polls.createDraft`, `polls.updateDraft` (takes `FOR UPDATE` on the poll first), `polls.fork`, `polls.addTranslation`, `polls.delist`, `polls.relist` (drafts and forks also save `content_hash`)
   - `subscriptions.subscribe`, `subscriptions.stop`, `subscriptions.archive`, `subscriptions.restart` (these adjust **today's** `counted_subscription_ids` only, per M2 `countedSetChange`), and `subscriptions.setSkipPolicy` (never touches snapshots)
   - `answers.record(…)`: one transaction that does the step CAS, locks the snapshot `FOR UPDATE`, upserts the answer, locks the poll, **recomputes** the counters (`domain/snapshot/aggregate`), bumps `graph_rev` and returns the new state
   - `snapshots.openDay(user, now)` (tick day-open), `snapshots.ensureToday(user)`, `snapshots.finalize(user, localDate)`, `snapshots.extendOnTzChange(user)`
   - `sessions.openOrGet` (generates `short_id`), `sessions.advanceCas`, `sessions.claimSend`, `sessions.expireForDate`
   - `reminders.rebuild(user)`, called in the same transaction as any subscription, default-time or timezone change
   - `queue.pending(user, now)`
   - `streaks.rebuild(user)`
   - `purge.user(userId)`, which sets `ritmova.purge` locally (steps in 04 §4)
   - DB errors map to API codes: the finalized-row trigger → `DAY_CLOSED`, a passed `entry_expires_at` → `ENTRY_EXPIRED`, the lock trigger → `POLL_LOCKED`
6. Seed script `db:seed`: system user, 3 starter packs with EN/FA/RU texts (content proposed in M5).
7. `scripts/migration-lint.ts` runs against the generated SQL.

## Tests (Testcontainers Postgres 17)
- Migrations apply on an empty DB and are repeatable.
- Lock:
  - first answer → `locked_at` is set
  - an update of a text afterwards → `POLL_LOCKED`
  - inserting a new locale works
  - inserting an option fails
- Lock race: two concurrent first answers → exactly one sets `locked_at`, and both answers persist.
- **Edit vs first answer**, on two connections with a barrier: either the edit commits before the lock, or it fails with `POLL_LOCKED`. Never both.
- Inserting an option into a locked poll → `POLL_LOCKED`.
- Concurrent identical taps (the same step, 10 in parallel) → one advance, and correct counters.
- Purging a user with locked private polls, a fork lineage, and a public poll with subscribers succeeds. No row anywhere still refers to the user. The public poll stays without an owner, and other users' answers are intact.
- The same Telegram user can sign up again and gets a new, empty account.
- Finalized snapshot update → error. An answer upsert for a finalized day → `DAY_CLOSED`.
- The composite FK rejects an `option_id` belonging to another poll.
- The `answers` CHECK rejects a skipped answer with an `option_id`.
- Fork copies everything with new ids, and the source is unchanged.
- The four confirmed mid-day cases in 04 `daily_snapshots` give the expected counters.
- Stop → restart keeps the same subscription row and one continuous history.
- A late answer to a poll stopped today is stored, and changes no counter, streak or graph.
- Archive hides the poll from the list and leaves snapshots unchanged.
- Delist blocks a new subscriber, while existing ones still answer and restart.
- Changing a poll's reminder time, stopping it, or changing a default leaves exactly the distinct times of the active polls in `reminder_times`.
- An answer after expiry → `ENTRY_EXPIRED`. Enlarging the window afterwards does not reopen the entry; the next day uses the new window.
- A poll with a 48 h window shows one entry per open day, each answered separately.
- The queue returns slot and all-day entries in expiry order, and drops a stopped poll at once.
- Changing a subscription after finalization never alters finalized rows (property test with M2 generators).

## Files it will create
```
packages/db/drizzle.config.ts
packages/db/src/schema/{enums,users,polls,packs,subscriptions,sessions,answers,snapshots}.ts
packages/db/migrations/0000_init.sql  0001_triggers.sql  (generated plus hand-written; committed)
packages/db/src/repositories/{users,polls,subscriptions,answers,queue,reminders,snapshots,sessions,streaks,purge}.ts
packages/db/src/{client,errors,tx}.ts
packages/db/seed/{index.ts, starter-packs.json}
packages/db/test/{setup.ts, *.int.test.ts}   (Testcontainers)
```

## Acceptance checks
- [ ] All tests are green in under 60 s.
- [ ] `migration-lint` passes: no `timestamp without time zone`, no brand terms.
- [ ] `db:seed` is idempotent.

## Open questions
1. Is uuid v7 generated in the app (`uuidv7` lib) or in the DB (`pg_uuidv7` extension)? [default: app side, which needs no extension]
