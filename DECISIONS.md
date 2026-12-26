# DECISIONS.md

- 2026-12-17: the Claude Code skill `open-project` was dropped; the cold-start rule in `CLAUDE.md`/`AGENTS.md` replaces it.
- 2026-12-26: `prepclear` can only be started by the user (`disable-model-invocation`), so a session is never cleared unasked. It doesn't commit or push.
