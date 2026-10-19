# Getting Started

## Prerequisites

- **Node.js 22+**
- **Docker** (Docker Desktop on Windows/macOS). It must be *running*, not just installed; the dev database lives in a container.

```bash
git clone https://github.com/Dael777z/secure-tenant-portal.git
cd secure-tenant-portal
npm install
npm run dev
```

Open http://localhost:5173. `npm run dev` starts Postgres in a container, migrates and seeds it, then runs the API (`tsx watch`, port 3000) and the page (Vite, port 5173) with hot reload.

## Demo logins (development data)

| Role | Email | Password |
|---|---|---|
| Property manager | `manager@example.com` | `manager-demo-password` |
| Maintenance staff | `maintenance@example.com` | `manager-demo-password` |
| Tenant | `tenant@example.com` | `tenant-demo-password` |
| Plaid Link (sandbox) | `user_good` | `pass_good` (code `1234` if asked) |

## The six ways to run it

|             | this machine      | containers            | Cloudflare Tunnel         |
|-------------|-------------------|-----------------------|---------------------------|
| development | `npm run dev`     | `npm run docker:dev`  | `npm run cloudflare:dev`  |
| production  | `npm run prod`    | `npm run docker:prod` | `npm run cloudflare:prod` |

Development and production are separate stacks (`portal-dev`, `portal-prod`) with separate databases, so both can run at once. All development flows share one development database.

| Command | URL | Data |
|---|---|---|
| `npm run dev` | http://localhost:5173 | sample data |
| `npm run prod` | http://localhost:8080 | dev database, migrated, never seeded |
| `npm run docker:dev` | http://localhost:3000 | sample data |
| `npm run docker:prod` | http://localhost:8080 | its own database, starts empty |
| `cloudflare:*` | your tunnel hostname | same as the matching stack |

Container and tunnel targets take an action: `logs`, `status`, `db <task>`, `down` (add `-- --volumes` to also delete the database).

## Database tasks

```
npm run db status                        applied and pending migrations
npm run db migrate                       apply pending migrations
npm run db admin you@example.com "Name"  add a staff login (asks for the password; --maintenance for maintenance staff)
npm run db seed                          load sample data (no-op if staff exist)
npm run db setup                         migrate + seed
npm run db reset                         wipe, migrate, seed   (add `clean` or `empty`)
```

For a container stack, prefix with the target: `npm run docker:prod db admin ...`.

## Settings

- **Development needs no settings.** `.env` is optional; `.env.example` lists what you can override (Plaid keys, ports, Cloudflare).
- **Production** reads `.env.prod`, which the first production run creates with random database passwords and secrets. **Keep it private and back it up.** If it is lost, so are the database passwords.
- Both files are git-ignored. Anything that is not per-machine (token lifetimes, rate limits, the `America/Denver` time zone) is a constant in `src/config.ts`.

## Turning on Plaid

Set `PLAID_CLIENT_ID` and `PLAID_SECRET` (sandbox keys) in `.env`. Then in the Plaid dashboard (Developers > API > Allowed redirect URIs) add the return address for each way you run it:

| Run | Redirect URI |
|---|---|
| `npm run dev` | `http://localhost:5173/plaid-oauth` |
| `npm run docker:dev` | `http://localhost:3000/plaid-oauth` |
| `npm run prod`, `docker:prod` | `http://localhost:8080/plaid-oauth` |
| `cloudflare:*` | `https://<your hostname>/plaid-oauth` |

Without Plaid keys, development records a test transfer instead. Production has no such fallback.

## Publishing through Cloudflare

1. Cloudflare dashboard > Zero Trust > Networks > Tunnels: create a tunnel, copy its token.
2. Add a public hostname (for example `portal.example.com`) pointing at `http://app:3000`.
3. In `.env.prod` (or `.env` for dev): `CLOUDFLARE_TUNNEL_TOKEN=...` and `WEB_ORIGIN=https://portal.example.com`.
4. `npm run cloudflare:prod`. The hosted site is public; the portal's login is the only gate.

## Troubleshooting

| Symptom | Likely cause |
|---|---|
| `npm run dev` hangs or fails on the database | Docker Desktop isn't running |
| Sign-in is refused with `FORBIDDEN` in a production-style run | `WEB_ORIGIN` doesn't match the address in your browser (the origin check rejects writes from any other origin) |
| `/api` calls hit the wrong app | Another dev server already owns port 3000; set `PORT` to a free port |
| Server refuses to start: pending migration | Run `npm run db migrate` |
| Plaid shows a redirect error | The redirect URI for this run mode isn't in the Plaid dashboard's allow list |
