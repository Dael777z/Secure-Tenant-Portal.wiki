# Git Workflow

Repo: https://github.com/Dael777z/secure-tenant-portal

## Branches

`main` is what we demo from. Everything else is a `feature/*` branch that merges into it through a pull request.

| Branch | Purpose |
|---|---|
| `main` | Stable, demo-ready |
| `feature/refactor-combined` | Current integration branch: Scott's refactor (Docker, Cloudflare, store interfaces) + messaging |
| `feature/refactor` | Scott's refactor and annotation work |
| `feature/messaging` | Tenant ↔ office messaging (migration 004) |
| `feature/manager-side` | Manager workspace (merged to `main` in PR #5) |
| `db` | Angel's schema work |
| `tenant-side-ui` | Juan's tenant React UI |
| `feature/plaid-connector` | Dael's Plaid work |
| `TypeScript-Skeleton` | Scott's original backend skeleton |
| `Friday-Demo` | Snapshot for a class demo |

## Day-to-day

```bash
git switch main && git pull
git switch -c feature/short-description

# ...work, commit in small steps...
npm test && npm run build

git push -u origin feature/short-description
# open a PR into main on GitHub; ask one teammate to review
```

## Commit messages

Say what changed for the user or the code, in the imperative or as a short summary. Good examples from our history:

- `M2 acceptance tests: role controls and cross-tenant probes`
- `Maintenance staff role, office charges, sign-in reset, idempotent tenant payments`
- `Deletes that keep records honest, payment receipts in the database, resident sign-up`

Keep a long explanation in the commit body, not the subject line.

## Bringing in a teammate's work

When integrating someone else's branch, **keep their authorship**:

1. Bring their files in **unchanged** as their own commit first (cherry-pick or merge), e.g. `Bring Juan's tenant-side React UI into frontend/ (from tenant-side-ui 43fff95, unchanged)`.
2. Make your integration changes in a **separate** commit after it.
3. Reference the source branch and short hash in the message.

This keeps `git blame` and `git shortlog` honest about who built what, which matters for grading.

## Merge conflicts

- **Migrations:** never resolve a conflict by editing an applied migration. If two branches both added `003_*.sql`, renumber the newer one to the next free number.
- **`src/db/postgres-db.ts` and `src/types/stores.ts`:** keep both sides' methods; conflicts here are usually two people adding methods in the same spot.
- **`package-lock.json`:** take either side, then run `npm install` and commit the result.
- After resolving: `npm test` before you push.

## Never commit

- `.env`, `.env.prod` (secrets, database passwords)
- Real Plaid keys anywhere
- `node_modules/`, `dist/`, `logs/`
- `local/` (git-ignored on purpose, for personal notes)

## Editing this wiki

The wiki is its own git repo:

```bash
git clone https://github.com/Dael777z/secure-tenant-portal.wiki.git
```

Page file names become titles (`Getting-Started.md` → "Getting Started"). `_Sidebar.md` is the navigation on every page. Edit, commit, push, same as code.
