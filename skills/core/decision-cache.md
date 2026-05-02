# Skill: Decision Cache

## When to read this
Read before making any architectural, library-selection, or structural decision to avoid relitigating settled choices.

## Settled decisions
| Decision | Choice | Reason | Revisit? |
|----------|--------|--------|----------|
| {{DECISION_1}} | {{CHOICE_1}} | {{REASON_1}} | No |
| {{DECISION_2}} | {{CHOICE_2}} | {{REASON_2}} | No |
| {{DECISION_3}} | {{CHOICE_3}} | {{REASON_3}} | No |

## Active tensions (not yet resolved)
- {{TENSION_1}}
- {{TENSION_2}}

## How to add a new decision
When a non-trivial decision is made during a session, append it:
```
| What was decided | The choice | Why | Revisit condition |
```

## Never do
1. Relitigate a settled decision without a concrete new reason (new requirement, new data, production failure)
2. Pick a different library than what's already in use for the same concern
3. Introduce a new architectural pattern that contradicts a settled decision above
4. Remove a decision from this cache — mark it "revisit: yes" instead
5. Make a one-way-door decision during a session without adding it here
