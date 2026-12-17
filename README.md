# Compasso

My development boilerplate: AI rules, skills, tool notes and editor settings, saved in one place to reuse on any new machine or project.

## New machine

1. Clone this repo.
2. Install the tools listed in `docs/tools.md`.
3. Add this line to `~/.claude/CLAUDE.md`, with the path of your clone: `@C:/path/to/compasso/global_rules/CLAUDE.md`
4. Copy the folders in `global_skills/` to `~/.claude/skills/`.
5. Copy `vscode/settings.json` into the VS Code user settings.
6. Turn off Claude Code attribution by adding `"attribution": { "commit": "", "pr": "" }` to `~/.claude/settings.json`.

## New project

Copy `claude-example.md` to the project root as `CLAUDE.md` and fill it in.

Context, memory, plans and references stay outside the repo, in `../workflow/` next to it. The global rules make Claude create and use it; the standard is `docs/workflow-folder.md`.
