# 10. GitHub workflow

**Why this matters:** every change is recorded, reviewed and reversible, and the company, not one person, owns the code.

## Repository

- MUST live in the company's GitHub organization, private, never in a personal account.
- MUST give access through GitHub teams, with the least permission needed.
- MUST commit: `README.md`, `CLAUDE.md`, `.env.example`, `.gitignore` (including `.env*` except `.env.example`), lockfile, `docs/`, `system-blueprint/`.
- MUST enable: Dependabot alerts and security updates, secret scanning, push protection, code scanning (CodeQL default setup).

## Branches

- `main` is always deployable and is what production runs.
- Work happens in short-lived branches: `feat/<slug>`, `fix/<slug>`, `chore/<slug>`.
- MUST protect `main` with a ruleset: no direct pushes, pull request required, CI checks required (`11`), at least one approval when the team has more than one person, linear history (squash merge), no force pushes.

## Pull requests

- One feature or fix per pull request, small enough to review in 15 minutes.
- Description: what changed and why, how it was tested, screenshots for UI changes, the preview URL.
- MUST pass CI before merge. Merge with squash.
- No attribution lines ("Generated with...") in descriptions.

## Commits

- One line, in English, summarizing what was done.
- No body, trailers or co-author lines.

## Templates to add

- `.github/pull_request_template.md`: What, Why, How tested, Screenshots, Checklist (tests added, docs updated, no secrets).
- `.github/ISSUE_TEMPLATE/bug.md` and `feature.md`, in plain language so the owner can file them.
- `.github/dependabot.yml`: weekly npm and GitHub Actions updates, grouped.
- `CODEOWNERS` when there is a team.

## Done when

- [ ] Repository is private in the company organization.
- [ ] `main` is protected and requires CI.
- [ ] Security features are enabled.
- [ ] Templates and `dependabot.yml` exist.
