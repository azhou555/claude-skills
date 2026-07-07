---
name: performance-pitfalls
description: >-
  Non-obvious performance traps that pass code review and pass tests at
  small N, then degrade in production: N+1 queries, cache stampede,
  wrong indexing signals, and complexity that only shows up at scale.
  Use when writing code that loops over a collection and queries/fetches
  per item, adds a cache in front of a slow read, or adds a DB index.
  Do not trigger for general algorithm complexity questions unrelated to
  a specific piece of code being written.
---

# Performance Pitfalls

Each of these is invisible in a 10-row test fixture and expensive in production. Spot the *shape*, not just the symptom.

## N+1: the loop-then-query shape

**Wrong:**
```
for (const order of orders) {
  order.customer = await db.customers.findById(order.customerId)
}
```

**Right:** Batch it — `const customers = await db.customers.findByIds(orders.map(o => o.customerId))`, then join in memory. Or use the ORM's eager-load/`include` for the relation.

**Why:** This shape is easy to write because it reads naturally ("for each order, get its customer") and is invisible with a 3-row test fixture — 3 extra queries feels free. At 10,000 orders it's 10,000 round trips. The tell is: a query or await *inside* a loop over a collection that came from another query.

## Cache stampede: check-then-set under concurrent misses

**Wrong:**
```
let v = cache.get(key)
if (!v) { v = await expensiveFetch(); cache.set(key, v) }
```

**Right:** Either a per-key lock/single-flight so only one caller computes a miss while others wait for that result, or stale-while-revalidate — serve the expired value while one background refresh runs.

**Why:** When a hot key expires, every concurrent request in that instant sees a miss simultaneously and all of them call `expensiveFetch()` at once — the cache made the load spike worse, not better, at exactly the moment (post-expiry) the backing store is least prepared for it. This is invisible in tests because tests rarely hit a cache with real concurrency.

## Indexing: infer from access pattern, not from "it's a foreign key"

**Wrong:** Add an index to every foreign key column reflexively, or add none and rely on the ORM's defaults.

**Right:** Index the columns that appear in `WHERE`/`JOIN`/`ORDER BY` for queries that run frequently or scan large tables; for composite filters, index in the order that matches the query's equality-then-range pattern. Skip indexing columns that are only ever written, never filtered/sorted on.

**Why:** An unused index isn't free — it slows every write and takes memory/disk. The wrong call in either direction (missing index → full table scan on a hot path; reflexive indexes everywhere → slow writes for no read benefit) both pass code review because nobody runs `EXPLAIN` on a PR. The signal to look for is the actual query shape, not the schema shape.

## Complexity that's fine at N=100

**Wrong:** Nested loops over the same collection (`for a of items: for b of items:`) to compare/dedupe/match pairs, tested against a 20-item fixture.

**Right:** Reach for a Set/Map keyed on the comparison field to make the inner lookup O(1), turning O(n²) into O(n), when the collection is not bounded to a small constant size.

**Why:** O(n²) code and O(n) code produce identical output and identical test results at every size a test suite typically uses. The divergence only shows up when real data — user-uploaded files, production row counts — is an order of magnitude bigger than any fixture. Grep for nested iteration over the *same* or *comparably-sized* collection as a review signal.
