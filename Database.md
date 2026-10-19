# Database

PostgreSQL 16. The schema is Angel's design, applied verbatim as migration 001; everything the app needed on top of it is in later migrations.

## Migrations

| File | Author | Adds |
|---|---|---|
| `001_schema.sql` | Angel | Core tables, indexes, triggers, `lease_balance` view, `audit_log`, `summit_app` role, RLS helpers and base policies |
| `002_portal.sql` | Alex | `Refresh_Tokens` (hashes only) + `auth_*` functions, `generate_rent_charges()`, `Payment_Details`, `Payment_Receipts`, `Bank_Accounts` |
| `003_maintenance_staff.sql` | Alex | `maintenance_staff` role policies, `app_is_maintenance()`, `app_admin_id()` |
| `004_messages.sql` | Alex | `Message_Threads`, `Messages`, read receipts, archive, RLS for both sides |

### The one rule

**Never edit a migration that has been applied.** Add the next number (`005_something.sql`) and run `npm run db migrate`. The runner records applied files and refuses an edited one, and the server won't start while a migration is pending. 001 belongs to the database owner (Angel); changes to his tables still go in a new file.

## Tables

| Table | Holds | Notes |
|---|---|---|
| `Property` | Buildings | Deactivated, not deleted |
| `Units` | Units within a property | A leased unit can't be deleted |
| `Tenants` | Residents | `password_hash` null until they sign up; `signed_up` flag |
| `Lease` | A lease on a unit | Ended, not deleted; can't be created on a deactivated unit |
| `Lease_Tenants` | Many tenants per lease | Each tenant once per lease |
| `Charge` | Rent (auto-billed), late fees, deposits, utilities, prorations | Column spelled `ammount` in Angel's schema; keep it |
| `Payment` | Payments and refunds | Guarded against edits; reversals are new rows |
| `Payment_Details` / `Payment_Receipts` | Method details, uploaded receipts | 002 |
| `Bank_Accounts` | Plaid-linked accounts | Access tokens encrypted; tenant sees only their own |
| `Maintenance_T` | Maintenance tickets | Status default `submitted` |
| `Maintenance_Status_History` | Every status change | Written by trigger |
| `Admin` | Staff | `role` is `admin` or `maintenance_staff` |
| `Refresh_Tokens` | Session refresh hashes | Accessed only through `auth_*` functions |
| `Message_Threads` / `Messages` | One thread per tenant, with read receipts | 004 |
| `audit_log` | Row change history | No RLS policy: the app can't read or change it |

`lease_balance` is a `security_invoker` view, so it respects the caller's RLS.

Emails are lower-case and unique **across** `Tenants` and `Admin` (trigger `email_not_in_other_table`).

## Two database logins

| Login | Used by | RLS |
|---|---|---|
| `portal` (owner) | `npm run db ...` only: migrate, seed, reset, admin | Bypasses |
| `summit_app` | The running app | Applies |

## Adding a query

1. Add the method to its interface in `src/types/stores.ts`.
2. Implement it in `src/db/postgres-db.ts` with `this.query(...)` (single statement) or `this.tx(...)` (transaction).
3. Alias columns to record field names (`l.start_date AS "startDate"`) and rows come back as typed records.
4. If the new table or column needs access rules, add RLS policies in the same migration. Test as each role.

## Rent

`generate_rent_charges(today, lease?)` bills rent automatically. `app.ts` keeps charges current while the server runs. "Today" is a date in `America/Denver`.
