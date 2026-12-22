<div align="center">

<img src="assets/compasso.svg" width="88" alt="Compasso logo">

# Compasso

**Rules, skills and settings for AI-assisted development.**

<sub>Set up any machine or project in minutes, and let non-technical owners ask an AI to build a complete, secure system the standard way.</sub>

<br>

[Overview](#overview) · [New machine](#setting-up-a-new-machine) · [New project](#starting-a-new-project) · [For managers](#creating-a-new-system-for-managers) · [Skills](#global-skills) · [Tools](#tools) · [Structure](#repository-structure) · [Conventions](#conventions)

</div>

---

## Overview

Compasso is not an application. It is the single source for everything needed to start working with AI-assisted development on a new machine or project, for developers and non-technical owners alike.

| Part | What it gives you |
|---|---|
| **Rules** | Instructions Claude Code follows in every project |
| **Skills** | Repeatable workflows that extend Claude Code |
| **Docs** | Settings, permissions, hooks, prompting practices and tool notes checked against official sources |
| **Editor settings** | VS Code user settings |
| **System blueprint** | A documentation-only standard (Next.js, TypeScript, Tailwind, shadcn/ui, Supabase, Vercel) that lets an owner say "create a CRM" while the AI asks only business questions and builds the rest |

## Setting up a new machine

1. Clone this repository.
2. Install the tools listed in [`docs/tools.md`](docs/tools.md).
3. Import the global rules by adding this line to `~/.claude/CLAUDE.md`, with the path of your clone:

   ```
   @C:/path/to/compasso/global_rules/CLAUDE.md
   ```

4. Link each folder in `global_skills/` into `~/.claude/skills/` with a directory junction (a symlink on macOS and Linux), so edits in the repo apply at once. Copy the folders instead only if the links do not load. In PowerShell:

   ```powershell
   New-Item -ItemType Junction -Path "$HOME\.claude\skills\<skill>" -Target "C:\path\to\compasso\global_skills\<skill>"
   ```

5. Copy `vscode/settings.json` into the VS Code user settings.
6. Create `~/.claude/settings.json` from the baseline in [`docs/claude-code-settings.md`](docs/claude-code-settings.md): chat replies in your language, attribution off, sessions start in auto mode, pushes, publishes and destructive git commands ask first, and secrets (`.env` files, `secrets/`, SSH keys, Claude credentials) are denied.

> [!NOTE]
> If you set `CLAUDE_CONFIG_DIR`, Claude Code no longer loads `~/.claude/CLAUDE.md` or `~/.claude/rules/`; put the import line and rules in that folder instead.

## Starting a new project

1. Copy `claude-example.md` to the project root as `CLAUDE.md` and fill it in.
2. Copy any skills the project needs from `skills/` to `<project>/.claude/skills/`.

Context, memory, plans and references stay outside the repository, in a `../workflow/` folder next to it. The global rules make Claude create and use it; the standard is described in [`docs/workflow-folder.md`](docs/workflow-folder.md).

## Creating a new system (for managers)

[`system-blueprint/`](system-blueprint/README.md) lets someone without a technical background ask an AI to build a new system the standard way. Copy the folder into an empty project folder, open Claude Code there and say:

> Read system-blueprint/START-HERE.md, then create a CRM for our sales team.

The AI asks business questions, writes a one-page product brief for approval, then builds in phases on the default stack (Next.js, TypeScript, Tailwind, shadcn/ui, Supabase, Vercel, GitHub Actions). Send [`system-blueprint/README.md`](system-blueprint/README.md) to management as the plain-language guide.

## Global skills

| Skill | Purpose | Trigger |
|---|---|---|
| `bug-hunter` | Hunts for hidden bugs, duplicated functions and dead code across the project or a given path | Manual: `/bug-hunter [path]` |
| `debug-root-cause` | Finds the root cause of a bug before any code changes | Automatic, when something fails or misbehaves |
| `review-feature` | Reviews a finished feature for bugs, security, duplication, excess code and missing tests | Manual: `/review-feature` |
| `write-tests` | Writes tests that verify real behavior | Automatic, when tests are requested or new behavior needs coverage |

## Tools

Full install, usage and removal steps are in [`docs/tools.md`](docs/tools.md).

| Tool | Purpose |
|---|---|
| Ponytail | Makes the agent write only the code the task needs |
| Graphify | Turns code and documents into a queryable knowledge graph |
| Base tools | Git, VS Code, Node.js LTS, uv, Claude Code and the JetBrains Mono font |

## Repository structure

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
| `docs/workflow-folder.md` | Standard for a project's local `../workflow/` folder (memory, plans, context, references) |
| `docs/claude-code-settings.md` | Baseline Claude Code settings, permission rules and hooks |
| `docs/claude-code-practices.md` | Where each kind of instruction goes, how to write for current models, subagents, MCP servers, sessions and parallel work, unattended runs and untrusted content |
| `system-blueprint/` | Documentation-only blueprint for building any new system; copied into a new project so a non-technical owner can ask an AI to build it |

## Conventions

- **Language:** everything in English, including file names, content and commit messages.
- **Commits:** a single line summarizing the change, with no body, trailers or attribution.
- **Secrets:** never committed (`.credentials.json`, `.env`, tokens, keys, `history.jsonl`, `~/.claude/projects/`).
- **Contents:** Markdown files and skill folders, plus `vscode/settings.json` and `assets/`. New knowledge about AI-assisted development goes in `docs/`.
