---
name: node-runtime-pitfalls
description: >-
  Non-obvious Node.js runtime behavior: unhandled promise rejections
  crashing the process, blocking the event loop with sync work, and
  stream backpressure mismanagement. Use when writing Node.js server
  code that does async work, heavy sync computation, or stream
  piping/transformation. Not for general async/await syntax or basic
  Express routing questions.
---

# Node.js Runtime Pitfalls

## Unhandled promise rejections crash the process

**Wrong:** Firing off an async call without `.catch()` or a surrounding `try/catch`, assuming a failure there just fails silently or fails that one request, the way an uncaught exception in a callback used to.

**Right:** Every promise that isn't awaited inline needs an explicit `.catch()` (or the awaiting code needs try/catch), and there should be a top-level `process.on('unhandledRejection', ...)` as a last-resort log-and-decide, not a silent default.

**Why:** Since Node 15, an unhandled promise rejection terminates the entire process by default — not just the request that triggered it. Code that "worked" for years on an older Node version or with the old warn-only behavior can take the whole server down on a single unawaited failed promise after an upgrade.

## Blocking the event loop with synchronous work

**Wrong:** Sync operations on the request-handling path that take real time — `JSON.parse`/`JSON.stringify` on a large payload, `crypto` sync APIs, synchronous `fs` calls, a tight computational loop.

**Right:** Use async equivalents (`fs.promises`, async crypto APIs), move heavy CPU-bound work to a worker thread (`worker_threads`), or chunk/yield during long synchronous loops.

**Why:** Node is single-threaded for JS execution — one slow synchronous call blocks every other in-flight request on that process, not just the one that triggered it. This is invisible in a load test with one concurrent user and shows up as the entire service stalling under real traffic.

## Stream backpressure ignored

**Wrong:** Calling `writable.write(chunk)` in a loop without checking its return value, or piping a fast readable into a slow writable without letting the stream machinery pace it.

**Right:** Check `write()`'s boolean return value and pause until `'drain'` fires if it returns `false`, or just use `.pipe()`/`pipeline()` which handles backpressure automatically instead of manually pumping data.

**Why:** If the writable side is slower than the readable side and nothing respects backpressure, data queues up in memory unbounded — no error, just growing memory usage until the process runs out of heap, and it only shows up under sustained load or with large payloads.
