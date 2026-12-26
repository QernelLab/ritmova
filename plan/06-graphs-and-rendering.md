# 06 — Graphs, Colors & Rendering
> **Status:** draft · **Depends on:** 02, 04 · **Last change:** 2026-12-26 (review O4–O9, O20)
> **Open questions:** see the bottom of this file

## 1. Shared layout model
One pure function in `packages/render` builds the layout. It is used by:
- the **TApp** (React renders interactive SVG: tap a tile → tooltip)
- the **worker** (SVG string → resvg → PNG for digests and shares)

```ts
type GraphLayout = {
  dir: 'ltr' | 'rtl';
  cells: { localDate: string; row: number; col: number;
           fill: ColorToken; marker?: 'frozen' | 'today' | 'skipped' }[];
  monthLabels: { col: number; text: string }[];   // in the user's calendar + digits
  weekdayLabels: { row: number; text: string }[];
  legend: LegendItem[];
  sidebar?: FrequencyBar[];                        // categorical n > 7
};
```
- Rows are the 7 weekdays, ordered starting at the user's `week_start`. Columns are weeks.
- The grid is anchored on `local_date` values, never instants (see [01](01-key-decisions.md) #6).
- Month labels follow the user's calendar. Jalali month boundaries **and** month names come from `jalaali-js` plus our own month-name table. ICU's `calendar:'persian'` is not used, so there is only one engine. A test checks a reference table for 1395–1410, including 30 Esfand 1403 = 2025-03-20 (a leap day that arithmetic algorithms get wrong). Labels and numbers use Persian digits when `digits = native`.
- For **RTL** (`fa`) the time axis is mirrored, so the newest week is on the left.

## 2. Profile graph (UI: Rhythm), with fairness
**Like GitHub across repositories:** each day's tile collects the **contributions from all of the user's polls** that day. A contribution is an answer, or a skip that counts as done. GitHub shades by a raw count. Rhythm shades by the share of that day's counted polls that got a contribution, so a 3-poll user and a 6-poll user can both reach "full". Adding a poll only ever adds contributions; it never darkens a past day (review ❓Q2). The tooltip shows both: "4 of 5 · 80%".

> ✅ Mid-day rule confirmed 2026-12-26; the cases are in [04](04-data-model.md) `daily_snapshots`.

Integer math, no floats. With `d = done = answered + skip_done` and `c = counted = active − skip_excluded`:

| Condition | Level | Meaning |
|---|---|---|
| no row, or `c = 0` | `none` | neutral: no polls that day, a date skipped by travel, or an outage (drawn distinctly from 0%) |
| `d = 0` | L0 | 0% |
| `3d ≤ c` | L1 | 1–33% |
| `3d ≤ 2c` | L2 | 34–66% |
| `d < c` | L3 | 67–99% |
| `d = c` | L4 | 100% |

- `frozen = true` (rest day) draws an outline or snowflake marker on top of the level.
- Today is outlined. Future days are not drawn.
- The streak number shown anywhere (Done message, digest, share) is the **provisional** streak from M2 `computeStreak`, over finalized plus live days. A live day that doesn't qualify yet doesn't break it. `streaks` (the cache) is updated only at day-close.

## 3. Per-poll graph (UI: Pulse Map)
Each poll has its own graph, built **only from its answers**. A day's tile takes **the color of the option answered that day**. A skip is hatched, an expired (missed) day is an empty outline, and a day when the poll wasn't active is blank. Only days when the poll was counted are drawn, so a late answer to a stopped poll never appears.

**Phase 1 keeps it simple:** colors are **not stored and not frozen**. They are computed at render time from the poll type and the option's position or rank, using the defaults below. Changing the palette later recolors graphs consistently, while history (`option_id`) is untouched. User-chosen colors come later (phase-3 "Later ideas").

**Binary**
| State | Fill |
|---|---|
| answered with the `is_positive` option | accent |
| answered with the other option | muted solid |
| skipped | hatched pattern |
| expired (missed) | empty outline |
| not active that day | blank |

**Ordinal (3–7 options)**
- `level` = the option's **rank by weight** (1 … k, where `k` is the option count). Weights are distinct, so ranks never collide. The earlier formula `1 + round(t·(k−1))` over normalized weights collided on uneven weights (0, 1, 10 → 1, 1, 3). Weights are still used for averages and insights.
- The level maps to a **k-step monochrome ramp generated in OKLCH**: fixed hue and chroma, with lightness from 0.85 to 0.45 in light mode (0.85 so the lowest level stays distinct from an empty cell), inverted in dark mode.
- This is stable forever because locked polls never change weights.

**Categorical (2–n options)**
- A colorblind-safe palette with 7 colored slots: **Okabe–Ito** without black, which is invisible in dark mode. Neutral gray is reserved for "Other". An option's color is palette slot = its position (0–6), so colors stay the same across ranges.
- If `n ≤ 7`, each option gets its own color (slot = position).
- If `n > 7`:
  - The first 6 options by position get slots 0–5. All others are drawn as **"Other"** (neutral gray). This replaces "top 6 by frequency in the viewed range", which made colors change with the range and conflicted with fixed indices.
  - A **frequency bar chart** (sorted and labelled) always sits beside the grid.
  - In the TApp, tapping a tile shows its exact label.

## 4. Themes
- Two token sets, `light` and `dark`. The graph palette is brand-fixed, so it stays consistent.
- The TApp maps `--tg-theme-bg-color` / `--tg-theme-text-color` / … only to surfaces and text.
- PNG digests follow `users.theme`. `auto` picks light for digests.

## 5. Layouts
| Surface | Range | Cell | Notes |
|---|---|---|---|
| TApp default | last 13 weeks (quarter) | ~20 px | tap → tooltip |
| TApp "Year" | 53 weeks | ~10 px, horizontal scroll snapping to months | pinch toggles quarter ↔ year |
| TApp poll details | full history | month or year blocks, newest first | **vertical** scroll, older blocks load on demand; free for everyone |
| Digest PNG | 13 weeks | | 1080×1350 (4:5) |
| Share PNG (pixel mode) | 13 or 26 weeks | | 1080×1920 (story) and 1080×1080 |

### 5a. Dashboard (Phase 2)
1. Contribution graph, with the public profile link (or a "make public" switch).
2. One card per active or stopped poll: this week's 7 tiles and a comparison with last week. Archived polls are hidden. Tapping a card opens the poll details.

The comparison uses the **same weekdays elapsed** (Mon–Wed against last Mon–Wed), so a part-finished week isn't shown as a drop:

| Type | Compared value |
|---|---|
| Binary | number of positive answers |
| Ordinal | average weight of answers; hidden if either week has none |
| Categorical | count per option, with no "better" or "worse" |

**Digest PNG content, top to bottom:**
1. Header: brand mark and the localized date in the user's calendar.
2. Profile graph, 13 weeks.
3. Up to 3 per-poll strips (the last 4 weeks, one row each).
4. Stats line: streak, 7-day completion %.
5. Caption: one short motivating line (i18n template plus numbers).

**Share image (anonymous pixel mode):** only the mosaic, streak, completion % and the handle. No titles, no labels. No watermark for now. It is encoded as **JPEG** because `InlineQueryResultPhoto` requires JPEG (see [05](05-api-and-bot.md) `/api/share/prepare`).

## 6. Text & fonts in PNG
- Fonts are bundled in `packages/render/fonts/`, subsetted to the needed ranges:
  - **Vazirmatn** (Regular and Bold) for `fa`. It includes Latin for mixed runs.
  - **Inter** (Regular and Bold) for `en` and `ru` (Latin + Cyrillic).
- resvg loads **only** these fonts (`loadSystemFonts: false`), so output is deterministic. **Both** fonts are always loaded with a fallback chain (`Inter, Vazirmatn` for en/ru; `Vazirmatn, Inter` for fa). An RU user subscribed to a FA-only community poll then gets no tofu.
- **Emoji:** neither font has emoji (the starter Sets use 😞…😄). Phase 1 strips emoji from PNG text (bot messages keep them). Bundling a monochrome emoji font (e.g. Noto Emoji, OFL) is a later option.
- **Licensing:** Vazirmatn and Inter are SIL OFL 1.1. Subsetting is permitted. Ship `OFL.txt` next to the subset files, and don't sell the fonts on their own.
- RTL text runs use `direction="rtl"` and `unicode-bidi="embed"`. User content inside localized sentences is wrapped in Unicode isolates.
- Digits are localized via `Intl.NumberFormat`.
- Text width is measured from the font metrics, so layout can wrap or shrink long RU strings (~30% wider than EN).
- **Spike in M7, which can trigger a fallback.** If resvg shapes anything incorrectly in golden tests, we switch labels to **harfbuzzjs (WASM) → `<path>` glyphs**, so resvg only draws paths.

**Golden test set:**
- FA ligatures: لا, ی (final and medial), ک, گ
- ZWNJ: چک‌این, می‌خوابم
- Mixed FA + EN Pulse title, plus Persian digits ۱۲۳
- RU long words: Последовательность, Отметка, plural forms
- EN baseline
- A glyph-coverage check: every code point in the rendered strings exists in the selected font

## 7. Caching & invalidation
- The key is `sha1(user_id, view, range, today_local_date, theme, locale, calendar, digits, week_start, dir, RENDER_VERSION, graph_rev)`.
  - `today_local_date`: the grid moves at midnight without any answer write.
  - `RENDER_VERSION`: bumped when fonts or layout code change.
- PNGs are stored on the `render-cache` volume (LRU GC nightly, 7-day TTL).
- Every answer write bumps `users.graph_rev`, which invalidates the cache naturally. Nothing is purged explicitly, except on account deletion (the purge job removes the user's cache files).
- Public images are served at `…/profile-graph.png?v=<graph_rev>-<today_local_date>` with `Cache-Control: public, max-age=31536000, immutable` and an ETag. The server still checks `profile_public` on every request, so turning a profile private takes effect immediately for new fetches.
- Telegram `file_id` values from a digest upload are reused for re-sends of the same image.

## 8. Performance targets
- Layout plus SVG build in under 10 ms.
- PNG render p95 under 150 ms at 1080×1350.
- Worker RSS under 512 MB under load.

## Open questions
1. Digest content: is "profile graph + up to 3 poll strips + streak + caption" right? [default: yes]
2. Which 3 polls get strips? [default: the 3 with the most answers in the last 14 days]
