---
name: worksession
description: "Approve the work the agent just proposed and run each task in its own new session, one after another or in parallel."
argument-hint: "[parallel] [which tasks]"
disable-model-invocation: true
---

# Start the proposed work in new sessions

By typing this, the user approves what you last said you could do and asks for a new session for each task.

Arguments:

- `parallel` as the first word: start all tasks at once. Without it, run them one after another.
- anything else: which tasks to take (`1 and 3`, `only the tests`), or extra instructions for them.

## 1. Collect the tasks

Take the follow-ups, suggestions, findings or plan steps from your latest proposal that are not done yet. One task per independent piece; keep things that must land in one change together. If you proposed alternatives for the same thing, take the one you recommended.

If nothing is waiting to be done, say so and stop. Don't invent work.

The approval covers these tasks as you described them. It does not cover anything destructive, costly or visible to others that you did not name: that still needs its own yes.

List the tasks in one line each, in the order you will start them, then start without asking again.

## 2. Start the sessions

Use `mcp__ccd_session__start_session` with `initiation: "user_asked"` (load it with ToolSearch if needed). If you already showed a card for a task, start it with just its `proposal_id`.

Each new session knows nothing of this one, unless you fork it. Give it a brief that stands alone: the task, the files or area, what you already found, what done looks like, and that it follows the project's rules for testing and committing. Commit nothing here just for this; if a task needs uncommitted changes from this session, say so and ask.

**One after another (default).** Put the tasks in dependency order and start only the first. End your turn; the app continues you when it finishes. Then check its result (files, commits, tests) before starting the next one, and tell the next brief what changed. Where this session is not in a git worktree, pass `use_worktree: false`, so each task builds on the one before. If a session's work is on its own branch and the next task needs it, ask whether to merge it. If a session fails or waits for the user's answer, stop the chain and say what is left.

**Parallel.** Start all of them, each with `use_worktree: true`. Tasks that touch the same files or need each other's result can't run side by side: run those one after another and say which.

## 3. Report

When a session finishes, say in a line or two what it did and what is still open. Check its result before calling it done.

## Without session tools

In a terminal or anywhere `start_session` does not exist, run each task in a subagent (the Agent tool) instead: sequentially by default, all at once with `parallel` (with `isolation: "worktree"` for those that write). Say that you used subagents, not sessions.
