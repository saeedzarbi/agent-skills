---
name: api-contract-design-review
description: Audit the design of a backend API contract and its integrations (REST, GraphQL, gRPC, webhooks) - resource modeling and HTTP semantics, idempotency keys and optimistic concurrency, pagination and payload limits, error contracts (RFC 9457 Problem Details), versioning and backward compatibility, schema drift versus OpenAPI/Protobuf, webhook signing/replay protection/retries, and rate-limit ergonomics. Use when the user asks for an "API design review", "API contract review", "REST review", "webhook design review", "breaking change check", or is preparing an API for external consumers.
---

# API contract & integration design review

Evidence-based review of the contract THIS repository exposes (and consumes) to clients and partners. The goal is an API that is predictable, safe to retry, evolvable without breaking consumers, and operable. This skill covers design and compatibility; use `api-security-audit` for vulnerability hunting.

## Ground rules

- Every finding must cite concrete code or schema: `path:line` plus a short snippet (route, handler, OpenAPI/Protobuf/GraphQL schema, serializer). No finding without evidence.
- Separate **Confirmed** (visible in code/schema) from **Needs verification** (e.g. behaviour of a gateway, real client usage, production traffic, partner expectations). Never claim a change is "breaking" for clients you cannot see without saying which consumers must be checked.
- Judge consistency against the API's own conventions first, then against standards (HTTP semantics RFC 9110, Problem Details RFC 9457, `Idempotency-Key` and `RateLimit` header drafts/RFCs as currently published). Do not enforce a style preference as a defect.
- Prefer few high-impact findings over bikeshedding about naming.
- Do not modify code during the review. Propose changes; implement only after the user confirms.

## Step 1 - Map the contract (brief)

Identify API styles (REST, GraphQL, gRPC, async/webhooks), where contracts are defined (OpenAPI files, `.proto`, GraphQL SDL, code-first annotations), whether specs are generated or hand-written, versioning scheme, authentication scheme as it affects the contract, clients (first-party, partners, public), and outbound webhooks or callbacks. Write a 5-10 line map, including which endpoints mutate money or critical state, before auditing.

## Step 2 - Audit checklist

Suggested search hints are starting points; adapt to the stack.

### 1. Resource modeling, HTTP semantics and status codes
- Unsafe operations behind `GET` (state changes, side effects on reads); `POST` used for idempotent updates without a reason; `PUT`/`PATCH` semantics mixed up (partial update via `PUT`); `DELETE` that is not idempotent.
- Status codes: `200 OK` with an error body (`{"success": false}`), `500` for client mistakes, `400` for everything, `404` vs `403` used inconsistently, missing `201` + `Location` on creation, `204` with a body, `202 Accepted` missing for async work.
- Inconsistent envelopes and naming: some endpoints wrap in `{data: ...}` and others do not; mixed `snake_case`/`camelCase`; mixed date/time formats (use RFC 3339/ISO 8601 UTC); money as floats instead of integer minor units or decimal strings with an explicit currency; IDs that change type across endpoints; nullable vs absent semantics undefined.
- Resource design: verbs in paths (`/getUser`, `/doPayment`) where a resource or sub-resource fits; unstable or internal IDs exposed; deeply nested routes; action endpoints that should be modeled as state transitions with a documented state machine.
- GraphQL/gRPC equivalents: mutations returning only booleans, mutations doing multiple unrelated things, nullable-everything schemas, gRPC status codes misused (`UNKNOWN`/`INTERNAL` for validation failures), use of `google.protobuf.Any` hiding the contract.
- Hints: route tables, `res.status(200).json({ error`, `return Response(..., status=200)` with error payloads, `@GetMapping` methods writing to the DB.
- Fix pattern: correct method and status semantics, one response envelope convention, one casing convention, RFC 3339 timestamps, integer minor units for money.

### 2. Idempotency and concurrency control
- Mutating endpoints that create resources or trigger side effects (payments, transfers, orders, emails, provisioning) without an `Idempotency-Key` (or equivalent natural-key dedupe), so client/network retries create duplicates.
- Idempotency implementations that are incomplete: key not scoped per client/user, no request-fingerprint check (same key with different body must be rejected), results not stored for replay, no expiry policy, key check not backed by a unique constraint, concurrent first requests both executing.
- Lost updates: read-modify-write endpoints with no optimistic concurrency - no `ETag` + `If-Match` (return `412 Precondition Failed`, or `428` when a precondition is required), no `version`/`updated_at` check; last-write-wins on shared resources.
- Long-running operations modeled as synchronous calls that hit gateway timeouts, with no operation resource or `202` + status endpoint.
- Hints: `POST /payments|orders|transfers` handlers, absent `Idempotency-Key`/`If-Match` reads, `UPDATE ... WHERE id = ?` without a version predicate.
- Fix pattern: scoped idempotency keys backed by a unique constraint and stored responses; `ETag`/`If-Match` or integer version fields; asynchronous operation resources for long tasks.

### 3. Pagination, filtering and payload hygiene
- List endpoints with no pagination or no maximum page size; `limit` accepted without an upper bound; unbounded `include`/`expand`/`fields` parameters; unbounded batch requests.
- Offset/limit pagination on large or frequently mutating collections (duplicates/skips and slow deep pages) where cursor/keyset pagination is appropriate; cursors that are not opaque or not stable under the sort order; no deterministic tie-breaker in sorting.
- Missing total/next/previous links or cursors; inconsistent pagination parameter names across endpoints; filters and sort keys not allow-listed (and unindexed).
- Over-fetching and under-fetching: responses always returning large nested objects; clients forced into many round trips (N+1 at the API level); GraphQL without depth/complexity limits or pagination on lists (`first`/`after` connections preferred).
- Input hygiene as a contract matter: no maximum lengths, array sizes, or body sizes documented and enforced; undocumented fields silently ignored (typos succeed silently) or silently accepted; unclear `null` vs missing in `PATCH` (consider JSON Merge Patch or JSON Patch with documented semantics).
- Fix pattern: default and maximum page sizes enforced server-side, keyset cursors, field selection or sparse fieldsets where useful, documented limits with explicit `400`/`413`/`422` responses.

### 4. Error contracts and validation
- No single error format; clients must parse free text. Prefer RFC 9457 Problem Details (`application/problem+json` with `type`, `title`, `status`, `detail`, `instance`, plus extension members such as stable machine-readable `code` and field-level `errors`).
- Error `code` values missing, unstable, or equal to the English message; message text changing between releases and breaking clients that match on it; localisation mixed into machine fields.
- Validation errors that report only the first problem, omit the offending field/pointer, or use a different shape per endpoint; `500` returned on bad input.
- Error responses that leak internals: stack traces, SQL fragments, class names, file paths, internal hostnames, upstream error bodies, or whether an account exists (see `api-security-audit` for the security impact).
- No correlation/request ID in error responses and logs; no documented retryability signal (which errors are safe to retry).
- Hints: global exception handler, `except Exception as e: return str(e)`, `res.status(500).send(err.stack)`, `@ControllerAdvice`, gRPC interceptors mapping errors.
- Fix pattern: one central error mapper, Problem Details, stable error code catalogue in the spec, request ID in every error, generic messages for server faults.

### 5. Versioning and backward compatibility
- Breaking changes visible in the diff or schema history: removed or renamed fields, changed types or formats, tightened validation, new required request fields, changed enum semantics, changed default sort/page size, changed status codes or error shapes, reused or renumbered Protobuf field tags, removed enum values.
- Enum handling: clients forced to handle only known enum values; no documented policy for adding new values (unknown-value tolerance); Protobuf enums without a safe `UNSPECIFIED = 0` default.
- No versioning strategy (URI, header, media type, or GraphQL schema evolution with `@deprecated`) or no deprecation process: missing `Deprecation` and `Sunset` headers (and `Link` to migration docs), no changelog, no usage telemetry by version/client to decide when to remove.
- Schema drift: OpenAPI/Protobuf/GraphQL schema that does not match the implementation (undocumented fields, wrong required/optional flags, wrong status codes), hand-maintained specs with no CI validation; generated clients that would break.
- No contract tests or breaking-change detection in CI (for example `oasdiff`, `buf breaking`, GraphQL schema diff, consumer-driven contract tests).
- Fix pattern: additive changes by default, expand/contract for removals, tolerant-reader guidance for clients, spec generated from or tested against code, breaking-change checks in CI.

### 6. Webhooks and asynchronous callbacks (outbound and inbound)
- **Inbound webhooks (this service receives them):**
  - Signature missing or unverified, computed over a re-serialised body instead of the raw bytes, compared with `==` instead of a constant-time comparison (`hmac.compare_digest`, `crypto.timingSafeEqual`, `subtle.ConstantTimeCompare`), secret shared across environments.
  - No timestamp tolerance or nonce/event-ID tracking, so captured requests can be replayed; no deduplication on event ID, so provider redelivery duplicates side effects.
  - Heavy processing done inside the HTTP handler, causing provider timeouts and retry loops; response returned only after all work completes instead of `2xx` after durable enqueue.
  - Out-of-order and duplicate events not handled (no event versioning or "last known state" check); handler not idempotent.
- **Outbound webhooks (this service sends them):**
  - No request signing (recommend HMAC-SHA256 over `timestamp + "." + raw body` with per-endpoint secrets, plus a timestamp header and a unique event ID header); no secret rotation story (support two active secrets).
  - Delivery without a retry policy, or retries without exponential backoff and jitter; no maximum attempts, no dead-letter/disabled-endpoint handling, no delivery log or replay tooling for customers.
  - Synchronous calls from the request path (a slow customer endpoint blocks the user); no per-delivery timeout; redirects followed; no SSRF protection on customer-supplied URLs (see `api-security-audit`).
  - Payload contract undocumented or unversioned; event schema changes breaking subscribers; no "thin vs fat" payload decision documented.
- Hints: `webhook`, `callback`, `X-Signature`, `hmac`, `X-Hub-Signature`, event-handler routes, delivery workers, retry tables.
- Fix pattern: verify signature on the raw body with constant-time comparison and a short timestamp window, persist the event then acknowledge, process asynchronously and idempotently, sign and version outbound events, retry with capped backoff and jitter, expose delivery logs.

### 7. Rate limiting and client ergonomics
- No documented or enforced rate limits on public endpoints; limits applied but clients cannot tell: missing `429 Too Many Requests` with `Retry-After`, and no `RateLimit` / `RateLimit-Policy` (or the older `X-RateLimit-*`) headers describing quota and reset.
- Inconsistent limit scoping (per IP vs per key vs per tenant) not documented; expensive endpoints sharing the same limit as cheap ones.
- Missing or unclear timeouts and size limits: no documented server timeout, no batch size limits, no bulk endpoints for common high-volume operations, no guidance for safe retry (which methods/status codes are retryable).
- Client ergonomics: no request/trace ID headers, no stable OpenAPI examples, SDKs generated from stale specs, cursors or enum values that require undocumented knowledge, authentication errors indistinguishable from authorization errors (`401` vs `403` semantics, `WWW-Authenticate`).
- Fix pattern: documented quotas, `429` + `Retry-After`, rate-limit headers, explicit batch/timeouts documentation, request IDs on every response.

## Step 3 - Report

Write the report to `docs/api-contract-review.md` (or show it in chat if the user prefers), in this format:

```
# API contract & integration review - <repo> - <date>

## Contract map
<5-10 lines: API styles, spec locations, versioning, consumers, webhooks>

## What is already well designed
<3-6 bullets with `path:line`>

## Findings (ranked by client impact)
### [P0|P1|P2] <title> - <checklist area #>
- Evidence: `path:line` - <snippet/summary of the endpoint, schema, or handler>
- Status: Confirmed | Needs verification (<which consumers/gateway/traffic to check>)
- Client impact: <what breaks, duplicates, or becomes ambiguous for API consumers>
- Fix: <concrete change, ideally with a short before/after request/response or schema snippet>
- Compatibility: additive | breaking (migration path: <...>)   Effort: S | M | L

## Quick wins (<= 1 day each)
## Suggested CI checks
<spec linting, breaking-change detection, contract tests>
## Could not be checked here
<real client usage, gateway behaviour, partner agreements, production traffic>
```

Severity: **P0** - causes duplicated or lost money/critical state, unsafe-to-retry mutations, unauthenticated or spoofable webhooks, or breaking changes shipped without a migration path; **P1** - will cause integration failures or ambiguity for clients (inconsistent errors, unbounded lists, schema drift, no concurrency control); **P2** - consistency, documentation, and ergonomics polish.

## Step 4 - Offer next steps

Offer to (a) implement P0/P1 fixes (idempotency layer, Problem Details error mapper, webhook verifier) with tests, (b) generate or repair the OpenAPI/Protobuf spec and add breaking-change checks to CI, (c) write a deprecation and versioning policy, or (d) hand the security-sensitive findings to `api-security-audit`. Wait for the user's choice.
