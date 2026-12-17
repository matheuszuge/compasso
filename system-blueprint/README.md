# System Blueprint

**Why this matters:** this folder lets anyone, technical or not, ask an AI to build a new business system ("create a CRM", "create an inventory app") and get one built the same safe, standard way every time.

## What it is

A set of documents that describe how every new system is designed and built: architecture, programming language, screens, database, logins and permissions, security and privacy, testing, GitHub, automatic deploys, monitoring and backups.

You do not need to read or understand the technical files. The AI reads them. Your job is to explain the business: who uses the system, what they need to do, and what data it keeps.

## How to use it

1. Create an empty folder for the new project.
2. Copy this whole `system-blueprint/` folder into it.
3. Open Claude Code in that folder and say:

   > Read system-blueprint/START-HERE.md, then create a CRM for our sales team.

4. Answer the AI's questions. They are about your business, not about technology.
5. Read and approve the one-page **product brief** the AI writes (`docs/product-brief.md`). Nothing is built before you approve it.
6. Follow the progress. After each phase the AI shows you what works, in plain language, with a link you can open.

## What to expect

| Step | What happens | What you do |
|---|---|---|
| Discovery | The AI asks about users, tasks, data and rules | Answer; say "I don't know" when you don't |
| Product brief | One page describing what will be built | Approve or correct it |
| Phase 1: MVP | The smallest version that does the core job, online | Try it and give feedback |
| Phase 2: v1 | The remaining must-have features, polished | Try it, approve go-live |
| Phase 3: Scale | Reports, integrations, performance as needed | Prioritize |

See [`13-delivery-phases.md`](13-delivery-phases.md) for details.

## What you get

- A web system that works on computer and phone, with login and user roles.
- The code on GitHub, tested automatically on every change.
- Automatic publishing: every approved change goes live without manual steps.
- Error alerts, daily backups and protection of personal data (LGPD).

## Decisions you may be asked to make

- **Who pays for the services** (GitHub, Vercel, Supabase, Sentry). Most start free; costs are listed in [`12-operations.md`](12-operations.md).
- **Who owns the accounts.** They must be company accounts, never a personal one.
- **Who approves changes** before they go live.

## Contents

| File | Topic |
|---|---|
| [`START-HERE.md`](START-HERE.md) | Instructions for the AI (entry point) |
| [`01-discovery.md`](01-discovery.md) | Questions asked to the business owner |
| [`02-architecture.md`](02-architecture.md) | How the system is organized |
| [`03-stack.md`](03-stack.md) | Technologies used, and why |
| [`04-ui-ux.md`](04-ui-ux.md) | Screens, look and usability |
| [`05-data.md`](05-data.md) | Database |
| [`06-auth-permissions.md`](06-auth-permissions.md) | Login, roles and access |
| [`07-api-integrations.md`](07-api-integrations.md) | Connections to other systems |
| [`08-security-privacy.md`](08-security-privacy.md) | Security and LGPD |
| [`09-quality-testing.md`](09-quality-testing.md) | Code quality and tests |
| [`10-github-workflow.md`](10-github-workflow.md) | GitHub and change approval |
| [`11-ci-cd-deploy.md`](11-ci-cd-deploy.md) | Automatic testing and publishing |
| [`12-operations.md`](12-operations.md) | Monitoring, backups, costs, maintenance |
| [`13-delivery-phases.md`](13-delivery-phases.md) | Phases and progress reports |
