# 02 — Terminology, Brand Voice & i18n (EN / FA / RU)
> **Status:** draft · **Depends on:** 01 (#5) · **Last change:** 2026-12-26 (review O9, namespace alignment)
> **Open questions:** FA and RU wording for "Check-in"; EN default week start

## 1. Two layers 🔒
| Layer | Where | Vocabulary |
|---|---|---|
| **Engineering identifiers** | tables, columns, enums, API paths, JSON fields, job names, metrics, logs, code | `poll`, `option`, `answer`, `daily_session`, `daily_snapshot`, `subscription`, `pack`, `fork`, `profile_graph`, `poll_graph`, `graph_cell`, `streak`, `streak_freeze` |
| **UI copy** | only `packages/i18n/locales/{en,fa,ru}.json` | Brand terms below |

Rule: changing a brand term (e.g. Pulse → Check) is a **JSON-only** change with zero DB or API changes.

## 2. Brand metaphor budget
At most **4 metaphorical terms**, so users never have to learn a dictionary:
- `poll` → **Pulse**
- `profile_graph` → **Rhythm** (the aggregate consistency graph)
- `fork` → **Remix** (clone and customize)
- `streak_freeze` → **Rest day** (badge: **Rest**)

All supporting terms stay plain and self-explanatory. Utility and navigation actions are **always unbranded** (Settings, Search, Skip, Archive, Report, Save, Edit, Delete, Share).

"Tone" is **not** a global label for options, because Yes/No habits are not tones. It may appear only as an optional subtitle on mood-type ordinal polls (`hint.mood_tone`).

## 3. Term table
| Key | en | fa | ru |
|---|---|---|---|
| `term.poll` | Pulse | پالس | Пульс |
| `term.profile_graph` | Rhythm | ریتم | Ритм |
| `term.fork` | Remix | ریمیکس | Ремикс |
| `term.streak_freeze` | Rest day | روز استراحت | День отдыха |
| `term.streak_freeze_short` | Rest | استراحت | Отдых |
| `term.daily_session` | Check-in | چک‌این *(alt: ثبت روزانه)* | Чекин *(alt: Отметка)* |
| `term.poll_graph` | Pulse Map | نقشه پالس | Карта пульса |
| `term.pack` | Set | مجموعه | Набор |
| `term.graph_cell` | Tile | کاشی | Плитка |
| `term.answer` | Log | ثبت | Запись |
| `term.answer_verb` | Log | ثبت کردن | Отметить |
| `term.option` | Option | گزینه | Вариант |
| `term.streak` | Streak | زنجیره | Серия |
| `action.settings` | Settings | تنظیمات | Настройки |
| `action.search` | Search | جستجو | Поиск |
| `action.skip` | Skip | رد کردن | Пропустить |
| `action.stop` | Stop | توقف | Остановить |
| `action.restart` | Restart | شروع دوباره | Возобновить |
| `action.archive` | Archive | بایگانی | Архив |
| `action.delist` | Remove from library | حذف از فهرست عمومی | Убрать из каталога |
| `slot.morning` | Morning | صبح | Утро |
| `slot.midday` | Midday | ظهر | День |
| `slot.night` | Night | شب | Вечер |
| `slot.all_day` | All day | تمام روز | Весь день |
| `status.answered` | Answered | پاسخ داده شده | Отвечено |
| `status.skipped` | Skipped | رد شده | Пропущено |
| `status.expired` | Missed | از دست رفته | Упущено |
| `action.report` | Report | گزارش تخلف | Пожаловаться |

Other plain actions (`action.save`, `action.edit`, `action.delete`, `action.share`, `action.cancel`, `action.back`) follow the same pattern and are written in M4.

Notes:
- چک‌این contains a real **ZWNJ (U+200C)** between چک and این. A test checks the code point.
- The Persian for `graph_cell` is strictly **کاشی**.

## 4. Catalog structure
- Format: **i18next JSON**, one file per locale: `packages/i18n/locales/en.json`, `fa.json`, `ru.json`.
- Namespaces inside each file:
  - `term.*` (brand and domain nouns)
  - `action.*` (buttons)
  - `bot.*` (bot messages)
  - `tapp.*` (Mini App)
  - `digest.*` (image captions)
  - `error.*` (API error message keys)
  - `hint.*`, `slot.*`, `status.*`
  - `settings.*`, `onboarding.*` (bot menus, Phase 1; matches M4)
- Strings **reference terms** via nesting, so a rename updates every sentence:
  ```json
  "bot.checkin.header": "$t(term.daily_session) · {{step}}/{{total}}"
  ```
  Grammatical-case caveat: Russian and Persian sometimes need a different form of a term inside a sentence (e.g. RU genitive "Пульса"). For those, add an explicit form key (`term.poll_gen`) instead of forcing nesting. Each such key is listed in the catalog with a comment.

## 5. Plurals
- Use CLDR plural rules via `Intl.PluralRules`, through i18next suffixes `_zero/_one/_two/_few/_many/_other`.
- **RU** needs `one/few/many/other`, for example:
  - `days_one`: "{{count}} день" (1, 21, 101)
  - `days_few`: "{{count}} дня" (2–4, 22–24)
  - `days_many`: "{{count}} дней" (5–20, 25–30, 11–14)
  - `days_other`: "{{count}} дня" (fractions)
- **FA** uses the singular noun after numbers ("۵ روز"). `fa` keys define `_one` and `_other` with the same noun.
- **EN** uses `_one/_other`.
- Test vector: counts `0, 1, 2, 5, 11, 21, 22, 25, 101, 111` for every plural key in RU.

## 6. Locale defaults
Defaults come from Telegram `language_code` and are overridable in settings:

| Locale | Direction | Calendar | Week start | Digits in UI and SVG |
|---|---|---|---|---|
| `en` | LTR | Gregorian | Sunday (Monday selectable) | Latin |
| `fa` | **RTL** | **Jalali** | **Saturday** | **Persian** (۰۱۲۳…) |
| `ru` | LTR | Gregorian | Monday | Latin |

- Unknown `language_code`: fall back to `en`. Prefix match: `fa-IR` → `fa`, `ru-UA` → `ru`.
- Numbers are formatted with `Intl.NumberFormat(locale)`.
- Gregorian dates are formatted with `Intl.DateTimeFormat(locale)`.
- **Jalali dates use `jalaali-js` for both arithmetic and formatting**, with our own month-name table in `fa.json`. ICU's `calendar:'persian'` is not used, so a second engine can't disagree on leap years such as 1403 (see [06 §1](06-graphs-and-rendering.md)).

## 7. Direction (RTL)
- TApp: `<html dir="rtl" lang="fa">` and CSS logical properties only (`margin-inline-start`, never `margin-left`).
- SVG/PNG: text runs use `direction="rtl"`, and the graph's time axis is mirrored (newest day on the left).
- Mixed runs (a Persian sentence with an English Pulse title) use Unicode isolates (U+2068…U+2069) around user content.

## 8. Fonts (for rendered images)
- **Vazirmatn** for `fa`: Persian/Arabic shaping plus Latin.
- **Inter** for `en` and `ru`: Latin plus Cyrillic.
- Both are subsetted and bundled in `packages/render/fonts/`. System fonts are never used, so there is "zero tofu". Details in [06-graphs-and-rendering.md](06-graphs-and-rendering.md).

## 9. Enforcement (CI)
| Check | Rule |
|---|---|
| `scripts/check-brand-terms` | Fails if `/\b(pulse|rhythm|remix|rest[_ ]?day)\b/i`, or the FA/RU forms (پالس, ریتم, ریمیکس, Пульс, Ритм, Ремикс…), appear in any file outside `packages/i18n/locales/` and `plan/`. |
| `scripts/i18n-parity` | Every key in `en.json` exists in `fa.json` and `ru.json` and vice versa. RU plural keys have `one/few/many/other`. No empty strings. |
| `scripts/i18n-zwnj` | Known FA terms that need ZWNJ contain U+200C. |
| Bot commands | Command names stay plain English (`/start`, `/checkin`, `/settings`, `/help`). Descriptions are localized with `setMyCommands({language_code})`. |

## Open questions
1. **FA "Check-in":** چک‌این or ثبت روزانه? [default: چک‌این]
2. **RU "Check-in":** Чекин or Отметка? [default: Отметка, which reads more natively]
3. **EN default week start:** Sunday or Monday? [default: Sunday]
