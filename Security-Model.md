# Security Model

The portal handles rent, bank accounts and personal details, so access is checked twice: once in the API and again in the database. If a route forgets a check, Postgres still refuses.

## Layer 1: authentication

| What | How |
|---|---|
| Passwords | bcrypt, 12 rounds (4 in tests) |
| Access token | JWT (HS256) in an **httpOnly** cookie, 15 minutes, with `iss=portal`, `aud=portal-web`, `sub=tenant:5` or `admin:3`, `role` |
| Refresh token | 7 days, **SameSite=Strict**, stored in the database **only as a hash**, rotated on every use (an old token is refused) |
| Cookies | `Secure` in production |
| Sign-up | **Invite-only.** An unknown email and an already-signed-up email both get the same `SIGNUP_NOT_ALLOWED`, so sign-up can't be used to discover who lives here |
| Login timing | Takes as long for an unknown email as for a wrong password (no user enumeration by timing) |
| Sign-in reset | A manager's **Reset sign-in** issues a new sign-up link; the old password and all sessions stop working |

## Layer 2: role-based permissions (API)

`src/middleware/auth.ts` maps each role to permissions. Every route declares one with `guard.can("permission")`.

| Permission | admin | maintenance_staff | tenant |
|---|:-:|:-:|:-:|
| `ledger:read:property` | ✓ | | |
| `ledger:adjust` | ✓ | | |
| `users:provision` | ✓ | | |
| `maintenance:manage` | ✓ | ✓ | |
| `messages:manage` | ✓ | | |
| `ledger:read:self` | | | ✓ |
| `payment:create:self` | | | ✓ |
| `maintenance:create` | | | ✓ |
| `messages:self` | | | ✓ |

## Layer 3: row-level security (database)

- The app connects as **`summit_app`**, a non-owner role. It refuses to start if connected as the owner, because owners bypass RLS.
- At the start of each transaction, `PostgresDatabase` sets `app.user_type`, `app.user_id` and `app.user_role` from the request's identity.
- SQL helpers (`app_is_admin()`, `app_tenant_id()`, `app_is_maintenance()`, `app_admin_id()`) read those settings, and every table has policies built on them.
- Examples:
  - `admin_all` on core tables: full access only when `app_is_admin()`.
  - `tenant_self` on `Tenants`: a tenant reads only their own row.
  - `maint_*` (003): maintenance staff read tickets, units, properties and tenant names, file and update tickets, and **nothing** about leases, money or bank accounts.
  - `audit_log` has RLS enabled and **no policy**, so the app role can't read or alter it.
- The M2 acceptance tests probe this directly: one tenant tries to read another's data, maintenance staff try to reach the ledger. See [Testing](Testing).

## Request-level protections

| Protection | Where | Detail |
|---|---|---|
| Origin check | `middleware/origin.ts` | `POST`/`PUT`/`PATCH`/`DELETE` with an `Origin` other than `WEB_ORIGIN` → `403` (CSRF defense alongside SameSite cookies) |
| Rate limits | `middleware/rate-limit.ts` | Per IP per 15 min. Production: login 10, signup 5, refresh 20, sensitive 10, messages 60 |
| Security headers | `middleware/security.ts` | helmet. In production: strict CSP (`self` + `cdn.plaid.com` for Link), HSTS over https, `frame-ancestors 'none'` |
| No API caching | `privateApiCache` | `Cache-Control: no-store` on `/api/*` |
| Body limit | `create-app.ts` | 6 MB JSON |

"Sensitive" covers payments, receipts, invites, sign-in resets and bank links.

## Money and records

- **Idempotent payments:** each checkout carries a key, so a double-click or retry records one payment.
- **Nothing is hard-deleted:** a reversed payment gets a matching refund; leases are ended; units and properties are deactivated. Triggers in 001 (`forbid_modification`, `payment_guard_update`) stop history from being rewritten.
- **Audit log:** a trigger records row changes into `audit_log`.

## Secrets

- **Plaid access tokens are encrypted at rest** with `TOKEN_ENCRYPTION_KEY`.
- Production refuses to start without a 32+ character `JWT_ACCESS_SECRET`, an `https://` `WEB_ORIGIN` (or localhost), and `TOKEN_ENCRYPTION_KEY` when Plaid is on.
- `.env` and `.env.prod` are git-ignored. **Never commit them**, and never paste real Plaid keys into issues, PRs or this wiki.
- Staff passwords for production are prompted for by `npm run db admin`, never typed on the command line.
