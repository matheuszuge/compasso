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
  "language": "Brazilian Portuguese",
  "attribution": { "commit": "", "pr": "" },
  "autoCompactWindow": 1000000,
  "permissions": {
    "defaultMode": "auto",
    "ask": [
      "Bash(git push)",
      "Bash(git push *)",
      "Bash(git reset --hard *)",
      "Bash(git clean *)",
      "Bash(npm publish *)",
      "Bash(gh pr merge *)",
      "Bash(gh release create *)",
      "PowerShell(git push)",
      "PowerShell(git push *)",
      "PowerShell(git reset --hard *)",
      "PowerShell(git clean *)",
      "PowerShell(npm publish *)",
      "PowerShell(gh pr merge *)",
      "PowerShell(gh release create *)"
    ],
    "deny": [
      "Read(.env)",
      "Read(.env.*)",
      "Read(!.env.example)",
      "Read(secrets/**)",
      "Read(~/.ssh/**)",
      "Read(~/.claude/.credentials.json)"
    ]
  }
}
```

- `$schema` gives autocomplete and validation in VS Code.
- `language` makes chat replies come in that language. Files stay in English because of the Language rule in `global_rules/CLAUDE.md`.
- `attribution` with empty strings removes the commit trailer and the pull request line Claude Code adds. An empty object `{}` does not turn them off. `includeCoAuthoredBy` is deprecated.
- `autoCompactWindow` at the top level replaces per-model entries in `modelSettings`; Claude Code caps it at each model's context window. Keep a `modelSettings` entry only to set `effortLevel` or `maxEffortLevel`.
- `defaultMode: "auto"` starts every session in auto mode (see [Permission modes](#permission-modes)).
- `ask` makes pushes, publishes, merges, releases and destructive git commands wait for confirmation, even in modes that would otherwise approve them.
- `Bash(...)` rules do not cover the PowerShell tool, so each `ask` rule has a `PowerShell(...)` twin. Do not add `Bash(...)` deny rules: on Windows with Git Bash they turn the PowerShell tool off.
- `deny` rules are checked first and hold in every permission mode. A `Read` deny also hides the file from search and blocks `Edit` and `Write` on it.
- Bare names such as `Read(.env)` match at any depth under the working directory; `Read(./.env)` matches only the top folder. The `!` rule keeps `.env.example` readable.

## Permission modes

- **Auto** is the default start mode since v2.1.283 and the recommended everyday mode.
- **Bypass** (`claude --permission-mode bypassPermissions`) is for containers and VMs only. In bypass, deny rules still block and ask rules still prompt, but allow rules do nothing.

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

The dialog can open behind the terminal. For a built-in alternative without a hook, set `"preferredNotifChannel": "terminal_bell"`.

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
