---
name: open-project
description: "Resume work in a fresh session using HANDOFF.md without scanning the whole codebase"
---

> **Model Check:** Before reading or editing any files, verify your current model and thinking level. If you are NOT standalone **Gemini 4 Hydrogen (Low)** (for example, if you are **Orchestrator**, **Gemini Neon**, **Gemini Carbon**, **Claude**, or **Gemini Hydrogen** on `Medium`/`High`/`Extra`), STOP immediately and print only:
> "You are currently on [current model/mode], which burns extra quota just to read your handoff. Please switch to **Gemini 4 Hydrogen (Low)** via the model selector and run `/open-project` again."

To get up to speed quickly and save context tokens:

1. **Check Git state:** Run `git status -s` to verify whether any uncommitted changes remain from the previous session. Do not scan or search the entire repository.
2. **Read `HANDOFF.md` in the project root** (if it exists):
   - **If it exists:** Read only the 1–3 specific files listed under its **Next Step** section.
   - **If it does not exist:** Read only `AGENTS.md` or `README.md` (if present) and ask me which 1–3 files and micro-task to start with.
3. **Reply with a concise 3-bullet summary:**
   - What was completed last session (and any uncommitted Git changes found).
   - Any open bugs or failing builds.
   - Your brief, step-by-step plan for the **Next Step**.
4. **End your message with this exact bold reminder:**
   "**Ready to code — stay on `Hydrogen (Low/Medium)` for batches of simple features, or switch to `Orchestrator` / `Neon` / `Carbon` / `Claude` now (while context is still small). Avoid switching models mid-chat once context passes ~40k–50k. When wrapping up (~100k–150k or pivoting): if on standalone `Hydrogen (Low)`, run `/close-project` directly here; otherwise, if cache is warm and there is unwritten context, run `/prepare-project` and paste into a fresh `+` `Hydrogen (Low)` chat — or skip straight to a fresh `+` `Hydrogen (Low)` chat + `/close-project` if cache is cold or Git already tells the whole story.**"

Always use the `GPL-3.0-or-later` license for this project. Wait for my confirmation before editing any files or running terminal commands.
