# 02. Architecture

**Why this matters:** a simple, predictable structure keeps the system cheap to run and easy for anyone (or any AI) to change later.

## Shape: one app, one database

- MUST start as a single full-stack web app (a "modular monolith") with one PostgreSQL database. No microservices, no separate backend, until a measured need appears (see "When to split").
- MUST keep business logic on the server. The browser only shows data and sends user actions.
- MUST organize code by **feature** (e.g. `contacts`, `deals`), not by technical type.

```mermaid
flowchart LR
  U[User browser] -->|HTTPS| A[Next.js app on Vercel]
  A -->|SQL| D[(PostgreSQL on Supabase)]
  A --> S[Supabase Auth and Storage]
  A --> X[External services: email, WhatsApp, ERP]
  A --> M[Sentry: errors]
  G[GitHub] -->|CI/CD| A
```

## Layers inside a feature

| Layer | Responsibility | Rule |
|---|---|---|
| UI (`components/`, `app/` pages) | Show data, collect input | No database access, no business rules |
| Actions (`actions.ts`, route handlers) | Entry point for a user action or webhook | Check auth and permission, validate input with Zod, call a service |
| Service (`service.ts`) | Business rules | Pure functions where possible; easy to unit test |
| Data (`queries.ts`, `schema.ts`) | Read and write the database | Only place that touches the ORM |

## Folder structure

```
src/
  app/                      # Routes (pages, layouts, route handlers)
    (auth)/login/
    (app)/                  # Logged-in area with the app shell
      contacts/
      deals/
    api/webhooks/<provider>/
  features/
    contacts/
      components/
      actions.ts
      service.ts
      queries.ts
      schema.ts             # Zod schemas for input
      contacts.test.ts
  components/ui/            # shadcn/ui components (generated, lightly edited)
  components/               # Shared app components (app shell, data table)
  db/
    schema/                 # Drizzle table definitions
    migrations/             # Generated SQL migrations, never edited after merge
    seed.ts
  lib/                      # Cross-cutting helpers: auth, logger, env, supabase clients
tests/e2e/                  # Playwright
docs/
```

## Principles

- MUST validate all configuration at startup (`lib/env.ts` with Zod), failing fast on missing variables.
- MUST keep one way to do each thing (one data table component, one form pattern, one auth helper).
- SHOULD prefer server components and server-side data loading; use client components only for interactivity.
- SHOULD NOT add a library when the stack or the platform already solves the problem.

## When to split something out

Only with evidence, recorded in `docs/decisions.md`:
- A job takes longer than the hosting time limit → background job (`07`).
- A part needs a different scaling or security boundary (e.g. public API used by partners at high volume).
- Another team must deploy it independently.

## Done when

- [ ] The project follows the folder structure above.
- [ ] No UI file imports from `db/`.
- [ ] Every server action checks auth and validates input.
- [ ] The architecture diagram in the project README matches reality.
