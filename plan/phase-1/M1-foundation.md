# M1 — Foundation
> **Status:** draft · **Depends on:** 01, 02, 03 approved · **Last change:** 2026-12-25 (review O17, O18)
> **Open questions:** see the bottom of this file

## Goal
An empty but fully wired monorepo where `pnpm check` (lint, typecheck, tests, custom checks) passes, and local Postgres and Redis start with one command.

## Tasks
1. `git init`, `.gitignore` (node_modules, dist, .env, coverage, backups) and `.editorconfig`.
2. Root `package.json` (pnpm workspaces), `pnpm-workspace.yaml`, `.nvmrc` (Node 24), `packageManager` pinned.
3. `tsconfig.base.json`: strict, `noUncheckedIndexedAccess`, ES2023, NodeNext. Per-package `tsconfig.json` with project references.
4. Tooling:
   - ESLint (flat config) with `@typescript-eslint`, import order, and `no-restricted-imports` to enforce the dependency rules in [03 §5](../03-architecture.md)
   - Prettier
   - Vitest workspace
5. Skeleton packages, each with a `src/index.ts` and one smoke test: `packages/{domain,db,render,i18n,config,telegram}`, `apps/{server,worker}`.
   - After M1, the **M7 resvg RTL spike** runs in parallel with M2 (review O18).
6. `packages/config`: zod env schema with `loadConfig()` that fails fast. `infra/.env.example`.
7. Custom check scripts in `scripts/`. They are wired into `pnpm check` and start with empty or near-empty inputs:
   - `check-brand-terms.ts`
   - `i18n-parity.ts`
   - `i18n-zwnj.ts`
   - `migration-lint.ts` (bans `timestamp without time zone`)
8. `infra/docker-compose.dev.yml`: postgres:17-alpine and redis:7-alpine on localhost ports with named volumes.
9. Root scripts: `dev`, `build`, `test`, `lint`, `typecheck`, `check`, `db:up`, `db:down`.
10. `docs/adr/0001…0009`: one ADR per decision in [01](../01-key-decisions.md), copied from there.
11. Optional CI script `scripts/ci.sh` that runs `pnpm check` (local or GitHub Actions later).

## Files it will create
```
.gitignore .editorconfig .nvmrc package.json pnpm-workspace.yaml tsconfig.base.json
eslint.config.js .prettierrc vitest.workspace.ts
packages/{domain,db,render,i18n,config,telegram}/{package.json,tsconfig.json,src/index.ts,test/smoke.test.ts}
apps/{server,worker}/{package.json,tsconfig.json,src/main.ts}
scripts/{check-brand-terms,i18n-parity,i18n-zwnj,migration-lint}.ts  scripts/ci.sh
infra/docker-compose.dev.yml infra/.env.example
docs/adr/0001-poll-lock.md … 0009-public-private-split.md
```

## Acceptance checks
- [ ] `pnpm i && pnpm check` passes on a clean clone.
- [ ] `pnpm db:up` brings up healthy Postgres and Redis.
- [ ] Adding the word `pulse` to any `.ts` file makes `check-brand-terms` fail.
- [ ] Importing `packages/db` from `packages/domain` makes lint fail.
- [ ] `loadConfig()` with a missing `BOT_TOKEN` throws a readable error.

## Open questions
1. Git hosting: GitHub (adds a GitHub Actions workflow) or none for now? [default: local only, add CI later]
2. License: private/proprietary? [default: no license file, all rights reserved]
