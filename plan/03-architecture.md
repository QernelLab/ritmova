# 03 — System Architecture & Stack
> **Status:** draft · **Depends on:** 01 (#4) · **Last change:** 2026-12-25 (review R7, R11; Node 24 per ❓Q1)
> **Open questions:** none blocking

## 1. System diagram
```
   Telegram user
   ├─ chat with bot ───────────┐              ┌─ opens Mini App (TApp) in Telegram
   │                           ▼              ▼
   │                  ┌──────────────────────────────────┐
   │                  │  Telegram servers (Bot API)      │
   │                  └───────┬──────────────────▲───────┘
   │          webhook updates │                  │ sendMessage / editMessageText / sendPhoto
   │                          ▼                  │
   │   ┌──── existing Traefik on the VPS (TLS, docker labels) ── network: vnet ────┐
   │   │  /tg/webhook   /api/*   /u/* (public, rate-limit mw)   /  (TApp files)   │
   │   └──────┬────────────┬──────────┬─────────────────────────┬────────────────┘
   │ ┄┄┄┄┄┄┄┄┄┼┄┄┄┄┄┄┄┄┄┄┄┄┼┄┄┄┄┄┄┄┄┄┄┼┄┄ vnet (external) ┄┄┄┄┄┄┄┄┼┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄
   │          ▼            ▼          ▼                         ▼
   │   ┌─────────────────────────────────────┐   ┌────────────────────────────┐
   │   │ server  (Fastify + grammY)          │   │ tapp (nginx:alpine, static │──► calls /api/*
   │   │ • bot handlers (check-in stepper)   │   │  React build)              │    with initData
   │   │ • private API (initData auth)       │   └────────────────────────────┘
   │   │ • public profile router (allowlist) │
   │   └───────┬───────────────┬─────────────┘
   │ ┄┄┄┄┄┄┄┄┄┄┼┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┼┄┄ ritmova_internal (private network, not on vnet) ┄┄┄┄┄
   │           │ SQL           │ cache, sessions, idempotency
   │           ▼               ▼
   │   ┌──────────────┐  ┌──────────────┐
   │   │  PostgreSQL  │  │    Redis     │◄── BullMQ queues: tick · deliver · render · day-close · nightly
   │   └──────▲───────┘  └──────▲───────┘
   │          │                 │
   │   ┌──────┴─────────────────┴────────────┐
   │   │ worker (same image, other command)  │── resvg → PNG digest ──► Bot API (25 msg/s cap)
   │   │ scheduler tick · delivery · render  │
   │   │ day-close · retention · Stars recon │
   │   └─────────────────────────────────────┘
   └── Prometheus + Grafana (+ Loki), optional, on network ritmova_metrics, scrape server & worker metrics/logs
       (worker also joins ritmova_egress for outbound Bot API calls, see 09 §2)
```

## 2. Containers
| Container | Role | Networks | Stateful? |
|---|---|---|---|
| `server` | Fastify HTTP API, bot webhook (grammY), public profile router | `vnet` (also its egress) + `ritmova_internal` + `ritmova_metrics` | no |
| `worker` | BullMQ processors: tick, deliver, render, day-close, nightly | `ritmova_internal` + `ritmova_egress` (it calls the Bot API) + `ritmova_metrics` | no |
| `tapp` | nginx serving the static React build (Phase 2) | `vnet` | no |
| `migrate` | One-shot `drizzle-kit migrate` before `server` starts | `ritmova_internal` | no |
| `postgres` | Source of truth | `ritmova_internal` | **yes** (`pgdata`) |
| `redis` | Queues, sessions, cache, dedupe | `ritmova_internal` | **yes** (`redisdata`, AOF, `maxmemory-policy noeviction`) |
| `backup` | Nightly `pg_dump` | `ritmova_internal` | writes to a backup dir |

`server` and `worker` are built from **one image** with different start commands.

## 3. Stack choices & trade-offs
| Concern | Choice | Why | Rejected |
|---|---|---|---|
| Runtime | **TypeScript, Node 24 LTS, pnpm workspaces** (Node 22 goes EOL 2027-04-30) | One language. Graph layout code is shared by the TApp and the PNG renderer | Python, Go (code duplication) |
| Bot | **grammY** + `@grammyjs/auto-retry`. Webhook in prod, long polling in dev | Best-maintained TS bot framework, first-class Bot API types | Telegraf (staler) |
| HTTP | **Fastify** + zod type provider | Fast, schema-first, plugins for rate-limit, helmet, metrics | Express (slower, untyped), NestJS (heavy) |
| DB | **PostgreSQL 17** | Partial indexes, triggers, `jsonb`, `timestamptz` | — |
| ORM | **Drizzle ORM + drizzle-kit**, SQL migrations committed | SQL-first. Triggers and partial indexes stay expressible | Prisma (heavier abstraction, awkward partial indexes) |
| Queue | **BullMQ on Redis 7** | Global rate limiter, delayed jobs, retries, `jobId` dedupe, job schedulers | pg-boss (fine, but weaker rate limiting), cron per user (does not scale) |
| i18n | **i18next** + JSON, `react-i18next` | CLDR plurals, nesting, wide ecosystem | Fluent (fine, but the user prefers JSON catalogs) |
| Dates | **Luxon** + **jalaali-js** (the single Jalali engine, for both arithmetic and formatting; `Intl` is used for digits only) | Mature IANA/DST handling. Jalali only for display and grid boundaries. One engine avoids ICU vs jalaali-js disagreements (review O9) | date-fns-tz (weaker DST API), Temporal (not stable everywhere yet), `Intl` `calendar:'persian'` (a second engine) |
| SVG→PNG | **Hand-built SVG + `@resvg/resvg-js`**, bundled fonts | No browser, ~20–60 ms per image, low RAM, rustybuzz shaping. resvg's `direction`/bidi support is **unproven** (issue #475; PRs #1184 and #1294 are recent), so the M7 spike runs early. Fallback: harfbuzzjs → glyph paths | Puppeteer (heavy RAM), Satori (weak RTL/bidi), node-canvas (native deps, weak bidi) |
| TApp | **React 19 + Vite + `@telegram-apps/sdk-react` + TanStack Query** | Typed Telegram SDK wrappers (fullscreen, CloudStorage, BiometricManager, share) | Vue (fine, but less shared code with the renderer) |
| Edge | **Existing Traefik** on the VPS, external network `vnet` | Already running. Routing via container labels | Bundled Caddy (unnecessary) |
| Logs and metrics | **pino** JSON → (Loki), **prom-client** → Prometheus → Grafana | Self-hosted standard | — |
| Validation | **zod** shared between API, config and the TApp | One schema source | — |

## 4. Repo layout
```
ritmova/
  apps/
    server/       Fastify API + bot webhook (stateless)
    worker/       scheduler tick, delivery, render, day-close, nightly jobs
    tapp/         React Mini App (Phase 2)
  packages/
    domain/       pure logic: local date & tz, Jalali helpers, ratio, skip policy, streaks, color mapping
    db/           Drizzle schema, SQL migrations, triggers, repositories
    render/       layout model → SVG string → PNG (resvg), fonts/
    i18n/         locales/{en,fa,ru}.json, plural/digit/bidi helpers, bot middleware
    config/       zod-validated env loader
    telegram/     TelegramSender, shared Redis send bucket, Bot API error mapping (used by server and worker)
  scripts/        check-brand-terms, i18n-parity, i18n-zwnj, migration-lint
  infra/          docker-compose.yml, docker-compose.dev.yml, .env.example, prometheus/, grafana/
  docs/adr/       one ADR per decision in plan/01
  plan/           this folder
```

## 5. Dependency rules (enforced by lint)
```
apps/*  ─►  packages/{domain, db, render, i18n, config, telegram}
packages/telegram ─► packages/{config}
packages/render ─► packages/{domain, i18n}
packages/db     ─► packages/{domain, config}
packages/domain ─► (nothing internal: pure, no I/O, no clock; time is passed in)
```
`domain` never calls `Date.now()`. The current instant is injected, which makes timezone and DST tests deterministic.

## 6. Observability
- **Metrics:**
  - `http_requests_total`, `http_duration_seconds`
  - `bot_updates_total{type}`
  - `deliver_sent_total{kind}`, `deliver_failed_total{code}`
  - `queue_lag_seconds{queue}`, `render_duration_seconds`
  - `day_close_finalized_total`
- **Logs:** pino JSON with `request_id`, `user_id` (internal UUID only, never the Telegram username) and `update_id`. Secrets and initData are redacted.
- **Health:** `/healthz` (liveness) and `/readyz` (DB and Redis reachable). Neither is routed publicly.

## Open questions
None blocking.
