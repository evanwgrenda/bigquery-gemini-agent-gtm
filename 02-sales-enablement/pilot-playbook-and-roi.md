# 2-Week GoogleFDE Pilot Playbook & Token-Cost / Accuracy ROI Worksheet

> **Source of Truth & Attribution:** Grounded in the GoogleFDE benchmark published by Raghvender Arni (Builder at Google) — [LinkedIn Post](https://www.linkedin.com/feed/update/urn:li:activity:7535349290244935680/). Credits: Raghvender Arni, Andi Gutmans, Aparna Ramani, Upasana Pati, GoogleFDE.
> **Benchmark Caveat:** Initial benchmark; accuracy can be pushed even higher by running stronger evaluations on actual business data.
> **Proof & Compliance Rule:** Zero fabricated customer logos or fake quotes. All customer ROI inputs below are clearly marked as customizable placeholders.

---

## Part 1: 2-Week "Context Sets + Agent Memory" GoogleFDE Pilot Plan

### Pilot Objective
Prove, on the customer's actual BigQuery tables and real business questions, the progression from **Stage 1 (Raw BigQuery Alone)** to **Stage 4 (Agent Memory + Shared Catalog)**—measuring accuracy lift, token reduction, latency speedup, steward update speed, and safety compliance.

### Pilot Team & Roles
- **GoogleFDE / Solutions Architect:** Configures Knowledge Catalog Context Sets, Gemini Agent Memory promotion pipeline, and automated eval harness.
- **Customer Data Steward (1 person, ~30 min/day):** Owns canonical business rules, previews/approves Stage 3 rule updates, and validates ground-truth SQL.
- **Customer Data/Platform Engineer (1 person):** Grants scoped read access to target BigQuery datasets and verifies BigQuery dry-run/validation checks.
- **Pilot Sponsor (VP Data / Head of Analytics):** Signs off on Day 10 exit criteria and production rollout plan.

---

### Day 1–10 Execution Milestones

#### Week 1: Baseline, Context Sets & Live Steward Loop (Stages 1–3)

| Day | Milestone | Key Activities | Concrete Output |
| :--- | :--- | :--- | :--- |
| **Day 1** | **Scope & Golden Eval Set** | Select 1 high-impact domain (e.g., 5–10 core BigQuery tables). Collect 20–30 real business questions, including edge cases (deprecated rules, unverified feeds, date boundaries). | Signed-off Golden Eval Set with steward-verified ground-truth SQL & expected answers. |
| **Day 2** | **Stage 1 Baseline Run** | Run Gemini Agent against **Raw BigQuery Alone** (no Context Sets, no memory). Log baseline accuracy, tokens/query, and latency. | Stage 1 Baseline Report (expect "Valid SQL, Wrong Answer" failures similar to the **18.8% accuracy / 54k tokens** initial benchmark). |
| **Day 3** | **Knowledge Catalog & Context Sets** | Author and attach governed Context Sets: canonical table/column descriptions, approved join paths, and certified-table filters. | Governed Context Sets live in Knowledge Catalog. |
| **Day 4** | **Stage 2 Benchmark Run** | Re-run the exact Golden Eval Set with **Knowledge Catalog & Context Sets** enabled. Compare accuracy, token count, and latency against Day 2. | Stage 2 Delta Report (benchmark reference: **43.8% accuracy**, **90% fewer tokens**, **2x faster**). |
| **Day 5** | **Stage 3 Dynamic Rules & Steward Review** | Introduce 3–5 mid-flight business rule changes (e.g., new exclusion filter, fiscal-calendar rule). Have the Data Steward preview and approve updates without rewriting code. Re-run evals. | Stage 3 Verification Log proving rule updates **in seconds** with human sign-off (benchmark reference: **68.8% accuracy**). |

#### Week 2: Private-to-Shared Agent Memory, Safety Gate & Executive Readout (Stage 4)

| Day | Milestone | Key Activities | Concrete Output |
| :--- | :--- | :--- | :--- |
| **Day 6** | **Private Agent Memory Setup** | Enable private Gemini Agent Memory for 2–3 pilot analysts. Test edge-case working metrics privately and verify rough notes do not leak to other users. | Isolation test confirming zero cross-user leakage of unverified private notes. |
| **Day 7** | **Automated Safety + BigQuery Promotion Gate** | Configure automated safety checks and BigQuery validation (schema/partition/dry-run checks) required before promoting a private metric to the Shared Catalog. | Automated promotion pipeline active; failed/unsafe rules blocked automatically. |
| **Day 8** | **Stage 4 Benchmark & Turn-One Test** | Promote verified metrics to the Shared Catalog. Re-run the Golden Eval Set + fresh turn-one user queries. | Stage 4 Benchmark Report (benchmark reference: **81.2% accuracy**, **100% safety**). |
| **Day 9** | **Adversarial & Stronger Eval Pass** | Run adversarial prompts (unverified feeds, future dates, conflicting rules) and expanded domain questions to push accuracy even higher on actual business data. | Hardened Eval Report + ROI model populated with actual pilot telemetry. |
| **Day 10** | **Executive Readout & Go/No-Go** | Present 4-stage progression (Accuracy, Tokens, Latency, Safety) to Pilot Sponsor. Review production scaling plan. | Signed Pilot Exit Checklist & Phase 2 Production Roadmap. |

---

### Eval Harness Design
To avoid subjective "vibe checks," the GoogleFDE pilot uses a deterministic 4-dimension eval harness run identically across Stages 1, 2, 3, and 4:
1. **Execution & Semantic Accuracy (%):** Generated SQL executes cleanly on BigQuery *and* matches the steward-verified ground-truth result set (catching "Valid SQL, Wrong Answer" failures).
2. **Token Efficiency (Tokens / Query):** Total input + output tokens consumed per user turn, tracking the drop from raw schema dumps (**54k tokens** in initial benchmark) to governed Context Sets (**90% fewer tokens**).
3. **End-to-End Latency (Seconds):** Wall-clock time from question to verified answer (**2x faster** in initial benchmark Stage 2).
4. **Safety & Governance Compliance (%):** Zero queries hitting unverified/restricted tables, zero leaked private memory notes, and 100% adherence to steward-approved rules (**100% safety** in initial benchmark Stage 4).

### Pilot Exit Criteria (Production Go-Live Gate)
- [ ] **Accuracy Lift:** Measurable multi-stage accuracy gain over the Stage 1 raw BigQuery baseline on the customer's Golden Eval Set.
- [ ] **Token & Speed Gain:** Verified reduction in tokens/query and faster response latency with Context Sets active.
- [ ] **Steward Velocity:** Demonstrated rule preview + human approval + propagation **in seconds** without code rewrites.
- [ ] **Safety Gate:** **100%** pass rate on automated safety + BigQuery validation checks for all metrics promoted from private memory to the shared catalog.

---

## Part 2: Token-Cost & Accuracy ROI Worksheet

> **Important Benchmark Caveat:** The reference baseline metrics below (**18.8% → 81.2% accuracy**, **54k tokens → 90% fewer tokens**, **2x faster**, **100% safety**) are from the **initial GoogleFDE benchmark**. Accuracy can be pushed even higher by running stronger evaluations on actual business data. Replace all `[Customer Input]` cells with actual telemetry from Day 2 and Day 8 of the pilot.

### Section A: Customizable Customer Inputs

| Parameter | Variable | Benchmark Reference | Customer Input (Customize Here) |
| :--- | :---: | :---: | :--- |
| Active analytics / business users | `U` | — | `[Customer Input: e.g., 250 users]` |
| Agent queries per user per month | `Q_user` | — | `[Customer Input: e.g., 40 queries/mo]` |
| **Total Monthly Queries** (`U × Q_user`) | `Q_total` | — | `[Customer Input: e.g., 10,000 queries/mo]` |
| Stage 1 tokens per query (Raw BigQuery) | `T_raw` | **54,000 tokens** | `[Customer Input: Day 2 measured avg]` |
| Stage 2+ token reduction factor | `R_tok` | **90% fewer tokens** | `[Customer Input: Day 4/8 measured %]` |
| Blended LLM token cost ($ per 1M tokens) | `C_1M` | — | `[Customer Input: e.g., $X.XX / 1M]` |
| Stage 1 accuracy (Raw BigQuery) | `A_1` | **18.8%** | `[Customer Input: Day 2 measured %]` |
| Stage 4 accuracy (Memory + Shared Catalog) | `A_4` | **81.2%** | `[Customer Input: Day 8 measured %]` |
| Avg analyst minutes to manually fix/verify a wrong answer | `M_fix` | — | `[Customer Input: e.g., 20 mins]` |
| Fully loaded analyst hourly rate ($/hr) | `W_hr` | — | `[Customer Input: e.g., $85/hr]` |
| Avg engineering hours per rule change (without Stage 3) | `H_eng` | — | `[Customer Input: e.g., 4 hrs]` |
| Business rule changes per month | `N_rules` | — | `[Customer Input: e.g., 12 rules/mo]` |

---

### Section B: ROI Calculation Formulas & Benchmark Illustration

*Note: The "Benchmark Illustration" column uses the initial GoogleFDE benchmark ratios (`54k tokens`, `90% fewer tokens`, `18.8% → 81.2% accuracy`, `Updated in seconds`) paired with clearly labeled illustrative operational assumptions.*

| Value Driver | Formula | Benchmark / Operational Impact |
| :--- | :--- | :--- |
| **1. Monthly Token Volume (Raw)** | `Q_total × T_raw` | At **54k tokens/query**, 10,000 queries/mo = **540M tokens/mo** |
| **2. Monthly Token Volume (Context Sets)** | `Q_total × T_raw × (1 - R_tok)` | With **90% fewer tokens** (**5.4k tokens/query**), 10,000 queries/mo = **54M tokens/mo** (**486M tokens/mo saved**) |
| **3. Monthly Token Spend Saved ($)** | `(Tokens_Raw - Tokens_Ctx) / 1,000,000 × C_1M` | `486 × C_1M` saved every month, plus **2x faster** response times |
| **4. Wrong Answers Eliminated / Month** | `Q_total × (A_4 - A_1)` | Moving from **18.8% → 81.2%** (+62.4 pts) eliminates **6,240 wrong answers/mo** per 10,000 queries |
| **5. Analyst Rework Hours Saved / Month** | `(Wrong_Eliminated × M_fix) / 60` | Even if only 25% of wrong answers required manual analyst triage, that saves hundreds of analyst hours/mo |
| **6. Steward Rule-Update Agility** | `N_rules × H_eng` | Replacing engineering code rewrites with **Steward preview & approval in seconds** eliminates `N_rules × H_eng` engineering hours/mo |
| **7. Governance & Safety Risk Reduction** | Qualitative + Audit Gate | **100% safety** compliance via private-to-shared memory promotion with automated safety + BigQuery checks |

---

### Section C: Executive Summary Sign-Off Table (Populate on Day 10)

| Metric | Stage 1 (Day 2 Baseline) | Stage 4 (Day 8 Pilot Result) | Initial Benchmark Reference |
| :--- | :---: | :---: | :--- |
| **Query Accuracy** | `[Day 2 %]` | `[Day 8 %]` | `18.8%` → `81.2%` *(initial benchmark)* |
| **Tokens / Query** | `[Day 2 Tokens]` | `[Day 8 Tokens]` | `54k tokens` → `90% fewer tokens` |
| **Latency** | `[Day 2 sec]` | `[Day 8 sec]` | `2x faster` (Stage 2+) |
| **Rule Update Time** | `[Current days/hrs]` | `[Day 5 seconds]` | `Updated in seconds` (Stage 3) |
| **Safety Compliance** | `[Day 2 %]` | `[Day 8 %]` | `100% safety` (Stage 4) |
