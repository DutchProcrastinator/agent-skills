# AGENTS.md

`agent-skills`: custom skills (one `SKILL.md` per folder) for Antigravity, Claude Code and VS Code Copilot.

## Cold start
Read `HANDOFF.md`, `TASKS.md` and `DECISIONS.md` before exploring or editing.

## Rules
- The files here are copies. The installed skills are in `~/.gemini/config/skills/` (Antigravity), `~/.claude/skills/` (Claude Code) and `~/.copilot/skills/` (VS Code Copilot). After a change, update both places.
- This repository is public: no names, usernames, home paths, addresses or other private details. Use `~`.
- List every added or removed skill in `README.md`.
- License: GPL-3.0-or-later.
- Keep this file under 60 lines.

## Verify
- Compare with the installed copies: `diff -r claude/<skill> ~/.claude/skills/<skill>`
- Try a Claude Code skill without a session: `claude -p "/<skill> <arguments>"` in a temporary folder.
