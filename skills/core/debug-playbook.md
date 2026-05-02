# Skill: Debug Playbook

## When to read this
Read when starting any debugging task before touching code.

## Universal debug protocol
1. **Reproduce first** — confirm the bug exists with a minimal case before reading any code
2. **Read the error** — full stack trace, not just the first line; the root cause is usually the last non-library frame
3. **Locate, don't grep** — use `search_symbols` to find the relevant function; don't scan files
4. **Blast radius** — run `blast_radius("the file you suspect")` before changing anything
5. **One change at a time** — change one thing, verify, then continue

## Stack-specific debug entry points
### {{SETUP}} / {{LANGUAGE}}
{{DEBUG_STEPS}}

## Common failure patterns for {{SETUP}}
{{FAILURE_PATTERNS}}

## Log reading rules
- Don't paste full logs into context — extract the relevant 5–10 lines only
- Stack trace: read bottom-up (root cause) then top-down (call path)
- Timestamps matter for async bugs — note the sequence

## Quick reference
```
# Debug sequence
1. reproduce → 2. read error → 3. locate symbol → 4. blast-radius → 5. fix → 6. verify
```

## Never do
1. Change multiple things at once to "see what sticks"
2. Read entire log files into context — extract only the relevant section
3. Skip reproduction and jump straight to a fix based on a guess
4. Modify `dist/` or generated files to "test a theory" — fix source
5. Ignore the full stack trace and only read the exception message
