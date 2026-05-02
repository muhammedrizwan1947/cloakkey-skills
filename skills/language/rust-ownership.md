# Skill: Rust Ownership

## When to read this
Read when writing Rust, hitting borrow checker errors, or designing data structures.

## Ownership rules in practice
```rust
// Clone only when you actually need two owners
let s2 = s1.clone();  // justified: two independent owners needed

// Borrow instead of move when the caller still needs the value
fn process(data: &[u8]) -> usize { data.len() }  // no ownership transfer needed

// Use lifetimes only when the compiler can't infer them
fn first_word<'a>(s: &'a str) -> &'a str { ... }
```

## Error handling
```rust
// Use thiserror for library errors, anyhow for application errors
#[derive(Debug, thiserror::Error)]
enum AppError {
    #[error("not found: {0}")]
    NotFound(String),
    #[error(transparent)]
    Io(#[from] std::io::Error),
}

// Propagate with ?
fn read_config(path: &Path) -> Result<Config, AppError> {
    let text = std::fs::read_to_string(path)?;
    Ok(toml::from_str(&text)?)
}
```

## Common patterns
```rust
// Builder pattern for complex structs
let client = Client::builder()
    .timeout(Duration::from_secs(30))
    .build()?;

// Newtype pattern for type-safe IDs
struct UserId(String);

// Use Arc<Mutex<T>> for shared mutable state across threads
let state = Arc::new(Mutex::new(AppState::default()));
```

## Async (Tokio)
```rust
// Spawn independent tasks
let handle = tokio::spawn(async move { do_thing(data).await });

// Join concurrent futures
let (a, b) = tokio::join!(fetch_a(), fetch_b());
```

## Never do
1. Use `unwrap()` in production code — use `?` or handle the error explicitly
2. Use `clone()` to silence borrow checker errors without understanding the root cause
3. Use `unsafe` without a `// SAFETY:` comment explaining the invariant upheld
4. Hold a `Mutex` guard across an `.await` — deadlock risk
5. Return `Box<dyn Error>` from public API functions — use a concrete error type
