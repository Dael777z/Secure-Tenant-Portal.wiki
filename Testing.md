# Testing

Vitest. **113 tests** across unit and integration suites.

```bash
npm test          # everything, including integration tests on the dev Postgres (Docker must be running)
npm run test:unit # no database needed
```

Each integration test file creates a fresh database of its own and drops it afterwards, so tests never touch your dev data and can run in any order.

## What each suite proves

### Integration (`src/integration/`)

| File | Tests | Proves |
|---|---:|---|
| `db.integration.test.ts` | 30 | Angel's rules hold in the database itself: units belong to a property, a leased unit can't be deleted, several tenants per lease (each once), maintenance status values, one email per account across tenants and staff |
| `m2-acceptance.integration.test.ts` | 14 | **M2 acceptance:** role controls and cross-tenant probes. A tenant can't read another tenant's data; maintenance staff can't reach leases, money or bank accounts |
| `http.integration.test.ts` | 11 | Auth over HTTP: invite-only signup, login cookies (httpOnly, refresh SameSite=Strict), `/auth/me`, staff roles, refresh rotation, logout, origin check |
| `team-additions.integration.test.ts` | 10 | Maintenance staff role, office charges, sign-in reset, idempotent tenant payments |
| `messages.integration.test.ts` | 8 | Tenant ↔ office messaging, read receipts, archive, RLS on threads |
| `setup.integration.test.ts` | 8 | Migrate, seed, reset and `db admin`; the startup check names the missing migration, refuses an edited one, and refuses to run as anyone but `summit_app` |

### Unit

| File | Tests | Covers |
|---|---:|---|
| `services/auth.test.ts` | 7 | Sign-up, login, refresh logic |
| `services/ledger.test.ts` | 7 | Balance and ledger math |
| `config.test.ts` | 5 | Production config refuses unsafe settings |
| `middleware/auth.test.ts` | 5 | JWT verification and permission checks |
| `utils/tokens.test.ts` | 3 | JWT issuer/audience claims; random tokens stored only as hashes; invitations expire in a week |
| `logging.test.ts` | 2 | Request id on every log line; secrets redacted |
| `services/plaid.test.ts` | 2 | Turning Plaid and network failures into readable errors |
| `utils/secrets.test.ts` | 1 | Plaid token encryption round-trips and refuses a wrong key or tampered value |

## Writing a test

- **Testing a rule about who can see what?** Write it as an integration test and run it as each role. An RLS bug only shows up against real Postgres.
- **Use `createApp()` with test dependencies** instead of starting a server. Helpers are in `src/integration/helpers.ts`.
- **Adding a migration?** Add it to the migration-list test, or `setup` will fail.
- Rate limits are 1000/window in `test` mode, so tests don't trip them.

## Before you open a PR

```bash
npm test
npm run build      # vite build + tsc + copy migrations
```

Both must pass.
