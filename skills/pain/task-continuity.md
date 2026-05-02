# Skill: Task Continuity

## When to read this
Read when resuming after a context reset, switching tasks, or starting a new session on an in-progress feature.

## Context recovery protocol
1. Read `CLAUDE.md` — stack, rules, load map
2. Read `.claude/context/active-plan.md` — current milestone and open tasks
3. Run `select_context("current task description")` — graph returns the relevant files
4. Read `.claude/skills/codebase-map.md` — orient to the codebase
5. Do NOT re-read files from the previous session unless the task explicitly requires it

## Checkpoint format
When pausing mid-task, write a checkpoint to `active-plan.md`:
```
## Checkpoint — {{DATE}}
**Task**: [what we were doing]
**Done**: [what was completed]
**Next**: [exact next step]
**Files touched**: [list]
**Open questions**: [anything unresolved]
```

## Session hand-off pattern
End of session → write checkpoint → close
Start of session → read checkpoint → continue from "Next"

## Context budget on resume
- Light resume (checkpoint exists, < 1 day): minimum load + checkpoint (~3,000t)
- Heavy resume (no checkpoint, > 1 day): full load + `select_context` (~7,000t)

## Never do
1. Re-read all files from the previous session "to get context" — use the checkpoint
2. Start coding without reading `active-plan.md` first on a resume
3. Abandon a task without writing a checkpoint — future sessions will repeat the work
4. Ask the user "where were we?" — the checkpoint should answer that
5. Load skills unrelated to the current task just because they might be useful
