# Always-installed tools

To add one, create a section with: what it does, requirements, install, usage and removal. Check the commands against the official README before running them.

## Ponytail

Makes the agent write only the code the task needs, without cutting validation, error handling, security or accessibility.

- **Official source:** https://github.com/DietrichGebert/ponytail (other repositories share the name; use only this one, or `@dietrichgebert/ponytail` on npm)
- **Requirements:** Node.js on PATH, for automatic activation through hooks
- **Install** (inside Claude Code, one command at a time):

  ```
  /plugin marketplace add DietrichGebert/ponytail
  /plugin install ponytail@ponytail
  ```

- **Usage:** `/ponytail lite|full|ultra|off`, `/ponytail-review`, `/ponytail-audit`, `/ponytail-debt`
- **Includes a mod:** since 5.3 the plugin runs code inside Claude Code to show a band above the prompt with cost, tokens and test status (see "Plugins with mods" in `docs/claude-code-settings.md`). Checked in 5.4.0: it does not handle `tool.check`, so it does not approve tool calls. It records each session's usage in `~/.config/ponytail/band/` unless you turn off the plugin's "Task board" option, and it sends data out only if you set a webhook URL. `/ponytail band off` hides the band. Check it again after a major update.
- **Removal:** through the `/plugin` menu

## Graphify

Turns code and documents into a queryable knowledge graph, written to `graphify-out/`.

- **Official source:** https://github.com/Graphify-Labs/graphify
- **Package:** `graphifyy` (double "y"); other `graphify*` packages on PyPI are not official
- **Requirements:** Python 3.11.5 to 3.14 and `uv` (or `pipx`)
- **Install** (PowerShell):

  ```powershell
  winget install astral-sh.uv
  # reopen the terminal
  uv tool install graphifyy
  graphify install
  ```

- **Caution:** `graphify install` changes the Claude Code configuration (skill, `CLAUDE.md` and hooks). Review what changed.
- **Usage:** `/graphify .` in Claude Code; `graphify query "..."`; `graphify update .` after a `git pull`
- **Per project:** add `graphify-out/` to `.gitignore`
- **Removal:** `graphify uninstall`

## Base tools

Install with winget: Git, VS Code, Node.js LTS, uv and Claude Code. Also install the JetBrains Mono font used by the VS Code settings.
