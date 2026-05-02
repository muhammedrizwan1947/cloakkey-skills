# Skill: Database Migrations

## When to read this
Read before creating, running, or rolling back any database migration.

## Migration rules
- **Never edit a committed migration** — create a new one
- **One concern per migration** — don't combine schema change + data backfill in one file
- **Always write a rollback** — every `up` must have a `down`
- **Test rollback locally** before committing
- **Data migrations separate from schema migrations** — schema first, data second, in separate files

## {{SETUP}} migration commands
```bash
{{MIGRATION_COMMANDS}}
```

## Safe column operations
```sql
-- Adding a nullable column: safe, no lock
ALTER TABLE users ADD COLUMN phone TEXT;

-- Adding NOT NULL: needs a default or backfill first
ALTER TABLE users ADD COLUMN status TEXT NOT NULL DEFAULT 'active';

-- Renaming: use a two-step deploy (add new → backfill → remove old)
-- Step 1: add new column, write to both
-- Step 2: backfill old → new
-- Step 3: remove old column in separate deploy
```

## Index creation
```sql
-- Use CONCURRENTLY on Postgres to avoid table lock
CREATE INDEX CONCURRENTLY idx_users_email ON users(email);
```

## Checklist before running in production
- [ ] Migration tested on a copy of prod data
- [ ] Rollback tested
- [ ] No full table scan without index
- [ ] No `DROP TABLE` or `DROP COLUMN` without confirming data is migrated

## Never do
1. Edit a migration that has already been applied in any environment
2. Run migrations without a tested rollback path
3. Add a NOT NULL column without a default value or backfill step
4. Drop a column in the same migration that stops writing to it
5. Run `DROP TABLE` without first archiving or confirming the data is no longer needed
