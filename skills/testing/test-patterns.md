# Skill: Test Patterns

## When to read this
Read before writing any test to follow project conventions and avoid common mistakes.

## Test structure (AAA)
```{{LANGUAGE_LC}}
{{TEST_EXAMPLE}}
```

## What to test
- **Behavior, not implementation** — test what the function does, not how it does it
- **Happy path** + **error cases** + **edge cases** (empty, null, boundary values)
- **Integration tests** for DB and API — don't mock what you can use for real

## What NOT to test
- Private implementation details that can change without breaking behavior
- Framework code (ORM, router) — test your code's use of it, not the framework itself
- Third-party library internals

## Mock discipline
```{{LANGUAGE_LC}}
{{MOCK_EXAMPLE}}
```
- Mock only external I/O (HTTP calls, emails, payment APIs)
- Never mock the database in integration tests — use a test DB
- Reset mocks between tests to avoid state leakage

## Test file placement
- `{{TEST_PLACEMENT}}`
- Test file naming: `{{TEST_NAMING}}`

## {{SETUP}}-specific patterns
{{TEST_FRAMEWORK_PATTERNS}}

## Never do
1. Mock the database to make tests faster — integration tests must hit a real DB
2. Share state between tests without explicit setup/teardown
3. Test implementation details that could change without breaking behavior
4. Write tests that only pass in one environment (hardcoded paths, env vars)
5. Skip the error-case tests — they're the ones that catch real bugs
