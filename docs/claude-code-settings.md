# Claude Code settings, permissions and hooks

Baseline configuration for Claude Code. Copy the parts you need; check each key against the official reference before relying on it, since Claude Code changes often.

- Settings reference: https://code.claude.com/docs/en/settings-reference
- Permissions: https://code.claude.com/docs/en/permissions
- Hooks: https://code.claude.com/docs/en/hooks-guide

## Where settings live

| Scope | File | Use it for |
|---|---|---|
| User | `~/.claude/settings.json` | Personal preferences and permission rules for every project |
| Project (shared) | `.claude/settings.json` | Permissions and hooks the whole team needs; committed |
| Project (local) | `.claude/settings.local.json` | Personal overrides for one project; kept out of git |

Precedence, highest first: managed, command line (`--settings`), project local, project shared, user. Lists such as `permissions.allow` merge across files. Settings files are strict JSON: no comments, no trailing commas. Run `/status` to see which files loaded and `/permissions` to audit the rules in effect.

## Baseline user settings

Put this in `~/.claude/settings.json` on every machine:

```json
{
  "$schema": "https://json.schemastore.org/claude-code-settings.json",
  "attribution": { "commit": "", "pr": "" },
  "permissions": {
    "ask": ["Bash(git push *)"],
    "deny": [
      "Read(./.env)",
      "Read(./.env.local)",
      "Read(./.env.*.local)",
      "Read(./secrets/**)"
    ]
  }
}
```

- `$schema` gives autocomplete and validation in VS Code.
- `attribution` with empty strings removes the commit trailer and the pull request line Claude Code adds. `includeCoAuthoredBy` is deprecated.
- `ask` makes every `git push` wait for confirmation, even in modes that would otherwise approve it.
- `deny` rules are checked first and hold in every permission mode. A `Read` deny also hides the file from search and blocks `Edit` and `Write` on it. `.env.example` stays readable.

## Limits of permission rules

Rules match tool calls, not intent:

- A `Read` deny also covers simple shell reads such as `cat .env`, but not a script that opens the file or a command that reads files without naming them, such as `grep -r pattern .`.
- A `Bash` rule matches the command as written: `Bash(curl *)` does not stop `sh -c 'curl ...'`.
- For OS-level limits, turn on the sandbox with `/sandbox` (macOS, Linux and WSL2; not native Windows). It also enforces `Read` deny rules and `WebFetch(domain:...)` rules on shell commands.

## Hooks

Hooks run shell commands at fixed points of a session, so they always happen instead of depending on the model. They run with your user's permissions: read every hook command before adding it, especially from someone else's repository. View the active hooks with `/hooks`.

### Notify when Claude needs input (Windows)

In `~/.claude/settings.json`:

```json
{
  "hooks": {
    "Notification": [
      {
        "matcher": "",
        "hooks": [
          {
            "type": "command",
            "command": "powershell.exe -Command \"[System.Reflection.Assembly]::LoadWithPartialName('System.Windows.Forms'); [System.Windows.Forms.MessageBox]::Show('Claude Code needs your attention', 'Claude Code')\""
          }
        ]
      }
    ]
  }
}
```

On macOS, use `osascript -e 'display notification \"Claude Code needs your attention\" with title \"Claude Code\"'` as the command.

### Require a check before Claude finishes (per project)

A `Stop` hook that exits with code 2 sends its stderr back to Claude and keeps it working until the check passes. In the project's `.claude/settings.json`, with the project's own typecheck or test command:

```json
{
  "hooks": {
    "Stop": [
      {
        "hooks": [
          { "type": "command", "command": "pnpm tsc --noEmit 1>&2 || exit 2" }
        ]
      }
    ]
  }
}
```

After eight blocked stops in a row with no tool call between them, Claude Code ends the turn anyway.

### Re-inject context after compaction (per project)

A `SessionStart` hook with the `compact` matcher adds its output to Claude's context after every compaction:

```json
{
  "hooks": {
    "SessionStart": [
      {
        "matcher": "compact",
        "hooks": [
          { "type": "command", "command": "git log --oneline -5" }
        ]
      }
    ]
  }
}
```

For context needed in every session, use `CLAUDE.md` instead.
