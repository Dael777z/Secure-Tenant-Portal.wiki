# Frontend

React 19 + Vite, in `frontend/`. One app serves both sides: after sign-in, `App.tsx` sends tenants to the resident portal and staff to `ManagerApp`.

In development Vite runs on :5173 and proxies `/api` to the API on :3000. In production `npm run build` writes `dist/` and Express serves it, with any non-API `GET` falling back to `index.html`.

## Tenant side (`frontend/src/pages/`)

Originally built by Juan on the `tenant-side-ui` branch and brought in unchanged with his authorship.

| Page | What it does |
|---|---|
| `LoginPage` | Sign-in; when the URL carries an invite token, the sign-up form (`SignUpForm`) where the tenant picks a password |
| `HomePage` | Recent activity, open maintenance, recent notices |
| `PayRentPage` | Pay from a Plaid-linked bank account (`PlaidLinkButton`); handles the return from a bank's own sign-in at `/plaid-oauth` |
| `LedgerPage` | Charges and payments on the lease |
| `MaintenancePage` | File requests, see status; the tenant's messages panel with the office |
| `NoticesPage` | Notices from the office |

`components/Sidebar.tsx` handles navigation and the unread-message badge. Pages read the tenant's data through the `useTenantData` hook (`data/tenantData.tsx`). `api/` holds the fetch wrappers; `api/session.ts` checks the session on load and refreshes the access cookie once when it expires.

## Manager side (`frontend/src/manager/`)

| Page | What it does |
|---|---|
| `DashboardPage` | KPIs and quick actions |
| `PropertiesPage` / `PropertyPage` | Buildings and their units |
| `RentRollPage` | Filter by owing, current, vacant |
| `TenantsPage` | Add tenants, copy sign-up link, reset sign-in |
| `LeasePage` | Ledger, post payment, **Add a charge**, void, receipts |
| `MaintenancePage` | The queue (the only page maintenance staff get) |
| `MessagesPage` | Shared office inbox: per-tenant threads, reply, archive, read receipts |
| `UpdatesPage` | Recent activity |

Routing is hash-based (`parseRoute` / `routeHash` in `ui.tsx`). `ui.tsx` also has the shared pieces: `ManagerContext`, `useLoad`, `useSubmit`, `Modal`, `Field`, `Kpi`, `StatusPill`, and formatters (`money`, `isoDate`, `timeAgo`).

What a staff member sees comes from their role's permissions, mirrored from the API.

## Conventions

- The frontend never decides access. Hiding a button is for UX; the API and RLS are what enforce it.
- Show the API's error code to the user in plain words; don't swallow it.
- Money is formatted through one helper (`formatCurrency` / `money`), never by hand.
