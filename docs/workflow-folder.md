<!-- Template: copy this file to <workflow>/README.md in each project. The workflow folder sits next to the repo (`../workflow/`), outside git. -->

# Workflow folder

Local workspace that lives next to a project's repo (`../workflow/`), outside git. It keeps what the repo does not: memory between sessions, background context, saved plans and reference material.

## Structure

```
workflow/
├── README.md                 # this standard
├── INDEX.md                  # hub: one row per feature, linking everything below
├── memory/
│   └── <feature>.md          # current state and decisions of one feature
├── plans/
│   └── <feature>/
│       └── YYYY-MM-DD-<slug>.md   # plans, specs and PR drafts, by date
├── context/
│   └── <topic>.md            # background knowledge not tied to one feature (domain, research)
└── references/
    ├── ui/                   # UI examples: HTML prototypes, screenshots
    ├── docs/                 # external docs, articles, API notes
    ├── code/                 # code snippets to reuse as a pattern
    └── templates/            # templates to fill in (PR, plan, etc.)
```

## Rules

- **Worktrees**: one workflow folder serves every worktree next to it (e.g. `crm/crm-transfast/` and `crm/crm-transfast-google-workspace/` share `crm/workflow/`). A worktree is named by its checkout folder. Every memory file, plan and `INDEX.md` row says which worktree its work lives in, so sessions in different worktrees never mix them up. Worktrees that `claude --worktree` creates in `.claude/worktrees/<name>/` use the same folder. Find it from the main checkout, the parent folder of what `git rev-parse --path-format=absolute --git-common-dir` prints, not from the worktree.
- **Names**: kebab-case. `<feature>` is the same slug in `memory/`, `plans/` and `INDEX.md` (e.g. `whatsapp`).
- **Plans**: every plan is saved in `plans/<feature>/YYYY-MM-DD-<slug>.md`, dated the day it was created. Never overwrite an old plan; a new version is a new dated file. PR drafts go in the same folder with the `-pr` suffix.
- **Memory**: one file per feature, holding only what the repo and the plans do not: status, the owner's decisions, pending items, environment gotchas. Update it at the end of each session.
- **Context and references**: material only, never state. A reference that belongs to one feature is listed in that feature's memory file.

## Cross-references

Everything is linked with relative Markdown links, so any file leads to the others:

1. `INDEX.md` has one row per feature: status, worktree, memory file, plans folder, related references and context.
2. Each `memory/<feature>.md` ends with a `## Links` section listing its plans (newest first), references and context.
3. Each plan starts with a line pointing back to its memory and naming its worktree: `Memory: [<feature>](../../memory/<feature>.md) · Worktree: <worktree>`.
4. When a file is created, moved or renamed, update `INDEX.md` and the links that point to it in the same step.

## INDEX.md template

```markdown
# Index

| Feature | Status | Worktree | Memory | Plans | References / context |
|---|---|---|---|---|---|
| <feature> | <status> (YYYY-MM-DD) | `<worktree>` | [<feature>](memory/<feature>.md) | [plans/<feature>/](plans/<feature>/) | — |
```

## Memory file template

```markdown
# <Feature>

Status (YYYY-MM-DD): <one line: where it stands>
Worktree: `<worktree>` · Branch: `<branch>` · PR: <link or "not opened">

## Decisions
- YYYY-MM-DD: <decision and why>

## Pending
- <item>

## Links
- Plans: [YYYY-MM-DD-<slug>](../plans/<feature>/YYYY-MM-DD-<slug>.md)
- References: [<name>](../references/ui/<file>)
- Context: [<topic>](../context/<topic>.md)
```

## Access from Claude Code

The folder sits outside the repo, so Claude Code may ask before reading or writing it. To add it as a working directory, run `/add-dir ../workflow` in a session, or add it to the project's `.claude/settings.local.json` (personal and kept out of git, so it binds no other contributor):

```json
{
  "permissions": {
    "additionalDirectories": ["../workflow/"]
  }
}
```

If you use `claude --worktree`, write the absolute path of the workflow folder instead of `../workflow/`, so it does not depend on where the session starts. On Windows, a worktree session does not read the main checkout's `.claude/settings.local.json`, so pass the folder at launch: `claude --worktree <name> --add-dir <absolute path to workflow>`.

## Where the rule lives

The rule that makes Claude use this folder is in the global rules (`global_rules/CLAUDE.md` in the `compasso` repo), never in the project's `CLAUDE.md`, so other contributors are not bound by it.
