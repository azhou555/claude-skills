---
name: docker-and-containers
description: >-
  Non-obvious containerization pitfalls: PID 1 signal handling, readiness
  vs liveness probe misconfiguration, layer-cache invalidation from
  Dockerfile ordering, and running as root by default. Use when writing
  a Dockerfile, container entrypoint/shutdown logic, or k8s health-check
  config. Not for general Docker CLI/compose syntax questions.
---

# Docker & Containers

## PID 1 doesn't forward signals by default

**Wrong:** Running the app directly as the container's entrypoint (`CMD ["node", "server.js"]`) and expecting `SIGTERM` on `docker stop`/pod termination to trigger normal app shutdown.

**Right:** Either use an init system that forwards signals (`tini`, or Docker's `--init` flag), or make sure the app itself is running as PID 1 and explicitly handles `SIGTERM` — many language runtimes don't forward signals to child processes, and shells (`sh -c "..."`) as the entrypoint swallow them entirely.

**Why:** A process running as PID 1 that doesn't handle `SIGTERM` gets ignored by default, so the container sits until the orchestrator's grace period expires and force-kills it with `SIGKILL` — every deploy/restart takes the full grace-period timeout instead of shutting down promptly, and in-flight requests get hard-killed instead of finishing.

## Liveness probes that trigger restart loops under load

**Wrong:** A liveness probe with the same tight timeout/threshold as a readiness probe, checking something that gets slow under normal load (e.g. a full DB round-trip) rather than "is the process alive."

**Right:** Keep liveness checks cheap and about process health only (is the event loop/process responsive at all); let readiness checks — which control traffic routing, not restarts — be the ones that reflect dependency health, with more tolerant thresholds.

**Why:** A failed liveness check gets the container restarted. If the liveness check depends on something that's merely slow under load (not actually broken), the orchestrator restarts a healthy-but-busy container — which drops its in-flight work and adds a cold-start on top of the load it was already struggling with, turning a slowdown into an outage.

## Layer-cache invalidation from Dockerfile ordering

**Wrong:**
```
COPY . .
RUN npm install
```

**Right:**
```
COPY package.json package-lock.json ./
RUN npm install
COPY . .
```

**Why:** Docker caches each layer and invalidates everything after the first changed layer. Copying the full source before installing dependencies means the dependency-install layer's cache key changes on every source-code edit (not just dependency changes), so every build reinstalls all dependencies from scratch instead of reusing the cached layer — same output, dramatically slower builds.

## Running as root by default

**Wrong:** No `USER` directive in the Dockerfile, so the process runs as root inside the container.

**Right:** Create a non-root user and switch to it with `USER` before running the app.

**Why:** Container isolation is not a security boundary on its own — a container escape or a vulnerability in the app gives an attacker root inside the container by default, and root-in-container plus certain misconfigurations (mounted volumes, some escape vectors) can mean more privilege than intended outside the container too. There's no upside to root for a typical app process; it's the default nobody removes rather than a deliberate choice.
