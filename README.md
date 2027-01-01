# Agent Skills

Custom project-workflow and Tampermonkey skills for **Antigravity** (`~/.gemini/config/skills/`), **Claude** (`~/.claude/skills/`), and **VS Code Copilot** (`~/.copilot/skills/`). Skills in `agents/` go in the shared folder `~/.agents/skills/`, which **Codex**, **Grok**, **Cursor** and **Gemini CLI** read.

## Structure

- `agents/` — Skills for Codex, Grok, Cursor and Gemini CLI (`prepclear`, `pickup`)
- `antigravity/` — Skills for Antigravity (`create-project`, `prepare-project`, `open-project`, `close-project`, `prepclear`, `pickup`, `new-tampermonkey-script`, `import-tampermonkey-script`)
- `claude/` — Skills for Claude Code (`create-project`, `prepare-project`, `close-project`, `prepclear`, `pickup`, `bug-hunt`, `worksession`, `new-tampermonkey-script`, `import-tampermonkey-script`)
- `vscode/` — Skills for VS Code Copilot (`create-project`, `prepare-project`, `open-project`, `close-project`, `prepclear`, `pickup`, `new-tampermonkey-script`, `import-tampermonkey-script`)

## prepclear

Saves a resume note so you can clear the chat without losing progress.

- `/prepclear` saves the note. In the Claude desktop app it also clears the session; elsewhere you type `/clear` or start a new chat yourself.
- `/prepclear resume` continues the work in the new chat.
- In Codex, type `$prepclear` instead of `/prepclear`.

## pickup

Reads the project's handoff (`HANDOFF.md`, `TASKS.md`, `DECISIONS.md` and a `prepclear` note), checks it against Git and resumes the work.

- `/pickup` continues with the next step.
- `/pickup status` only reports where the work stands.
- `/pickup <task>` does that task first.
- In Codex, type `$pickup`.

## bug-hunt

Claude Code only. `/bug-hunt` looks for bugs, proves them and fixes them, and keeps going until the context holds 150k tokens.

- `/bug-hunt report` only reports.
- `/bug-hunt 100k src/` sets another limit and a focus.

## worksession

Claude Code only. Type `/worksession` after Claude has proposed some work: it approves that work and starts a new session for each task. Sessions need the Claude desktop app; elsewhere subagents are used.

- `/worksession` runs the tasks one after another.
- `/worksession parallel` runs them at the same time.
- `/worksession 1 and 3` takes only those tasks.

## License

Licensed under **GPL-3.0-or-later**. See [LICENSE](LICENSE).
