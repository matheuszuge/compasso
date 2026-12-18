# Global rules

## Commits

- A commit message is one line in English that summarizes the change, with no body and no trailers.

<!-- Attribution lines are turned off by "attribution" in ~/.claude/settings.json, so no rule is needed for them. -->

## Language

- Files, code, comments, commit messages and pull request text are in English, even when we talk in another language in the chat.

## Dependencies

- Ask before adding a new dependency, and say which one and why; each one has to be kept up to date and trusted.

## Workflow folder

Every project has a `workflow/` folder next to its repo, outside git: `../workflow/` from the repo root (worktrees next to the repo share it). Context, memory, plans and references live there, never in the repo, so nothing in it reaches or binds other contributors.

- Never mention the workflow folder in the project's files (`CLAUDE.md`, docs, code) and never commit anything from it.
- If it does not exist, create it with `README.md` (a copy of `docs/workflow-folder.md` from the `compasso` repo, the one holding this rules file) and an empty `INDEX.md`, but only when the repo sits inside its own project folder (e.g. `crm/crm-transfast/` → `crm/workflow/`). When the repo has no project folder of its own (it sits straight in a shared folder, e.g. `git/compasso/`), ask before creating anything.
- Worktrees next to the repo share one workflow folder, so every memory file, plan and `INDEX.md` row names its worktree: the folder name of the repo checkout (from `git rev-parse --show-toplevel`, e.g. `crm-transfast-google-workspace`). Work only on the features of the current worktree unless asked.
- At the start of a task, read `../workflow/INDEX.md` and the memory of the feature in hand; follow `../workflow/README.md`.
- Save every plan to `../workflow/plans/<feature>/YYYY-MM-DD-<slug>.md`, starting with `Memory: [<feature>](../../memory/<feature>.md) · Worktree: <worktree>`.
- At the end of a task, update `../workflow/memory/<feature>.md` (status, worktree, branch, decisions, pending, `## Links`) and `../workflow/INDEX.md`.

## Honesty

- When something could not be checked (a test that did not run, a file that was not read, a source that was not found), say so in the answer.
- Do not guess facts, file contents or command output.

<!-- Sources: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices
     (self-check is not needed on Opus 5 and later) and https://code.claude.com/docs/en/best-practices ("What you can stop doing").
     Block-level HTML comments are stripped before Claude reads this file. -->
