# 12. Operations

**Why this matters:** after launch, the system must keep working, alert someone when it doesn't, recover from accidents and stay affordable.

## Monitoring

| What | Tool | Alert goes to |
|---|---|---|
| Errors in browser and server, slow pages | Sentry (with personal data scrubbing) | Technical owner, email or Slack |
| Site down | Better Stack or UptimeRobot on `/api/health` (checks app and database) | Technical owner + business owner |
| Logs | Vercel logs; structured JSON logs from `lib/logger.ts` with request id, no personal data | On demand |
| Usage and costs | Vercel, Supabase and Sentry dashboards; spend alerts enabled | Account owner |

- MUST create `/api/health` and an uptime check before go-live.
- MUST tag Sentry releases with the commit so errors point to the change that caused them.

## Backups and recovery

- MUST enable daily backups and point-in-time recovery on the production database.
- MUST back up Storage buckets that hold business files (scheduled copy to a second location) if files are critical.
- MUST test a restore into a separate project before go-live and every quarter; record the date in `docs/runbook.md`.
- Targets (adjust in the brief): lose at most 1 hour of data, back online within 4 hours.

## Performance budgets

- Pages: Largest Contentful Paint under 2.5 s, Interaction to Next Paint under 200 ms (Vercel Speed Insights).
- Server actions: under 500 ms for typical requests.
- No query without an index on large tables; no list without pagination.

## Costs

Typical starting point (check current prices before committing):

| Service | Start | When it grows |
|---|---|---|
| GitHub | Free or Team plan | Per user |
| Vercel | Pro plan for company use | Usage-based |
| Supabase | Pro plan needed for production backups | Compute and storage |
| Sentry | Free/Team | Events |
| Resend | Free tier | Emails sent |

- MUST open every account under a company email and payment method, with at least two admins.
- MUST enable spend limits or alerts on usage-based services.

## Maintenance

| Frequency | Task |
|---|---|
| Weekly | Merge Dependabot updates that pass CI |
| Monthly | Review Sentry issues, slow pages and costs; send a short report to the owner |
| Quarterly | Restore test; review user access and remove people who left; update major versions |
| Yearly | Review `docs/privacy.md` and `docs/permissions.md` with the owner |

## Documentation to keep current

`README.md`, `CLAUDE.md`, `docs/product-brief.md`, `docs/decisions.md`, `docs/permissions.md`, `docs/privacy.md`, `docs/runbook.md` (deploy, rollback, restore, rotate a secret, who to call).

## Done when

- [ ] Sentry, uptime check and spend alerts are active.
- [ ] A restore was tested and recorded.
- [ ] `docs/runbook.md` covers deploy, rollback, restore and secret rotation.
- [ ] All accounts are company-owned with two admins.
