---
name: api-security-audit
description: Audit a backend codebase (REST, GraphQL, gRPC, webhooks, workers) for application-security flaws mapped to the OWASP API Security Top 10 (2023) - BOLA/IDOR, BFLA, tenant isolation, authentication/JWT/session/OAuth weaknesses, mass assignment, injection, SSRF, race conditions in business logic, resource exhaustion, secrets/crypto mistakes, and data exposure. Use when the user asks for a "security audit", "API security review", "AppSec review", "find vulnerabilities", "IDOR/BOLA check", or a pre-release/pentest-prep review of backend code.
---

# API security audit (OWASP API Top 10 - 2023)

Senior-level, code-grounded AppSec review of THIS repository. The goal is to find exploitable flaws with evidence, not to produce a generic checklist. Every finding must be traceable to specific code and explain, conceptually, how an attacker would reach it.

## Ground rules

- Every finding must cite concrete code: `path:line` plus a short snippet. No finding without evidence.
- Separate **Confirmed** (the vulnerable data flow is fully visible in code) from **Needs dynamic/runtime verification** (depends on gateway/WAF config, runtime flags, database state, deployed infrastructure, or middleware you cannot see). Say exactly what to test.
- Trace data from source (request, queue message, webhook body, file, header) to sink (query, shell, template, URL fetch, response). A risky function call with a constant argument is not a finding.
- Exploit scenarios must be **conceptual and safe**: describe the attacker's steps and the impact in prose. Do not write weaponised payloads, working exploit scripts, or run attacks against live systems.
- Never print, copy, or exfiltrate secrets found in the repo. Report their location (`path:line`) and type only, and mask values (e.g. `sk_live_****`).
- Do not modify code during the audit. Propose fixes; implement only after the user confirms.
- Prefer few high-confidence findings over a long list of theoretical ones. Do not report style issues or "missing best practice" items that have no exploitable consequence in this codebase.

## Step 1 - Map the attack surface (brief)

Identify language/framework, API styles (REST, GraphQL, gRPC, WebSocket), all entry points (routes, resolvers, RPC methods, webhooks, queue consumers, cron/admin commands), the authentication middleware and how it is attached (global vs per-route), the authorization model (roles, scopes, tenants/organizations, ownership), data stores, outbound HTTP clients, file handling, and third-party integrations. Write a 5-10 line map, including which routes are public, authenticated, or admin-only, before auditing.

## Step 2 - Audit checklist

Suggested search hints are starting points; adapt to the stack. Always confirm by reading the surrounding code.

### 1. Object-level authorization - BOLA/IDOR (API1) and tenant isolation
- Handlers that load a resource by a client-supplied ID without scoping the query to the caller (owner, tenant, organization, membership).
- Hints: `findById(req.params.id)`, `Model.objects.get(pk=...)`, `repository.findOne({ where: { id } })` with no `userId`/`tenantId` filter; GraphQL resolvers fetching nodes by global ID; bulk endpoints accepting arrays of IDs; export/download/report endpoints; nested resources (`/orgs/:orgId/items/:itemId`) where only the parent is checked.
- Tenant isolation: ORM default scopes missing, raw SQL without a tenant predicate, cache keys not including the tenant, background jobs running without tenant context, search/analytics indexes shared across tenants.
- Fix pattern: centralise authorization (policy layer or ORM scope) so the caller's identity is part of every query; return `404` for foreign objects; add negative tests per resource type.

### 2. Function-level authorization - BFLA (API5) and broken property-level authorization (API3)
- Admin, internal, or privileged operations reachable by ordinary users because a role check is missing, applied only in the UI, or attached to the wrong route group.
- Hints: routes registered outside the auth middleware group, `/admin`, `/internal`, `/debug`, `/actuator`, `/metrics`, `/graphql` introspection or mutations without per-field authorization, HTTP-method confusion (`GET` is protected, `PUT`/`DELETE` is not), role taken from the request body or an unsigned claim.
- Mass assignment / excessive data exposure: request bodies bound directly to models (`Object.assign(model, req.body)`, `**request.data`, `@RequestBody Entity`) allowing fields such as `role`, `isAdmin`, `tenantId`, `balance`, `status`; responses serialising whole entities including internal fields (password hashes, tokens, other users' emails).
- Fix pattern: deny by default; explicit DTO allow-lists for input and output; per-field authorization for sensitive properties.

### 3. Authentication, sessions and tokens (API2)
- JWT: `alg: none` accepted, algorithm taken from the token header, HS256 with a weak/default/hardcoded secret, verification disabled (`verify=False`, `ignoreExpiration`), missing validation of `exp`, `nbf`, `iss`, `aud`; key confusion between RS256 and HS256; `kid` used in file paths or queries without validation; long-lived access tokens.
- Refresh tokens: no rotation, no reuse detection, not revocable, stored in plaintext, not bound to a session/device; logout that does not invalidate server-side state; password change that does not revoke sessions.
- Passwords: fast or unsalted hashes (`md5`, `sha1`, `sha256`) instead of Argon2id/bcrypt/scrypt; custom crypto; missing lockout/throttling; user enumeration through different errors or timings on login/reset/registration.
- Cookies and sessions: missing `HttpOnly`, `Secure`, `SameSite`; session ID not regenerated after login; CSRF protection missing on cookie-authenticated state-changing routes.
- OAuth/OIDC: missing or unchecked `state`, missing PKCE for public clients, loose `redirect_uri` matching, unvalidated `id_token` signature/nonce, account linking by unverified email.
- Password reset/OTP/magic links: predictable or long-lived tokens, tokens not single-use, tokens not hashed at rest, reset links built from the `Host` header.
- Fix pattern: pin algorithms and validate all registered claims; short-lived access tokens with rotating, revocable refresh tokens; Argon2id with tuned parameters; secure cookie attributes; constant-time comparison for secrets.

### 4. Input validation and injection (API8 - security misconfiguration overlaps)
- SQL injection: string concatenation or interpolation into queries, ORM raw escape hatches (`raw()`, `$queryRawUnsafe`, `text(f"...")`, `.extra()`, `Sequelize.literal`), dynamic `ORDER BY`/column names from user input.
- NoSQL injection: request bodies passed straight into query operators (`{ "$ne": null }`, `$where`, `$regex`).
- OS command injection: `exec`, `system`, `subprocess(..., shell=True)`, `Runtime.exec` with user data; LDAP/XPath/header/CRLF injection.
- Server-side template injection: user input compiled as a template (`render_template_string`, `Handlebars.compile(userInput)`, `eval`).
- File handling: upload type validated only by client-provided `Content-Type` or extension, user-controlled file names or paths (`../`), archive extraction without path checks (zip-slip), files served from the web root, missing size limits, image/PDF processors fed untrusted input.
- Unsafe deserialization: `pickle`, `yaml.load` without safe loader, Java `ObjectInputStream`, `node-serialize`, .NET `BinaryFormatter`, polymorphic JSON type handling.
- Fix pattern: parameterised queries and allow-listed identifiers; schema validation at the boundary (Zod, Joi, Pydantic, Bean Validation); generated server-side file names and storage outside the web root; safe parsers only.

### 5. SSRF and outbound request controls (API7)
- Server fetches a URL influenced by the user (webhook targets, avatar/import-by-URL, link previews, PDF/HTML renderers, OAuth/OIDC discovery, image proxies).
- Hints: `requests.get(user_url)`, `fetch(req.body.url)`, `HttpClient` built from request data, missing allow-list, validation done on the hostname string but not on the resolved IP.
- Look for: no blocking of loopback, link-local (`169.254.169.254` cloud metadata), private ranges, and internal service names; redirects followed automatically; DNS rebinding (validate-then-fetch with a second resolution); non-HTTP schemes (`file://`, `gopher://`); IPv6 and decimal/octal IP encodings.
- Fix pattern: allow-list of destinations; resolve once and connect to the validated IP; disable or re-validate redirects; egress firewall/proxy; require IMDSv2 on cloud hosts.

### 6. Business-logic flaws and race conditions (API6)
- Check-then-act sequences without atomicity: balance/credit checks, coupon or voucher redemption, quota/limit enforcement, inventory, one-time tokens, state transitions (`pending -> paid -> shipped`) that can be skipped, repeated, or run concurrently (TOCTOU).
- Hints: `SELECT` followed by `UPDATE` without `FOR UPDATE`, read-modify-write in application code, missing unique constraints or conditional updates (`UPDATE ... WHERE status = 'pending'`), no idempotency on payment/refund endpoints, client-supplied prices/amounts/currency, negative or fractional quantities, floating-point money.
- Sensitive flows to inspect explicitly: registration, login, OTP/reset, payment, refund, transfer, invite/referral rewards, subscription changes, export of personal data.
- Fix pattern: database constraints and atomic conditional updates; row locks or serialisable transactions where needed; server-side price calculation; explicit state machine with allowed transitions; idempotency keys.

### 7. Resource exhaustion and abuse (API4, API6)
- Missing rate limiting or lockout on login, OTP/SMS/email sending, password reset, signup, search, and expensive or costly third-party calls (SMS, email, LLM, PDF generation).
- Unbounded inputs: no maximum `limit`/`page_size`, no body/file size limit, unbounded array or batch sizes, GraphQL without depth/complexity/alias limits or with introspection exposed in production, regexes vulnerable to catastrophic backtracking (ReDoS) on user input, zip bombs, unbounded recursion in parsers.
- Rate limits keyed only on an easily rotated or spoofable value (`X-Forwarded-For` trusted blindly).
- Fix pattern: layered limits per IP, account, and API key; hard caps on page size and body size; query cost analysis; timeouts on all expensive operations.

### 8. Secrets, cryptography and data exposure (API8, API9, API10)
- Hardcoded secrets: API keys, JWT secrets, DB passwords, private keys, and tokens in source, config samples, Dockerfiles, CI files, or committed `.env` files. Check git history hints (`.env` in history, removed files) only if the user permits.
- Weak randomness for security values (`Math.random`, `random.random`, `rand()`, timestamps) used for tokens, OTPs, reset codes, or IDs; broken or outdated algorithms (`md5`, `sha1`, `DES`, `ECB`, static IVs); homegrown crypto; TLS verification disabled (`verify=False`, `rejectUnauthorized: false`, `InsecureSkipVerify`).
- Data exposure: PII, tokens, passwords, or full request bodies in logs; stack traces and framework debug pages in responses; verbose database errors; secrets in error messages or URLs; sensitive data in query strings.
- CORS and headers: `Access-Control-Allow-Origin: *` or reflected `Origin` combined with `Allow-Credentials: true`; missing `Strict-Transport-Security`/`X-Content-Type-Options` where the app sets headers itself.
- Improper inventory (API9) and unsafe consumption of APIs (API10): old API versions or debug endpoints still routed, undocumented routes, third-party responses trusted without validation, redirects from partners followed blindly.
- Fix pattern: secrets manager and rotation (treat any committed secret as compromised); CSPRNG (`crypto.randomBytes`, `secrets`, `SecureRandom`); redaction in the logging layer; generic error responses with a correlation ID; strict origin allow-list.

## Step 3 - Report

Write the report to `docs/api-security-audit.md` (or show it in chat if the user prefers), in this format:

```
# API security audit - <repo> - <date>

## Attack surface map
<5-10 lines: stack, entry points, auth model, trust boundaries>

## Summary
<counts per severity; top 3 risks in one sentence each>

## Findings (ranked by exploitability and impact)
### [P0|P1|P2] <title> - <OWASP API category> / <checklist area #>
- Evidence: `path:line` - <snippet/summary of the vulnerable data flow>
- Status: Confirmed | Needs dynamic/runtime verification (<exactly what to test and where>)
- Exploit scenario (conceptual): <who the attacker is, the steps in prose, the resulting impact>
- Fix: <concrete code/config change, ideally with a short corrected snippet>
- Effort: S | M | L   Regression test to add: <one line>

## Positive controls observed
<auth middleware, parameterised queries, validation libraries, etc., with `path:line`>

## Could not be checked here
<WAF/gateway rules, cloud IAM, deployed config, dependency CVEs (recommend SCA tooling), runtime behaviour>
```

Severity:
- **P0** - exploitable now with high impact: unauthenticated access, BOLA/BFLA exposing other users' data or actions, auth bypass, injection reaching data or code execution, SSRF to internal/metadata services, live secrets committed.
- **P1** - high: exploitable under realistic conditions or chained with another issue (weak token validation, race conditions with financial impact, missing rate limits on OTP/login, mass assignment of sensitive fields).
- **P2** - hardening and defence in depth: cookie flags, verbose errors, missing headers, weak-but-unexploitable configuration, inventory hygiene.

## Step 4 - Offer next steps

Offer to (a) implement P0/P1 fixes one at a time with regression tests, (b) write negative authorization tests (user A cannot access user B's resource), (c) draft a rate-limiting and token-lifecycle design, or (d) run `threat-modeling-review` for a broader view. Wait for the user's choice.
