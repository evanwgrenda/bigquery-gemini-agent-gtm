# Source of Truth — BigQuery + Knowledge Catalog + Gemini Agent GTM

> **Lock Notice:** All downstream messaging, sales enablement, use cases, video scripts, social outreach, and GTM hub assets MUST strictly adhere to the verified facts below.

## Attribution & Source
- **Author:** Raghvender Arni (Builder at Google)
- **LinkedIn Post:** https://www.linkedin.com/feed/update/urn:li:activity:7535349290244935680/
- **Credits:** Raghvender Arni, Andi Gutmans, Aparna Ramani, Upasana Pati, GoogleFDE
- **Reference Infographic:** `assets/reference-infographic.jpg`

## Core Thesis
Connecting an intelligent data catalog (Knowledge Catalog + Context Sets) and Gemini Agent's memory to BigQuery takes AI agents from guessing raw tables (**18.8% accuracy**) to trusted, shared answers (**81.2% accuracy**, **90% fewer tokens**, **100% safety compliance**).

## The 4-Stage Progression

### Stage 1 — Raw BigQuery Alone
- **Metrics:** `18.8% Accuracy` | `54k Tokens`
- **Behavior:** Guesses cryptic column names; writes valid SQL that gives the wrong answer (mixes old rules, unverified feeds, future dates).

### Stage 2 — Knowledge Catalog & Context Sets
- **Metrics:** `43.8% Accuracy` | `90% Fewer Tokens` | `2x Faster`
- **Behavior:** Self-learning knowledge catalog powered by context sets; agent reads governed definitions and table joins first.

### Stage 3 — Dynamic Rules + Human Review
- **Metrics:** `68.8% Accuracy` | `Updated in Seconds`
- **Behavior:** Business rules change fast; steward previews and approves proposed updates without code rewrites; instant propagation with human sign-off.

### Stage 4 — Agent Memory + Shared Catalog
- **Metrics:** `81.2% Accuracy` | `100% Safety`
- **Behavior:** Private Gemini Agent memory lets team members test working metrics safely without leaking rough notes; automated safety + BigQuery check promotes proven metrics to the shared catalog for turn-one trusted answers.

## Benchmark Caveat
- Initial benchmark; accuracy can be pushed even higher by running stronger evaluations on actual business data.

## Proof & Compliance Rules
- **No Fabrication:** Zero fabricated customer logos or fake quotes.
- **Scenario Labeling:** All vertical scenarios MUST be explicitly labeled **"Illustrative Use Case"**.
