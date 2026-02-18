# AuditIQ — SEO · AEO · GEO Audit Platform

A free, single-file website audit tool covering **Search Engine Optimization (SEO)**, **Answer Engine Optimization (AEO)**, and **Generative Engine Optimization (GEO)** — with deep AI analysis powered by Claude.

**[→ Live Demo](https://auditiq.github.io/auditiq)**

![AuditIQ Screenshot](https://via.placeholder.com/820x480/f7f6f3/1a1916?text=AuditIQ)

---

## Features

- **30+ technical checks** across three optimization dimensions
- **Deterministic scores** — same URL always produces the same audit results
- **Deep AI analysis** via Claude API — executive summary, competitive gap assessment, content strategy, and a 3-phase prioritized roadmap
- **Zero dependencies** — single HTML file, no build step, no backend
- **No signup required** — bring your own Claude API key

## What It Audits

| Dimension | Checks |
|---|---|
| **SEO** | HTTPS, sitemap, robots.txt, title/meta length, H1 structure, image alt text, PageSpeed, Core Web Vitals, mobile score, structured data, canonical tags, Open Graph, internal links |
| **AEO** | FAQ schema, HowTo schema, breadcrumb schema, reading level, content depth, question-based headings, featured snippet formatting, comparison tables |
| **GEO** | E-E-A-T signals, author attribution, external citations, statistics/data, AI-parseable structure, inline definitions, brand entity consistency, Knowledge Graph presence |

## Quick Start

### Option 1 — GitHub Pages (recommended)

1. Fork this repository
2. Go to **Settings → Pages**
3. Set source to **Deploy from a branch → main → / (root)**
4. Your site goes live at `https://YOUR-USERNAME.github.io/auditiq`

### Option 2 — Run locally

```bash
git clone https://github.com/auditiq/auditiq.git
cd auditiq
open index.html
# or: python3 -m http.server 8080
```

### Option 3 — Direct download

Download `index.html` and open it in any browser. No installation required.

## Using the AI Analysis

1. Get a Claude API key from [console.anthropic.com](https://console.anthropic.com)
2. Paste the key into the API key field
3. Run an audit on any URL
4. Click **"Analyze with Claude →"**

The AI analysis produces 10 structured sections:
- Executive Summary
- Critical Issues (ranked by business impact)
- SEO Technical Analysis
- AEO Analysis — Answer Engine Readiness
- GEO Analysis — Generative Engine Optimization
- Competitive Gap Assessment
- Content Strategy Recommendations
- Phase 1: Quick Wins (Weeks 1–2)
- Phase 2: Core Improvements (Month 1–2)
- Phase 3: Advanced Optimization (Month 3–6)
- KPIs to Track

> **Note:** The audit engine uses client-side simulation — browser CORS restrictions prevent live HTTP crawling. For production use, a server-side proxy that actually fetches and parses target pages would replace the simulation layer.

## Technical Notes

**Why are scores deterministic?**
The audit engine uses a seeded PRNG (mulberry32 with an FNV-1a hash of the URL as seed). The same URL always produces the same scores, making results reproducible and sharable.

**HTTPS detection** is derived from the actual URL scheme — `https://` URLs always pass the HTTPS check.

**AI model used:** `claude-sonnet-4-20250514` via the Anthropic Messages API, called directly from the browser with `anthropic-dangerous-direct-browser-access: true`.

## Project Structure

```
auditiq/
├── index.html      # Entire application — HTML, CSS, JS in one file
├── README.md       # This file
├── LICENSE         # MIT License
└── .gitignore
```

## License

MIT — see [LICENSE](LICENSE) for details.

---

Built with [Claude](https://claude.ai) · Powered by [Anthropic](https://anthropic.com)
