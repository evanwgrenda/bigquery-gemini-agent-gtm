# BigQuery + Knowledge Catalog + Gemini Agent — Executive GTM Kit

> **Core Thesis:** Connecting an intelligent data catalog (**Knowledge Catalog + Context Sets**) and **Gemini Agent's memory** to **BigQuery** takes AI agents from guessing raw tables (**18.8% accuracy**, **54k tokens**) to trusted, shared answers (**81.2% accuracy**, **90% fewer tokens**, **100% safety compliance**).  
> **Benchmark Caveat:** *Initial benchmark; accuracy can be pushed even higher by running stronger evaluations on actual business data.*  
> **Credits:** Raghvender Arni (Builder at Google), Andi Gutmans, Aparna Ramani, Upasana Pati, GoogleFDE  
> **Source Post:** [LinkedIn — BigQuery + Knowledge Catalog + Gemini Agent](https://www.linkedin.com/feed/update/urn:li:activity:7535349290244935680/)

---

## Top 3 Assets to Send Raghvender Arni First

1. **Interactive GTM Command Center ([`index.html`](index.html))** — Single-file executive pitch hub featuring the 56s hero video player with chapter jump buttons, interactive 4-stage accuracy/token explorer (`18.8% → 43.8% → 68.8% → 81.2%`), customizable ROI estimator, and full asset browser.
2. **56-Second Flagship Hero Video ([`04-video-hero/bigquery-gemini-agent-hero.mp4`](04-video-hero/bigquery-gemini-agent-hero.mp4))** — Rendered 1920×1080 MP4 walking through the 4-stage progression from raw SQL guessing to governed shared answers.
3. **Outreach & Social Pack ([`05-social-outreach/outreach-to-raghvender.md`](05-social-outreach/outreach-to-raghvender.md))** — Copy-paste ready DM to Raghvender Arni, LinkedIn comment, companion post, hero card, and 6-slide LinkedIn carousel.

---

## How to Preview `index.html` Locally

`index.html` embeds all core structured data inline (no `fetch()` required), so it works both directly via `file://` and over a local HTTP server:

- **Option A — Direct File Preview:** Open `index.html` directly in Chrome, Safari, or Edge (`open index.html` on macOS).
- **Option B — Local HTTP Server (Recommended for full video scrubbing):**
  ```bash
  cd bigquery-gemini-agent-gtm
  python3 -m http.server 8080
  # Open http://localhost:8080/index.html
  ```

---

## Complete GTM Kit Inventory

### Root & Governance
- [`index.html`](index.html) — Interactive GTM Command Center & Pitch Hub
- [`README.md`](README.md) — Executive inventory and preview guide
- [`SOURCE_TRUTH.md`](SOURCE_TRUTH.md) — Locked benchmark metrics, stage behaviors, and attribution
- [`DESIGN_TOKENS.json`](DESIGN_TOKENS.json) — Google Cloud executive color, surface, and typography tokens
- [`assets/reference-infographic.jpg`](assets/reference-infographic.jpg) — Source benchmark infographic

### `01-messaging/` — Executive Narrative & Persona Tracks
- [`01-messaging/executive-one-pager.pdf`](01-messaging/executive-one-pager.pdf) (plus [`.html`](01-messaging/executive-one-pager.html) and [`.png`](01-messaging/executive-one-pager.png)) — Print-ready executive brief
- [`01-messaging/positioning-framework.md`](01-messaging/positioning-framework.md) — Category narrative ("From Guessing SQL to Governed Agent Truth") & 15s / 60s / 3m pitches
- [`01-messaging/persona-tracks.md`](01-messaging/persona-tracks.md) — Value hooks, proof points, and objections for CDO, CIO/VP Eng, Head of AI/ML, and Analytics Engineering Lead

### `02-sales-enablement/` — Field Playbooks & Competitive Battlecards
- [`02-sales-enablement/competitive-battlecards.md`](02-sales-enablement/competitive-battlecards.md) — Architectural comparisons vs. Raw Text-to-SQL/DIY RAG, Snowflake Cortex Analyst, and Databricks Genie
- [`02-sales-enablement/discovery-and-objections.md`](02-sales-enablement/discovery-and-objections.md) — Discovery questions and objection handling
- [`02-sales-enablement/pilot-playbook-and-roi.md`](02-sales-enablement/pilot-playbook-and-roi.md) — 2-week (Day 1–10) GoogleFDE pilot plan, deterministic eval harness, and customizable ROI worksheet

### `03-use-cases/` — 4 Illustrative Use Cases
> *Note: Every vertical scenario is explicitly labeled **Illustrative Use Case** with zero fabricated customer logos or fake quotes.*
- [`03-use-cases/use-case-catalog.md`](03-use-cases/use-case-catalog.md) — Detailed SQL failure vs. governed Stage 2–4 flows for:
  - UC-01: FinServ Risk & Regulatory Reporting *(Illustrative Use Case)* — [`uc-01.png`](03-use-cases/uc-01.png)
  - UC-02: Retail Promo & Margin Analytics *(Illustrative Use Case)* — [`uc-02.png`](03-use-cases/uc-02.png)
  - UC-03: Healthcare Operations & Compliance *(Illustrative Use Case)* — [`uc-03.png`](03-use-cases/uc-03.png)
  - UC-04: B2B SaaS ARR & Churn Governance *(Illustrative Use Case)* — [`uc-04.png`](03-use-cases/uc-04.png)
- [`03-use-cases/use-case-video-scripts.md`](03-use-cases/use-case-video-scripts.md) — Short-form video scripts for each illustrative use case

### `04-video-hero/` — Flagship 56s Hero Video
- [`04-video-hero/bigquery-gemini-agent-hero.mp4`](04-video-hero/bigquery-gemini-agent-hero.mp4) — 56s 1920×1080 rendered explainer video
- [`04-video-hero/voiceover-script.md`](04-video-hero/voiceover-script.md) — Timed voiceover script
- [`04-video-hero/captions.srt`](04-video-hero/captions.srt) — SubRip subtitle track
- [`04-video-hero/qa-contact-sheet.png`](04-video-hero/qa-contact-sheet.png) — Frame QA contact sheet
- [`04-video-hero/ffprobe.json`](04-video-hero/ffprobe.json) — Video stream metadata

### `05-social-outreach/` — Social Carousel & Outreach
- [`05-social-outreach/outreach-to-raghvender.md`](05-social-outreach/outreach-to-raghvender.md) — Ready-to-send DM, LinkedIn comment, and companion post
- [`05-social-outreach/hero-card.png`](05-social-outreach/hero-card.png) — Hero social card
- [`05-social-outreach/slide-01.png`](05-social-outreach/slide-01.png) through [`05-social-outreach/slide-06.png`](05-social-outreach/slide-06.png) — 6-slide LinkedIn carousel

### `06-gtm-hub/` — Visual QA Screenshots
- [`06-gtm-hub/qa-desktop.png`](06-gtm-hub/qa-desktop.png) — 1440×900 desktop screenshot of `index.html`
- [`06-gtm-hub/qa-mobile.png`](06-gtm-hub/qa-mobile.png) — 390×844 mobile screenshot of `index.html`

---

> *Personal creative sprint built on my own time. Code, opinions, and neon choices are my own.*
