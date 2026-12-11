---
name: backend-architecture-review
description: Audit a backend codebase for system-design, data-consistency, and reliability problems - module boundaries and coupling, transactions and idempotency, dual writes without a transactional outbox, missing timeouts and unsafe retries, graceful shutdown, zero-downtime database migrations, job/queue and distributed-lock pitfalls, and observability gaps. Use when the user asks for a "backend design review", "architecture review", "reliability review", "consistency audit", "migration safety check", or "production readiness review".
---

# Backend architecture & reliability review

Evidence-based design and reliability audit of THIS repository. Focus on defects that cause data corruption, duplicate side effects, outages during deploys, cascading failures, and slow incident response. Do not apply patterns (microservices, CQRS, event sourcing) as goals in themselves; recommend them only when the code shows the problem they solve.

## Ground rules

- Every finding must cite concrete code: `path:line` plus a short snippet. No finding without evidence.
- Separate **Confirmed** (visible in code/config) from **Needs load/production verification** (depends on traffic, table sizes, database version, infrastructure, or runtime behaviour). Say what to measure or test. Never invent latency, throughput, or table-size numbers.
- Describe failure modes concretely: what fails, what the system does next, and what the user or data ends up looking like.
- Prefer few high-impact findings over a long list of nitpicks. Do not recommend a rewrite or re-architecture unless there is evidence the current design cannot be fixed incrementally.
- Do not modify code during the audit. Propose fixes; implement only after the user confirms.

## Step 1 - Map the system (brief)

Identify language/framework, deployable units and how they communicate (HTTP, gRPC, queues, shared DB), data stores and their owners, background workers and schedulers, external dependencies, deployment model (replicas, autoscaling, rolling updates, Kubernetes probes), migration tooling, and the logging/metrics/tracing stack. Write a 5-10 line map, including which flows move money or critical state, before auditing.

## Step 2 - Audit checklist

Suggested search hints are starting points; adapt to the stack.

### 1. Module and domain boundaries
- Tight coupling and layering violations: controllers containing business rules or SQL; domain code importing framework/transport types; one module reaching into another's tables or private internals.
- Circular dependencies between packages/modules; "god" services or utility classes that everything imports; shared mutable state (module-level singletons, global caches, static fields) used from concurrent requests.
- Leaky abstractions: ORM entities returned from the API layer, database schema shared across services, persistence details (IDs, enums) leaking into public contracts.
- Hints: files with very high fan-in/fan-out, `utils`/`common`/`helpers` growing unbounded, import cycles reported by the build or linters, cross-module direct DB access.
- Fix pattern: explicit module APIs, dependency inversion at I/O boundaries, ownership of tables by exactly one module/service, immutable or request-scoped state.

### 2. Transactions, consistency and idempotency
- Multi-step writes without a transaction (create order, then payment, then stock update) or with a transaction scope that does not cover all steps; transactions held open across network calls.
- Dual writes: updating the database and publishing to a broker/HTTP in the same code path with no transactional outbox, change-data-capture, or reconciliation - the process can crash between the two.
- Non-idempotent side effects: payments, emails/SMS, webhooks, and message consumers that re-run on retry or redelivery and duplicate effects; no idempotency key or deduplication table; handlers that assume exactly-once delivery.
- Missing database guarantees: no unique constraints for natural keys/idempotency keys, check-then-insert races, read-modify-write without locking or conditional updates, missing foreign keys or state constraints, inconsistent isolation assumptions.
- Hints: `save()` followed by `publish()`/`send()`, `try/except` that swallows a failure after a partial write, `SELECT` then `INSERT` for uniqueness, `@Transactional` missing or self-invoked (Spring proxy bypass), nested transaction misuse, retries wrapped around non-idempotent calls.
- Fix pattern: single local transaction per aggregate; transactional outbox with a relay and consumer-side deduplication; idempotency keys with unique constraints; compensating actions (sagas) only for genuinely distributed steps.

### 3. Resilience and failure modes
- Missing timeouts on HTTP clients, DB connections/queries, RPC calls, and lock acquisition (the default is often infinite or very long); no overall request deadline propagated downstream.
- Retries without exponential backoff and jitter; retrying non-idempotent operations; retry at every layer multiplying load (retry storms); no retry budget.
- No circuit breaker or bulkhead isolation around slow dependencies; one slow downstream consuming the shared thread/connection pool of the whole service.
- Unbounded resources: unbounded queues, channels, in-memory buffers, goroutines/threads/promises per request, caches without eviction or size limits, loading whole result sets or files into memory.
- Missing graceful shutdown: no `SIGTERM` handler, no draining of in-flight requests and consumers, workers acknowledging messages before processing is complete (or never acknowledging), connections not closed; readiness not turned off before shutdown.
- No fallback or degradation strategy for non-critical dependencies (recommendations, analytics) so they can take down critical paths.
- Hints: `http.Client{}` / `requests.get(url)` / `fetch` without timeout, `for { go ... }`, `unbounded` channels or queues, `retry(` helpers without backoff, `process.on('SIGTERM')`/`signal.Notify`/`@PreDestroy` absence.
- Fix pattern: explicit timeouts and deadlines everywhere, bounded pools and queues with backpressure/load shedding, capped exponential backoff with jitter on idempotent calls only, circuit breakers and bulkheads for critical dependencies, proper drain on shutdown.

### 4. Database schema and zero-downtime migrations
- Lock-heavy or rewriting DDL on large tables: `ADD COLUMN ... DEFAULT` or `NOT NULL` on older PostgreSQL versions (pre-11) or MySQL engines that rewrite the table, column type changes, `ALTER TABLE` without lock/statement timeouts, adding foreign keys or check constraints without `NOT VALID` then `VALIDATE`.
- Index creation without `CONCURRENTLY` (PostgreSQL) or online DDL options (MySQL); long-running data backfills inside the same migration transaction.
- Breaking rollouts: dropping or renaming columns/tables still read by running pods during a rolling deploy; migrations that must run before or after code deploy with no expand/contract (parallel change) sequence; no rollback path.
- Query and index design: N+1 queries, missing composite indexes matching `WHERE`/`ORDER BY` patterns, `SELECT *` on wide tables, `OFFSET` on large tables, unbounded queries, missing foreign-key indexes, hot rows or counters updated by every request.
- Hints: migration directories (`db/migrate`, `alembic`, `flyway`, `liquibase`, `prisma/migrations`), `CREATE INDEX` without `CONCURRENTLY`, ORM queries in loops, `.all()` without limits.
- Fix pattern: expand -> migrate/backfill in batches -> contract across separate deploys; `lock_timeout`/`statement_timeout` on migrations; concurrent/online index builds; indexes derived from real access patterns (verify with `EXPLAIN`).

### 5. Concurrency and background jobs
- Distributed lock pitfalls: locks without expiry (stuck forever) or with expiry shorter than the job (two holders); no fencing token; `SETNX` without owner check on release; assuming Redis locks are a correctness guarantee for money-critical work.
- Scheduled jobs running on every replica (duplicate cron execution) with no leader election, advisory lock, or unique-job guard.
- Queue handling: poison-pill messages retried forever with no max attempts or dead-letter queue (DLQ); missing visibility timeout/ack deadline tuned to job duration; no ordering assumptions documented; consumers that are not idempotent; no per-message timeout; no backpressure from slow consumers.
- Long-running work in request threads instead of a job; jobs without progress persistence, so a restart redoes everything.
- Hints: `cron`, `@Scheduled`, `node-cron`, `setInterval` in the app process, `SETNX`/`redlock`, `maxReceiveCount`, `visibilityTimeout`, `nack`/`requeue=true` loops.
- Fix pattern: single-run guarantees via DB advisory lock or leader election, bounded retries with DLQ and alerting, lease renewal and fencing tokens, idempotent handlers.

### 6. Observability and operability
- Unstructured or inconsistent logs (string concatenation, no levels, no JSON/key-value), missing correlation/trace IDs propagated across HTTP, queue, and job boundaries, logging of secrets/PII.
- No separation of liveness (`/healthz`) from readiness (`/readyz`); readiness that ignores dependencies, or liveness that checks dependencies and causes restart storms during a dependency outage; no startup probe for slow boots.
- Missing SLI metrics: request rate, error rate, latency histograms (p50/p95/p99), saturation (pool usage, queue depth, consumer lag, goroutine/thread counts), and dependency-call metrics; no tracing on critical paths (OpenTelemetry).
- Errors swallowed or logged without context; no alertable signal for failed jobs, DLQ growth, or outbox lag; configuration that cannot be inspected safely at runtime; no documented runbook hooks for the critical flows.
- Hints: `console.log`/`print` in production paths, missing middleware for request IDs, no `/metrics`, health endpoint returning a constant `200`.
- Fix pattern: structured logging with request and trace IDs, RED/USE metrics, separate liveness/readiness/startup probes, alerts on SLO burn and queue/outbox lag.

## Step 3 - Report

Write the report to `docs/backend-architecture-review.md` (or show it in chat if the user prefers), in this format:

```
# Backend architecture & reliability review - <repo> - <date>

## System map
<5-10 lines>

## Top findings (ranked by blast radius and likelihood)
### [P0|P1|P2] <title> - <checklist area #>
- Evidence: `path:line` - <snippet/summary>
- Status: Confirmed | Needs load/production verification (<what to measure or test>)
- Failure mode: <what breaks, what the system and the data look like afterwards>
- Fix: <concrete change, with a short code/SQL sketch where helpful>
- Effort: S | M | L   Risk: low | med | high   Rollout: <flag/staged/expand-contract?>

## Quick wins (<= 1 day each)
## Verification to run before changing anything
<load tests, EXPLAIN plans, chaos/failure drills, migration dry-runs on production-sized data>
## Areas checked with no issues found
```

Severity: **P0** - can corrupt or lose data, double-charge/duplicate critical side effects, or cause outages during normal operations or deploys; **P1** - degrades or cascades under load or partial failure, or makes incidents hard to diagnose; **P2** - maintainability, boundary hygiene, and observability polish.

## Step 4 - Offer next steps

Offer to (a) implement the top P0/P1 fixes behind flags or in expand/contract steps, (b) add an outbox/idempotency layer to the highest-risk flow, (c) write timeouts/retry/shutdown defaults as a shared library, or (d) deep-dive one area (for example migrations or the job system). Wait for the user's choice.
