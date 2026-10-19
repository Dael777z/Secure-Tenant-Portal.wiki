# Secure Tenant Portal

A resident portal for **Summit Property Management**, built as the NMSU CSCI 4980 senior project.
Tenants pay rent from a linked bank account, read their ledger, file maintenance requests and message the
office. Property managers run properties, units, leases, charges and tenants from the manager side.
Maintenance staff see only the maintenance queue.

**Stack:** React 19 (Vite) · Express 5 · TypeScript · PostgreSQL 16 with row-level security · Plaid · Docker · Cloudflare Tunnel

## Start here

| If you want to... | Read |
|---|---|
| Run it on your machine in five minutes | [Getting Started](Getting-Started) |
| Understand how a request moves through the code | [Architecture](Architecture) |
| Know why a tenant can't see another tenant's data | [Security Model](Security-Model) |
| Change the schema or add a query | [Database](Database) |
| Find an endpoint and the permission it needs | [API Reference](API-Reference) |
| Work on the tenant or manager screens | [Frontend](Frontend) |
| Run or write tests | [Testing](Testing) |
| Open a branch, merge, or bring in a teammate's work | [Git Workflow](Git-Workflow) |
| See who built what, and the milestones so far | [Team and History](Team-and-History) |

## The three roles

| Role | Stored as | Can |
|---|---|---|
| Property manager | `Admin.role = 'admin'` | Everything on the manager side |
| Maintenance staff | `Admin.role = 'maintenance_staff'` (migration 003) | The maintenance queue only: read, file, change status |
| Tenant | `Tenants` table | Their own lease, ledger, payments, requests, bank links and messages |

## Ground rules the code follows

- **Nothing is hard-deleted.** `DELETE` routes deactivate a record, end a lease, or add a matching refund for a payment.
- **Tenants are invited.** The office adds a tenant and sends a sign-up link; the tenant only chooses a password.
- **The database enforces access, not just the API.** Every query runs as the signed-in user, and Postgres row-level security filters every table.
- **Applied migrations are never edited.** Schema changes go in the next numbered file.
