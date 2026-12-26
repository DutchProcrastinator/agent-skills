# HANDOFF.md

## Completed (2026-12-26)
- New Claude Code skill `prepclear`, installed in `~/.claude/skills/prepclear/SKILL.md`: writes a resume note and clears the session (`keep` only saves, `resume` continues).
- Added `AGENTS.md`, `CLAUDE.md`, `TASKS.md`, `DECISIONS.md` and this file.

## Current State
- `prepclear` is not in this repository yet.
- Tested: its header is valid and `resume` works in a temporary folder. Not tested: saving a note, and the automatic clear (Claude desktop app only; elsewhere it asks the user to type `/clear`).

## Next Step
- Test `/prepclear keep`, then `/prepclear`; fix what fails. After the owner's OK, copy it to `claude/prepclear/` and add it to the Claude line in `README.md`.
- Files: `~/.claude/skills/prepclear/SKILL.md`, `README.md`.
