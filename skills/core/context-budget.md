# Skill: Context Budget

## When to read this
Read at the start of any task to decide which skills and files to load. Prevents context overload.

## Minimum load — every task
| File | ~Tokens | Why |
|------|---------|-----|
| `CLAUDE.md` | 800 | Stack, rules, load map |
| `.claude/skills/codebase-map.md` | 1,200 | Find any symbol without opening files |
| `.claude/skills/context-budget.md` | 300 | This file |
| **Total minimum** | **2,300** | |

## Load by task type
| Task | Add these | Skip |
|------|-----------|------|
| Add a feature | `placement-guide` + `pattern-library` | `architecture.md` |
| Fix a bug | `debug-playbook` + `codebase-map` | `active-plan.md` |
| Refactor | `conventions` + `pattern-library` | deployment skills |
| Review code | `conventions` + `decision-cache` | `placement-guide` |
| New session / resume | `active-plan` + `codebase-map` | deployment skills |
| Schema / DB change | stack DB skill + `conventions` | UI skills |

## Budget tiers for this project
**Project size: {{FILE_COUNT}} source files**

| Tier | Tasks | Budget |
|------|-------|--------|
| Light | rename, typo fix, single-field add | ~2,000t |
| Medium | new component, endpoint, migration | ~4,500t |
| Heavy | debug, refactor module, PR review | ~7,000t |
| Full load | architectural change, new feature area | ~10,000t |

## Never do
1. Load all skills upfront — pay only for what the task needs
2. Re-read `architecture.md` for a simple bug fix — it's heavy context for rare need
3. Keep file read outputs in context after extracting the needed fact — evict them
4. Load deployment skills when doing frontend work, or vice versa
5. Exceed the budget tier without explicitly deciding the task warrants it
