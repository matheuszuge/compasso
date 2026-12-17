# 07. API and integrations

**Why this matters:** connections to other systems (email, WhatsApp, ERP, payments) are where data gets lost or duplicated. Clear rules keep them reliable.

## Internal actions

- MUST use **Server Actions** for actions triggered from the app's own screens (create, update, delete).
- MUST use **Route Handlers** (`app/api/...`) only for: webhooks from other systems, endpoints called by external clients, file downloads.
- Every action and handler MUST, in this order: check authentication → check permission (`06`) → validate input with Zod → call the service → return a typed result (`{ ok: true, data } | { ok: false, error }`).
- MUST NOT return database errors or stack traces to the client.

## Public API (only if the brief needs one)

- Versioned paths (`/api/v1/...`), JSON, API keys per client stored hashed, rate limited (`08`), documented in `docs/api.md` with examples.

## Calling external services

- MUST wrap each provider in one module (`src/lib/<provider>.ts`); features never call the provider directly.
- MUST set timeouts and retry only safe (idempotent) calls, with backoff.
- MUST keep provider keys in environment variables (`08`).
- SHOULD log every outbound call's result (without personal data) for troubleshooting.

## Receiving webhooks

- MUST verify the signature of every webhook before reading it.
- MUST be idempotent: store the event id and ignore repeats.
- MUST answer fast (under a few seconds) and move slow work to a background job.

## Background and scheduled work

| Need | Use |
|---|---|
| Runs on a schedule (daily report, reminders) | Vercel Cron calling a protected route handler (secret header) |
| Slow, retried or multi-step work (imports, bulk emails, syncs) | Inngest, added only when the need appears, recorded in `docs/decisions.md` |
| Instant, small (send one email after saving) | Directly in the action, with error handling |

## Common integrations

| Integration | Default approach |
|---|---|
| Transactional email | Resend, templates in code |
| Company login | Supabase Auth OAuth (Google, Microsoft) |
| WhatsApp | Official WhatsApp Business Cloud API or an approved provider; never unofficial libraries |
| Spreadsheet import/export | CSV upload with validation and a preview step; CSV/XLSX export of the current list view |
| ERP / accounting | Provider's official API through one wrapper module, with a sync log table |

## Done when

- [ ] Every action follows auth → permission → validation → service.
- [ ] Every webhook verifies signatures and is idempotent.
- [ ] Every provider is behind one wrapper module with timeouts.
- [ ] `docs/api.md` exists if there is a public API.
