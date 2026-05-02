# Skill: TypeScript Patterns

## When to read this
Read when writing or reviewing TypeScript in this codebase.

## Type system rules
- Prefer `interface` for object shapes that may be extended; `type` for unions, intersections, and aliases
- Never use `any` — use `unknown` and narrow, or model the type properly
- Use `satisfies` operator to validate without widening: `const cfg = { ... } satisfies Config`
- Prefer `readonly` arrays and properties for data that shouldn't mutate
- Use `as const` for literal tuples and enums: `const ROLES = ['admin', 'user'] as const`

## Null handling
```typescript
// Prefer nullish coalescing over ||
const val = input ?? defaultValue

// Prefer optional chaining over manual checks
const name = user?.profile?.displayName

// Narrow unknown errors in catch
catch (err) {
  const message = err instanceof Error ? err.message : String(err)
}
```

## Async patterns
```typescript
// Always type the return of async functions
async function fetchUser(id: string): Promise<User> { ... }

// Prefer Promise.all for independent async work
const [user, posts] = await Promise.all([getUser(id), getPosts(id)])
```

## Generic constraints
```typescript
// Constrain generics to what you actually use
function pick<T, K extends keyof T>(obj: T, keys: K[]): Pick<T, K> { ... }
```

## Import / export
- Use named exports by default; default exports only for page/route components
- Barrel files (`index.ts`) only at module boundaries, not inside feature folders
- Import types with `import type` to avoid runtime cost

## {{SETUP}}-specific TypeScript patterns
{{TS_FRAMEWORK_PATTERNS}}

## Never do
1. Use `// @ts-ignore` — fix the type or use `// @ts-expect-error` with a comment
2. Cast with `as` to silence an error without understanding why the types don't match
3. Use `object` or `{}` as a type — they accept almost anything
4. Write `Promise<any>` return types on async functions
5. Mix `.js` imports with `.ts` imports in the same module
