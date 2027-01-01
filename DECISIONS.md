# DECISIONS.md

- 2026-12-17: the Claude Code skill `open-project` was dropped; the cold-start rule in `CLAUDE.md`/`AGENTS.md` replaces it.
- 2026-12-26: `prepclear` can only be started by the user (`disable-model-invocation`), so a session is never cleared unasked. It doesn't commit or push.
- 2026-12-26: Codex, Grok, Cursor and Gemini CLI share one `prepclear` in `agents/`, because they all read `~/.agents/skills/`. Only the Claude version clears by itself: no way to do that is known for the others.
- 2027-01-01: the resume skill is named `pickup`, because Claude Code has a built-in `/resume`. Unlike `prepclear`, the model may start it on its own.
- 2027-01-01: `worksession` is Claude Code only and can only be started by the user (`disable-model-invocation`), because typing it is the approval. Sequential is the default.
