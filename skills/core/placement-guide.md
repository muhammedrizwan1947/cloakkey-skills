# Skill: Placement Guide

## When to read this
Read before creating any new file, function, or module to confirm exactly where it belongs.

## {{SETUP}} file placement rules

### New {{COMPONENT_TYPE}} → `{{COMPONENT_DIR}}/`
{{COMPONENT_RULES}}

### New utility / helper → `{{UTIL_DIR}}/`
{{UTIL_RULES}}

### New {{SERVICE_TYPE}} → `{{SERVICE_DIR}}/`
{{SERVICE_RULES}}

### New test → `{{TEST_DIR}}/`
{{TEST_RULES}}

### New type / interface / schema → `{{TYPE_DIR}}/`
{{TYPE_RULES}}

## Decision tree
```
Is it UI?         → {{COMPONENT_DIR}}/
Is it shared logic? → {{UTIL_DIR}}/
Is it a {{SERVICE_TYPE}}? → {{SERVICE_DIR}}/
Is it a type/schema? → {{TYPE_DIR}}/
Is it a test?     → {{TEST_DIR}}/ (co-located or separate per convention)
```

## File naming
- New files follow: `{{FILE_NAMING}}`
- Test files follow: `{{TEST_NAMING}}`
- Index files: `{{INDEX_RULE}}`

## Never do
1. Create a file and decide its location based on what "feels right" — check this guide first
2. Put shared utilities inside a feature folder — they belong in `{{UTIL_DIR}}/`
3. Co-locate tests unless `{{TEST_COLOCATE}}` is the project convention
4. Create a new top-level directory without checking `architecture.md` first
5. Duplicate a utility that already exists — check `codebase-map.md` before creating
