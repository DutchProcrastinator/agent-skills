# Agent Skills

Custom project-workflow and Tampermonkey skills for **Antigravity** (`~/.gemini/config/skills/`), **Claude** (`~/.claude/skills/`), and **VS Code Copilot** (`~/.copilot/skills/`). Skills in `agents/` go in the shared folder `~/.agents/skills/`, which **Codex**, **Grok**, **Cursor** and **Gemini CLI** read.

## Structure

- `agents/` — Skills for Codex, Grok, Cursor and Gemini CLI (`prepclear`)
- `antigravity/` — Skills for Antigravity (`create-project`, `prepare-project`, `open-project`, `close-project`, `prepclear`, `new-tampermonkey-script`, `import-tampermonkey-script`)
- `claude/` — Skills for Claude Code (`create-project`, `prepare-project`, `close-project`, `prepclear`, `bug-hunt`, `new-tampermonkey-script`, `import-tampermonkey-script`)
- `vscode/` — Skills for VS Code Copilot (`create-project`, `prepare-project`, `open-project`, `close-project`, `prepclear`, `new-tampermonkey-script`, `import-tampermonkey-script`)

## prepclear

Saves a resume note so you can clear the chat without losing progress.

- `/prepclear` saves the note. In the Claude desktop app it also clears the session; elsewhere you type `/clear` or start a new chat yourself.
- `/prepclear resume` continues the work in the new chat.
- In Codex, type `$prepclear` instead of `/prepclear`.

## bug-hunt

Claude Code only. `/bug-hunt` looks for bugs, proves them and fixes them, and keeps going until the context holds 150k tokens.

- `/bug-hunt report` only reports.
- `/bug-hunt 100k src/` sets another limit and a focus.

## License

Licensed under **GPL-3.0-or-later**. See [LICENSE](LICENSE).
