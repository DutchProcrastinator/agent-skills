---
name: prepare-project
description: "Emit a 1-turn, zero-tool handoff snippet (while cache is warm) to paste into a fresh low-cost Copilot chat running /close-project"
---

> **When to use:** Only run this at the end of a premium/reasoning model chat **while the prompt cache is still warm** (within a few minutes of your last message) AND there is unwritten context Git won't show. If the cache is cold or Git already tells the whole story, skip this and run `/close-project` in a fresh `+` chat on a low-cost model (e.g. **GPT-4o mini**, **Claude Haiku**, or **Gemini Flash**).

1. **Model check:** If you are already on a low-cost model, STOP and reply only:
   "You are already on a low-cost model — skip `/prepare-project` and run `/close-project` directly in this chat."
2. **Strict zero-tool rule:** Do **NOT** run any terminal commands, do **NOT** read any files, and do **NOT** edit any files. Answer purely from conversation memory so this finishes in **1 single turn**.
3. **License:** Always assume `GPL-3.0-or-later` for any license or new file headers.
4. **Output only** a single copy-pasteable fenced code block (strictly ≤10 lines) in this exact shape, followed by one short instruction line:

```text
/close-project
Context from previous session:
- Committed / completed: <short summary, or note uncommitted changes>
- Decisions / gotchas (for AGENTS.md / .github/copilot-instructions.md / README.md): <permanent rules/changes, or "none">
- Open issues: <failing tests, bugs, blockers, or "none">
- Next step: <exact task> (files: <1-3 file paths>)
```

End with one line below the block:
`Paste the block above into a fresh + chat on a low-cost model (e.g. GPT-4o mini, Claude Haiku, or Gemini Flash).`
