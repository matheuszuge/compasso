# 11. CI/CD and deploy

**Why this matters:** changes are tested automatically and published with no manual steps, so releases are frequent, safe and reversible.

## Environments

| Environment | Where | Database | Data | Deployed when |
|---|---|---|---|---|
| Local | Developer machine | Local Supabase (`supabase start`) | Seed | Always |
| Preview | Vercel preview URL per pull request | Separate Supabase project (staging) | Seed | Every push to a PR |
| Production | Vercel production domain | Production Supabase project | Real | Merge to `main` |

- MUST keep production and non-production databases, keys and storage fully separate.
- MUST set environment variables per environment in Vercel; never share production secrets with previews.

## CI pipeline (GitHub Actions, `.github/workflows/ci.yml`)

Runs on every pull request and on push to `main`:

1. Checkout, set up pnpm and Node (current LTS), install with the frozen lockfile, with cache.
2. `pnpm lint`
3. `pnpm typecheck`
4. `pnpm test` (with a database service or local Supabase)
5. `pnpm build`
6. `pnpm test:e2e` against the build or the preview URL
7. `pnpm audit --audit-level=high`

- MUST make these checks required on `main` (`10`).
- MUST set `permissions: contents: read` by default in workflows, pin third-party actions to a version, and use `concurrency` to cancel outdated runs.

## Deploy (Vercel Git integration)

- Pull request → preview deploy, URL posted on the PR.
- Merge to `main` → production deploy.
- Database migrations MUST run before the new code serves traffic: a GitHub Actions job on `main` runs `pnpm db:migrate` against production (secret `DATABASE_URL`), and production deploy waits for it (Vercel "deployment checks" or deploy via the Vercel CLI from that job).
- Migrations MUST be backward compatible (`05`) so a rollback of code never breaks the database.

## Rollback

- Code: Vercel "Instant Rollback" to the previous deployment, then fix forward with a pull request.
- Database: write a new migration that reverts the change; restore from backup only for data loss (`12`).
- Write both procedures in `docs/runbook.md`.

## Domains

- Custom domain on Vercel with automatic HTTPS. DNS managed by the company, documented in `docs/runbook.md`.

## Done when

- [ ] CI runs on every PR and blocks merge on failure.
- [ ] Every PR gets a working preview URL with seed data.
- [ ] Merging to `main` migrates and deploys production without manual steps.
- [ ] Rollback was tested once before go-live.
