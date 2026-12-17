# 13. Delivery phases

**Why this matters:** the owner sees something working early, gives feedback while changes are cheap, and decides what comes next.

## Phases

| Phase | Goal | Includes | Ends when |
|---|---|---|---|
| 0. Discovery | Agree on what to build | Questions, product brief (`01`) | Brief approved |
| 1. MVP | Smallest system that does the core job | Login and roles, core flows of the brief, app shell, CI/CD, preview and production deploys, security baseline, seed data | Owner used it on a preview URL and approved |
| 2. v1 (go-live) | Ready for real users and real data | Remaining must-have features, data import, email notifications, monitoring, backups with tested restore, privacy features, runbook | Every "Done when" checklist passes; owner approves go-live |
| 3. Scale | Grow based on real use | Reports and dashboards, integrations, automations, performance work, items from "Later phases" | Ongoing, prioritized by the owner |

- MUST NOT start a phase before the previous one is approved.
- MUST keep the security, permission and testing rules in every phase; only features are cut, never safety.
- SHOULD deliver in small increments inside each phase, each one deployed to a preview URL.

## Progress report to the owner

After each increment, send a short report in the owner's language and plain words:

```markdown
## Progress: <date>

**Ready to try:** <link>
Log in with: <test user and role, never real credentials in shared channels>

**What works now**
- <user-visible capability, e.g. "Sales reps can add a contact and log a call">

**What's next**
- <next item>

**Decisions needed from you**
- <question with 2–3 options and a recommendation>

**Risks or delays**
- <plain explanation, or "none">
```

- MUST describe results from the user's point of view, not technical tasks.
- MUST say clearly when something failed or was skipped.

## Go-live checklist

- [ ] Owner approved v1 on the preview/staging environment.
- [ ] Real data imported and checked by the owner (counts match).
- [ ] Users invited with the right roles; admins have MFA.
- [ ] Custom domain, monitoring, backups and spend alerts active.
- [ ] `docs/runbook.md` complete; someone named is responsible for support.
- [ ] Short user guide (one page per role) delivered.

## Done when

- [ ] Each phase ended with an explicit owner approval, recorded in `docs/product-brief.md`.
- [ ] The owner received a progress report after every increment.
