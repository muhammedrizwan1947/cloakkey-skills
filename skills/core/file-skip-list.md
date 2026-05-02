# Skill: File Skip List

## When to read this
Read before opening any file to confirm it is not generated, vendored, compiled, or sensitive output.

## Always skip
- `node_modules/` — vendored deps, never source
- `.git/` — version control internals
- `dist/`, `build/`, `out/`, `.next/`, `.nuxt/` — compiled output
- `*.lock` — `package-lock.json`, `yarn.lock`, `pnpm-lock.yaml`, `Cargo.lock`, `go.sum`
- `*.log`, `*.logs/` — runtime output
- `.env`, `.env.*` — secrets; reference env var names from docs only
- `*.map` — source maps
- `coverage/`, `.nyc_output/`, `htmlcov/` — test coverage reports
- `*.min.js`, `*.min.css` — minified assets
- `__pycache__/`, `*.pyc`, `*.pyo`, `.pytest_cache/`, `*.egg-info/` — Python artifacts
- `.dart_tool/`, `*.g.dart`, `*.freezed.dart`, `*.mocks.dart` — Dart generated
- `vendor/` — Go vendored deps
- `target/` — Rust/Java build output
- `.turbo/`, `.cache/` — build caches
- `*.d.ts.map` — TypeScript declaration maps

## Stack-specific additions
### {{LANGUAGE}} / {{SETUP}}
{{SKIP_EXTRAS}}

## Quick reference
```
# Before opening a file, check:
# 1. Is it in node_modules/, dist/, build/, .next/?  → skip
# 2. Does it end in .lock, .log, .map, .min.js?      → skip
# 3. Is it *.g.dart, *.pyc, *.d.ts.map?              → skip
# 4. Is it .env or .env.*?                            → skip, use env var name only
```

## Never do
1. Open `node_modules/` to understand a library — read its types or official docs instead
2. Edit any `*.lock` file directly — use the package manager
3. Modify `dist/` or `build/` output — edit source and rebuild
4. Read `.env` or `.env.*` contents — reference the documented env var name only
5. Treat `*.g.dart` / `*.freezed.dart` / `*.pb.go` as editable source — regenerate with the appropriate tool
