# Skill: Debug Accelerator

## When to read this
Read at the start of any debugging session. Replaces ad-hoc exploration with a structured fast path.

## 5-minute debug protocol
```
0:00 — Read the full error message and stack trace (don't skim)
0:30 — Identify the last non-library frame — that's your entry point
1:00 — search_symbols("function name from stack") — get file + line
1:30 — blast_radius("that file") — know what you must not break
2:00 — Read only the relevant function, not the whole file
3:00 — Form ONE hypothesis. Write it down.
4:00 — Test the hypothesis with the smallest possible change
5:00 — If hypothesis was wrong, write down why, form a new one
```

## Common false starts (avoid these)
- ❌ "Let me read the whole file first" — read only the relevant function
- ❌ "Let me add logging everywhere" — add one targeted log at the hypothesis point
- ❌ "Let me try a few things and see" — one change, one test, one conclusion
- ❌ "Let me Google this error" — read the full stack trace first; the answer is usually there

## Async bug pattern
When the bug is intermittent or timing-related:
1. Add timestamps to the logs around the suspected race
2. Look for missing `await`, shared mutable state, or event ordering assumptions

## Hypothesis log (use during long debug sessions)
```
Hypothesis 1: [what you thought]  →  Result: [wrong because X]
Hypothesis 2: [revised theory]    →  Result: [confirmed / wrong because Y]
```

## Never do
1. Change multiple things at once — one change, then verify
2. Keep reading files after you've found the relevant function — stay focused
3. Paste full log output into context — extract only the relevant 5–10 lines
4. "Fix" a symptom without understanding the root cause
5. Give up and rewrite the module — bugs are almost always in a single function
