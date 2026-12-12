---
name: close-project
description: "Verify Git checkpoint, inspect diff summary, update AGENTS.md/README.md, and generate a compact HANDOFF.md before closing"
---

> **Model Check:** Before reading or editing any files, verify your current model. This skill must ONLY run on a low-cost / `0x` model (e.g. **GPT-4o mini**, **Claude Haiku**, or **Gemini Flash**):
> - **If this is a fresh chat** and you are on a premium/reasoning model (e.g. **Claude Opus**, **o1**, **o3**, or a high-multiplier model), STOP immediately (zero tools/edits) and print only:
>   "You are currently on [current model], which burns extra quota for handoff updates. Please switch to a low-cost model (e.g. **GPT-4o mini**, **Claude Haiku**, or **Gemini Flash**) in the Copilot Chat model picker and run `/close-project` again."
> - **If this is an ongoing chat** and you are on a premium/reasoning model, STOP immediately (zero tools/edits) and print only:
>   "Do not run `/close-project` in an ongoing [current model] chat (and do not switch models mid-chat). Instead: if your prompt cache is still warm and there is unwritten context, run `/prepare-project` here and paste the output into a fresh `+` chat on a low-cost model (e.g. **GPT-4o mini**, **Claude Haiku**, or **Gemini Flash**); otherwise start a fresh `+` chat on a low-cost model and run `/close-project` directly."
> - **If you ARE on a low-cost model**, proceed directly (whether this is an existing chat or a fresh one).

Before wrapping up this session, perform these steps cleanly and concisely:

1. **Verify Git checkpoint & inspect changes:**
   - Run `git status -s` and `git diff --stat`. If running in a fresh session or the working tree is clean, also run `git log -n 5 --stat` to see what was recently committed.
   - Incorporate any pasted `Context from previous session` (e.g. from `/prepare-project`) if provided in the prompt.
   - If there are uncommitted working changes, ask me if I want to commit them (or reset failed experiments) before writing the handoff, or explicitly note them as uncommitted in `HANDOFF.md`.

2. **Update `AGENTS.md` (or `.github/copilot-instructions.md` if the repo uses it; create a minimal `AGENTS.md` if neither exists):**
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
