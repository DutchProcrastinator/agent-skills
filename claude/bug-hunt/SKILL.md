---
name: bug-hunt
description: "Hunt for bugs in the current project, prove and fix them, and keep going until the context reaches 150k tokens. Use when the user says \"bug hunt\", \"hunt for bugs\" or invokes /bug-hunt."
argument-hint: "[report] [limit, e.g. 100k] [folder or focus]"
---

# Bug hunt

Argument given: `$ARGUMENTS`

- `report`: find and prove bugs, but change no project code
- a number such as `100k`: stop at that context size instead of 150k
- anything else: the folder, file or kind of bug to focus on
- empty: hunt the whole project and fix what you prove

Work without checking in, and don't ask whether to continue.

**The context limit is the only reason to stop.** A clean round, a few fixed bugs, a small project or "everything is covered" are not reasons: pick a new angle, go deeper (write tests, run the program with odd input, check the libraries it calls) and continue. Never write the final report unless the command below has just shown that you are near the limit.

## Measure the context

After every round, run:

```bash
f=$(ls ~/.claude/projects/*/"$CLAUDE_CODE_SESSION_ID".jsonl) && grep '"usage"' "$f" | grep -v '"isSidechain":true' | tail -n 1 | jq '.message.usage | .input_tokens + .cache_creation_input_tokens + .cache_read_input_tokens + .output_tokens'
```

It prints the tokens now in context. If it fails, estimate, and err on the high side. Within about 10k of the limit, start no new round: go to "Wrap up".

## Start

1. Read the project's notes (`HANDOFF.md`, `TASKS.md`, `DECISIONS.md`, `AGENTS.md`, whichever exist). Don't report what is listed there as known or decided.
2. Run `git status -s`. Leave the user's uncommitted changes intact.
3. Run the existing tests, build and linter, and note what already fails. Those failures are the first leads.

## Hunt in rounds

One round is one angle on one area. Choose where bugs are likeliest first: recently changed code (`git log`), complex code, code without tests.

Angles to rotate through:

- failing tests, warnings, type and lint errors
- edge cases: empty, zero, negative, very large, unicode, spaces in paths, time zones
- error handling: swallowed errors, missing timeouts, partial writes, resources not closed
- state and concurrency: races, stale caches, restarts, running twice
- input and security: injection, unchecked paths, secrets in logs
- callers against callees: wrong arguments, units or return values
- code against its documentation: README, help text, comments, example settings
- running the program the way a user would, including wrong input

Read only what the round needs: search first, read parts of files, and cut long command output. That leaves room for more rounds. Subagents count as a way to read widely without filling the context; check their claims yourself.

## For each suspected bug

1. **Prove it** before calling it a bug: a failing test, a command that shows it, or an exact input and code path that gives the wrong result. Unproven suspicions are listed as such, never as bugs.
2. **Fix it** (not with `report`): the smallest change that solves the cause. Then repeat the proof and run the tests. If the fix breaks something, undo only your own change.
3. If the fix needs the user's decision (changed behavior, new dependency, large redesign), note it and carry on with the next one.

## Limits

- Don't commit or push unless the project's rules or the user say to.
- Run nothing that touches real data, accounts, services or other machines. Use temporary folders and test data.
- No style changes, refactors or new features.

## Wrap up

1. Run the tests once more.
2. Add what is open (unfixed bugs, suspicions, angles and areas not yet covered) to `TASKS.md` if it exists, so a next hunt starts there. Leave security holes and private details out of files in a public repository; give those only in the chat.
3. Report briefly: why you stopped and at what context size, bugs fixed (one line each, with `file:line` and how it was proven), bugs not fixed, and what was not covered.
