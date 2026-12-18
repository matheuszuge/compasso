<!-- Template: copy to the project root as CLAUDE.md, fill in the <...> and delete what does not apply.
     Keep it under 200 lines and write only what Claude cannot work out from the code.
     Block-level HTML comments like this one are stripped before Claude reads the file. -->

# <Project name>

<One or two sentences: what the project does and for whom.>

## Commands

| Action | Command |
|---|---|
| Install dependencies | `<command>` |
| Run locally | `<command>` |
| Run all tests | `<command>` |
| Run one test file | `<command> <path>` |
| Typecheck | `<command>` |
| Lint / format | `<command>` |

## Conventions

- <Decisions that are not visible in the code, e.g. "Use the error helpers in src/lib/errors.ts; never throw raw strings".>

## Gotchas

- <Places where the code misleads, e.g. "src/legacy/ is still live, but do not copy its patterns".>
- <Anything you had to correct twice.>

## Commits

- The message is always a single line, in English, summarizing what was done in the feature.
- The message holds only that description: no body, trailers, `Co-Authored-By` or any other attribution.
- Pull request descriptions carry no attribution either (no "Generated with Claude Code").

## Rules for the AI

- Write everything in English: file names, folder names, content, code, comments and commit messages.
- Do not add dependencies without asking.
- Never commit secrets or `.env` files.
- Ask for confirmation before deleting data, pushing or publishing.

<!-- Rules that can never bend (never read .env, a check that must pass before finishing) belong in
     .claude/settings.json as permission deny rules or hooks, not here. See docs/claude-code-settings.md in the compasso repo. -->

## Tools

- Ponytail and Graphify must be installed (see `docs/tools.md` in the `compasso` repo).
- If `graphify-out/` exists, query the graph before scanning the code.
