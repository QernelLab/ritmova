# 09 — Deployment (VPS + existing Traefik on `vnet`)
> **Status:** draft · **Depends on:** 03 · **Last change:** 2026-12-26 (review R6, R7, R11, O21)
> **Open questions:** Traefik details (needed at M8)

## 1. Environment
- A VPS with Docker and Docker Compose, and **Traefik already running** on the external Docker network **`vnet`**.
- This repo ships **no** reverse proxy. It only adds labels for the existing Traefik.

## 2. Networks
```yaml
networks:
  vnet:
    external: true          # existing Traefik network
  ritmova_internal:
    internal: true          # no egress from postgres/redis
  ritmova_egress: {}        # plain bridge: outbound internet for worker only
  ritmova_metrics:          # optional: attach an existing Prometheus here to scrape /metrics
    internal: true
```
| Service | vnet | ritmova_internal | Needs internet egress |
|---|---|---|---|
| server | ✅ | ✅ | ✅ (Telegram API, via vnet) |
| worker | — | ✅ | ✅ (Telegram API), so it also gets a non-internal egress network (`ritmova_egress`) |
| tapp | ✅ | — | — |
| postgres, redis, migrate, backup | — | ✅ | — |

No database or Redis ports are published. `server` and `worker` also join `ritmova_metrics`. Prometheus, if present, joins `ritmova_metrics` only, never `ritmova_internal`.

## 3. Traefik labels (server)
```yaml
labels:
  - traefik.enable=true
  - traefik.docker.network=vnet
  - traefik.http.routers.ritmova-api.rule=Host(`${APP_DOMAIN}`) && (PathPrefix(`/api/`) || Path(`/tg/webhook`))
  - traefik.http.routers.ritmova-api.entrypoints=${TRAEFIK_ENTRYPOINT}
  - traefik.http.routers.ritmova-api.tls.certresolver=${TRAEFIK_CERTRESOLVER}
  - traefik.http.routers.ritmova-api.priority=20
  - traefik.http.routers.ritmova-api.service=ritmova-api
  - traefik.http.services.ritmova-api.loadbalancer.server.port=3000
  # public profile: its own TLS router, so the rate limit can't be bypassed over HTTPS
  - traefik.http.routers.ritmova-public.rule=Host(`${APP_DOMAIN}`) && PathPrefix(`/u/`)
  - traefik.http.routers.ritmova-public.entrypoints=${TRAEFIK_ENTRYPOINT}
  - traefik.http.routers.ritmova-public.tls.certresolver=${TRAEFIK_CERTRESOLVER}
  - traefik.http.routers.ritmova-public.priority=30
  - traefik.http.routers.ritmova-public.service=ritmova-api
  - traefik.http.routers.ritmova-public.middlewares=ritmova-public-rl
  - traefik.http.middlewares.ritmova-public-rl.ratelimit.average=60
  - traefik.http.middlewares.ritmova-public-rl.ratelimit.period=1m   # default period is 1 s
  - traefik.http.middlewares.ritmova-public-rl.ratelimit.burst=20
```
- Every router declares `entrypoints` and `tls`. A router without them is HTTP-only on every entrypoint, and HTTPS traffic would fall through to another router.
- `PathPrefix(`/u/`)` (with the slash) avoids matching `/uploads…`.
- Fastify `trustProxy` is restricted to Traefik (see [05 §4](05-api-and-bot.md)).
`tapp` (Phase 2): `Host(${APP_DOMAIN})` → port 80, priority 10 (the catch-all).
`/healthz`, `/readyz` and `/metrics` are **not** routed. Prometheus scrapes them over the internal network.

## 4. Services
| Service | Image | Command | Healthcheck | Depends on |
|---|---|---|---|---|
| postgres | `postgres:17-alpine` | — | `pg_isready` | — |
| redis | `redis:7-alpine` | `--appendonly yes --maxmemory 200mb --maxmemory-policy noeviction` (**required** by BullMQ: eviction drops job and lock keys) | `redis-cli ping` | — |
| migrate | `ritmova-app` | `pnpm db:migrate` | — (one-shot) | postgres healthy |
| server | `ritmova-app` | `node apps/server/dist/main.js` | `GET /healthz` | migrate completed, redis healthy |
| worker | `ritmova-app` | `node apps/worker/dist/main.js` | heartbeat file / `/healthz` on an internal port | migrate completed, redis healthy |
| tapp | `ritmova-tapp` (nginx:alpine) | — | `GET /` | — (Phase 2) |
| backup | `postgres:17-alpine` + cron script | nightly `pg_dump -Fc` | — | postgres |

- One multi-stage Dockerfile builds `ritmova-app`: install, then build, then a slim runtime that runs as the non-root `node` user.
- `restart: unless-stopped`. Memory limits: server 384 MB, worker 768 MB, postgres 1 GB, redis 256 MB (all tunable).
- Every cache or session key in Redis has a TTL, because nothing is evicted. Alert when `used_memory` exceeds 80% of `maxmemory`.
- Healthchecks use `node -e "fetch('http://127.0.0.1:3000/healthz').then(r=>process.exit(r.ok?0:1))"`, since slim images have no curl.

## 5. Volumes
| Volume | Used by | Backup |
|---|---|---|
| `pgdata` | postgres | nightly `pg_dump` |
| `redisdata` | redis (AOF) | no (rebuildable: queues, cache) |
| `render-cache` | worker, server | no |
| `./backups` (bind mount) | backup | keep 14 days. Copy off-site manually or with a later cron. |

## 6. Configuration & secrets
- `.env` lives on the VPS only and is git-ignored. `infra/.env.example` is committed.
- Variables:
  - `APP_DOMAIN`, `TRAEFIK_ENTRYPOINT`, `TRAEFIK_CERTRESOLVER`
  - `BOT_TOKEN`, `WEBHOOK_SECRET`, `BOT_USERNAME`
  - `DATABASE_URL`, `POSTGRES_PASSWORD`, `REDIS_URL`
  - `SOFT_CAP=6`, `ADMIN_TG_USER_IDS` (approves listings, Phase 2), `LOG_LEVEL=info`
  - `IMAGE_TAG`, `TRUSTED_PROXY_CIDR` (the vnet subnet), `ALLOWED_TG_USER_IDS` (beta gate, M8)
- `packages/config` validates all env vars with zod at startup and fails fast.
- Secrets never appear in logs. pino redaction covers `BOT_TOKEN`, `WEBHOOK_SECRET`, `authorization` and `initData`.

## 7. Release procedure
1. `git pull` on the VPS, or pull images from a registry later.
2. `IMAGE_TAG=$(git rev-parse --short HEAD) docker compose build`. This tags `ritmova-app:<sha>`; keep the last 5 tags.
3. Set `IMAGE_TAG` in `.env`, then `docker compose up -d`. This runs `migrate` first, then `server` and `worker`.
4. Webhook registration is idempotent at server start: `setWebhook(url = https://${APP_DOMAIN}/tg/webhook, secret_token = WEBHOOK_SECRET, allowed_updates = [...])`.
5. Smoke check: `/start` in Telegram and the logs.

Rollback: set `IMAGE_TAG` to the previous sha and run `docker compose up -d`. Migrations are **additive only** (expand, then contract later), so rolling back the app is safe. The older `migrate` finds nothing new to apply.

## 8. Dev setup (laptop)
- `infra/docker-compose.dev.yml` runs Postgres and Redis only, on localhost ports.
- `pnpm dev` runs the server in **long-polling** mode, so no Traefik or public URL is needed, plus the worker with watch.
- A separate dev bot token comes from BotFather.

## 9. Monitoring
- **Phase 1:** the `/metrics` endpoints and pino JSON logs to stdout (`docker logs`).
- **Optional:** add Prometheus, Grafana and Loki to the same Compose file, or connect to existing ones on the VPS.

## Open questions
1. What is `APP_DOMAIN` (e.g. `ritmova.example.com`)?
2. What is the Traefik **entrypoint** name (e.g. `websecure`) and the **certresolver** name (e.g. `letsencrypt`)?
3. Do you already run Prometheus/Grafana on the VPS, or should they be added to the Compose file?
4. Off-site backup target: none for now, or S3/rsync? [default: local only in Phase 1]
