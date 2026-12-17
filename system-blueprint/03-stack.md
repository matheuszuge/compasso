# 03. Stack

**Why this matters:** one standard set of proven technologies means every system looks the same inside, so any developer or AI can maintain any of them, and costs are predictable.

## Rules

- MUST use the default stack below. This file is the only place technologies are chosen.
- MUST use the latest stable version of each tool at project start, then update on a schedule (`12-operations.md`).
- MUST record any deviation in `docs/decisions.md` (what, why, date, who approved). New vendors or new costs need the owner's approval.
- MUST NOT add a dependency for something a few lines of code or an existing tool can do.

## Default stack

| Area | Choice | Why |
|---|---|---|
| Language | TypeScript (strict mode) | One language for screens and server; types catch errors early |
| Framework | Next.js (App Router) with React | Full-stack in one app; server rendering; first-class on Vercel |
| Package manager | pnpm | Fast, strict, disk-efficient |
| Styling | Tailwind CSS | Consistent design without custom CSS files |
| Components | shadcn/ui (Radix UI underneath) | Accessible, good-looking components owned by the project |
| Icons | lucide-react | Default icon set of shadcn/ui |
| Forms | react-hook-form + Zod | Same validation on browser and server |
| Tables | TanStack Table (via shadcn/ui data table) | Sorting, filtering, pagination |
| Charts | Recharts (via shadcn/ui charts) | Simple dashboards |
| Database | PostgreSQL on Supabase | Reliable relational database, managed backups |
| ORM and migrations | Drizzle ORM + drizzle-kit | Type-safe SQL, plain SQL migrations |
| Auth | Supabase Auth (`@supabase/ssr`) | Email, magic link, Google/Microsoft login; works with row level security |
| File storage | Supabase Storage | Private buckets with access policies |
| Email | Resend | Simple transactional email API |
| Scheduled jobs | Vercel Cron | Daily or hourly tasks without extra servers |
| Background jobs | Inngest (only when needed, see `07`) | Retries and long-running work |
| Unit tests | Vitest | Fast, TypeScript-native |
| End-to-end tests | Playwright | Real browser tests of main flows |
| Lint and format | ESLint + Prettier | One code style |
| Source control | GitHub | Pull requests, protections, Actions |
| CI/CD | GitHub Actions + Vercel Git integration | Automatic checks, previews and production deploys |
| Hosting | Vercel | Zero-ops hosting, preview URL per change |
| Errors and performance | Sentry | Alerts with the exact failing line |
| Uptime | Better Stack (or UptimeRobot) | Alert when the site is down |
| Dependency updates | Dependabot | Automatic security update pull requests |

## Common deviations (allowed with a reason)

| Need | Alternative |
|---|---|
| Company data must stay on own servers | Self-hosted PostgreSQL + Docker on the company's cloud; Auth.js instead of Supabase Auth |
| Heavy data processing or AI pipelines | A separate Python (FastAPI) service, called by the main app |
| Native mobile app required | Expo (React Native) sharing the same API |
| Public site with marketing content | Same Next.js app; static pages |

## Done when

- [ ] `package.json` contains only stack tools plus libraries justified in `docs/decisions.md`.
- [ ] TypeScript `strict` is on.
- [ ] Versions are current stable at project start.
