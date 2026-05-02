# Skill: Codebase Map

## When to read this
Read before navigating the codebase to find a symbol, file, or module. Prevents blind file reads.

## How to find things without opening files
1. **Use the graph MCP first** — `select_context("what you need")` returns relevant files ranked by structural importance
2. **Symbol search** — `search_symbols("ClassName")` finds any function or class with file + line
3. **Impact check** — `blast_radius("src/auth.ts")` shows what breaks if you change a file
4. **Dependency chain** — `find_dependents("src/utils/db.ts")` shows what imports a file

## Project structure
```
{{DIR_TREE}}
```

## Key entry points
{{ENTRY_POINTS}}

## Naming conventions
- **Files**: {{FILE_NAMING}}
- **Components/Classes**: {{CLASS_NAMING}}
- **Functions**: {{FN_NAMING}}
- **Constants**: {{CONST_NAMING}}

## Where things live
| Concern | Location |
|---------|----------|
| {{CONCERN_1}} | `{{PATH_1}}` |
| {{CONCERN_2}} | `{{PATH_2}}` |
| {{CONCERN_3}} | `{{PATH_3}}` |
| {{CONCERN_4}} | `{{PATH_4}}` |
| {{CONCERN_5}} | `{{PATH_5}}` |

## Never do
1. Open files one by one to find a symbol — use `search_symbols` or `select_context` first
2. Assume a file's location based on its name — check the map above
3. Read entire directories to understand structure — read this skill instead
4. Duplicate code before checking if it already exists in `pattern-library.md`
5. Create files without checking `placement-guide.md` for where they belong
