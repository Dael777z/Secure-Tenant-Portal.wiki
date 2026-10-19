# Architecture

## The one-sentence version

A request goes **route → service → store interface → Postgres**, and the signed-in user's identity rides along on every database transaction so Postgres row-level security can filter what that user sees.

```
Browser (React, Vite)
   │  fetch /api/...  (httpOnly cookies)
   ▼
Express app  (src/create-app.ts)
   request log → security headers → JSON body + cookies → origin check
   │
   ├─ /api/auth/*        routes/auth.ts      ─┐
   ├─ /api/tenant/*      routes/tenant.ts     │  validate input,
   ├─ /api/manager/*     routes/manager.ts    │  check permission,
   ├─ /api/.../messages  routes/messages.ts   │  call ONE service method,
   └─ /api/*plaid*       routes/plaid.ts     ─┘  send JSON
   │
   ▼
Services  (src/services/)          business rules: Auth, Tenant, Manager, Message, RentCharges, Plaid
   │
   ▼
Store interfaces  (src/types/stores.ts)   the database contract, one interface per area
   │
   ▼
PostgresDatabase  (src/db/postgres-db.ts) all the app's SQL; sets app.user_type / user_id / user_role per transaction
   │
   ▼
PostgreSQL  (connects as summit_app, never the owner)   RLS policies filter every table
```

## Layers and their rules

| Layer | Lives in | Allowed to | Not allowed to |
|---|---|---|---|
| Route | `src/routes/<area>.ts` | Validate input, check a permission with `guard.can(...)`, call one service method | Contain business logic or SQL |
| Service | `src/services/` | Apply business rules, combine store calls, throw `AppError` | Import `pg` or write SQL |
| Store interface | `src/types/stores.ts` | Declare what data access exists | — |
| Postgres store | `src/db/postgres-db.ts` | Hold every SQL statement | Decide *who* the user is (it reads that from the identity context) |

This split came out of Scott's refactor (`3ee770d`): services depend on an interface, not on Postgres, so tests can drive them and the SQL stays in one file.

## Dependency wiring

- `src/container.ts` builds the real dependencies (pool, stores, services, Plaid gateway, logger).
- `src/create-app.ts` takes those as `AppDependencies` and returns an Express app that is **not yet listening**. Integration tests call `createApp()` directly with a test database.
- `src/app.ts` checks the database, starts listening, and keeps rent charges current.

If Plaid isn't configured, `plaid` is `null` and the bank-link routes answer `503 PLAID_NOT_CONFIGURED`.

## Identity without passing it around

`src/db/identity.ts` uses Node's `AsyncLocalStorage`. The `authenticate` middleware verifies the JWT and then runs the rest of the request inside `runAs(identity, next)`. Anything downstream can call `currentIdentity()`; store methods never take a user parameter.

There are four identities:

| Identity | Who | Sees |
|---|---|---|
| `admin` | Staff, with role `admin` or `maintenance_staff` | Per their role's RLS policies |
| `tenant` | A signed-in tenant | Their own rows only |
| `system` | No person: the rent job, and writing a payment a tenant started | What the system policies allow |
| `anonymous` | Sign-in and sign-up | Nothing; only the `auth_*` SQL functions work |

User IDs carry their table: `tenant:5` and `admin:5` are different people. That string is the JWT `sub`.

## Request pipeline order

From `createApp()`:

1. `/health/live` and `/health/ready` (before logging, so Docker probes stay out of the log)
2. Request log (pino, JSON)
3. Security headers (helmet; CSP and HSTS in production)
4. `Cache-Control: no-store` on `/api/*`
5. JSON body (6 MB limit, room for a base64 receipt up to 4 MB) and cookies
6. Origin check on writes
7. API routers
8. JSON `404` for unknown `/api` paths
9. Built frontend + SPA fallback (production only)
10. Error handler: `AppError("CODE")` becomes `{ "error": "CODE" }` with the mapped status

## Repository layout

```
db/migrations/        001 = Angel's schema (verbatim), 002+ = what the app adds
src/config.ts         every setting
src/cli.ts            database tasks (npm run db ...)
src/app.ts            server entry
src/container.ts      builds real dependencies
src/create-app.ts     the Express app
src/middleware/       auth, origin, rate limits, security headers, errors, request log
src/routes/           HTTP layer
src/services/         business rules
src/types/            stores (DB contract), access (roles/permissions), errors, records
src/db/               postgres-db, identity, migrate, pool, seed
frontend/             the React app (tenant pages + manager/)
scripts/portal.mjs    all the npm run flows
compose.yaml          containers (compose.dev.yaml overrides for dev)
```

## Common changes

- **Sample data:** edit `src/db/seed/data.ts`, then `npm run db reset`.
- **Schema:** add the next numbered file in `db/migrations/`, then `npm run db migrate`. See [Database](Database).
- **A query:** add the method to its interface in `src/types/stores.ts`, implement it in `postgres-db.ts` with `this.query(...)` or `this.tx(...)`. Alias columns to field names (`l.start_date AS "startDate"`).
- **A route:** a service method, then one line in `src/routes/<area>.ts`:
  `router.get("/x", ...guard.can("permission"), async (req, res) => { res.json(await service.x()) })`
- **An error:** `throw new AppError("CODE")`; add new codes and statuses to `src/types/errors.ts`.
