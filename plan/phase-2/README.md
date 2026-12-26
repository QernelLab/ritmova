# Phase 2 — Mini App, Community & Sharing (outline)
> **Status:** draft (outline only) · **Depends on:** Phase 1 shipped to beta · **Last change:** 2026-12-26 (review O1, O20)
> Detailed milestone files (M9…) will be written **after** the Phase 1 review, using what the beta teaches us.

## Goal
Make Ritmova visual, social and self-serve: a fullscreen Mini App with interactive graphs, user-created polls, Remix, a community library, Sets via deep links, public profiles and anonymous sharing.

## Candidate milestones
| # | Milestone | Key content |
|---|---|---|
| M9 | TApp foundation | React + Vite + `@telegram-apps/sdk-react`, initData auth on `/api/*` via `@tma.js/init-data-node` (re-verify the `signature` rule against the official docs, review O1), theme mapping (`--tg-theme-*`), `dir="rtl"` for FA, `react-i18next`, fullscreen, add-to-home-screen prompt, CloudStorage for UI prefs only, `tapp` nginx container plus Traefik label |
| M10 | Queue, dashboard & graphs | Queue (soonest to expire first, across open days), dashboard (Rhythm, public link, weekly cards vs last week), poll details with full history in vertical month / year blocks, Rhythm (quarter and year views, tap a tile for a tooltip), Pulse Map per poll, reusing the `packages/render` layout model |
| M11 | Poll editor & Remix | Create a draft (3 types, options, weights, translations), the locked state UX, Remix/fork with lineage, "replaced by" hint, "Continue history", stop / archive / delist |
| M12 | Library & Sets | `/api/library` ranked by `retention_30d` (nightly `poll_stats`), Set pages, `startapp=pack_<code>` and single-poll `startapp=poll_<id>` deep links (public polls only), subscribe flow, soft-cap warnings, per-subscription skip setting UI |
| M13 | Sharing & public profile | Pixel-mode share image as **JPEG** (`InlineQueryResultPhoto` requires JPEG), served from an unguessable 24 h URL (`shareToStory`, `shareMessage` via `savePreparedInlineMessage`; the prepared message has an `expiration_date`), public handle, `/u/:handle`, allowlist serializer plus contract tests |
| M14 | Settings, export & delete | Full settings UI, `GET /api/me/export` (JSON and CSV zip), `DELETE /api/me` with the purge job and cache cleanup |

## Continue history (forks)
- After a fork, if the options are identical (for example, only a typo in the question changed), ask once: "Continue your old history?"
- **Yes** links the new subscription to my old one and stops the old one. My graph then shows both as one.
- It joins only **my own** answers and changes nothing for other users, so it can't be used for spam.
- Changed options always start a new history.

## Public listings (admin approval)
- Forks and new polls start private. Private polls can't be shared, not even by link.
- The owner asks for a listing. Admins (`ADMIN_TG_USER_IDS`) get a bot message with the full poll in every language and [Approve] [Reject + reason].
- The owner's slot, reminder, answer window and skip rule are saved as defaults for new users, who can change them.
- Approval makes the poll public and **locks** it. Editing while a request is pending cancels the request.
- After a delist, the owner can relist without a new approval, because the content is locked. A poll an admin has hidden stays hidden.
- **Ownerless polls:** when an author deletes their account, their listed polls leave the library and go to the admins with [Make available] [Remove]. Current users keep the poll in both cases.
- A poll with the same `content_hash` as a listed one can't be requested; the user is pointed to the existing poll.
- At most 3 pending requests per user (config), so nobody can flood the admins.
- Report button from day one; reports go to the same admins, who can hide the poll.
- The library ranks by 30-day retention, so unused polls sink.

## Acceptance criteria (phase level)
- Forged or stale initData is rejected (tests).
- The FA UI is mirrored correctly in the TApp and in shared images. The Jalali year view has correct month boundaries.
- RU strings fit on 360 px screens.
- A fork never mutates the source, and lineage is visible.
- Public payloads contain no titles or answers (contract test).
- A categorical poll with n = 12 stays legible.
- Deleting an account erases it right after confirmation, including caches. Published polls lose their author, and listed ones wait for an admin decision.
- Changing the owner's default settings never changes an existing subscriber's settings.
- Playwright E2E is green in EN, RU and FA.

## Open questions to revisit before detailing
1. Mini App navigation: tabs (Queue / Dashboard / Library / Profile) or a single scroll?
2. ~~Who can publish?~~ Decided 2026-12-26: admin approval.
3. Default public handle: Telegram username, or chosen by the user?
