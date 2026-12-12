---
name: close-project
description: "Verify Git checkpoint, inspect diff summary, update AGENTS.md/README.md, generate a compact HANDOFF.md, and commit & push before closing"
---

> **Model Check:** Before reading or editing any files, verify your current model and thinking level. This skill must ONLY run on standalone **Gemini 4 Hydrogen (Low)**:
> - **If this is a fresh `+` thread** and you are NOT standalone **Gemini 4 Hydrogen (Low)**, STOP immediately (zero tools/edits) and print only:
>   "You are currently on [current model/mode], which burns extra quota for handoff updates. Please switch to **Gemini 4 Hydrogen (Low)** and run `/close-project` again."
> - **If this is an ongoing thread** and you are NOT standalone **Gemini 4 Hydrogen (Low)** (for example, **Orchestrator**, **Neon**, **Carbon**, **Claude**, or **Hydrogen** on `Medium`/`High`/`Extra`), STOP immediately (zero tools/edits) and print only:
>   "Do not run `/close-project` in an ongoing [current model/mode] chat (and do not switch models mid-chat). Instead: if your prompt cache is still warm and there is unwritten context, run `/prepare-project` here and paste the output into a fresh `+` chat on **Gemini 4 Hydrogen (Low)**; otherwise open a fresh `+` chat on **Gemini 4 Hydrogen (Low)** and run `/close-project` directly."
> - **If you ARE on standalone Gemini 4 Hydrogen (Low)**, proceed directly (whether this is an existing chat or a fresh `+` chat).

Before wrapping up this session, perform these steps cleanly and concisely:

1. **Verify Git checkpoint & inspect changes:**
   - Run `git status -s` and `git diff --stat`. If running in a fresh `+` thread or the working tree is clean, also run `git log -n 5 --stat` to see what was recently committed.
   - Incorporate any pasted `Context from previous session` (e.g. from `/prepare-project`) if provided in the prompt.
   - If there are uncommitted working changes, ask me if I want to commit them (or reset failed experiments) before writing the handoff, or explicitly note them as uncommitted in `HANDOFF.md`.

2. **Update `AGENTS.md` (if it exists, or create a minimal one):**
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

5. **Commit & push handoff updates (when a remote is configured):**
   - Stage and commit only the updated continuity docs (`AGENTS.md`, `README.md`, `HANDOFF.md`, plus `TASKS.md`/`DECISIONS.md` if modified) with a concise commit message (e.g., `docs: update session handoff`) — do not stage unrelated changes the user chose to leave uncommitted in step 1.
   - If a Git remote (e.g., `origin`) is configured and there are unpushed commits, run `git push` without asking first. Skip pushing if the repo is local-only.

Keep your final chat response to a 2-sentence confirmation once the files are saved (and pushed, if a remote is configured).
