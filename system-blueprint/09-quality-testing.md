# 09. Quality and testing

**Why this matters:** automatic tests let the system change every week without breaking what already works.

## Code quality

- MUST use TypeScript `strict`, no `any` without a comment explaining why.
- MUST pass ESLint (Next.js config + `@typescript-eslint`) and Prettier with zero errors.
- MUST keep functions small and named after business terms from the brief.
- SHOULD comment only the "why" that the code cannot show.

## What to test

| Level | Tool | What | Required |
|---|---|---|---|
| Unit | Vitest | Business rules in services, validation schemas, calculations (money, dates, statuses) | Every service function with a rule |
| Integration | Vitest + a test database | Server actions with permission checks and database writes; RLS policies | Every action; every role allowed/denied |
| End-to-end | Playwright | Main flows from the brief, in a real browser: log in, create, edit, search, delete | Each core flow of the current phase |

- MUST test behavior, not implementation details.
- MUST add a test that reproduces every bug before fixing it.
- MUST NOT mock the database for integration tests; use a local Supabase (`supabase start`) or a disposable test database.
- SHOULD keep the whole suite under 10 minutes in CI.

## Scripts in `package.json`

| Script | Does |
|---|---|
| `dev` | Run locally |
| `lint` | ESLint |
| `format` | Prettier |
| `typecheck` | `tsc --noEmit` |
| `test` | Vitest |
| `test:e2e` | Playwright |
| `db:generate` / `db:migrate` / `db:seed` | Drizzle migrations and seed |

## Review

- Every change goes through a pull request (`10`). The AI reviews its own diff for bugs, security, duplication and missing tests before asking for human review.

## Done when

- [ ] `lint`, `typecheck`, `test` and `test:e2e` pass locally and in CI.
- [ ] Every core flow in the brief has an end-to-end test.
- [ ] Every role's allowed and denied actions are tested.
