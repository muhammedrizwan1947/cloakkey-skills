# CloakKey Skills Registry

Pre-authored skill files for [CloakKey](https://github.com/rizwanmuhammed1947/cloak-k).

CloakKey fetches skills from this registry at project setup time. Skills are cached locally for 24 hours. If the registry is unreachable, CloakKey falls back to its bundled library, then to LLM generation.

## Structure

```
index.json              ← manifest — CloakKey reads this first
skills/
  core/                 ← every project gets these
  language/             ← per language (TypeScript, Python, Go, Rust)
  framework/            ← per framework (Next.js, FastAPI, Express, ...)
  data/                 ← per data layer (Postgres, MongoDB, Firebase, ...)
  testing/              ← per testing approach
  platform/             ← per platform (web, mobile, API, CLI)
  pain/                 ← per pain point (context loss, slow debug, ...)
```

## Skill file format

Every skill file uses `{{PLACEHOLDER}}` tokens that CloakKey fills at generation time from the project's interview answers:

| Token | Filled with |
|---|---|
| `{{LANGUAGE}}` | e.g. `JS/TS`, `Python`, `Go` |
| `{{SETUP}}` | e.g. `Next.js`, `FastAPI`, `Express` |
| `{{FILE_NAMING}}` | e.g. `kebab-case.ts` |
| `{{FILE_COUNT}}` | Actual source file count from project scan |
| `{{STRICTNESS_LABEL}}` | e.g. `Strict`, `Balanced` |
| `{{DEBUG_STEPS}}` | Framework-specific debug entry points |
| `{{SKIP_EXTRAS}}` | Language-specific skip rules |

## Adding a new skill

1. Create the `.md` file in the correct folder
2. Add an entry to `index.json`:
```json
"my-skill-slug": { "path": "skills/framework/my-skill.md", "tags": ["framework", "MyFramework"] }
```
3. Push — CloakKey picks it up on next project generation or `/sync`

## Placeholders reference

See `skills/core/conventions.md` for the full list of supported `{{PLACEHOLDER}}` tokens.
