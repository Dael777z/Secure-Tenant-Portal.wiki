# Team and History

NMSU CSCI 4980 Senior Project, Fall 2026. Client: Summit Property Management.

## Team

| Member | GitHub | Main areas |
|---|---|---|
| Dael | [@Dael777z](https://github.com/Dael777z) | Repository owner; Plaid bank-account integration (account and routing numbers); README and stack |
| Scott | | Original TypeScript backend skeleton; refactor to store interfaces and services; Docker and Cloudflare Tunnel deployment; rate limiting and JWT hardening; code annotation |
| Angel Martinez | | Database design: the schema in migration 001 (tables, triggers, audit log, RLS foundation) |
| Juan | | Tenant-side React UI (all resident pages), Maintenance page, property-management messaging screen |
| Alex Donaghe | [@Adonis7575](https://github.com/Adonis7575) | Backend and integration testing: Postgres integration (M1), wiring Juan's UI to the API, manager side, maintenance staff role, messaging, M2 acceptance tests, one-click Windows demo |

## Milestones

| Milestone | What shipped | Key commits |
|---|---|---|
| Skeleton | Express + TypeScript backend skeleton, auth with JWT | `a89e6c3`, `278f7f6` (Scott) |
| Plaid prototype | Retrieve account and routing numbers through Plaid | `042c64e` (Dael) |
| Tenant UI | Resident pages in React | `43fff95` (Juan) |
| **M1: database integration** | Skeleton on Angel's schema, invite-only signup, first integration tests | `57030f6` |
| Full integration | Tenant API on Angel's schema, Juan's pages on live data, Plaid link in the main app | `4c0eb81` |
| Manager side | Workspace for property managers and maintenance staff (PR #5) | `541cd7f`, `e482730` |
| New database | Backend moved onto Angel's revised `summitdatabase.sql` | `bd05ca2` |
| Refactor | Store interfaces, services, Docker + Cloudflare, rate limits | `3ee770d` (Scott) |
| Team additions | Maintenance staff role, office charges, sign-in reset, idempotent payments | `a769aa4`, `dbac117` |
| **M2: acceptance** | Role controls and cross-tenant probes as tests | `1557d6b` |
| Messaging | Tenant ↔ office messaging with read receipts (004), combined with the refactor | `5fd18f4`, `dfa0656` |

## Known issues

- **Message archive:** archiving one tenant's thread was once seen to archive a different tenant's thread and mark it read. It may have come from two tabs sharing a cookie; not yet reproduced or confirmed. If you see it, note the steps in an issue.

## What's next

<!-- TODO(team): fill in M3 goals, owners and dates. -->
