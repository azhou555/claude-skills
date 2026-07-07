---
name: resilient-integrations
description: >-
  Non-obvious patterns for calling external APIs and receiving webhooks:
  what to retry, pagination correctness, and write-endpoint idempotency.
  Use when writing HTTP client retry logic, consuming a paginated API,
  verifying/handling incoming webhooks, or designing a POST/write endpoint
  that a caller might retry. Do not trigger for basic fetch/HTTP client setup.
---

# Resilient Integrations

## Retry only what's actually retryable

**Wrong:** `catch (e) { retry() }` — retry on any exception.

**Right:** Retry on 429, 502/503/504, and connection-level failures. Do not retry 400/401/403/404/409/422 — those will fail identically every time and just burn the retry budget while masking the real error.

**Why:** A blanket retry on a 400 (bad request) or 422 (validation error) can't succeed — the request is wrong, not the network. Retrying it delays the error surfacing to the caller and, combined with backoff, can turn an instant 400 into a multi-second hang before the same 400 finally surfaces.

## Retry storms vs circuit breaking

**Wrong:** Every caller independently retries with its own backoff when a downstream dependency is down.

**Right:** Track failure rate per dependency; once it crosses a threshold, fail fast (open the circuit) for a cooldown window instead of letting every caller retry into a dead service.

**Why:** Backoff+jitter (see [[concurrency-and-consistency]]) helps one caller be polite. It doesn't stop N callers from collectively hammering a struggling dependency during its recovery window — each one backing off independently still adds up to sustained load exactly when the dependency can least take it.

## Webhook verification: timing-safe compare, and a replay window

**Wrong:** `if (computedSignature === headerSignature)` and no timestamp check.

**Right:** Constant-time comparison (`crypto.timingSafeEqual` or equivalent), and reject requests whose signed timestamp is older than a few minutes.

**Why:** `===` on secrets leaks timing information byte-by-byte to an attacker who can send enough requests. Without a timestamp/replay check, a captured valid webhook payload (e.g. from a proxy log or MITM) can be replayed indefinitely — signature verification alone doesn't stop replay, only forgery.

## Pagination: cursor vs offset under concurrent writes

**Wrong:** `?offset=100&limit=50` for paginating through a live, mutable table.

**Right:** Cursor/keyset pagination — `?after=<last_seen_id>&limit=50`, ordered by a stable, indexed column (e.g. id or created_at+id tiebreak).

**Why:** Offset pagination re-evaluates "skip N rows" against the table's *current* state on every page fetch. If rows are inserted or deleted between page 1 and page 2, offset silently skips or duplicates rows — no error, just wrong data. Cursor pagination anchors to a value, not a position, so it's stable under concurrent writes.

## Idempotency keys on write endpoints

**Wrong:** A POST /charge endpoint that just processes whatever it receives; client retries on timeout create a second charge.

**Right:** Require an `Idempotency-Key` header from the caller; store (key → result) and return the stored result on a repeat key instead of reprocessing.

**Why:** A client can't tell the difference between "request failed" and "request succeeded but the response was lost" — a timeout looks identical either way. Without an idempotency key, the only safe client behavior is to never retry writes, which pushes silent data loss onto the caller instead. This is the same idempotency principle as [[concurrency-and-consistency]], applied at the API boundary instead of inside a single service.
