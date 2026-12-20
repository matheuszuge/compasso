# Global Claude configuration review

Snapshot of the global Claude Code setup (2026-12-18), checked against current best practices, to decide what to change or add.

## 1. What is active today

### Global rules: `global_rules/CLAUDE.md` (35 lines, imported by `~/.claude/CLAUDE.md`)

| Section | Content |
|---|---|
| Commits | Single-line English message summarizing the change; no body, no trailers (attribution is turned off in settings) |
| Language | Files, code, comments, commit messages and PR text in English, even when the chat is in another language |
| Dependencies | Ask before adding a new dependency, saying which one and why |
| Workflow folder | Context, memory and plans in `../workflow/`, outside git; every memory, plan and index row names its worktree; read `INDEX.md` and the feature memory at the start, save plans to `plans/<feature>/YYYY-MM-DD-<slug>.md`, update memory and index at the end; create the folder only when the repo has its own project folder, otherwise ask |
| Honesty | Say what could not be checked; do not guess facts, file contents or command output |

### Global skills: `global_skills/`, copied to `~/.claude/skills/`

| Skill | Trigger | Purpose |
|---|---|---|
| `bug-hunter` | Manual, `context: fork` | Whole-project audit: bugs, security, duplication, dead code; report only |
| `review-feature` | Manual, `context: fork` | Review a finished feature: correctness, security, duplication, excess, tests |
| `debug-root-cause` | Automatic | Reproduce, hypothesize, fix the cause, prove it with a test |
| `write-tests` | Automatic | Test through the public interface, minimal mocks, make sure each test can fail |

### `~/.claude/settings.json`

- `attribution` empty, `model: opus`, Ponytail plugin enabled, `autoUpdatesChannel: latest`
- `skipDangerousModePermissionPrompt: true`
- `modelSettings` with 10 models, all with `autoCompactWindow: 1000000`

### Supporting docs

- `docs/claude-code-settings.md`: settings scopes, baseline settings, hooks
- `docs/claude-code-practices.md`: where each instruction goes, how to write for current models
- `docs/tools.md`: Ponytail, Graphify, base tools
- `docs/workflow-folder.md`: workflow folder standard
- `claude-example.md`: base `CLAUDE.md` for each project

## 2. Analysis against best practices

### Strengths

- The global `CLAUDE.md` is short, concrete and free of emphasis (no IMPORTANT or ALL CAPS), as Anthropic's docs recommend.
- Procedures live in skills; heavy reviews run in a forked context.
- The honesty rules can be checked.

### Problems, most severe first

1. **The repo's own baseline settings are not applied.** `docs/claude-code-settings.md` recommends `permissions.deny` for `.env` and `secrets/**`, `ask` for `git push`, and `$schema`. None of it is in `~/.claude/settings.json`. Sessions run in bypass mode with `skipDangerousModePermissionPrompt: true`, where `deny` and `ask` rules are the only protection left.
2. **Installed skills are out of date with the repo.** All four differ: the copies in `~/.claude/skills/` still use imperative descriptions ("Find...") and an older `bug-hunter`; the repo versions use the third person.
3. **The commit rule is repeated in three places**: the global `CLAUDE.md`, the compasso `CLAUDE.md` and `claude-example.md`. The global file already loads everywhere, so the copies cost context and can drift apart. The empty `attribution` setting already enforces the trailer part. Done 2026-12-18: the commit rule now lives only in the global rules.
4. **Overlapping skills**: `bug-hunter` with `/ponytail-audit`; `review-feature` with `/code-review` and `/ponytail-review`. Keep one of each pair or state when to use which.
5. **`modelSettings` lists old models** (opus-4-7, opus-4-8, fable-5 and others): noise; keep only the ones in use.
6. **The Windows notification hook is documented but not applied.**

### Missing from the global setup

- **Chat reply language.** "Everything in English" covers files only, and only in compasso and projects based on `claude-example.md`. If replies should be in Portuguese and code in English, say so globally. (done)
- **Confirm before destructive or outward actions** (push, delete, publish). It is in `claude-example.md`, not global; better enforced with `ask` rules in settings.
- **No new dependencies without asking.** Also only in `claude-example.md`; a candidate for the global rules. (done)
- **Optional:** `~/.claude/rules/` for language- or path-specific rules, and an MCP server such as Context7 if not installed.

## 3. Suggested next steps

1. Apply the baseline permissions block and the notification hook to `~/.claude/settings.json` (show the diff first).
2. Sync `global_skills/` to `~/.claude/skills/`.
3. Move reply language, destructive-action confirmation and the dependency rule to the global rules; remove the duplicated commit rule from the other two files.
4. Decide on the skills that overlap with Ponytail and `/code-review`.

## Not checked

- Installed MCP servers (`claude mcp list`), `~/.claude/plugins` and `remote-settings.json`.
- Checked 2026-12-19 in the Claude Code changelog: `/doctor prompt-audit` exists since v2.1.283, and the `CLAUDE_CONFIG_DIR` change described in `docs/claude-code-practices.md` shipped in v2.1.347.
