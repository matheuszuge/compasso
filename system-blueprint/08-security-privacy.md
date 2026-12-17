# 08. Security and privacy

**Why this matters:** a breach or misuse of personal data costs money, fines under the LGPD and customer trust. These rules apply from the first version.

## Secrets

- MUST keep secrets only in `.env.local` (git-ignored) and in Vercel/GitHub encrypted settings. `.env.example` lists names only.
- MUST use different keys for development, preview and production.
- MUST NOT expose server secrets to the browser: only variables that are safe to be public get the `NEXT_PUBLIC_` prefix.
- MUST enable GitHub secret scanning and push protection (`10`).
- If a secret leaks: rotate it immediately, then clean up (`docs/runbook.md`).

## OWASP Top 10 checklist

| Risk | Rule |
|---|---|
| Broken access control | Server permission checks + RLS on every table (`06`) |
| Injection | Only ORM or parameterized queries; never build SQL from strings |
| Cross-site scripting | Rely on React escaping; never `dangerouslySetInnerHTML` with user content |
| Bad input | Zod validation on every server entry point |
| Security misconfiguration | Security headers below; no debug output in production |
| Vulnerable dependencies | Dependabot + `pnpm audit` in CI; fix high/critical before release |
| Authentication failures | Supabase Auth, MFA for admins, rate-limited login |
| Data integrity | Verified webhook signatures; lockfile committed |
| Logging failures | Security events logged (login, role change, export, delete) |
| Server-side request forgery | Never fetch a URL supplied by a user without an allowlist |

## HTTP security

- MUST serve only over HTTPS (Vercel default) with HSTS.
- MUST set headers in `next.config`: `Content-Security-Policy`, `X-Content-Type-Options: nosniff`, `Referrer-Policy: strict-origin-when-cross-origin`, `Permissions-Policy`, `frame-ancestors 'none'` (in CSP).
- MUST rate limit login, sign-up, password reset, public endpoints and expensive actions.

## Files

- MUST store uploads in private Supabase Storage buckets, served through short-lived signed URLs.
- MUST check file type and size on the server.

## Privacy (LGPD)

- MUST list in `docs/privacy.md` every kind of personal data stored, why (legal basis), where, who can access it and for how long.
- MUST collect only data the brief needs.
- MUST support the data subject's rights: export a person's data, correct it, and delete or anonymize it on request.
- MUST NOT put personal data in logs, error reports, URLs or analytics. Configure Sentry to scrub it.
- MUST keep all real personal data out of development and preview environments (use seeds).
- SHOULD encrypt especially sensitive fields (ID numbers, health, financial) at the column level.
- MUST name a person responsible for privacy requests (from the brief) and record it in `docs/privacy.md`.

## Done when

- [ ] No secret is in the repository or its history.
- [ ] Security headers are present (check with securityheaders.com on the preview URL).
- [ ] `pnpm audit` shows no high or critical issues.
- [ ] `docs/privacy.md` is complete, and export/delete of a person's data works.
- [ ] Rate limiting is active on login and public endpoints.
