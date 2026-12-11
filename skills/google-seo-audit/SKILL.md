---
name: google-seo-audit
description: "Audit a web project (codebase, nginx/server config, and optionally a live URL) against 2026 Google Search fundamentals: crawlability, SSR/rendering, Core Web Vitals, compression/caching/HTTP redirects, accurate lastmod/dateModified, structured data, E-E-A-T trust signals, spam-policy safety, and AI Overviews readiness. Use when the user asks for an \"SEO audit\", \"SEO review\", \"check SEO\", or to prepare a site for Google Search."
---

# Google SEO audit (2026)

Evidence-based technical and content SEO audit grounded in Google Search Central documentation (2025–2026). Works on a **local codebase** (and server/CDN configs like nginx, Vercel, Cloudflare, Next.js, Vite, Astro) and optionally against a **live URL** if the user provides one.

## Ground rules

- Cite concrete evidence for every finding: `path:line` (for code/config) or exact HTTP status/header/HTML snippet (for a live URL). No finding without evidence.
- Never invent Core Web Vitals (LCP/INP/CLS), Google Search Console indexing counts, impressions, or rankings. Clearly list what could not be measured locally.
- Separate **Confirmed** issues from **Needs verification** (e.g., Search Console indexing, CrUX/PageSpeed Insights, production network tests).
- Do not modify files during the audit. Propose concrete fixes; implement only after the user confirms.
- Ignore outdated SEO myths (see "Do not waste time on" below).

## Step 1 — Map the site (brief)

Identify framework/rendering model (SSR, SSG, pre-rendered SPA, CSR), routing/trailing-slash behavior, sitemap & robots generation, metadata/schema helpers, server/proxy config (`nginx.conf`, `vercel.json`, `next.config.*`, etc.), and content sources (Markdown, CMS, hardcoded pages). Write a 5–10 line map before auditing.

## Step 2 — Audit checklist

### 1. HTTP, redirects, canonicals & server headers
- `http://` -> `https://` single-hop `301` redirect (verify port 80 does not drop or return empty reply).
- Single canonical host (`www` vs apex) with `301`, consistent trailing-slash behavior, and real `404` status (with `noindex`) on unknown routes.
- Self-referencing `<link rel="canonical">` on every indexable page; no canonical pointing to a redirect or 404.
- Compression enabled (`gzip` or `brotli`) for HTML, **JS, CSS, JSON, SVG, XML** (uncompressed JS/CSS bundles are a common P0 hit to LCP/INP).
- Caching: `Cache-Control: public, max-age=31536000, immutable` for content-hashed static assets; sensible revalidation (`ETag`/`no-cache` or short TTL) for HTML.
- Security & MIME hygiene: `Strict-Transport-Security`, `X-Content-Type-Options: nosniff`, `Referrer-Policy`, correct MIME for `site.webmanifest` (`application/manifest+json`).

### 2. Crawlability, indexing & freshness hygiene
- Valid `robots.txt` pointing to `Sitemap: ...`; no accidental `Disallow: /` or blocking of JS/CSS assets needed for rendering.
- Valid `sitemap.xml` listing only canonical, `200 OK`, indexable URLs (no `noindex`, redirects, or 404s).
- **Honest `lastmod` and `dateModified`:** check whether the build script stamps every URL/post with the current build date. Setting all pages to today's date teaches Google to ignore `lastmod` and looks like fake freshness. Derive `lastmod`/`dateModified` from actual content edits (e.g. git commit date or frontmatter `updatedAt`).
- No unintended `noindex` in meta robots or `X-Robots-Tag`, and matching robots tags between mobile and desktop.

### 3. Rendering (SSR vs CSR) & mobile-first
- Verify raw HTML (before JS execution) contains primary content, `<title>`, `<meta name="description">`, `<h1>`, and crawlable `<a href="...">` internal links (not an empty `<div id="root"></div>` or JS-only `onClick` navigation).
- No primary content hidden behind user interactions (clicks/swipes) that Googlebot does not perform.
- Valid `<html lang="..." dir="...">` and mobile viewport meta tag; mobile version has full parity with desktop.

### 4. Performance & Core Web Vitals signals
Target thresholds: `LCP <= 2.5s`, `INP < 200ms`, `CLS < 0.1`.
- Flag uncompressed or oversized single JS/CSS bundles, render-blocking stylesheets/scripts, unoptimized images (prefer WebP/AVIF with `srcset`), missing explicit `width`/`height` on images (causes CLS), missing font `preload` / `font-display: swap`, and heavy third-party scripts.
- Note that lab/field CWV must be verified in PageSpeed Insights and Search Console CrUX.

### 5. On-page & structured data (Schema.org)
- Unique, descriptive `<title>` and `<meta name="description">` per page; single clear `<h1>`; clean Open Graph / Twitter metadata; meaningful `alt` text on images.
- Check for typos, duplicated words, or broken templates in titles, headings, and sitemaps.
- Strong internal linking from the homepage and hub pages to key commercial and guide pages; watch for keyword cannibalization across near-duplicate posts.
- Valid JSON-LD (`Organization`, `WebSite`, `BreadcrumbList`, `Article`/`BlogPosting`, `Person`, `SoftwareApplication` / `Product` where applicable).
- Flag unrealistic expectations: `FAQPage` rich results are limited to authoritative government/health sites, `HowTo` rich results are deprecated, and `SoftwareApplication` requires real ratings/reviews (never add fake ones).

### 6. Content quality, E-E-A-T trust signals & spam safety
- **Who / How / Why** trust signals (especially critical for financial, security, health, or commercial/YMYL-adjacent sites):
  - Dedicated `/about/` and `/contact/` pages with real company/owner details, email/phone/address (not just a social handle), and `ContactPoint` in `Organization` schema.
  - Named authors (`Person` schema + bio/credentials) rather than generic "Team" authorship on advisory articles.
  - Clear `/privacy/` and `/terms/` (including billing/refund terms for paid plans), real product screenshots/demos/case studies instead of only generic mockups.
- **Spam policy check:** flag any programmatic/mass-generated pages (Scaled Content Abuse), doorway pages for slight keyword/fan-out variations, thin affiliate/third-party sections (Site Reputation Abuse), or unverified AI-generated claims.

### 7. AI Overviews & AI Mode readiness
- Eligibility relies on standard indexability and snippet eligibility (`index, follow`, no `nosnippet` blocking key passages) plus clear, direct, original answers.
- Do not recommend special AI-only files or hacks.

## Do not waste time on (outdated myths)
- `meta name="keywords"` (ignored by Google).
- `llms.txt`, artificial "chunking", or separate pages per query fan-out for Google Search (Google ignores `llms.txt` and treats fan-out doorway pages as spam).
- Chasing arbitrary word counts, keyword density, or exact-match domains.
- Treating E-E-A-T or Schema markup as direct ranking-boost scores.
- Obsessing over `h1`–`h6` strict order for ranking (matters for accessibility, not Google ranking).

## Step 3 — Report

Write the report to `docs/seo-audit.md` (or show it in chat if the user prefers):

```
# Google SEO audit — <site/repo> — <date>

## Site map
<5–10 lines>

## What is already working well
<3–6 bullets>

## Findings (ranked by impact)
### [P0|P1|P2] <title> — <checklist area #>
- Evidence: `path:line` or `<URL / HTTP header / HTML snippet>`
- Status: Confirmed | Needs verification (<how to check>)
- Why it matters: <1–2 sentences>
- Fix: <concrete code/config/content change>

## Could not be checked here
<Search Console indexing, CrUX/PSI, production network checks, backlinks>
```

Severity: **P0** blocks crawling/indexing or causes major load/redirect failures; **P1** high impact on trust/E-E-A-T, freshness signals, caching/headers, or CWV; **P2** quick wins, content polish, internal linking, and growth pages.

## Step 4 — Offer next steps

Offer to (a) implement the P0/P1 code and server-config fixes, (b) fix `lastmod`/`dateModified` generation from git history, or (c) draft missing trust pages (`/about/`, `/contact/`) and `Person`/`ContactPoint` schema. Wait for the user's choice.
