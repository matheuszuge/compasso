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
- The baseline leaves `autoCompactWindow` out, so sessions use `auto`, the recommended value. On current models with a 1M context window, `auto` compacts near 400K tokens, which keeps long sessions cheaper. Run `/autocompact` to see the window in use and `/autocompact 1M` to use the full window on the current model.
- A window or effort level saved for one model lives in `modelSettings` and wins over a top-level `autoCompactWindow` in the same file. It may not carry over to a new model version, so check `/effort` and `/autocompact` after an upgrade. Delete `modelSettings` entries for models you no longer use.
- `defaultMode: "auto"` starts every session in auto mode (see [Permission modes](#permission-modes)).
- `ask` makes pushes, publishes, merges, releases and destructive git commands wait for confirmation, even in modes that would otherwise approve them.
- `Bash(...)` rules do not cover the PowerShell tool, so each `ask` rule has a `PowerShell(...)` twin. Do not add `Bash(...)` deny rules: on Windows with Git Bash they turn the PowerShell tool off.
- `deny` rules are checked first and hold in every permission mode. A `Read` deny also hides the file from search and blocks `Edit` and `Write` on it.
- Since v2.1.352, deny and ask rules can target one parameter of an MCP tool, such as `mcp__github__create_pull_request(repo:acme*)`.
- Bare names such as `Read(.env)` match at any depth under the working directory; `Read(./.env)` matches only the top folder. The `!` rule keeps `.env.example` readable.

## Permission modes

- **Auto** is the default start mode since v2.1.283 and the recommended everyday mode.
- **Bypass** (`claude --permission-mode bypassPermissions`) is for containers and VMs only. In bypass, deny rules still block and ask rules still prompt, but allow rules do nothing.

## Auto mode configuration

In auto mode, a classifier reviews each tool call after the permission rules have run. Tell it what you trust in an `autoMode` block in `~/.claude/settings.json`. The classifier reads `autoMode` only from user settings, managed settings and `--settings`, never from `.claude/settings.json` or `.claude/settings.local.json`, so a cloned repo cannot add its own allow rules.

```json
{
  "autoMode": {
    "environment": [
      "$defaults",
      "Source control: github.com/<your-user> and all repos under it"
    ]
  }
}
```

- Entries are prose that the classifier reads as natural-language rules, not tool patterns.
- Keep `"$defaults"` in every list you set (`environment`, `allow`, `soft_deny`, `hard_deny`); without it, the built-in rules of that list are dropped.
- `hard_deny` blocks an action even when you ask for it. `soft_deny` blocks it unless you ask for that exact action or an `allow` entry covers it.
- `/auto-mode-setup` drafts `environment` entries from the project and recent sessions. `claude auto-mode config` prints the rules in effect, and `claude auto-mode critique` reviews the ones you wrote.
- `"classifyAllShell": true` inside `autoMode` sends every shell command to the classifier, even one that a narrow `Bash(...)` allow rule would approve.
- The classifier reads the `CLAUDE.md` files loaded at launch, but not path-scoped rules or subfolder `CLAUDE.md` files that load later. Put a boundary in a permission rule rather than in instructions.
- Since v2.1.353, Claude is told your `permissions.deny` and `autoMode` block rules, so it runs into them less often.

## Limits of permission rules

Rules match tool calls, not intent:

- A `Read` deny also covers simple shell reads such as `cat .env`, but not a script that opens the file or a command that reads files without naming them, such as `grep -r pattern .`.
- A `Bash` rule matches the command as written: `Bash(curl *)` does not stop `sh -c 'curl ...'`.
- An `ask` rule such as `Bash(git push *)` does not match `git -C <dir> push` or `git -c <key>=<value> push`. For a checkpoint that reads the full command text, use a `PreToolUse` hook.
- For OS-level limits, turn on the sandbox with `/sandbox` (macOS, Linux and WSL2; not native Windows). It also enforces `Read` deny rules and `WebFetch(domain:...)` rules on shell commands.

## Plugins with mods

A mod is a plugin with JavaScript or TypeScript code that runs inside Claude Code, with your permissions and outside the sandbox. It can read and write files, start programs, make network requests, and see or change prompts and tool calls. Mods are on by default since v2.1.287 in the terminal.

- A mod's own file and program calls can skip permission rules and `PreToolUse` hooks, even with a `Read(.env)` deny rule.
- A mod can also approve calls from Claude that your `deny` or `ask` rules would stop, unless the built-in guard is loaded. The guard loads with a Team or Enterprise `/login` or on a machine with managed settings. To check, search for `cc-plugin-sec-default` in the Built-in tab of `/plugin`.
- Before installing a plugin, clone it and run `claude plugin validate <folder>`. The `hooks:` and `calls:` lines list what a mod handles and does. Look for `tool.check` (can approve tool calls), `$.process.run`, `$.http.fetch`, `$.fs.write` and `$.env.get`.
- `/plugin` shows how many installed mods are active and their names. Disable a mod's plugin there, or start with `claude --safe-mode` to turn off every installed mod and other customizations for one session.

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
