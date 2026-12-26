# M8 — Deploy & Closed Beta
> **Status:** draft · **Depends on:** M1–M7, 09 approved · **Last change:** 2026-12-25 (review R6, R7, R11, O17, O21)
> **Open questions:** Traefik details (from 09)

## Goal
Ritmova runs on the VPS behind the existing Traefik on `vnet`, receives webhooks over TLS, survives restarts, is backed up nightly, and is ready for closed-beta users.

## Tasks
1. Multi-stage `Dockerfile` (deps → build → runtime on node:24-alpine as non-root) producing `ritmova-app`.
2. `infra/docker-compose.yml` following [09](../09-deployment.md):
   - services: postgres, redis, migrate, server, worker, backup
   - networks: `vnet` (external), `ritmova_internal` (internal), `ritmova_egress` for the worker, and an optional `ritmova_metrics`
   - Traefik labels on `server`, plus the public rate-limit middleware (with its own TLS router and `period=1m`, see [09 §3](../09-deployment.md))
   - Redis with `--maxmemory-policy noeviction`
   - images tagged `ritmova-app:${IMAGE_TAG}`
   - healthchecks, memory limits, `restart: unless-stopped`
3. `migrate` one-shot service, with `server` and `worker` depending on `service_completed_successfully`.
4. Webhook registration at server start: idempotent `setWebhook`, `secret_token`, `allowed_updates` = message, callback_query, my_chat_member, pre_checkout_query (future-proof).
5. `my_chat_member` handler: a user blocks the bot → `bot_blocked_at`. A user unblocks → it is cleared.
6. Backup container: nightly `pg_dump -Fc` to `./backups`, keeping 14 days. Restore script plus a **restore drill** documented in `infra/RESTORE.md`.
7. Beta gate: an `ALLOWED_TG_USER_IDS` env allowlist (empty = open). Non-allowed users get a polite "closed beta" message.
8. Ops docs in `infra/README.md`: deploy, update, rollback, logs, restore.
9. Optional: Prometheus scrape config and a Grafana dashboard JSON (queues, sends, errors, render time) if you run them.

## Pre-beta checklist
- [ ] `.env` on the VPS is complete. `loadConfig()` passes.
- [ ] `https://<APP_DOMAIN>/healthz` is **not** reachable publicly, and `/tg/webhook` without the secret returns 401.
- [ ] Over **HTTPS**, burst requests to `/u/x` from one IP get 429 from Traefik, and requests from two different IPs are limited independently. This proves the public router is on TLS and `trustProxy` works.
- [ ] `redis-cli CONFIG GET maxmemory-policy` returns `noeviction`.
- [ ] Rollback drill: deploy sha A, then sha B, then set `IMAGE_TAG=A` and run `up -d`. Healthy, with no migration errors.
- [ ] From the `worker` container, `api.telegram.org` is reachable. From `postgres` and `redis`, the internet is not.
- [ ] `getWebhookInfo` shows no errors and `pending_update_count` stays near 0.
- [ ] Restore drill done: dump → restore into a fresh container → row counts match.
- [ ] Brand-term, i18n and migration lint are green on the deployed commit.
- [ ] 3 test accounts (EN/FA/RU) completed onboarding, 2 days of check-ins and a digest.

## Files it will create
```
Dockerfile  .dockerignore
infra/docker-compose.yml  infra/.env.example (updated)
infra/backup/{backup.sh, restore.sh, crontab}
infra/README.md  infra/RESTORE.md
infra/prometheus/prometheus.yml  infra/grafana/ritmova.json   (optional)
apps/server/src/bot/{webhookSetup,betaGate}.ts
```

## Acceptance checks
- [ ] `docker compose up -d` on the VPS gives all services healthy.
- [ ] `docker compose restart server worker` loses no scheduled sends and creates no duplicates.
- [ ] TLS certificate is valid through the existing certresolver.

## Open questions
1. `APP_DOMAIN`, Traefik entrypoint name and certresolver name? (from 09)
2. Beta allowlist on or off at launch? [default: on]
