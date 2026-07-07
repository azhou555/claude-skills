---
name: react-and-nextjs
description: >-
  Non-obvious React/Next.js footguns: Server/Client Component boundary
  mistakes, Next.js fetch caching defaults, hydration mismatches, and
  useEffect/useMemo misuse. Use when writing React components, Next.js
  App Router routes/data-fetching, or reviewing either for correctness.
  Not for general React syntax/JSX questions.
---

# React & Next.js

## Server/Client boundary

**Wrong:** Marking a component `"use client"` reflexively because it's easier than thinking about the boundary, or reaching for `useState`/`useEffect` inside what should be a Server Component.

**Right:** Keep components server-rendered by default; push `"use client"` down to the smallest leaf that actually needs interactivity/state/browser APIs, not up to the page or layout.

**Why:** Every `"use client"` boundary ships that component (and everything it imports) to the browser as JS and opts it out of server-only data access. Marking it at the top of the tree instead of the leaf silently converts the whole subtree back into a client-rendered SPA, defeating the reason to use the App Router at all — no error, just a bigger bundle and slower TTI.

## Next.js `fetch()` caching defaults

**Wrong:** Assuming `fetch()` in a Server Component behaves like a normal fetch — always hits the network — and being surprised when data looks stale after the underlying resource changed.

**Right:** Be explicit: `fetch(url, { cache: 'no-store' })` for per-request data, or `{ next: { revalidate: N } }` for time-based revalidation. Know which one you intended.

**Why:** The App Router caches `fetch()` calls indefinitely by default unless told otherwise. This isn't a crash or a visible error — it's a page that quietly keeps serving the response from the first request it ever made, which reads as "the backend isn't updating" when the backend is fine.

## Hydration mismatches from non-deterministic render

**Wrong:** Computing `Date.now()`, `Math.random()`, or locale-dependent formatting directly during render in a component that's server-rendered then hydrated.

**Right:** Compute the value after mount (`useEffect` + state, client-only), or pass it in as a prop from something stable, so server output and client's first render match exactly.

**Why:** The server renders once and the client re-renders that same output to "hydrate" it — if the value differs between the two (because time passed, or `Math.random()` ran twice), React detects a mismatch and either warns loudly or silently uses the wrong one, and the bug is intermittent because it depends on timing.

## `useEffect` for derived state instead of computing it

**Wrong:** `useEffect(() => setDerived(computeFromProps(props)), [props])` to keep a piece of state in sync with props/other state.

**Right:** Just compute it inline during render: `const derived = computeFromProps(props)`. No effect, no extra state, no render-then-re-render.

**Why:** An effect-based sync always causes an extra render (render with stale value → effect runs → setState → re-render with correct value) and is a common source of stale-closure bugs when the dependency array is incomplete. If the value can be computed from what you already have during render, there's no reason to route it through an effect.

## `useMemo`/`useCallback` without a consuming reason

**Wrong:** Wrapping a cheap computation in `useMemo`, or a callback in `useCallback`, by default "for performance," when the value's referential identity doesn't affect anything downstream (no memoized child depending on it, not in a dependency array that would cause a loop).

**Right:** Only memoize when the computation is actually expensive, or when the referential stability is consumed by something that checks it (a memoized child component's `React.memo`, or another hook's dependency array).

**Why:** `useMemo`/`useCallback` aren't free — they add a comparison and a cache slot every render. Applied where nothing checks referential identity, they cost more than the thing they're "optimizing" and add a dependency array that's one more place for a stale-closure bug to hide.
