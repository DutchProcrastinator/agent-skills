---
name: open-project
description: "Resume work in a fresh Claude session using HANDOFF.md without scanning the whole codebase"
---

> **Model Check:** Before reading or editing any files, verify your current model and thinking/effort mode. If you are on **Claude Opus** (or a high-effort/extended-thinking mode), STOP immediately (zero tools/edits) and print only:
> "You are currently on [current model/mode], which burns extra quota just to read your handoff. Please switch to **Claude Haiku** (or **Sonnet** on low/standard effort) via `/model` and run `/open-project` again."

To get up to speed quickly and save context tokens:

1. **Check Git state:** Run `git status -s` to verify whether any uncommitted changes remain from the previous session. Do not scan or search the entire repository.
2. **Read `HANDOFF.md` in the project root** (if it exists):
   - **If it exists:** Read only the 1–3 specific files listed under its **Next Step** section.
   - **If it does not exist:** Read only `CLAUDE.md`, `AGENTS.md`, or `README.md` (if present) and ask me which 1–3 files and micro-task to start with.
3. **Reply with a concise 3-bullet summary:**
   - What was completed last session (and any uncommitted Git changes found).
   - Any open bugs or failing builds.
   - Your brief, step-by-step plan for the **Next Step**.
4. **End your message with this exact bold reminder:**
   "**Ready to code — stay on `Haiku` / standard `Sonnet` for straightforward tasks, or switch to `Opus` via `/model` now (while context is still small) for complex architecture or debugging. Avoid switching models mid-chat once context passes ~40k–50k. Around ~100k–150k: use `/compact` only if continuing the same deep task; when wrapping up or pivoting, run `/close-project` directly if already on `Haiku` / standard `Sonnet`, otherwise run `/prepare-project` while cache is warm (if there is unwritten context) and paste into a fresh `Haiku` / standard `Sonnet` session — or skip straight to a fresh session + `/close-project` if cache is cold or Git already tells the whole story.**"

Always use the `GPL-3.0-or-later` license for this project. Wait for my confirmation before editing any files or running terminal commands.
