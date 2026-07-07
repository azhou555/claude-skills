---
name: concurrency-and-consistency
description: >-
  Non-obvious correctness patterns for retries, distributed locks, and
  "at-least-once" delivery. Use when writing code that retries operations,
  deduplicates events/webhooks/jobs, acquires locks across processes, or
  claims to be "exactly-once." Do not trigger for basic single-process
  mutex/race-condition questions — models already know those.
---

# Concurrency & Consistency

Default instincts on these topics look reasonable and fail under replicas, restarts, or concurrent callers. Each entry: wrong instinct → what actually holds → why.

## Idempotency: dedup that survives a restart

**Wrong:** `if (seen.has(eventId)) return; seen.add(eventId)` — in-memory Set/Map.

**Right:** A dedup table with a UNIQUE/PK constraint on the event ID; insert-or-ignore, let the DB reject duplicates.

**Why:** In-memory dedup is per-process. It silently stops working the moment there's more than one replica, or the process restarts mid-stream. The failure is silent — no error, just double-processing — which is worse than a crash.

## Backoff: fixed delay vs jittered exponential

**Wrong:** `await sleep(1000); retry()` on every failure.

**Right:** `delay = min(cap, base * 2^attempt) * random(0.5, 1.0)` — exponential growth plus jitter.

**Why:** Fixed delay retries from every failed caller line up and hit the dependency at the same instant on the next tick — the thundering herd is self-inflicted by the retry logic, not the outage. Jitter desyncs them. The cap matters too: unbounded exponential growth turns a 5-second blip into a 10-minute retry gap.

## Distributed locks: TTL expiry mid-critical-section

**Wrong:** Acquire a lock with a TTL, do the work, release. Treat "I hold the lock" as a fact for the whole critical section.

**Right:** Either keep the critical section provably shorter than the TTL with margin, or use a lease that's renewed (heartbeated) while work is in progress, and have the work check "do I still hold the lease?" before any side effect that can't be undone.

**Why:** If the work runs longer than the TTL (GC pause, slow I/O, a retry inside the critical section), the lock expires, a second worker acquires it, and now two workers believe they're exclusive. The lock's existence is not a guarantee once you're past its TTL — treat expiry as "lock may already be gone," not "lock is definitely still mine."

## "Exactly-once" doesn't exist at the network layer

**Wrong:** Design a handler assuming the queue/webhook system's "exactly-once" guarantee means the handler runs once.

**Right:** Assume at-least-once delivery always. Make the handler's *effects* idempotent (via the dedup-table pattern above), not the delivery.

**Why:** Every "exactly-once" system is at-least-once delivery plus dedup somewhere in the stack — the guarantee is about not losing messages, not about calling your handler once. Relying on the platform's claim instead of your own idempotency key is the single most common source of double-charged payments and duplicate emails.
