---
name: close-project
description: "Verify Git checkpoint, inspect diff summary, update CLAUDE.md/README.md, and generate a compact HANDOFF.md before closing"
---

> **Model Check:** Before reading or editing any files, verify your current model and thinking/effort mode. This skill must ONLY run on **Claude Haiku** (or **Claude Sonnet** on low/standard effort):
> - **If this is a fresh session** and you are on **Claude Opus** (or a high-effort/extended-thinking mode), STOP immediately (zero tools/edits) and print only:
>   "You are currently on [current model/mode], which burns extra quota for handoff updates. Please switch to **Claude Haiku** (or **Sonnet** on low/standard effort) via `/model` and run `/close-project` again."
> - **If this is an ongoing session** and you are on **Claude Opus** (or a high-effort/extended-thinking mode), STOP immediately (zero tools/edits) and print only:
>   "Do not run `/close-project` in an ongoing [current model/mode] session (and do not switch models mid-chat). Instead: if your prompt cache is still warm and there is unwritten context, run `/prepare-project` here and paste the output into a fresh session (`/clear` or new session) on **Claude Haiku** (or **Sonnet** on low/standard effort); otherwise start a fresh session on **Haiku** (or low/standard **Sonnet**) and run `/close-project` directly."
> - **If you ARE on Claude Haiku (or Sonnet on low/standard effort)**, proceed directly (whether this is an existing session or a fresh one).

Before wrapping up this session, perform these steps cleanly and concisely:

1. **Verify Git checkpoint & inspect changes:**
   - Run `git status -s` and `git diff --stat`. If running in a fresh session or the working tree is clean, also run `git log -n 5 --stat` to see what was recently committed.
   - Incorporate any pasted `Context from previous session` (e.g. from `/prepare-project`) if provided in the prompt.
   - If there are uncommitted working changes, ask me if I want to commit them (or reset failed experiments) before writing the handoff, or explicitly note them as uncommitted in `HANDOFF.md`.

2. **Update `CLAUDE.md` (or `AGENTS.md` if the repo uses it; create a minimal `CLAUDE.md` if neither exists):**
   - Only add or update permanent architectural decisions, new build/test commands, or strict coding conventions discovered in this session.
   - Keep the entire file strictly under 60 lines since it loads into context on every request. If new entries would push it over 60 lines, merge or remove outdated rules first. Never put temporary task status here.

3. **Update `README.md` (only if user-facing behavior changed):**
   - Update setup steps, environment variables, CLI flags, or feature descriptions only if our changes in this session made the current README inaccurate.
   - Skip this step if we only worked on internal refactoring or bug fixes.
   - Ensure any license references or `LICENSE` file use `GPL-3.0-or-later`.

4. **Write `HANDOFF.md` in the project root:**
   - Overwrite any previous content so the file stays strictly under 40 lines.
   - Include only:
     - **Completed:** Summary of what was finished in this session and which files were modified.
     - **Current State:** Any failing tests, broken builds, known bugs, or uncommitted Git changes.
     - **Next Step:** The exact next task to tackle and the 1–3 specific files needed for it.

Keep your final chat response to a 2-sentence confirmation once the files are saved.
