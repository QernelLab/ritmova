# M2 — Domain Core (`packages/domain`)
> **Status:** draft · **Depends on:** M1, 01, 06, 07 · **Last change:** 2026-12-26 (review R1, R2, O2–O6, O9, O17, O26)
> **Open questions:** streak rule (see the bottom)

## Goal
All business rules as **pure, clock-free TypeScript**, tests first, with no I/O. Every later milestone calls into this package.

## Modules
| Module | Functions (indicative) | Notes |
|---|---|---|
| `time/localDay.ts` | `localDateOf(instant, tz)`, `dayWindow(localDate, tz) → {startUtc, endUtc} \| null`, `todayFor(user, now) = max(lastLocalDate, localDateOf(now, tz))`, `expiresAt(slot, answerWindow, dayWindow)`, `extendWindowOnTzChange(window, date, newTz)` | Luxon. Handles 23 h / 25 h days, zones without a local midnight (the day starts at the first valid instant), and `null` for dates a zone skipped. `extend…` = `max(old end, end in new zone)` (07 §6). |
| `time/slots.ts` | `nextFireAt(localTime, tz, after)`, `slotWindow(slot, dayWindow)`, `isInSlot(time, slot)`, `reminderTimes(subscriptions, defaults) → distinct times` | Gap → forward. Overlap → earlier offset. |
| `time/tz.ts` | `isValidTz(tz)`, `tzFromLocation(lat, lon)` (lookup lib) | |
| `calendar/jalali.ts` | `toJalali(date)`, `jalaliMonthStarts(range)`, `formatDate(date, locale, calendar, digits)` | jalaali-js is the only Jalali engine (month names from i18n). `Intl` is used only for Gregorian dates and digits. |
| `calendar/week.ts` | `weekRow(date, weekStart)`, `gridColumns(range, weekStart)` | |
| `poll/validate.ts` | `validatePollDraft(draft) → Result` | binary 2 options + 1 positive, ordinal 3–7 with distinct weights, categorical ≥ 2, default-locale labels present |
| `poll/contentHash.ts` | `canonicalContent(poll)`, `contentHash(poll)` | Normalization rules from 04 "Content hash". Uses a pure SHA-256. |
| `queue/queue.ts` | `entryStatus(window, answer?, now) → pending \| answered \| skipped \| expired`, `sortQueue(entries)` | 04 "Queue". |
| `poll/lock.ts` | `canEdit(poll)`, `editableFields(poll)` | Mirrors the DB trigger for nice errors. |
| `answer/skip.ts` | `classifySkip(policy) → 'done' \| 'excluded' \| 'miss'` | |
| `snapshot/ratio.ts` | `done(s)`, `counted(s)`, `level(s) → none\|0..4` | integer math from [06 §2](../06-graphs-and-rendering.md) |
| `snapshot/aggregate.ts` | `aggregateDay(countedSubscriptionIds, answers[]) → counters`, `applyAnswerChange(snapshot, before?, after) → snapshot`, `countedSetChange(set, event, answeredToday) → set` | The DB **recomputes** with `aggregateDay`. `applyAnswerChange` is kept for the UI and must equal the recompute (property). `countedSetChange` encodes the mid-day subscription rule (04, review ❓Q2). Rule confirmed 2026-12-26. |
| `streak/compute.ts` | `computeStreak(days[], freezes[], rule, today) → {current, longest, lastCounted, provisional}` | The rule is configurable. A missing day = neutral (skipped, never breaks). A live (unfinalized) day that doesn't qualify yet doesn't break the streak; the result is **provisional** until day-close. |
| `color/scale.ts` | `ordinalLevel(weight, weights)` = rank by weight (1…k), `oklchRamp(k, theme)`, `optionColor(type, option, options, theme)`: derived at render time and never stored (binary accent/muted, ordinal ramp by rank, categorical slot by position or Other) | Matches [06 §3](../06-graphs-and-rendering.md). |
| `limits.ts` | `softCapWarning(activeCount, cap)`, `freezeAllowance(month, used)` | |

## Tasks
1. Write test files first: one per module, with fixed vectors plus fast-check properties.
2. Implement the modules with no imports from other workspace packages.
3. Property tests (minimum set):
   - `localDateOf(dayWindow(d, tz).startUtc, tz) === d` for all `d` and `tz` in the test-zone list, **excluding dates where `dayWindow` is `null`** (skipped dates such as Pacific/Apia 2011-12-30).
   - Applying any sequence of answer changes with `applyAnswerChange` gives the same counters as `aggregateDay`.
   - The counters always satisfy `answered + skip_* ≤ active`.
   - A missing or neutral day never changes `current` in `computeStreak`.
   - `level` is monotonic in `done` for fixed `counted`.
   - Timezone changes never decrease `todayFor`.
   - `nextFireAt` is always later than `after` and lands on the expected local wall time (or the shifted time in a gap).
4. Fixed vectors:
   - Europe/Berlin and America/New_York DST dates
   - Asia/Tehran (+3:30, including historical DST before 2022)
   - Asia/Kathmandu (+5:45)
   - Pacific/Kiritimati (+14) and Etc/GMT+12
   - America/Santiago and America/Havana (no local midnight on the DST day), Pacific/Apia 2011-12-30 (a skipped date)
   - Jalali boundary: 1 Farvardin (Nowruz), and a reference table for 1395–1410 including 30 Esfand 1403 = 2025-03-20
   - Mid-day changes: the four confirmed cases in 04 `daily_snapshots`
   - Queue windows: each slot and all-day, on 23 h and 25 h days
   - Reminders: midday at 14:00 → expires 18:00; all-day at 14:00 → expires at day end; midday at 19:00 → rejected; equal times are grouped
   - Answer windows: all 5 options × all 4 slots, and across a DST change
   - Content hash: same content → same hash; a changed question, option, order or weight → different; description or translation → unchanged
   - Ordinal: weights 0, 1, 10 → levels 1, 2, 3 (rank, no collision)

## Files it will create
```
packages/domain/src/{index.ts, limits.ts}
packages/domain/src/time/{localDay,slots,tz}.ts
packages/domain/src/calendar/{jalali,week}.ts  packages/domain/src/calendar/jalali-reference.json
packages/domain/src/poll/{validate,lock,contentHash}.ts
packages/domain/src/queue/queue.ts
packages/domain/src/answer/skip.ts
packages/domain/src/snapshot/{ratio,aggregate}.ts
packages/domain/src/streak/compute.ts
packages/domain/src/color/scale.ts
packages/domain/test/**/*.test.ts  packages/domain/test/arbitraries.ts (fast-check generators shared with M3)
```

## Acceptance checks
- [ ] 90% or more line coverage in `packages/domain`.
- [ ] No `Date.now()` / `new Date()` without arguments in the package (lint rule).
- [ ] The full domain suite runs in under 10 s.

## Open questions
1. **Streak rule:** a day counts toward the streak when … [default: `level ≥ L3`, i.e. at least 67% done, or a rest day. Neutral days (no row or `c = 0`) are skipped: they neither break nor extend the streak.]
2. Rest-day allowance: [default: 2/month for everyone]
