# Compasso

This file is about the `compasso` repository itself. The base `CLAUDE.md` for other projects is `claude-example.md`.

## Purpose

A personal development boilerplate: everything needed to set up a new machine or project (tools, editor settings, AI rules, skills, knowledge about AI-assisted development) is saved here and brought back when needed. It is not an application. Keep it organized.

## Rules

1. **Everything in English**: file names, folder names, content, code, comments and commit messages. This applies even when the request is written in another language.
2. Never commit secrets: `.credentials.json`, `.env`, tokens, keys, `history.jsonl` or anything from `~/.claude/projects/`.
3. Before overwriting anything outside this repo, show the diff and ask for confirmation.
4. Keep the repo to Markdown files and skill folders (plus `vscode/settings.json` and `assets/`); do not add scripts unless asked.
5. New knowledge about AI-assisted development (prompts, hooks, MCPs, workflows) goes in `docs/`; update the structure table if you create a folder.

## Structure

| Path | Content |
|---|---|
| `assets/` | Images used by the docs, such as the logo |
| `claude-example.md` | Base `CLAUDE.md` for every project |
| `global-config-review.md` | Review of the global Claude setup against best practices, with pending changes |
| `global_rules/CLAUDE.md` | Rules for every project, imported by `~/.claude/CLAUDE.md` |
| `global_skills/` | Skills for every project, linked into `~/.claude/skills/` |
| `skills/` | Skills for specific kinds of project, copied by hand to `<project>/.claude/skills/` |
| `vscode/settings.json` | VS Code user settings |
| `docs/tools.md` | Tools that must always be installed |
| `docs/workflow-folder.md` | Standard for a project's local `../workflow/` folder (memory, plans, context, references), copied to `<workflow>/README.md` |
| `docs/claude-code-settings.md` | Baseline Claude Code settings, permission rules and hooks |
| `docs/claude-code-practices.md` | Where each kind of instruction goes, how to write for current models, subagents, MCP servers, sessions and parallel work, unattended runs and untrusted content |
| `system-blueprint/` | Documentation-only blueprint for building any new system (architecture, stack, UI, data, security, CI/CD, operations); copied into a new project so a non-technical owner can ask an AI to build it |

## Adding a skill

1. Create `<folder>/<skill-name>/SKILL.md`, with `<skill-name>` in kebab-case (lowercase letters, numbers and hyphens, at most 64 characters, without the words `claude` or `anthropic`).
2. Start the file with the frontmatter:

   ```markdown
   ---
   name: skill-name
   description: What it does and when to use it.
   ---
   ```

3. The `description` decides when the skill triggers. Write it in the third person ("Finds...", not "Find..." or "I can..."): first what it does, then the situations or requests that should trigger it ("Use when..."). Put the key use case first: the listing cuts `description` plus `when_to_use` at 1,536 characters combined. Keep `description` itself under 1,024 characters.
4. Optional fields used in this repo: `disable-model-invocation: true` for skills that only run when called by name, `context: fork` to run in a separate context, and `argument-hint` for arguments, read in the body as `$ARGUMENTS` (or `$ARGUMENTS[0]`, shorthand `$0`, for one argument). Others available: `when_to_use` (trigger phrases), `paths` (globs that activate the skill), `allowed-tools` and `disallowed-tools`. `${CLAUDE_SKILL_DIR}` points to the skill's own folder.
5. Keep `SKILL.md` under 500 lines. Put longer material in files inside the skill's own folder and link each one directly from `SKILL.md` (one level deep). Scripts live there too.
