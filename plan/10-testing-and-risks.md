# 10 — Testing Strategy & Risks
> **Status:** draft · **Depends on:** all · **Last change:** 2026-12-26 (review R1, R4, R9, O24, O26)
> **Open questions:** none blocking

## 1. Risk table
| Risk / edge case | Impact | Mitigation | Test |
|---|---|---|---|
| Timezone change mid-week (Tehran → Moscow → New York) | past tiles shift, double-counted days | immutable `local_date` + `tz_snapshot`, monotonic `last_local_date`, unique natural key | property test with random tz changes, where past snapshots stay byte-identical |
| Answering an earlier day after a timezone change | answer lands on the wrong day | `local_date` = the target day, `tz_snapshot` copied from that day's snapshot | unit plus integration |
| DST gap and overlap for reminder times | missed or double reminder | Luxon resolution rules, `jobId` dedupe | fixed-clock tests: Europe/Berlin, America/New_York, Australia/Sydney, Asia/Tehran (historical DST) |
| 23 h / 25 h day | wrong expiry | `day_start_utc` / `day_end_utc` stored per snapshot | unit |
| Lock race (**owner edit vs first answer**; also two first answers) | edit slips through after an answer | conditional `UPDATE … WHERE locked_at IS NULL`, trigger reads the parent `FOR SHARE`, edit path takes `FOR UPDATE` | concurrent integration test with two connections and a barrier between them |
| Double tap or concurrent taps on one step | counters double-counted, a poll skipped | step compare-and-set, snapshot row `FOR UPDATE`, counters recomputed from answers | concurrent integration test: N parallel identical callbacks → one advance, correct counters |
| Account deletion is incomplete, or damages a shared poll | privacy breach, or lost history for others | one-transaction purge with the `ritmova.purge` bypass; public polls keep only a NULL owner | integration: purge a user with locked private polls and a public poll with subscribers, then scan every table for their ids and texts |
| Ownerless public polls | unmaintained polls fill the library | delisted at once, admin decides to make available or remove | integration: purge an author → poll leaves the library, an admin request exists, subscribers still answer |
| Spam public polls | library full of junk | admin approval, lock on approval, duplicate check, reports ([phase-2](phase-2/README.md)) | integration (Phase 2) |
| Skip-policy change mid-day | past day recolored | policy snapshotted per answer | unit |
| Denominator drift | past ratios change | `daily_snapshots` finalization plus an immutability trigger | property test: random subscribe, stop, archive and restart after finalization, with no change |
| Categorical n > 7 | illegible grid | top-6 + Other + frequency bar | snapshot tests at n = 2, 7, 8, 12, 20 |
| Persian rendering (ligatures, ZWNJ, bidi with digits) | broken text in PNG | bundled fonts, golden images, harfbuzzjs fallback | golden PNG diffs (pixelmatch, threshold 0.1%) |
| Russian text overflow and plurals | truncated UI, wrong grammar | width measurement, plural suffix keys | RU plural vector test, render overflow test |
| Brand terms leaking into code | costly rename later | CI lint | `scripts/check-brand-terms` |
| i18n keys missing in one locale | raw keys shown to users | parity check | `scripts/i18n-parity` |
| Telegram 429 storms | delayed or dropped sends | global limiter, `rateLimit(retry_after)` | k6 or a synthetic 10k-send load test against a mock Bot API |
| Blocked users (403) | wasted sends; reminders never resume after an unblock | `bot_blocked_at` filter (reminder settings untouched), `my_chat_member` unblock clears it | integration with a mock API: block → no sends; unblock → sends resume with the original reminder times |
| Many different reminder times | too many messages, more blocks | polls with the same time share a message; defaults group by slot; answered polls send nothing; back-off | integration: 5 polls at 2 times → 2 messages |
| Stop → restart | history splits in two | one subscription row per user and poll | integration: stop, restart, one continuous graph |
| Late tap on a stopped poll | a hidden answer changes the graph or streak | counters and graphs use the counted set only | integration: stop, tap the old message, nothing visible changes |
| Delist | existing subscribers lose the poll | only new subscription rows are blocked | integration |
| Redis eviction | lost jobs and locks | `maxmemory-policy noeviction`, TTL on every cache key | config test asserts the policy at worker start (`CONFIG GET`) |
| Telegram filtering or national internet outages (Iran) | mass missed days, unfair streak loss, churn | longer answer windows; admin "neutral day" per zone (marks open snapshots frozen) | runbook plus an integration test of the admin command |
| Stars not purchasable for many FA users | Phase 3 revenue gap in the core audience | validate before M17; keep free tier generous | product check before Phase 3 |
| tzdata changes (new or abolished DST) | wrong local days and fire times | keep Node patched (ICU tzdata), alert on Node security releases | CI prints `process.versions.tz` |
| Jalali leap-year disagreement (e.g. 1403) | labels off by one day | single engine (jalaali-js) | reference table test 1395–1410 |
| Forged or replayed initData | account takeover | HMAC check, 24 h `auth_date` | unit with known vectors (Phase 2) |
| Public route leaks private data | privacy breach | separate router, allowlist serializer | contract test scanning payloads for forbidden keys (Phase 2) |
| Stars webhook missed or duplicated | wrong entitlement | unique charge id, nightly `getStarTransactions` reconciliation | integration (Phase 3) |
| Telegram API drift | features break on old clients | `isVersionAtLeast` feature detection, fallbacks, Bot API version pinned in an ADR | manual matrix |
| Data loss | catastrophic | nightly `pg_dump`, additive migrations | restore drill once before beta |

## 2. Test layers
| Layer | Tool | Scope | Runs |
|---|---|---|---|
| Domain unit and property | **Vitest + fast-check** | `packages/domain`: dates and tz, Jalali, ratio, skip policy, streaks, colors | every commit, under 10 s |
| DB integration | Vitest + **Testcontainers (Postgres 17)** | migrations, triggers (lock, finalize), constraints, repositories | every commit |
| Bot flow | Vitest + grammY with a **mocked Bot API transport** | onboarding, stepper, stale taps, expiry | every commit |
| Worker | Vitest + Testcontainers Redis + a fake clock | tick, dedupe, DST, 429/403 handling, day-close | every commit |
| Render golden | Vitest + resvg + pixelmatch | EN/FA/RU digests, edge strings, glyph coverage | every commit |
| i18n and brand lint | node scripts | parity, plurals, ZWNJ, brand terms, TIMESTAMPTZ lint | every commit |
| TApp E2E (Phase 2) | **Playwright** + stubbed `window.Telegram.WebApp` | EN (LTR), RU (long strings), FA (RTL) | PR |
| Load | k6 or a node script + mock Bot API | 10k sends, limiter behaviour | before beta |

## 3. Clock & tz discipline
- `packages/domain` never reads the clock. `now` is passed in.
- Tests use fixed instants and IANA zones covering UTC−12…UTC+14, including a half-hour zone (Asia/Tehran +3:30) and a 45-minute zone (Asia/Kathmandu +5:45).
- Also covered: zones with **no local midnight** on DST days (America/Santiago, America/Havana), **skipped dates** (Pacific/Apia 2011-12-30), and date-line travel both ways (Pacific/Auckland ↔ Pacific/Honolulu).
- The test container runs with `TZ=UTC`. A CI job also runs with `TZ=Asia/Tehran` to catch accidental local-time use.

## 4. Definition of done (per milestone)
- All tests are green, and the new code has tests (domain coverage at 90% or more).
- Lint, typecheck, brand-term and i18n checks pass.
- [STATUS.md](STATUS.md) is updated, there is one commit (or a few logical ones), and a short summary goes to the user.
