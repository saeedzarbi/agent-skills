---
name: latency-architecture-review
description: Audit a backend or client codebase for latency and system-design problems (head-of-line blocking, extra round trips, fixed concurrency, unprioritised startup, local I/O waste, risky rollouts, unmeasured performance claims). Use when the user asks to review a project's performance, architecture, networking, sync, or startup path, or says "latency review" / "performance audit".
---

# Latency & architecture review

Lessons distilled from Telegram's late-2026 speed work (Rust MTProto engine, adaptive CDN downloads, launch-sync rewrite, HLS prioritisation, Loom renderer). Apply them as an evidence-based audit of THIS repository, not as generic advice.

## Ground rules

- Every finding must cite concrete code: `path:line` plus a short snippet. No finding without evidence.
- Separate **Confirmed** (visible in code) from **Suspected** (needs profiling to confirm). Never invent measurements.
- Prefer few high-impact findings over a long list of nitpicks.
- Do not modify code during the audit. Propose fixes; implement only if the user asks.

## Step 1 — Map the system (brief)

Identify language/framework, entry points, network clients/servers, queues/workers, DB and cache layers, startup/bootstrap path, sync/replication logic, and media/file transfer paths. Write a 5–10 line map before auditing.

## Step 2 — Audit checklist

For each area, look for the listed smells. Suggested search hints are starting points; adapt to the stack.

### 1. Head-of-line blocking / shared serial paths
Latency-sensitive work (control messages, updates, health checks, user-facing requests) sharing one queue, thread, event loop, lock, connection, or pool with bulk work (uploads, downloads, exports, batch jobs).
- Hints: single global executor/queue, `serial`, `Mutex`/`synchronized` around I/O, one shared HTTP/DB pool for everything, blocking calls on async event loops (`time.sleep`, sync DB drivers in async handlers), one Kafka consumer handling both urgent and bulk topics.
- Fix pattern: separate pools/sessions/queues per traffic class; bounded bulk concurrency; priority queues.

### 2. Avoidable round trips
- N+1 queries, sequential awaits that could be parallel or batched, chatty APIs, handshake/auth repeated per request, no connection reuse/keep-alive, retries that restart from scratch.
- Hints: queries inside loops, `await` inside `for`, new client per request, missing HTTP keep-alive / pooling, no `Idempotency-Key`, no resumable uploads.
- Fix pattern: batching, `gather`/`Promise.all` with limits, pipelining, connection reuse, idempotent retry with original request ID, resumable transfers.

### 3. Fixed or unbounded concurrency
- Hard-coded parallelism/chunk sizes regardless of network conditions; or unbounded fan-out that overloads downstream.
- Hints: constant worker counts, constant chunk/page sizes, `Promise.all` over unbounded arrays, no semaphore/rate limiter, retries without backoff+jitter.
- Fix pattern: adaptive window (start small, grow on observed throughput, shrink on errors/latency), adaptive chunk size, semaphores, exponential backoff with jitter, circuit breakers.

### 4. Unprioritised startup / reconnect / sync
- On boot or reconnect, everything fires at once and competes; critical-path data waits behind non-critical work.
- Hints: bootstrap functions that kick off many requests/jobs simultaneously; full resync instead of delta (`since`/cursor/version); cache warmers blocking readiness.
- Fix pattern: critical-first gate (fetch the delta/state the user needs first, alone), then a bounded refresh queue; delta sync with cursors; lazy loading.

### 5. Perceived latency vs throughput
- Optimising averages while the user-visible first result is slow.
- Hints: no streaming/pagination of first page, large payloads before first render, no prioritisation of the item the user is viewing, no early flush.
- Fix pattern: prioritise the foreground item, stream/paginate, measure time-to-first-byte/frame/interactive.

### 6. Local I/O, DB and cache waste
- Redundant reads, missing indexes, `SELECT *`, over-eager preloading, cache stampedes, unbounded in-memory caches.
- Hints: repeated identical queries per request, queries without indexed predicates, `COUNT(*)` where `EXISTS` suffices, missing TTL/size limits, no request coalescing.
- Fix pattern: indexes, `EXISTS`, projection, smaller preload windows, singleflight/request coalescing, bounded LRU.

### 7. Rollout safety for core changes
- Big rewrites of networking/sync/storage shipped without a kill switch.
- Hints: absence of feature flags around core paths, no metrics comparing old vs new path, no staged rollout config.
- Fix pattern: server-side flags, dual-path with fallback, staged rollout (one platform/cohort first), automatic rollback on SLO breach.

### 8. Targeted rewrite candidates (incl. security)
- Hot paths or parsers/crypto in memory-unsafe or slow code; untrusted-input parsers without bounds checks.
- Only recommend rewriting a component when there is evidence it is the bottleneck or a security risk; never recommend a full rewrite.

### 9. Measurement & claims
- Performance work without benchmarks, baselines, or percentiles.
- Hints: no latency histograms (p50/p95/p99), no tracing spans on critical paths, benchmarks without fixed scenario/environment, README claims like "10x faster" without method.
- Fix pattern: define scenarios, record baseline, report p50/p99 with environment; add tracing (e.g. OpenTelemetry) on critical paths.

## Step 3 — Report

Write the report to `docs/latency-review.md` (or show it in chat if the user prefers), in this format:

```
# Latency & architecture review — <repo> — <date>

## System map
<5–10 lines>

## Top findings (ranked by expected user-visible impact)
### [P0|P1|P2] <title> — <checklist area #>
- Evidence: `path:line` — <snippet/summary>
- Status: Confirmed | Suspected (needs profiling: <what to measure>)
- Why it hurts: <mechanism, one or two sentences>
- Fix: <concrete change>
- Effort: S | M | L   Risk: low | med | high   Rollout: <flag/staged?>

## Quick wins (≤ 1 day each)
## Measurements to add before optimising
## Areas checked with no issues found
```

Severity: **P0** blocks or noticeably delays user-facing paths under normal load; **P1** degrades under load or bad networks; **P2** hygiene/measurement gaps.

## Step 4 — Offer next steps

Offer to (a) implement the top quick wins behind a flag, (b) add benchmarks/tracing for suspected findings, or (c) deep-dive one area. Wait for the user's choice.
