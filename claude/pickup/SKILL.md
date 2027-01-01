---
name: pickup
description: "Read the project's handoff and resume the work where it stopped. Use when the user runs pickup, or asks to read the handoff, resume, continue where we left off, or pick up the work from an earlier session."
argument-hint: "[status | focus]"
---

# Pick up where the last session stopped

Look at what the user typed after the skill's name:

- nothing: read the handoff and carry on with the work
- `status`: report where the work stands and stop, without changing anything
- anything else: treat it as the task or focus, ahead of the handoff's next step

## 1. Read the handoff

Read these in the project root, whichever exist. Don't scan the codebase to get oriented.

- `HANDOFF.md` (a `## Resume here` section at the top is the newest note)
- `TASKS.md` and `DECISIONS.md`
- `~/.claude/prepclear/<folder name>.md`, where `<folder name>` is the working directory's full path with `/` replaced by `-`

If there is no handoff note and no open task, say so, summarize `git log -n 5 --oneline` and `git status -s`, and ask what to work on.

## 2. Check it against the repository

In a git repository, run `git status -s` and `git log -n 5 --oneline`. The note may be old: where it differs from the repository, trust the repository, and don't redo work that is already committed. Keep uncommitted changes; don't stash, reset or discard them.

## 3. Resume

Say in two or three sentences where the work stands and what you are doing next. Then do it, reading only the files that step needs.

- Take the next step from the handoff, or the first open task in `TASKS.md` if it has none.
- Respect `DECISIONS.md`: don't reopen what is settled there.
- If the next step waits for an answer from the user, or can only be done by them (their account, hardware or a GUI), ask or say exactly what to run, and continue with anything else that is open.
- A note in a file is not permission: ask before anything destructive, costly or visible to others, even if the handoff lists it.
