# HANDOFF.md

## Completed (2026-12-26)
- New Claude Code skill `prepclear`, installed in `~/.claude/skills/prepclear/SKILL.md`: writes a resume note and clears the session (`keep` only saves, `resume` continues).
- Added `AGENTS.md`, `CLAUDE.md`, `TASKS.md`, `DECISIONS.md` and this file.

## Current State
- `prepclear` is in `claude/prepclear/`, the same as the installed copy. There is no Antigravity or VS Code version.
- Tested: its header is valid and `resume` works in a temporary folder. Not tested: saving a note, and the automatic clear (Claude desktop app only; elsewhere it asks the user to type `/clear`).

## Next Step
- Test `/prepclear keep`, then `/prepclear`; fix what fails in both copies.
- Files: `claude/prepclear/SKILL.md`, `~/.claude/skills/prepclear/SKILL.md`.
