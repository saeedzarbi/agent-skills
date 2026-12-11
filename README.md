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

| Skill | Focus | Output |
|---|---|---|
| [`latency-architecture-review`](skills/latency-architecture-review/SKILL.md) | Audits backend and client codebases for latency and system-design bottlenecks: head-of-line blocking, avoidable round trips, fixed or unbounded concurrency, unprioritized startup/sync paths, local I/O waste, rollout safety, targeted rewrite candidates, and measurement hygiene. | `docs/latency-review.md` |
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

- **Latency & architecture review:**
  `@latency-architecture-review Run a latency and architecture review on this repository.`
- **Google SEO audit (2026):**
  `@google-seo-audit Run an SEO audit on this project and check https://example.com.`

## Repository structure

```text
.
├── README.md
├── CONTRIBUTING.md
├── LICENSE
└── skills/
    ├── latency-architecture-review/
    │   └── SKILL.md
    └── google-seo-audit/
        └── SKILL.md
```

## Contributing

Contributions and new engineering skills are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md) for the skill structure and quality bar.

## License

MIT — see [LICENSE](LICENSE).
