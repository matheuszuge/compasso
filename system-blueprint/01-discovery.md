# 01. Discovery

**Why this matters:** most failed systems solve the wrong problem. A few business questions up front save weeks of rework.

## Rules

- MUST ask in the owner's language, in plain words, 3 to 5 questions at a time.
- MUST NOT ask technical questions (framework, database, hosting). Those are decided in `03-stack.md`.
- MUST accept "I don't know": pick a sensible default and record it under **Assumptions** in the brief.
- SHOULD give examples with each question ("e.g. sales reps, their managers, the finance team").
- SHOULD stop asking once the brief can be written; details can be refined in later phases.

## Questions

### Purpose
1. What problem should this system solve? What happens today without it (spreadsheets, paper, another tool)?
2. How will you know it is working? (e.g. "every lead is followed up within 24h")

### People
3. Who will use it? List the kinds of user (e.g. salesperson, sales manager, admin).
4. What can each kind of user see and do? Is there anything someone must not see?
5. About how many users at launch, and in a year?
6. Will people outside the company use it (customers, partners)?

### Work
7. Describe the 3 to 5 most important tasks, step by step, as they happen today.
8. Are there approvals, statuses or stages? (e.g. lead → qualified → proposal → won/lost)
9. What should happen automatically? (reminders, emails, status changes)

### Data
10. What information does the system keep? (e.g. companies, contacts, deals, notes, files)
11. Is there existing data to import? Where is it and roughly how much?
12. Does it store personal data (names, phone numbers, ID numbers, health or financial data)?
13. Which reports or numbers do managers need to see?

### Connections
14. Must it talk to other systems? (email, WhatsApp, ERP, payment, Google/Microsoft accounts)
15. How should people log in? (email and password, Google or Microsoft company account)

### Constraints
16. Is there a deadline or a date it must be live?
17. Any budget limit for monthly services?
18. Any rules from law, clients or audits the system must follow?
19. Must it work on phones? Offline?
20. Which languages must the screens support?

## Product brief template (`docs/product-brief.md`)

```markdown
# <System name>: product brief

Owner: <name, role> · Approved: <date or "pending">

## Problem
<2–3 sentences.>

## Success measures
- <measurable outcome>

## Users and permissions
| Role | Can do | Cannot do |
|---|---|---|

## Core flows (MVP)
1. <flow, step by step>

## Data
| Entity | Key fields | Personal data? |
|---|---|---|

## Integrations
- <system: what goes in/out>

## Out of scope for MVP
- <item>

## Later phases
- <item>

## Constraints
<deadline, budget, legal, devices, languages>

## Assumptions
- <default chosen because the owner did not know>
```

## Done when

- [ ] Every section of the brief is filled in or marked "none".
- [ ] Personal data is identified (feeds `08-security-privacy.md`).
- [ ] The owner approved the brief, and the approval date is written in it.
