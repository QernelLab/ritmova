# M7 — Rendering & Morning Digest (`packages/render`)
> **Status:** draft · **Depends on:** M2, M4, M6, 06 approved (the **spike** depends only on M1) · **Last change:** 2026-12-26 (review O5–O9, O17, O18)
> **Open questions:** digest content (from 06)

## Goal
Deterministic SVG → PNG digests in EN/FA/RU with correct Persian shaping and Cyrillic glyphs, under 150 ms p95, delivered by the worker every morning.

## Tasks
1. **Spike first (half a day), run in parallel with M2, right after M1.** It is the plan's largest technical unknown: resvg issue #475 reports `direction`/bidi as unsupported, and fixes (PRs #1184, #1294) may not be in the released `@resvg/resvg-js`. Render the golden strings from [06 §6](../06-graphs-and-rendering.md) with resvg and the bundled Vazirmatn and Inter fonts, and record the exact resvg-js version tested.
   - If FA shaping or bidi is wrong, switch the text path to **harfbuzzjs → SVG `<path>`**.
   - Record the result as ADR `0010-text-rendering.md`.
2. Fonts: subset Vazirmatn (Arabic + Persian + Latin + digits) and Inter (Latin + Cyrillic) into `packages/render/fonts/`, with license files.
3. Layout model builder `buildGraphLayout(snapshots | answers, opts)` with the profile and per-poll modes, implementing [06 §1–3](../06-graphs-and-rendering.md). It is shared with the TApp later.
4. SVG builders: `profileGraphSvg`, `pollStripSvg`, `digestSvg(layout, stats, caption, theme, locale)`.
   - Text measured from font metrics, with wrapping and shrinking for long RU strings.
   - RTL mirroring for FA.
5. `renderPng(svg) → Buffer` via `@resvg/resvg-js`, with system fonts off and **both** bundled fonts always loaded (a fallback chain per locale). Emoji are stripped from PNG text in Phase 1. `renderJpeg` (for share images, Phase 2) re-encodes the PNG.
6. Caption generator: choose an i18n template from the stats (streak milestone, perfect day, comeback after a gap, rest day, default), with plural-aware numbers and localized digits.
7. Cache: key from [06 §7](../06-graphs-and-rendering.md), which includes `today_local_date`, `week_start` and `RENDER_VERSION`. It is stored on the `render-cache` volume, with nightly GC.
8. Worker integration:
   - `render` job builds the digest and stores its path
   - `deliver` sends it with `sendPhoto`, caching `file_id` keyed by the cache key
9. Digest selection: the top 3 polls by answers in the last 14 days get strips.

## Tests
- **Golden PNG diffs** (pixelmatch, ≤ 0.1%):
  - EN light and dark
  - FA light (RTL, Jalali months, Persian digits, ZWNJ, ligatures)
  - RU light (long words, plurals)
  - categorical n = 8 and 12 (Other plus the frequency bar)
- Glyph coverage: every code point in rendered strings exists in the loaded font chain, so there is no tofu. This includes an RU digest showing a FA-only poll title.
- Jalali month labels around Esfand 1403 → Farvardin 1404 (the leap day 2025-03-20).
- Ordinal ramp with uneven weights: k distinct colors. Categorical n = 12: options 7–12 drawn as Other, with stable colors across two different ranges.
- Layout unit tests: the week start rotates rows correctly, RTL mirrors columns, Jalali month labels fall at the right columns.
- Benchmark: 200 renders, p95 under 150 ms, RSS under 512 MB.

## Files it will create
```
packages/render/src/{index,layout,profileGraph,pollStrip,digest,caption,text,png,cache}.ts
packages/render/src/text/{measure,bidi,shape-fallback}.ts   (shape-fallback only if the spike fails)
packages/render/fonts/{Vazirmatn-Regular,Vazirmatn-Bold,Inter-Regular,Inter-Bold}.subset.ttf  packages/render/fonts/OFL.txt
packages/render/scripts/subset-fonts.ts
packages/render/test/golden/*.png  packages/render/test/*.test.ts  packages/render/bench/render.bench.ts
apps/worker/src/jobs/render.ts   (replaces the M6 stub)
docs/adr/0010-text-rendering.md
spike/resvg-rtl/   (throwaway, deleted after ADR 0010)
```

## Acceptance checks
- [ ] ADR 0010 written (resvg text or harfbuzz paths).
- [ ] Golden suite is green. Reviewing the images in `packages/render/test/golden/` with you is part of milestone sign-off.
- [ ] Manually in dev: the morning digest arrives in Telegram in each of the 3 languages.

## Open questions
1. Digest layout: profile graph, up to 3 strips, streak and caption, confirmed? (from 06)
2. Is a visual style or brand palette preferred (accent color)? [default: a warm teal accent, which I'll propose with sample PNGs for you to pick from]
