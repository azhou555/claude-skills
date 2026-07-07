---
name: sql-and-migrations
description: >-
  Non-obvious SQL/database pitfalls: table-locking migrations, transaction
  isolation surprises, unsafe migration reversibility, and connection pool
  exhaustion. Use when writing a schema migration, a multi-step read-then-write
  DB operation, or database connection/pool setup. Not for basic SQL syntax
  or query-writing questions.
---

# SQL & Migrations

## Locking a large table with a naive column addition

**Wrong:** `ALTER TABLE big_table ADD COLUMN status TEXT NOT NULL DEFAULT 'pending'` shipped directly against a table with real production volume.

**Right:** Add the column nullable with no default, backfill existing rows in batches, then add the `NOT NULL` constraint (and default, if needed) once backfilled. Check your specific engine/version — some now optimize the plain-default case, but batch-backfill is safe everywhere.

**Why:** On many engines/versions, adding a `NOT NULL` column with a default rewrites every existing row to populate it, holding a lock on the table for the duration. On a large, actively-written table, that's an outage-length lock, not a fast schema change — and it looks identical to a trivial migration in the migration file.

## Transaction isolation: "read then act" isn't atomic by default

**Wrong:** `SELECT balance FROM accounts WHERE id = ?` followed by application code that checks the value and issues a separate `UPDATE`, assuming nothing else touches that row in between.

**Right:** Do the check-and-update in one statement (`UPDATE ... WHERE balance >= amount`), or wrap the read and write in an explicit transaction with a lock (`SELECT ... FOR UPDATE`) that actually prevents a concurrent modification.

**Why:** The default isolation level on most databases (`READ COMMITTED`) still allows another transaction to modify the row between your read and your write — the read doesn't hold a lock. Code that "checks then acts" without an explicit lock or atomic statement has a race condition that won't show up in testing because tests rarely have real concurrent writers.

## Migration reversibility

**Wrong:** A migration that drops a column, drops a table, or narrows a type, with a "down" migration that just recreates the empty structure — treating reversibility as a formality rather than actually restoring data.

**Right:** For destructive changes, use an expand/contract pattern across multiple deploys: add the new structure alongside the old, migrate reads/writes over, then drop the old structure in a later, separate migration once nothing depends on it.

**Why:** A "down" migration that doesn't restore dropped data isn't actually reversible — running it after the forward migration has been live for any time destroys real data, not just schema. Expand/contract means every individual deploy is safe to roll back without data loss, because the old and new structures coexist during the transition.

## Connection pool exhaustion

**Wrong:** Not releasing a connection back to the pool on an error path (an exception thrown between acquiring and releasing), or sizing the pool without relating it to actual concurrent request volume.

**Right:** Release connections in a `finally`/equivalent guaranteed-cleanup path regardless of success or failure, and size the pool based on expected concurrent DB-bound operations, not a default left untouched.

**Why:** A connection leaked on an error path doesn't fail loudly — the pool just has one fewer usable connection, indefinitely. Under sustained errors, the pool fills with unreleased connections until every new request blocks waiting for one that never comes back, and the resulting outage looks like "the database is down" when the database is fine.
