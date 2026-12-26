---
name: prepclear
description: "Save a resume note for the current work, then clear the conversation so it can continue without losing progress. /prepclear saves and clears, /prepclear keep saves only, /prepclear resume picks the work up again."
argument-hint: "[keep | resume]"
disable-model-invocation: true
---

# Prepare for a clear

Argument given: `$ARGUMENTS`

- empty: save the note, then clear this session
- `keep`: save the note, don't clear
- `resume`: skip to "Resume" below
- anything else: treat it as extra context or a focus for the note, then save and clear

The next conversation knows nothing except what is on disk. Typing `/prepclear` is the user's request to clear this session; don't ask again.

## 1. Reach a safe point

- Don't start new work. Finish or undo a half-made edit so no file is left broken.
- In a git repository, run `git status -s` and `git diff --stat`. Uncommitted changes survive a clear: list them in the note. Don't commit, push, stash or reset for this skill.
- Note any background command, subagent, loop or watcher that is still running in this session.

## 2. Choose where the note goes

- **`HANDOFF.md` in the project root**, if it exists, or if this is the user's own project under `~/Documents/Projects/` (create it then). New sessions read it by themselves.
- **Otherwise** (forks, other people's repositories, no project): `~/.claude/prepclear/<folder name>.md`, where `<folder name>` is the working directory's full path with `/` replaced by `-`.

In `HANDOFF.md`, put the note at the top in one section, `## Resume here`, replacing an earlier section of that name. Read the file first and keep the rest, correcting only lines that this session made untrue.

`HANDOFF.md` may be public: no names, usernames, home paths, addresses, credentials or other private details. If the work can't be resumed without such a detail, put that detail in the `~/.claude/prepclear/` file and write in `HANDOFF.md` only: "More context: run `/prepclear resume`". Never write credentials in either file.

## 3. Write the note

Aim for under 40 lines. Write for a reader who has not seen this conversation: file paths relative to the project root (never absolute ones in `HANDOFF.md`, they contain the username), exact commands and exact error text, no "as discussed". Leave out what the code, git log or project docs already show. Skip empty headings.

- **Goal:** what the user asked for, including their constraints and preferences from this conversation
- **Done:** what is finished, and how it was verified (or that it was not)
- **In progress:** the exact point reached, and uncommitted files
- **Decisions and dead ends:** what was chosen and why, what was tried and failed
- **Open questions:** what waits for the user's answer
- **Next step:** the first concrete action, with the 1-3 files it needs

Then compare the note with the conversation once: is there an instruction, finding or unfinished request that would be lost? Add it.

## 4. Clear

With `keep`, skip this step: say where the note is and stop.

1. If something from step 1 is still running in the background, don't clear it yourself, because the clear tool stops it. Say what is running and tell the user to type `/clear`, which normally leaves it running.
2. Otherwise look for the tool `mcp__ccd_session_mgmt__clear_session` (Claude desktop app; load it with ToolSearch if it is deferred). Only once the note is saved, call it with `session_id: "self"`. The clear happens when the turn ends.
3. If the tool is missing, refused or fails, don't try another way: tell the user to type `/clear`.

End with two short lines: where the note is, and that `/prepclear resume` continues the work after the clear. Say that the clear is queued only if the tool's result says so.

## Resume

1. Read `HANDOFF.md` in the project root and the matching `~/.claude/prepclear/` file, whichever exist. If there is neither, say so and stop.
2. Check the note against `git status -s` and `git log -n 5 --oneline`. Where they differ, trust the repository.
3. Say in one or two sentences where the work stands, then carry on with the next step. If the note has an open question that blocks it, ask that instead.
