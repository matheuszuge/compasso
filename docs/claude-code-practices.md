# Claude Code practices

Current guidance from Anthropic's docs, kept short. Re-check the sources when models or Claude Code change.

- https://code.claude.com/docs/en/best-practices
- https://code.claude.com/docs/en/memory
- https://claude.com/resources/articles/steering-claude-code-skills-hooks-rules-subagents-and-more

## Where each instruction goes

| Need | Put it in | Why |
|---|---|---|
| Commands, conventions and gotchas Claude cannot work out from the code | `CLAUDE.md` | Loaded in every session, so every line costs attention on every task |
| Rules for one part of the codebase | `.claude/rules/*.md` with a `paths:` glob in the frontmatter | Loaded only when Claude touches matching files |
| The language Claude replies in | The `language` setting in `~/.claude/settings.json`, not `CLAUDE.md` | A setting applies to every session without costing context |
| Personal rules for every project | `~/.claude/CLAUDE.md` (this repo imports `global_rules/CLAUDE.md` there) or `~/.claude/rules/` | User scope, loads in every project |
| A repeatable procedure | A skill | Only the name and description load until the skill runs |
| A rule that can never bend | A permission `deny` rule or a hook (`docs/claude-code-settings.md`) | Enforced by Claude Code, not by the model |
| Parallel work, noisy output, or an independent review | A subagent, or a skill with `context: fork` | Runs in its own context and returns a summary |
| Data or actions in an external service | An MCP server, or its CLI plus a skill | Gives Claude what it cannot see |

## Writing instructions for current models

- Keep each `CLAUDE.md` under 200 lines. Imports organize a file but do not reduce what it costs.
- Write lines that can be checked: "Run `pnpm vitest run <file>` for one test file", not "Test your changes".
- Give the reason behind a rule; Claude generalizes from it.
- Do not use IMPORTANT, ALL CAPS or "CRITICAL: you MUST". Current models follow plain wording, and emphasis makes them over-apply the rule. If a line keeps being ignored, the file is too long or the rule belongs in a hook.
- Do not write "think hard", "be thorough" or "keep going until done". Effort (`/effort`) controls depth; `ultrathink` asks for deeper reasoning on a single turn.
- Do not ask Opus 5 or later to double-check its answer: it already verifies its work, and the instruction causes over-verification. Giving it a check to run (a test command, a `Stop` hook) still helps.
- Do not describe the architecture or file layout; Claude reads the repo.
- Block-level HTML comments in `CLAUDE.md` are stripped before Claude reads it; use them for notes to people.

## Maintenance

- After a model or Claude Code upgrade, run `/doctor prompt-audit`: it flags instructions written for older models, references to files that no longer exist, and rules that contradict each other, and proposes edits. Since v2.1.354 it also checks saved memories and finds writing-style rules that make Claude's writing worse, and `/status` warns when auto memory's `MEMORY.md` is over its load limit (200 lines or 25 KB).
- Run `/context all` to confirm which instruction files loaded.
- In a new project, `/init` writes a first `CLAUDE.md`; most of the work after that is deleting lines.
- If you set `CLAUDE_CONFIG_DIR`, Claude Code stops loading `~/.claude/CLAUDE.md` and `~/.claude/rules/` (since v2.1.347). Keep them in that folder instead, or link them there.

## Subagents

- Use them for work that can run in parallel, for noisy output (logs, long test runs), and for an independent review by a reviewer that has not seen your reasoning.
- Handing the same task to a subagent does not make the answer better, and each one costs extra tokens.
- The built-in agents cover most needs: `Explore` (read-only search), `Plan`, and `general-purpose`. Built-in `/code-review` and `/security-review` review the current changes.
- Write a custom agent only for a role you repeat often. Put it in `~/.claude/agents/<name>.md` (every project) or `.claude/agents/<name>.md` (one project). Subagents start without the conversation, so put the rules they need in the agent file or the request.
- Only `name` and `description` are required. Keep the description short and about when to delegate; the body loads only when the agent runs.
- Fields worth knowing:

| Field | Use |
|---|---|
| `tools` / `disallowedTools` | Allowlist or denylist of tools. `Bash` in `tools` still lets the agent change files through shell commands. |
| `model` | `sonnet`, `opus`, `haiku`, `fable`, a full model ID or `inherit` |
| `effort` | `low` to `max` for this agent |
| `maxTurns` | Stops the agent after that many turns |
| `memory` | `user`, `project` (recommended) or `local`: a memory folder that persists between runs |
| `isolation: worktree` | Runs the agent in a temporary git worktree |
| `background: true` | Always runs it in the background |
| `skills` | Skills preloaded at startup |

## MCP servers

- When a tool has both a CLI and an MCP server, prefer the CLI plus a skill for coding work: it does not load large tool schemas into the context.
- Use only servers from the service's own organization or another source you trust. Anthropic does not security-audit MCP servers.
- Give each server the least access it needs (read-only scopes, a separate account, non-production data) and keep tokens in environment variables, not in committed files.
- Pin versions instead of `@latest` where you can.
- A project's `.mcp.json` asks for approval before its servers start; read it before approving.

Servers worth having:

| Server | Use | Install |
|---|---|---|
| Context7 (https://github.com/upstash/context7) | Current, version-specific library docs | `npx ctx7 setup --claude` (sets up the skill or MCP); add "use context7" to a prompt |
| Playwright MCP (https://github.com/microsoft/playwright-mcp) | Drive a real browser to test UI flows | `claude mcp add playwright npx @playwright/mcp@latest`; for coding agents the project also offers a CLI plus skills, which use fewer tokens |

## Sessions and parallel work

- Run `/clear` between unrelated tasks: every request sends the whole conversation. `/clear <name>` names the session you leave, so `/resume` can find it.
- After two failed corrections, stop correcting. Run `/clear` and write one better prompt with what you learned, or use `/rewind` (`Esc` twice on an empty prompt) to go back to an earlier prompt. Rewind restores files Claude edited with its own tools, not files changed by a shell command.
- Mid-task, use `/compact` with a focus, such as `/compact keep the API changes and the test commands`.
- `/btw` answers a side question without adding it to the history.
- When the idea is still vague, ask Claude to interview you until it could write the spec, save the spec as a plan in the workflow folder, and build it in a fresh session.
- Use `/effort high` for bugs in unfamiliar code, flaky tests and schema changes, and `/effort low` for quick back-and-forth.
- `claude --worktree <name>` starts a session in its own checkout, in `.claude/worktrees/<name>/` on the branch `worktree-<name>`, created from the remote default branch. Add `.claude/worktrees/` to the project's `.gitignore`.
- A worktree has no ignored files and no installed dependencies. List small files such as `.env.local` in a `.worktreeinclude` file at the repo root (same syntax as `.gitignore`) and keep the install command in `CLAUDE.md`. Removing a worktree deletes its ignored files without a warning.
- `/batch <change>` splits one large mechanical change into units, each in its own worktree, after you approve the plan.

## Unattended runs

Before leaving Claude alone, answer five questions:

1. Does it know what done looks like (a spec, a failing test, a `/goal` condition)?
2. Can it check its own work (tests, a `Stop` hook)?
3. What may it touch (permission rules, a worktree, one branch)?
4. What stops it (`--max-turns` or `--max-budget-usd` with `claude -p`)?
5. Who approves the result (a pull request, not a push to `main`)?

- `/loop 15m <prompt>` repeats a prompt inside an open session. Each run adds to that conversation, so do not leave it in a long one.
- `/schedule` creates a task that runs in the cloud with your computer off. Remove the connectors it does not need, since all of them are included by default. Protect `main` with a GitHub rule that your own account cannot bypass, because the task pushes with your access. Watch the first runs.
- Your local `~/.claude/settings.json` does not reach cloud sessions, so its `ask` and `deny` rules do not protect them.

## Untrusted content

- Text from web pages, issues, emails, MCP results and files you did not write is data, not instructions. Review commands Claude proposes after reading such content.
- Do not pipe untrusted content straight into Claude.
- Run risky work (unknown scripts, heavy web interaction) in a dev container or VM.
