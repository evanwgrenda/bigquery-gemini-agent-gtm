# Positioning Framework: From Guessing SQL to Governed Agent Truth

> **Source of Truth Alignment:** All metrics, stage behaviors, and credits strictly adhere to `SOURCE_TRUTH.md`.  
> **Credits:** Raghvender Arni (Builder at Google), Andi Gutmans, Aparna Ramani, Upasana Pati, GoogleFDE  
> **Reference:** [LinkedIn Post](https://www.linkedin.com/feed/update/urn:li:activity:7535349290244935680/)

---

## 1. Category Narrative: "From Guessing SQL to Governed Agent Truth"

### The Core Problem
Enterprise AI agents connected directly to raw cloud data warehouses don't fail because they can't write SQL—they fail because **valid SQL is not the same as the right business answer**.

When an agent queries raw BigQuery tables alone, it guesses cryptic column names, mixes deprecated business rules, pulls from unverified feeds, and accidentally includes future dates. In an initial benchmark, raw BigQuery alone yields just **18.8% accuracy** while burning **54k tokens** per run.

### The Category Shift
The market is shifting from **"Text-to-SQL Copilots"** (which treat schema guessing as a prompt-engineering problem) to **"Governed Agent Truth"** (which treats enterprise data context as a living, governed system).

By pairing **BigQuery** with an intelligent **Knowledge Catalog + Context Sets**, **Dynamic Rules with Human Review**, and **Gemini Agent Memory + Shared Catalog**, organizations move from fragile table-guessing (**18.8% accuracy**) to turn-one trusted, shared answers (**81.2% accuracy**, **90% fewer tokens**, **2x faster**, **100% safety compliance**).

> **Benchmark Caveat:** *Initial benchmark; accuracy can be pushed even higher by running stronger evaluations on actual business data.*

---

## 2. The 4 Value Pillars (Mapped to Stages 1–4)

| Stage | Value Pillar | Core Capability | Verified Benchmark |
| :--- | :--- | :--- | :--- |
| **Stage 1** | **Expose the Cost of Guessing** *(Baseline)* | Raw BigQuery alone guesses cryptic column names; writes valid SQL that gives the wrong answer (mixes old rules, unverified feeds, future dates). | **18.8% Accuracy**<br>**54k Tokens** |
| **Stage 2** | **Ground Agents in Governed Context** | Self-learning **Knowledge Catalog & Context Sets** let the agent read governed definitions and verified table joins before writing a single line of SQL. | **43.8% Accuracy**<br>**90% Fewer Tokens**<br>**2x Faster** |
| **Stage 3** | **Adapt Rules in Seconds with Human Sign-Off** | **Dynamic Rules + Human Review** lets data stewards preview and approve proposed rule updates without code rewrites—propagating changes instantly with human governance. | **68.8% Accuracy**<br>**Updated in Seconds** |
| **Stage 4** | **Scale Institutional Memory Safely** | **Gemini Agent Memory + Shared Catalog** lets team members test working metrics privately without leaking rough notes; automated safety + BigQuery checks promote proven metrics to the shared catalog for turn-one trusted answers. | **81.2% Accuracy**<br>**100% Safety** |

---

## 3. Elevator Pitches

### 15-Second Pitch (Executive Hook)
> "AI agents fail on raw data warehouses not because they write bad SQL, but because they guess business rules—scoring just **18.8% accuracy** at **54k tokens**. Connecting **BigQuery** with **Knowledge Catalog + Context Sets** and **Gemini Agent Memory** takes accuracy to **81.2%**, cuts tokens by **90%**, runs **2x faster**, and enforces **100% safety**." *(Initial benchmark; accuracy can be pushed even higher on actual business data.)*

### 60-Second Pitch (Discovery & Qualification)
> "Most teams think connecting an AI agent to BigQuery is a prompting problem. In reality, raw BigQuery alone hits only **18.8% accuracy** and burns **54k tokens** because the agent guesses cryptic columns and mixes old rules, unverified feeds, and future dates.
>
> Our 4-stage architecture turns that into **Governed Agent Truth**:
> 1. **Knowledge Catalog & Context Sets** give agents governed definitions and verified joins first—jumping to **43.8% accuracy**, **90% fewer tokens**, and **2x faster** execution.
> 2. **Dynamic Rules + Human Review** let stewards preview and approve rule updates without code rewrites—reaching **68.8% accuracy** and **updated in seconds**.
> 3. **Gemini Agent Memory + Shared Catalog** lets analysts test metrics privately, then promotes proven metrics via automated safety and BigQuery checks—delivering **81.2% accuracy** and **100% safety**.
>
> *Note: This is an initial benchmark; accuracy can be pushed even higher by running stronger evaluations on actual business data.*"

### 3-Minute Pitch (Full Narrative & Architecture Walkthrough)
> **The Trap:** Every enterprise wants conversational analytics over BigQuery. Yet when you point an agent at raw tables, it writes syntactically valid SQL that returns the wrong business answer. It doesn't know which revenue table is deprecated, which feed is unverified, or that future-dated rows must be excluded. In our initial benchmark, Stage 1 (Raw BigQuery Alone) achieves just **18.8% accuracy** while consuming **54k tokens**.
>
> **The Progression to Governed Agent Truth:**
> - **Stage 2 — Knowledge Catalog & Context Sets:** Instead of brute-forcing raw schemas, the agent reads governed definitions and table joins first from a self-learning Knowledge Catalog powered by Context Sets. Result: **43.8% accuracy**, **90% fewer tokens**, and **2x faster** responses.
> - **Stage 3 — Dynamic Rules + Human Review:** Business rules change constantly. Instead of filing engineering tickets for code rewrites, a data steward previews and approves proposed rule updates—propagating them across the catalog **updated in seconds** with human sign-off. Result: **68.8% accuracy**.
> - **Stage 4 — Agent Memory + Shared Catalog:** Individual team members use private Gemini Agent memory to iterate on working metrics safely without polluting shared truth or leaking rough notes. Once a metric is proven, automated safety and BigQuery checks promote it to the shared catalog so the whole organization gets turn-one trusted answers. Result: **81.2% accuracy** and **100% safety**.
>
> **Proof Discipline:** Built and benchmarked by **Raghvender Arni**, **Andi Gutmans**, **Aparna Ramani**, **Upasana Pati**, and **GoogleFDE**. This is an initial benchmark—running stronger evaluations on your actual business data can push accuracy even higher.

---

## 4. "Why Now"

1. **Agents Are Moving from Demo to Production:** Prototype text-to-SQL bots could tolerate hallucinated joins; production decision agents cannot. **18.8% accuracy** is a non-starter for enterprise trust.
2. **Token & Latency Economics Matter at Scale:** Burning **54k tokens** per query makes multi-turn agent workflows prohibitively slow and expensive. Cutting tokens by **90%** and running **2x faster** via Context Sets makes agentic BI economically viable.
3. **Business Rules Change Faster Than Engineering Sprints:** Static dbt/SQL documentation drifts immediately. **Dynamic Rules + Human Review** (**updated in seconds**) bridges governance speed with business agility.
4. **Memory Without Governance Leaks Risk:** Teams need private scratchpads to experiment, paired with automated safety + BigQuery promotion gates (**100% safety**) before anything becomes shared enterprise truth.

---

## 5. Proof Discipline & Compliance Rules

- **Strict Metric Fidelity:** Always cite exact verified figures (`18.8%`, `54k tokens`, `43.8%`, `90% fewer tokens`, `2x faster`, `68.8%`, `updated in seconds`, `81.2%`, `100% safety`). Never round, extrapolate, or invent intermediate numbers.
- **Mandatory Benchmark Caveat:** Every external deck, brief, and pitch citing these numbers MUST include: *"Initial benchmark; accuracy can be pushed even higher by running stronger evaluations on actual business data."*
- **Zero Fabrication:** Never invent customer logos, deployments, or quotes.
- **Scenario Labeling:** Any vertical or industry example MUST be explicitly labeled **"Illustrative Use Case"**.
- **Attribution:** Credit **Raghvender Arni**, **Andi Gutmans**, **Aparna Ramani**, **Upasana Pati**, and **GoogleFDE**.
