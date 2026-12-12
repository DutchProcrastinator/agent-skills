---
name: create-project
description: "Scaffold a new project (AGENTS.md, CLAUDE.md, TASKS.md, DECISIONS.md, HANDOFF.md, README.md, .gitignore) and initialize a Git/GitHub repository from a project brief"
---

> **Model Check:** Before reading, creating, or running anything, check your current model and thinking/effort mode. If you are on **Claude Opus** (or a high-effort/extended-thinking mode), STOP immediately (zero tools/edits) and print only:
> "Check your model to be sure — it should be **Claude Haiku** (or **Sonnet** on low/standard effort). You appear to be on [current model/mode], which burns extra quota just to scaffold a new project. Switch via `/model` and run `/create-project` again."

Use the project description provided in the prompt to bootstrap a clean, ready-to-code project and repository:

1. **Parse the project brief:**
   - Extract the project name (derive a clean lowercase `kebab-case` slug if not given), purpose, tech stack/language, core features, and any explicit target path or repository visibility (`private`, `public`, or `local only`).
   - If no project description was provided, STOP and ask me what the project is about before creating any files.

2. **Resolve target directory safely:**
   - If I specified a path, use it.
   - Otherwise, check `pwd`:
     - If the current working directory is an **empty** directory and is NOT `$HOME` or `$HOME/Projects`, initialize in place.
     - Otherwise, create and use `~/Projects/<slug>` (creating `~/Projects` if needed).
   - **Safety check:** If the target directory already contains `.git` or existing files, STOP and ask before overwriting or initializing anything.

3. **Scaffold tailored project files** (populate every file using the project brief — avoid empty boilerplate):
   - **`AGENTS.md`** (the source of truth; strictly **under 60 lines** so it stays lightweight on every turn; target ~30–45 lines initially):
     - Project overview (1-line purpose + tech stack).
     - Cold-start rules: read `HANDOFF.md` (if present), `TASKS.md`, and `DECISIONS.md` before exploring or editing.
     - State-sync rules: verify builds/tests first; keep `TASKS.md`, `DECISIONS.md`, `README.md`, and `HANDOFF.md` current.
     - Stack-specific coding standards and the rule to keep `AGENTS.md` strictly under 60 lines.
     - Verification commands (or initial placeholder) and atomic Git commit hygiene: make small commits after verified changes and always `git push` to `origin` without asking first (when a remote is configured).
   - **`CLAUDE.md`** (Claude Code loads this file automatically, not `AGENTS.md`): contains exactly one line, `@AGENTS.md`, so Claude reads the shared rules without duplicating them.
   - **`TASKS.md`** (`# TASKS.md — Project State & Continuity Tracker`):
     - `## Current Focus`: Initial project bootstrap and first milestone from the brief.
     - `## Immediate Next Steps`: 2–4 concrete, ordered starter tasks derived from the brief.
     - `## Active Bugs / Blockers`: `- None.`
     - `## Recently Completed`: `- [YYYY-MM-DD] Initialized project scaffold and repository.`
   - **`DECISIONS.md`** (`# DECISIONS.md — Architecture Decision Log`):
     - Format: `[YYYY-MM-DD] Decision — Reason`.
     - Seed with 1–3 initial decisions directly grounded in the project brief (stack, architecture, or scope). Do not invent unrequested decisions.
   - **`HANDOFF.md`** (strictly **under 40 lines**, matching `/open-project` and `/close-project`):
     - `## Completed`: Scaffolded project continuity docs and initialized the Git repository.
     - `## Current State`: Clean working tree on `main` (note local-only or remote URL).
     - `## Next Step`: The #1 immediate implementation step from `TASKS.md` and the 1–3 files to create/edit first.
   - **`README.md`**:
     - Project title, concise description, planned features/scope, tech stack, initial setup/usage notes tailored to the stack, and a short pointer to the continuity docs (`AGENTS.md`, `TASKS.md`, `DECISIONS.md`, `HANDOFF.md`).
   - **`.gitignore`**:
     - Appropriate ignores for the detected tech stack (e.g., Python, Node/JS, Rust, .NET, etc.) plus common OS/editor/secrets files (`.DS_Store`, `*.swp`, `.env`, `.env.local`, `.vscode/`, `.idea/`, `.claude/settings.local.json`).
   - **`LICENSE`**:
     - Always create a `GPL-3.0-or-later` `LICENSE` (using the current year and `git config user.name`).

4. **Initialize Git & handle GitHub repository:**
   - Inside the target directory, run `git init -b main`, stage all created files (`git add .`), and create the initial commit: `git commit -m "chore: initialize project scaffold"`.
   - **GitHub remote:**
     - If I already specified `public` or `private` in the prompt, run:
       `gh repo create <slug> --<visibility> --source=. --remote=origin --push --description "<short 1-line summary>"`
       and report the created repo URL.
     - If I specified `local only`, skip GitHub creation.
     - If I did **not** specify GitHub visibility, do **not** run `gh repo create` yet — ask me whether to create a **private** GitHub repo, a **public** GitHub repo, or keep it **local only**.

5. **Reply concisely:**
   - Summarize the project path, created files, Git/remote status (or ask the GitHub visibility question if not yet specified), and the #1 **Next Step**.
   - End your message with this exact bold line:
     "**Scaffolded — open `<project-path>` to start. Use `/open-project` next session and `/close-project` when wrapping up.**"
