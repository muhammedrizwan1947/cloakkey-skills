# Skill: Pattern Library

## When to read this
Read before writing any new code to check if the pattern already exists. Copy from here, don't reinvent.

## {{SETUP}} / {{LANGUAGE}} patterns

### {{PATTERN_1_NAME}}
```{{LANGUAGE_LC}}
{{PATTERN_1_CODE}}
```

### {{PATTERN_2_NAME}}
```{{LANGUAGE_LC}}
{{PATTERN_2_CODE}}
```

### {{PATTERN_3_NAME}}
```{{LANGUAGE_LC}}
{{PATTERN_3_CODE}}
```

### {{PATTERN_4_NAME}}
```{{LANGUAGE_LC}}
{{PATTERN_4_CODE}}
```

### {{PATTERN_5_NAME}}
```{{LANGUAGE_LC}}
{{PATTERN_5_CODE}}
```

## Error handling pattern
```{{LANGUAGE_LC}}
{{ERROR_PATTERN}}
```

## Data validation pattern
```{{LANGUAGE_LC}}
{{VALIDATION_PATTERN}}
```

## Never do
1. Implement a pattern from scratch without checking this library first
2. Use a different error handling style than the one shown above — consistency matters
3. Mix async styles (callbacks + promises + async/await) in the same file
4. Copy-paste patterns without adapting imports to the actual module paths
5. Add a new pattern to this library without also checking `conventions.md` for naming rules
