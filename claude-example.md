<!-- Template: copy to the project root as CLAUDE.md, fill in the <...> and delete what does not apply. -->

# <Project name>

<One or two sentences: what the project does and for whom.>

## Stack

- Language: <e.g. TypeScript 5>
- Framework: <e.g. Next.js>
- Database: <e.g. PostgreSQL>

## Commands

| Action | Command |
|---|---|
| Install dependencies | `<command>` |
| Run locally | `<command>` |
| Test | `<command>` |
| Lint / format | `<command>` |

## Structure

- `<folder>/`: <responsibility>

## Conventions

- <Patterns that cannot be inferred from reading the code.>

## Commits

- The message is always a single line, in English, summarizing what was done in the feature.
- The message holds only that description: no body, trailers, `Co-Authored-By` or any other attribution.
- Pull request descriptions carry no attribution either (no "Generated with Claude Code").

## Rules for the AI

- Write everything in English: file names, folder names, content, code, comments and commit messages.
- Follow the existing code's patterns before proposing new ones.
- Do not add dependencies without asking.
- Run the tests before saying you are done; if they fail, show the output.
- Never commit secrets or `.env` files.
- Ask for confirmation before deleting data, pushing or publishing.

## Tools

- Ponytail and Graphify must be installed (see `docs/tools.md` in the `compasso` repo).
- If `graphify-out/` exists, query the graph before scanning the code.
