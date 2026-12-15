---
name: open-project
description: "Resume work in a fresh Claude session using HANDOFF.md without scanning the whole codebase"
---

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
