# Skill: Go Idioms

## When to read this
Read when writing or reviewing Go in this codebase.

## Error handling
```go
// Always check errors immediately — never use _
result, err := doThing()
if err != nil {
    return fmt.Errorf("doThing: %w", err)  // wrap with context
}

// Sentinel errors for expected failures
var ErrNotFound = errors.New("not found")

// Type-assert for structured errors
var notFound *NotFoundError
if errors.As(err, &notFound) { ... }
```

## Structs and interfaces
```go
// Accept interfaces, return structs
func NewService(repo Repository) *Service { ... }

// Keep interfaces small — one or two methods
type Repository interface {
    FindByID(ctx context.Context, id string) (*User, error)
}

// Use struct embedding for composition, not inheritance
type AdminUser struct {
    User
    Permissions []string
}
```

## Concurrency
```go
// Always pass context for cancellation
func FetchUser(ctx context.Context, id string) (*User, error) { ... }

// Use errgroup for concurrent work with error propagation
g, ctx := errgroup.WithContext(ctx)
g.Go(func() error { return doA(ctx) })
g.Go(func() error { return doB(ctx) })
if err := g.Wait(); err != nil { ... }
```

## Naming
- Exported: `PascalCase` — unexported: `camelCase`
- Interfaces: noun or `-er` suffix (`Reader`, `UserStore`)
- Error variables: `ErrXxx` — error types: `XxxError`
- Avoid stuttering: `user.UserID` → `user.ID`

## {{SETUP}}-specific patterns
{{GO_FRAMEWORK_PATTERNS}}

## Never do
1. Use `panic` for expected errors — reserve it for truly unrecoverable programmer errors
2. Shadow `err` with `:=` inside an `if` block — create a new variable name
3. Return `nil, nil` from a function that should return an error — always signal absence explicitly
4. Use `interface{}` / `any` when a concrete type or generic works
5. Ignore the `context.Context` parameter — always thread it through
