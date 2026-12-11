# agent-skills

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Format: SKILL.md](https://img.shields.io/badge/Format-SKILL.md-black.svg)](#repository-structure)

A curated collection of evidence-based engineering skills for **Cursor** and other AI coding agents that support the open `SKILL.md` specification.

## Design principles

Every skill in this collection enforces the same engineering standards:

- **Evidence over checklists:** every finding must cite concrete code (`path:line` + snippet) or exact HTTP/HTML output.
- **No fabricated metrics:** confirmed issues are strictly separated from suspected issues that require profiling, benchmarks, or production telemetry.
- **Read-only audits by default:** skills generate a prioritized `P0 / P1 / P2` report first and wait for explicit approval before modifying code.
- **Up-to-date practices:** outdated advice and cargo-cult rules are explicitly filtered out.

## Available skills

### Backend Security

| Skill | Focus | Output |
|---|---|---|
| [`api-security-audit`](skills/api-security-audit/SKILL.md) | Code-level AppSec audit mapped to the OWASP API Security Top 10 (2023) for REST, GraphQL, gRPC, webhooks, and workers: BOLA/IDOR, BFLA, tenant isolation, mass assignment, JWT/session/OAuth weaknesses, injection, SSRF, race conditions in business logic, resource exhaustion, secrets, weak crypto, and data exposure. | `docs/api-security-audit.md` |
| [`threat-modeling-review`](skills/threat-modeling-review/SKILL.md) | Code-grounded STRIDE threat modeling: extracts real assets, entry points, data stores, dependencies, and trust boundaries from the repository, draws a Mermaid data-flow diagram, and produces a prioritized threat register with existing controls, residual gaps, and mitigations (including supply-chain and CI/CD trust). | `docs/threat-model.md` |

### Backend Design & Performance

| Skill | Focus | Output |
|---|---|---|
| [`backend-architecture-review`](skills/backend-architecture-review/SKILL.md) | System design, consistency, and reliability audit: module boundaries, transactions and idempotency, transactional outbox, timeouts/retries/circuit breakers, graceful shutdown, zero-downtime migrations, distributed locks and job queues (DLQ), and observability/operability. | `docs/backend-architecture-review.md` |
| [`api-contract-design-review`](skills/api-contract-design-review/SKILL.md) | API contract, integration, and webhook design audit: HTTP semantics, idempotency keys and optimistic concurrency, pagination, RFC 9457 error contracts, versioning and schema drift, webhook signing and replay protection, and rate-limit ergonomics. | `docs/api-contract-review.md` |
| [`latency-architecture-review`](skills/latency-architecture-review/SKILL.md) | Audits backend and client codebases for latency and system-design bottlenecks: head-of-line blocking, avoidable round trips, fixed or unbounded concurrency, unprioritized startup/sync paths, local I/O waste, rollout safety, targeted rewrite candidates, and measurement hygiene. | `docs/latency-review.md` |

### Web & SEO

| Skill | Focus | Output |
|---|---|---|
| [`google-seo-audit`](skills/google-seo-audit/SKILL.md) | Audits web codebases, server configs (e.g., nginx), and optionally live URLs against 2026 Google Search fundamentals: HTTP/HTTPS redirects, compression/caching/security headers, SSR vs. CSR rendering, honest `lastmod`/`dateModified`, Core Web Vitals signals, Schema.org validity, E-E-A-T trust pages, spam-policy safety, and AI Overviews readiness. | `docs/seo-audit.md` |

## Installation

### Cursor (per-project)

```bash
git clone https://github.com/saeedzarbi/agent-skills.git /tmp/agent-skills
mkdir -p .cursor/skills
cp -r /tmp/agent-skills/skills/* .cursor/skills/
```

### Cursor (global — all projects)

```bash
git clone https://github.com/saeedzarbi/agent-skills.git /tmp/agent-skills
mkdir -p ~/.cursor/skills
cp -r /tmp/agent-skills/skills/* ~/.cursor/skills/
```

### Using the `skills` CLI

```bash
npx skills add saeedzarbi/agent-skills
```

## Usage

Once installed, your agent loads the relevant skill automatically when you ask for a matching audit, or you can invoke it directly:

**Backend Security**

- **API security audit:**
  `@api-security-audit Audit this repository against the OWASP API Security Top 10 (2023), focusing on authorization and the payment endpoints.`
- **Threat modeling:**
  `@threat-modeling-review Build a STRIDE threat model of this service from the code, including the webhook and CI/CD trust boundaries.`

**Backend Design & Performance**

- **Backend architecture review:**
  `@backend-architecture-review Review this backend for consistency and reliability issues, including migration safety and background jobs.`
- **API contract review:**
  `@api-contract-design-review Review our public API and webhooks for idempotency, error contracts, pagination, and breaking changes.`
- **Latency & architecture review:**
  `@latency-architecture-review Run a latency and architecture review on this repository.`

**Web & SEO**

- **Google SEO audit (2026):**
  `@google-seo-audit Run an SEO audit on this project and check https://example.com.`

Suggested workflow for a new service: `threat-modeling-review` -> `api-security-audit` on the highest-risk entry points -> `backend-architecture-review` -> `api-contract-design-review` before exposing the API to external consumers.

## Repository structure

```text
.
├── README.md
├── CONTRIBUTING.md
├── LICENSE
└── skills/
    ├── api-security-audit/
    │   └── SKILL.md
    ├── threat-modeling-review/
    │   └── SKILL.md
    ├── backend-architecture-review/
    │   └── SKILL.md
    ├── api-contract-design-review/
    │   └── SKILL.md
    ├── latency-architecture-review/
    │   └── SKILL.md
    └── google-seo-audit/
        └── SKILL.md
```

## Contributing

Contributions and new engineering skills are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md) for the skill structure and quality bar.

## License

MIT — see [LICENSE](LICENSE).
