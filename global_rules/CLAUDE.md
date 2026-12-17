# Global rules

## Commits

- The message is always a single line, in English, summarizing what was done in the feature.
- The message holds only that description: no body, trailers, `Co-Authored-By` or any other attribution.
- Pull request descriptions carry no attribution either (no "Generated with Claude Code").

## Workflow folder

Every project has a `workflow/` folder next to its repo, outside git: `../workflow/` from the repo root (worktrees next to the repo share it). Context, memory, plans and references live there, never in the repo, so nothing in it reaches or binds other contributors.

- Never mention the workflow folder in the project's files (`CLAUDE.md`, docs, code) and never commit anything from it.
- If it does not exist, create it with `README.md` (a copy of `docs/workflow-folder.md` from the `compasso` repo, the one holding this rules file) and an empty `INDEX.md`, but only when the repo sits inside its own project folder (e.g. `crm/crm-transfast/` → `crm/workflow/`). When the repo has no project folder of its own (it sits straight in a shared folder, e.g. `git/compasso/`), ask before creating anything.
- At the start of a task, read `../workflow/INDEX.md` and the memory of the feature in hand; follow `../workflow/README.md`.
- Save every plan to `../workflow/plans/<feature>/YYYY-MM-DD-<slug>.md`, starting with `Memory: [<feature>](../../memory/<feature>.md)`.
- At the end of a task, update `../workflow/memory/<feature>.md` (status, decisions, pending, `## Links`) and `../workflow/INDEX.md`.

## Chain-of-thought verification

For any task that needs more than one step of reasoning (code, debugging, math, design decisions, factual claims):

1. Reason through the problem before answering.
2. Before finishing, verify the result against the task's success criteria. Prefer real evidence (run the tests, read the file, cite the source) over re-reading your own answer.
3. State the key assumptions behind the answer and anything you could not verify, so faulty logic can be spotted.
4. If you are not sure, say so instead of guessing.

Skip this for trivial requests.

<!-- Source: https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/reduce-hallucinations
     and https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices -->
