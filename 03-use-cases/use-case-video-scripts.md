# 30-Second Video Scripts: BigQuery + Knowledge Catalog + Gemini Agent

> **Illustrative Scenarios Notice:** All four scripts below depict **Illustrative Use Cases** with zero fabricated customer logos or fake quotes.
> **Benchmark Caveat:** Initial benchmark; accuracy can be pushed even higher by running stronger evaluations on actual business data.
> **Credits:** Raghvender Arni (Builder at Google), Andi Gutmans, Aparna Ramani, Upasana Pati, GoogleFDE.

---

## Script 01: UC-01 — FinServ Risk & Regulatory Reporting *(Illustrative Use Case)*

**Duration:** 30 seconds | **Format:** 16:9 / 9:16 screen-split + voiceover | **Title Card:** `uc-01.png`

| Time | Visual Beat | On-Screen Caption | Spoken Narration |
| :--- | :--- | :--- | :--- |
| **0:00–0:05** | Split screen: clean SQL query vs. red audit variance alert (`#D93025`). | **Illustrative Use Case: FinServ Risk** — Valid SQL. Wrong Answer. (`18.8%` Accuracy \| `54k tokens`) | "In financial risk reporting, an AI agent can write 100% valid SQL and still fail an audit—hitting just 18.8% accuracy while burning 54k tokens." |
| **0:05–0:12** | Highlight `exp_raw_v1` mixing `'P'` pending intraday feeds & future dates; transition to Knowledge Catalog Context Set badge (`#F9AB00`). | **Stage 2: Context Sets** — `43.8%` Accuracy \| `90% fewer tokens` \| `2x faster` | "Raw tables mix unverified intraday feeds and future dates. Connect Knowledge Catalog Context Sets, and the agent reads governed definitions first—43.8% accuracy, 90% fewer tokens, 2x faster." |
| **0:12–0:20** | Steward clicks **Approve Rule Diff** for new sovereign repo collateral haircut; status flips to green (`#1A73E8`). | **Stage 3: Live Steward Review** — `68.8%` Accuracy \| `Updated in seconds` | "When regulatory rules shift mid-quarter, a steward previews and approves the rule update in seconds—no code rewrites—jumping to 68.8% accuracy." |
| **0:20–0:30** | Private Gemini Agent memory card promotes `stressed_netting_ratio` after automated safety + BigQuery check passes (`#1E8E3E`). | **Stage 4: Agent Memory + Shared Catalog** — `81.2%` Accuracy \| `100% safety` *(Initial benchmark)* | "Analysts test new risk ratios safely in private Gemini Agent memory, then automated safety and BigQuery checks promote proven metrics to the shared catalog: 81.2% accuracy, 100% safety." |

---

## Script 02: UC-02 — Retail Promo & Margin Analytics *(Illustrative Use Case)*

**Duration:** 30 seconds | **Format:** 16:9 / 9:16 screen-split + voiceover | **Title Card:** `uc-02.png`

| Time | Visual Beat | On-Screen Caption | Spoken Narration |
| :--- | :--- | :--- | :--- |
| **0:00–0:05** | Retail margin dashboard flashes inflated profit number, then red warning badge (`#D93025`). | **Illustrative Use Case: Retail Margin** — `18.8%` Accuracy \| `54k tokens` | "Ask a raw BigQuery agent for last week's promo margin, and it guesses table columns—18.8% accuracy, 54k tokens, and inflated numbers." |
| **0:05–0:12** | Code diff shows missing return refunds and promo discounts; Context Set locks onto `v_omnichannel_net_orders` (`#F9AB00`). | **Stage 2: Context Sets** — `43.8%` Accuracy \| `90% fewer tokens` \| `2x faster` | "Without context, it ignores returns and discounts. With Knowledge Catalog Context Sets, it reads your governed net-margin rules first—90% fewer tokens, 2x faster, 43.8% accuracy." |
| **0:12–0:20** | Flash clearance co-op rebate rule diff previewed and approved by Pricing Steward (`#1A73E8`). | **Stage 3: Dynamic Rules** — `68.8%` Accuracy \| `Updated in seconds` | "Flash clearance starts today? Your pricing steward approves the co-op rebate rule in seconds—zero engineering backlog—reaching 68.8% accuracy." |
| **0:20–0:30** | Private memory metric `promo_to_fullprice_unit_ratio` passes BigQuery dry-run + PII check and lands in Shared Catalog (`#1E8E3E`). | **Stage 4: Shared Catalog** — `81.2%` Accuracy \| `100% safety` *(Initial benchmark)* | "Merchandising tests cannibalization metrics in private Gemini Agent memory; automated safety and BigQuery checks promote the winners for turn-one trusted answers—81.2% accuracy, 100% safety." |

---

## Script 03: UC-03 — Healthcare Operations & Compliance *(Illustrative Use Case)*

**Duration:** 30 seconds | **Format:** 16:9 / 9:16 screen-split + voiceover | **Title Card:** `uc-03.png`

| Time | Visual Beat | On-Screen Caption | Spoken Narration |
| :--- | :--- | :--- | :--- |
| **0:00–0:05** | Clinical readmission query runs on `encounters_raw`; red compliance alert highlights observation stays (`#D93025`). | **Illustrative Use Case: Healthcare Ops** — `18.8%` Accuracy \| `54k tokens` | "In healthcare operations, an agent querying raw EHR tables mixes observation stays with inpatient discharges—18.8% accuracy and 54k wasted tokens." |
| **0:05–0:12** | Knowledge Catalog Context Set routes query to `v_deid_inpatient_index_discharges` (`#F9AB00`). | **Stage 2: Context Sets** — `43.8%` Accuracy \| `90% fewer tokens` \| `2x faster` | "Knowledge Catalog Context Sets guide Gemini straight to de-identified, CMS-aligned inpatient views—cutting 90% fewer tokens, running 2x faster, at 43.8% accuracy." |
| **0:12–0:20** | HIPAA Steward approves CMS `drg_exclusion_flag = FALSE` filter in one click (`#1A73E8`). | **Stage 3: Human Review** — `68.8%` Accuracy \| `Updated in seconds` | "When CMS exclusion criteria update, a data steward previews and approves the rule in seconds without touching pipeline code—68.8% accuracy." |
| **0:20–0:30** | `avg_los_variance_days` promoted from private memory after k-anonymity (`>=11`) & zero-PHI check (`#1E8E3E`). | **Stage 4: 100% Safety Gate** — `81.2%` Accuracy \| `100% safety` *(Initial benchmark)* | "Ops leads prototype length-of-stay metrics in private Gemini Agent memory; automated safety and BigQuery checks enforce k-anonymity and zero PHI before sharing—81.2% accuracy, 100% safety." |

---

## Script 04: UC-04 — B2B SaaS ARR & Churn Governance *(Illustrative Use Case)*

**Duration:** 30 seconds | **Format:** 16:9 / 9:16 screen-split + voiceover | **Title Card:** `uc-04.png`

| Time | Visual Beat | On-Screen Caption | Spoken Narration |
| :--- | :--- | :--- | :--- |
| **0:00–0:05** | Board deck ARR chart vs. raw `crm_opportunities_raw` query summing one-time services (`#D93025`). | **Illustrative Use Case: B2B SaaS ARR** — `18.8%` Accuracy \| `54k tokens` | "Ask a raw AI agent for Net Dollar Retention, and it sums one-time onboarding fees and test sandboxes—18.8% accuracy while burning 54k tokens." |
| **0:05–0:12** | Context Set locks ARR to `v_monthly_account_arr_bridge` with `revenue_type = 'RECURRING'` (`#F9AB00`). | **Stage 2: Context Sets** — `43.8%` Accuracy \| `90% fewer tokens` \| `2x faster` | "Connect Knowledge Catalog Context Sets, and the agent reads your governed recurring-revenue definitions first—90% fewer tokens, 2x faster, 43.8% accuracy." |
| **0:12–0:20** | FP&A Steward approves 90-day consumption true-up rule diff (`#1A73E8`). | **Stage 3: Steward Sign-Off** — `68.8%` Accuracy \| `Updated in seconds` | "Pricing model shifts? Your FP&A steward previews and approves the new ARR rule in seconds—no SQL rewrites—pushing accuracy to 68.8%." |
| **0:20–0:30** | `gross_arr_churn_rate` promoted from private memory to shared catalog after lineage & BigQuery check (`#1E8E3E`). | **Stage 4: Shared Catalog** — `81.2%` Accuracy \| `100% safety` *(Initial benchmark)* | "RevOps tests churn metrics in private Gemini Agent memory, and automated safety plus BigQuery checks promote trusted definitions to everyone—81.2% accuracy, 100% safety." |
