---
name: open-project
description: "Resume work in a fresh Claude session using HANDOFF.md without scanning the whole codebase"
---

> **Model Check:** Before reading or editing any files, check your current model and thinking/effort mode. If you are on **Claude Opus** (or a high-effort/extended-thinking mode), STOP immediately (zero tools/edits) and print only:
> "Check your model to be sure — it should be **Claude Haiku** (or **Sonnet** on low/standard effort). You appear to be on [current model/mode], which burns extra quota just to read your handoff. Switch via `/model` and run `/open-project` again."

To get up to speed quickly and save context tokens:

1. **Check Git state:** Run `git status -s` to verify whether any uncommitted changes remain from the previous session. Do not scan or search the entire repository.
2. **Read `HANDOFF.md` in the project root** (if it exists):
   - **If it exists:** Read only the 1–3 specific files listed under its **Next Step** section.
   - **If it does not exist:** Read only `AGENTS.md` or `README.md` (if present) and ask me which 1–3 files and micro-task to start with.
3. **Reply with a concise 3-bullet summary:**
   - What was completed last session (and any uncommitted Git changes found).
   - Any open bugs or failing builds.
   - Your brief, step-by-step plan for the **Next Step**.
4. **End your message with this exact bold line:**
   "**Ready to code — stay on `Haiku` / `Sonnet` for routine work; `/close-project` when wrapping up.**"

Always use the `GPL-3.0-or-later` license for this project. Wait for my confirmation before editing any files or running terminal commands.
