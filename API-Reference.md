# API Reference

All routes are under `/api`. Auth is by httpOnly cookie (set by `/api/auth/login`). Errors are `{ "error": "CODE" }`; codes and statuses live in `src/types/errors.ts`.

**Limit** column: the rate limiter on that route (see [Security Model](Security-Model)).

## Health (no `/api` prefix)

| Method | Path | Returns |
|---|---|---|
| GET | `/health/live` | 200 when the process answers |
| GET | `/health/ready` | 200 when Postgres is reachable, else 503 |

## Auth (`routes/auth.ts`)

| Method | Path | Permission | Limit |
|---|---|---|---|
| POST | `/auth/signup` | none (invite-only) | signup |
| POST | `/auth/login` | none | login |
| POST | `/auth/refresh` | refresh cookie | refresh |
| POST | `/auth/logout` | none | |
| GET | `/auth/me` | signed in | |

## Tenant (`routes/tenant.ts`, `routes/plaid.ts`)

| Method | Path | Permission | Limit |
|---|---|---|---|
| GET | `/tenant/summary` | `ledger:read:self` | |
| POST | `/tenant/payments` | `payment:create:self` | sensitive |
| POST | `/tenant/maintenance` | `maintenance:create` | sensitive |
| POST | `/create_link_token` | `payment:create:self` | sensitive |
| POST | `/exchange_and_get_auth` | `payment:create:self` | sensitive |

## Manager: reads (`routes/manager.ts`)

| Method | Path | Permission |
|---|---|---|
| GET | `/manager/me` | `maintenance:manage` |
| GET | `/manager/dashboard` | `ledger:read:property` |
| GET | `/manager/properties` | `ledger:read:property` |
| GET | `/manager/units` | `ledger:read:property` |
| GET | `/manager/tenants` | `ledger:read:property` |
| GET | `/manager/leases/:leaseId` | `ledger:read:property` |
| GET | `/manager/updates` | `ledger:read:property` |
| GET | `/manager/leases/:leaseId/payments/:paymentId/receipt` | `ledger:read:property` |

## Manager: properties, units, tenants, leases

| Method | Path | Permission | Limit |
|---|---|---|---|
| POST | `/manager/properties` | `users:provision` | |
| PUT | `/manager/properties/:propertyId` | `users:provision` | |
| DELETE | `/manager/properties/:propertyId` | `users:provision` (deactivates) | |
| POST | `/manager/units` | `users:provision` | |
| PUT | `/manager/units/:unitId` | `users:provision` | |
| DELETE | `/manager/units/:unitId` | `users:provision` (deactivates) | |
| POST | `/manager/tenants` | `users:provision` | |
| PUT | `/manager/tenants/:tenantId` | `users:provision` | |
| POST | `/manager/tenants/:tenantId/invite` | `users:provision` | sensitive |
| POST | `/manager/tenants/:tenantId/reset` | `users:provision` | sensitive |
| DELETE | `/manager/tenants/:tenantId` | `users:provision` (deactivates) | |
| POST | `/manager/leases` | `users:provision` | |
| PUT | `/manager/leases/:leaseId` | `users:provision` | |
| POST | `/manager/leases/:leaseId/tenants` | `users:provision` | |
| DELETE | `/manager/leases/:leaseId/tenants/:tenantId` | `users:provision` | |

## Manager: money

| Method | Path | Permission | Limit |
|---|---|---|---|
| POST | `/manager/leases/:leaseId/payments` | `ledger:adjust` | sensitive |
| POST | `/manager/leases/:leaseId/charges` | `ledger:adjust` | sensitive |
| DELETE | `/manager/leases/:leaseId/payments/:paymentId` | `ledger:adjust` (adds a refund) | |
| PUT | `/manager/leases/:leaseId/payments/:paymentId/receipt` | `ledger:adjust` | sensitive |

## Maintenance

| Method | Path | Permission |
|---|---|---|
| GET | `/manager/maintenance` | `maintenance:manage` |
| POST | `/manager/maintenance` | `maintenance:manage` |
| PUT | `/manager/maintenance/:requestId` | `maintenance:manage` |
| DELETE | `/manager/maintenance/:requestId` | `maintenance:manage` |

## Messages (`routes/messages.ts`)

| Method | Path | Permission | Limit |
|---|---|---|---|
| GET | `/manager/messages` | `messages:manage` | |
| GET | `/manager/messages/unread` | `messages:manage` | |
| GET | `/manager/messages/:tenantId` | `messages:manage` | |
| POST | `/manager/messages/:tenantId` | `messages:manage` | messages |
| POST | `/manager/messages/:tenantId/read` | `messages:manage` | |
| PUT | `/manager/messages/:tenantId/archive` | `messages:manage` | |
| GET | `/tenant/messages` | `messages:self` | |
| POST | `/tenant/messages` | `messages:self` | messages |
| POST | `/tenant/messages/read` | `messages:self` | |

## Error codes

| Status | Codes |
|---|---|
| 400 | `VALIDATION_ERROR`, `RECEIPT_INVALID` |
| 401 | `UNAUTHENTICATED`, `INVALID_CREDENTIALS`, `INVALID_TOKEN` |
| 403 | `FORBIDDEN`, `SIGNUP_NOT_ALLOWED`, `MFA_NOT_SUPPORTED` |
| 404 | `NOT_FOUND`, `NO_ACTIVE_LEASE` |
| 409 | `EMAIL_IN_USE`, `UNIT_OCCUPIED`, `UNIT_INACTIVE`, `TENANT_ON_LEASE`, `TENANT_ALREADY_SIGNED_UP`, `TENANT_NOT_SIGNED_UP`, `UNIT_HAS_LEASES`, `PROPERTY_HAS_LEASES`, `NOT_OFFICE_PAYMENT`, `PAYMENT_ALREADY_REVERSED` |
| 429 | `RATE_LIMITED` |
| 502 | `PLAID_ERROR` |
| 503 | `PLAID_NOT_CONFIGURED` |

> This page is written by hand from `src/routes/`. If you add a route, add a row here in the same PR.
