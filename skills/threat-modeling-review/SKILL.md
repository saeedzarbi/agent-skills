---
name: threat-modeling-review
description: Build a code-grounded STRIDE threat model directly from the repository - extract real assets, entry points, data stores, external dependencies, and trust boundaries from code and configs, draw a Mermaid data-flow diagram, and produce a prioritised threat register with existing controls, residual gaps, and mitigations. Use when the user asks for "threat model", "STRIDE", "trust boundaries", "abuse cases", "security design review", or wants a security overview of a backend before a launch, audit, or architecture change.
---

# Threat modeling review (code-grounded STRIDE)

Produce a threat model of THIS repository from what the code and configuration actually do, not from a whiteboard idea of how the system should work. Every asset, entry point, boundary, and control in the output must be traceable to a file in the repo; anything inferred must be labelled as an assumption.

## Ground rules

- Every element of the model and every threat must cite concrete evidence: `path:line` plus a short snippet (route definition, config key, IaC resource, queue consumer, middleware). No element without evidence.
- Separate **Confirmed** (visible in code/config) from **Assumed** (inferred from naming, docs, or typical deployment) and list assumptions explicitly with how to verify them.
- Threats are about **mechanisms and impact**, not exploit code. Describe abuse cases conceptually and safely; do not write payloads or run attacks.
- Do not invent likelihood/impact numbers from nowhere: use the qualitative scale in Step 4 and justify each rating in one sentence.
- Never print secrets found in the repo. Report `path:line` and secret type only, with values masked.
- Do not modify code during the review. Propose mitigations; implement only after the user confirms.
- Scope honestly: if the repo is one service of many, say which neighbouring components and boundaries are out of view.

## Step 1 - Extract the system from code

Read the repository and build an inventory. For each row, record `path:line` evidence.

1. **Assets** - what an attacker would want or what the business cannot lose: user credentials and sessions, API keys and signing secrets, PII and financial data, balances/orders/payments, tenant data, uploaded files, audit logs, models/prompts/business IP, build and deploy credentials.
2. **Entry points** - every way data or control enters the system:
   - HTTP/GraphQL/gRPC/WebSocket routes (note which are public, user-authenticated, service-authenticated, or admin-only),
   - webhooks and callbacks from third parties,
   - queue/topic consumers and scheduled jobs (cron, workers),
   - admin panels, management commands, debug/actuator/metrics endpoints,
   - file upload/import paths, CLI tools, and CI/CD triggers.
3. **Data stores** - databases, caches, object storage, search indexes, queues, local disk, secrets stores; note what each holds, encryption, and who can reach it.
4. **External dependencies** - third-party APIs (payments, SMS, email, identity providers), internal services, package registries, container base images, GitHub Actions/CI plugins, infrastructure-as-code providers.
5. **Identities and privileges** - end users, tenants/organisations, roles, service accounts, workers, CI identities, cloud IAM roles; how each authenticates and what each can reach.
6. **Trust boundaries** - places where the level of trust changes: internet -> edge/gateway, gateway -> service, service -> database, service -> third party, tenant A -> tenant B, user -> admin, worker -> queue, CI -> production, and container -> host. Derive these from network config, auth middleware, IAM policies, Dockerfiles, Kubernetes manifests, and Terraform/Compose files.

Suggested search hints: route registrations, `@app.route|router.|@Controller|@GrpcService`, consumers (`subscribe`, `@KafkaListener`, `Celery`, `Sidekiq`), `cron`, `docker-compose.yml`, `k8s/`, `*.tf`, `.github/workflows/`, `Dockerfile`, auth middleware, `env`/config loaders, outbound HTTP client wrappers.

## Step 2 - Draw the data-flow diagram

Produce one Mermaid `flowchart` showing external actors, processes, data stores, and trust boundaries as `subgraph`s. Label edges with the protocol and data class (e.g. `HTTPS / JWT`, `SQL / PII`). Keep it readable: group by boundary, at most about 25 nodes, and split into a second diagram for CI/CD or admin planes if needed. Number the flows (`F1`, `F2`, ...) so threats can refer to them.

```mermaid
flowchart LR
  subgraph Internet["Untrusted: Internet"]
    U[End user]
    P[Payment provider]
  end
  subgraph Edge["DMZ: Gateway"]
    GW[API gateway / WAF]
  end
  subgraph App["Trusted: Application network"]
    API[API service]
    W[Worker]
    Q[(Queue)]
  end
  subgraph Data["Restricted: Data tier"]
    DB[(Primary DB)]
    S3[(Object storage)]
  end
  U -- "F1 HTTPS / JWT" --> GW --> API
  P -- "F2 webhook / HMAC" --> GW
  API -- "F3 SQL / PII" --> DB
  API -- "F4 enqueue" --> Q --> W
  W -- "F5 files" --> S3
```

The example above is a template only. The real diagram must reflect this repository.

## Step 3 - Apply STRIDE and backend abuse cases

For every entry point and every flow that crosses a trust boundary, ask the STRIDE questions and record only threats that are plausible in THIS code:

- **S**poofing - can a caller or upstream impersonate a user, service, or webhook sender? (weak token validation, unauthenticated internal endpoints, missing mTLS/signature checks)
- **T**ampering - can data be altered in transit, at rest, or via client-controlled fields? (mass assignment, unsigned callbacks, writable shared storage, mutable message payloads)
- **R**epudiation - can actions be denied because audit trails are missing, mutable, or lack actor identity? (no audit log on admin/financial actions, logs writable by the app)
- **I**nformation disclosure - can data leak across users, tenants, logs, errors, caches, backups, or third parties? (BOLA, verbose errors, PII in logs, public buckets)
- **D**enial of service - can an attacker exhaust CPU, memory, connections, queue depth, or paid third-party quota? (unbounded inputs, missing rate limits, expensive queries, retry storms)
- **E**levation of privilege - can a lower-privilege identity gain higher privileges or cross a boundary? (missing function-level authorisation, injectable queries/commands, over-broad IAM roles, container breakout paths)

Then check these high-value backend abuse cases explicitly, even if STRIDE did not surface them:

1. **Privilege escalation** - role/claim sources, admin bootstrap paths, invite/role-assignment endpoints, service-to-service trust without authentication.
2. **Tenant boundary crossing** - tenant ID derived from client input, shared caches/indexes/queues/files, background jobs without tenant context.
3. **State-machine and payment bypass** - skipping or replaying states (`pending -> paid`), client-trusted amounts/currency, double spend and race conditions on balances, coupons, refunds, and webhooks that mark orders paid without verification.
4. **Replay and webhook spoofing** - missing signature verification, non-constant-time comparison, no timestamp/nonce window, no idempotent event handling, unauthenticated "internal" callbacks.
5. **Secret exfiltration** - secrets in code, images, CI logs, error output, or environment dumps; SSRF reaching cloud metadata; over-broad service-account tokens; debug endpoints that expose configuration.
6. **Supply chain and CI/CD trust** - unpinned dependencies and base images, install scripts, `pull_request_target` or untrusted-input interpolation in workflows, third-party Actions pinned to tags not commit SHAs, long-lived deploy credentials, build artefacts without provenance, who can push to the default branch or modify deployment manifests.
7. **Data lifecycle** - backups, exports, analytics pipelines, and test/staging copies of production data that bypass production access controls.
8. **Abuse of legitimate features** - enumeration, scraping, credential stuffing, referral/reward fraud, resource-cost amplification (SMS, email, LLM calls).

## Step 4 - Report

Write the report to `docs/threat-model.md` (or show it in chat if the user prefers), in this format:

````
# Threat model - <repo> - <date>

## Scope and assumptions
<what is in/out of scope; assumptions with how to verify each>

## Assets
| Asset | Why it matters | Where it lives (`path:line`) |

## Entry points
| ID | Entry point | Exposure (public/user/service/admin) | Auth mechanism | Evidence |

## Data-flow diagram
```mermaid
<diagram from Step 2>
```

## Trust boundaries
| ID | Boundary | Crossing flows | Controls found (`path:line`) | Gaps |

## Threat register (ranked)
### [P0|P1|P2] T-<n> <title> - <STRIDE letter(s)> / <abuse case #>
- Flow / entry point: <F# / E#>
- Scenario (conceptual): <who, how, what they obtain>
- Likelihood: Low | Medium | High - <one-sentence justification>
- Impact: Low | Medium | High - <one-sentence justification>
- Existing controls: `path:line` - <what is already in place> (or "none found")
- Residual gap: <what is still exposed>
- Mitigation: <concrete change: code, config, IaC, process>
- Status: Confirmed | Assumed (<how to verify>)

## Controls observed working well
<bullets with `path:line`>

## Out of view / needs follow-up
<neighbouring services, cloud IAM, network policy, runtime config, pen-test targets>
````

Severity: **P0** - high impact and high likelihood (or trivially reachable) with no effective control in the code; **P1** - high impact with partial controls, or medium impact with high likelihood; **P2** - low likelihood/impact or defence-in-depth gaps. Order the register by severity, then by breadth of impact.

## Step 5 - Offer next steps

Offer to (a) run `api-security-audit` on the highest-risk entry points, (b) turn the top mitigations into issues or tasks, (c) add security tests or CI checks for the P0/P1 threats, or (d) refine the diagram once the user confirms the assumptions. Wait for the user's choice.
