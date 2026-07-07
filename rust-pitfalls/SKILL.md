---
name: rust-pitfalls
description: >-
  Non-obvious Rust issues the compiler won't catch: blocking async
  executors, Send/Sync surprises across await points, unwrap() left in
  production paths, debug-vs-release overflow behavior, and lock
  contention from reflexive Arc<Mutex<T>>. Use when writing async Rust
  (tokio/async-std), code with unwrap()/expect(), or shared-state
  concurrency. Not for basic ownership/borrow-checker questions — the
  compiler already teaches those.
---

# Rust Pitfalls

The borrow checker catches memory-safety bugs. These are the class of bugs it doesn't — things that compile cleanly and misbehave at runtime.

## Blocking the async executor

**Wrong:** Calling sync, CPU-bound, or blocking I/O work directly inside an `async fn` — a heavy computation, `std::fs::read`, a sync mutex held across logic, `std::thread::sleep`.

**Right:** Move blocking work to `tokio::task::spawn_blocking` (or the equivalent in your runtime), and use async-native equivalents (`tokio::fs`, `tokio::time::sleep`) where available.

**Why:** An async runtime multiplexes many tasks onto a small thread pool. Blocking one of those threads doesn't just slow the blocking task — it stalls every other task scheduled on that thread, so a single slow synchronous call can silently freeze unrelated request handling. Nothing errors; latency for everything just spikes.

## `Send`/`Sync` surprises across `.await`

**Wrong:** Holding a `Rc<T>`, `RefCell<T>`, or non-`Send` trait object across an `.await` point inside a function that needs to be spawned onto a multi-threaded runtime, then being confused by a compiler error far from the actual cause, or reaching for `unsafe impl Send` to silence it.

**Right:** Use `Arc`/`Mutex` (or better, message passing) instead of `Rc`/`RefCell` for anything that lives across an await point in a spawned task, and treat a `Send` error as a real signal about the type, not an obstacle to force past with `unsafe`.

**Why:** The compiler error is correct but often appears at the `tokio::spawn` call site rather than at the actual `Rc`/`RefCell` usage, so it reads as confusing/unrelated. Silencing it with `unsafe impl Send` on a type that genuinely isn't thread-safe reintroduces the exact data race the type system was preventing — the crash shows up later, non-deterministically, far from the `unsafe` line.

## `unwrap()`/`expect()` outside prototype code

**Wrong:** Leaving `.unwrap()` on a `Result`/`Option` that came from user input, network response, file I/O, or any other source that fails in production, because it was fine while prototyping.

**Right:** Propagate with `?`, or handle explicitly, on any path reachable with real-world input. Reserve `.unwrap()`/`.expect("reason")` for invariants the code itself establishes (e.g. right after an explicit check that guarantees `Some`/`Ok`).

**Why:** `unwrap()` turns a recoverable error into an immediate process panic. In a server, that can take down the whole process (or the request, depending on the runtime) instead of returning an error response — the failure mode is categorically worse than the error it was avoiding handling.

## Debug-mode overflow panics vs release-mode silent wraparound

**Wrong:** Writing arithmetic on integers without considering overflow, and trusting "it panicked in debug so I'd know" as a safety net.

**Right:** For anywhere overflow is a real possibility (counters, sizes, arithmetic on external input), use `checked_add`/`checked_mul` etc. or `saturating_*`/`wrapping_*` explicitly, matching the behavior you actually want.

**Why:** Debug builds panic on integer overflow; release builds silently wrap by default. Code that "worked" throughout development because debug builds would have caught an overflow can ship a silent wraparound bug the moment it's built in release mode — the safety net that made it feel safe isn't present in production.

## `Arc<Mutex<T>>` reached for by default

**Wrong:** Sharing state between tasks by wrapping it in `Arc<Mutex<T>>` as the first instinct, then serializing every access through that one lock.

**Right:** Consider whether ownership can just be transferred instead — a channel (`mpsc`, `tokio::sync::mpsc`) handing data to a single task that owns it exclusively, avoiding a shared lock entirely.

**Why:** `Arc<Mutex<T>>` works, but every task now contends on one lock, and it's easy to end up holding it longer than intended (across an `.await`, for instance) which serializes work that didn't need to be serialized. A design where one task owns the data and others send it messages often removes the contention point altogether instead of just managing it.
