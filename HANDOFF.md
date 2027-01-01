# HANDOFF.md

## Completed (2027-01-01)
- `create-project` (`claude/`, `antigravity/`, `vscode/`): new projects get a `TASKS.md` item to add the shared CI workflows later. Installed for Claude Code and Antigravity. Tried in Claude Code only (Python brief).
- New Claude-only skill `worksession` (runs proposed work in new sessions), installed. Not tried in the desktop app yet.
- New skill `pickup` (reads the handoff and resumes) in `claude/`, `agents/`, `antigravity/` and `vscode/`, all installed. `README.md` and `AGENTS.md` updated.

## Current State
- `pickup` in Claude Code (`claude -p`): `status` changed nothing, the plain run did the next step. The Git check was blocked by headless permissions, so it is untested. Not tried in the other tools.
- `prepclear`: `keep` and `resume` work in Claude Code; the automatic clear is not tested. In Antigravity `resume` works, saving is not tested.
- Codex, Grok, Gemini CLI, Cursor and VS Code Copilot: neither skill has been run.
- Of the VS Code Copilot skills, only `prepclear` and `pickup` are installed on this computer.
- No uncommitted changes.

## Next Step
- Do the checks in `TASKS.md`; fix problems in the repository and the installed copies.
- Files: `claude/pickup/SKILL.md`, `claude/prepclear/SKILL.md`, `agents/prepclear/SKILL.md`.
