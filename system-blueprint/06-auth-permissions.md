# 06. Authentication and permissions

**Why this matters:** each person must see and change only what their job requires. A leak or a wrong change by the wrong person is the most common and costly failure.

## Login

- MUST use Supabase Auth with the `@supabase/ssr` helpers and cookie-based sessions.
- Login method from the brief: company Google or Microsoft account (preferred for internal systems), otherwise email magic link or email + password.
- MUST NOT allow open sign-up for internal systems: users are invited by an admin.
- MUST require MFA for admins in production.
- MUST protect every route under `(app)/` with middleware that refreshes the session and redirects to login.
- SHOULD expire idle sessions according to the data's sensitivity (default: 7 days, 12 hours for financial or health data).

## Roles

Start with these and adapt them to the brief:

| Role | Can |
|---|---|
| `admin` | Everything, including users, roles and settings |
| `manager` | Read all records of their team, edit team records, see reports |
| `member` | Create and edit their own records, read shared records |
| `viewer` | Read only (optional) |

- MUST store the role in the database (`memberships` table: `user_id`, `organization_id`, `role`), not in client-side code.
- MUST write a permission matrix (role × action × resource) in `docs/permissions.md` from the brief.

## Enforcement, in two places

1. **Server code**: every action and route handler calls one helper (e.g. `requireRole('manager')` or `can(user, 'edit', deal)`) before doing anything.
2. **Database**: MUST enable Row Level Security (RLS) on every table exposed to Supabase clients, with policies matching the permission matrix. Default is deny.

The UI hides what a role cannot do, but hiding is never protection.

## Multi-tenant (only if the brief has more than one company or client using it)

- Every business table has `organization_id`, and every policy and query filters by the user's organization.
- Tests MUST prove that a user of organization A cannot read or change data of organization B.

## Keys

- The Supabase **service role** key bypasses RLS. MUST be used only in server code for admin tasks and webhooks, never sent to the browser, never prefixed `NEXT_PUBLIC_`.

## Done when

- [ ] `docs/permissions.md` exists and matches the code and the RLS policies.
- [ ] RLS is enabled on every table.
- [ ] Tests cover: logged-out access is blocked, each role's allowed and denied actions, cross-organization access is blocked.
- [ ] Admin MFA is required in production.
