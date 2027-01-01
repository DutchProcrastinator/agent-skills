# HANDOFF.md

## Completed (2027-01-01)
- New skill `pickup` (reads the handoff and resumes), identical in `claude/`, `agents/`, `antigravity/` and `vscode/`, all installed. Tried in Claude Code with `claude -p`: `status` changed nothing, the plain run did the next step. Not tried in the other tools.

## Completed (2026-12-26)
- New skill `prepclear`: writes a resume note before a clear; `resume` continues. Versions in `claude/`, `agents/` (Codex, Grok, Cursor, Gemini CLI), `antigravity/` and `vscode/`, all installed.
- Added `AGENTS.md`, `CLAUDE.md`, `TASKS.md`, `DECISIONS.md` and this file.

## Current State
- Claude Code: `keep` and `resume` work. The automatic clear is not tested.
- Antigravity: `resume` works. Saving is not tested.
- Grok and Gemini CLI find the skill, but it was not run: no usage left. Codex: not run for the same reason, and not confirmed that it finds the skill.
- Cursor and VS Code Copilot: not tested; folders taken from their docs.
- Of the VS Code Copilot skills, only `prepclear` is installed on this computer.

## Next Step
- Do the checks in `TASKS.md`; fix problems in the repository and the installed copies.
- Files: `claude/prepclear/SKILL.md`, `agents/prepclear/SKILL.md`.
