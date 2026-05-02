# Skill: Python Patterns

## When to read this
Read when writing or reviewing Python in this codebase.

## Type hints
```python
# Always annotate function signatures
def get_user(user_id: str) -> User | None: ...

# Use TypeAlias for complex types
type UserId = str

# Prefer dataclasses or Pydantic models over plain dicts for structured data
@dataclass
class Config:
    host: str
    port: int = 8080
```

## Error handling
```python
# Be specific — never catch bare Exception unless re-raising
try:
    result = do_thing()
except ValueError as e:
    raise HTTPException(status_code=400, detail=str(e)) from e

# Use contextlib.suppress only for truly ignorable errors
with contextlib.suppress(FileNotFoundError):
    cache.clear()
```

## Async patterns (if {{SETUP}} uses async)
```python
# Use asyncio.gather for independent coroutines
user, posts = await asyncio.gather(get_user(id), get_posts(id))

# Never mix sync blocking calls inside async functions
# ❌ time.sleep(1)  →  ✅ await asyncio.sleep(1)
```

## Imports
- Standard library → third-party → local (one blank line between each group)
- Use absolute imports; avoid relative imports beyond one level
- Import specific names, not modules, when used frequently: `from pathlib import Path`

## Collections
```python
# Prefer list/dict/set comprehensions over map/filter
squares = [x**2 for x in range(10) if x % 2 == 0]

# Use defaultdict / Counter for accumulation patterns
from collections import defaultdict
counts: defaultdict[str, int] = defaultdict(int)
```

## {{SETUP}}-specific patterns
{{PY_FRAMEWORK_PATTERNS}}

## Never do
1. Use mutable default arguments: `def fn(items=[])` — use `None` and assign inside
2. Catch `Exception` without re-raising or logging — silent failures are worse than crashes
3. Use `print()` for debugging in production code — use `logging`
4. Write `type: ignore` without a comment explaining why
5. Import `*` from any module — explicit imports only
