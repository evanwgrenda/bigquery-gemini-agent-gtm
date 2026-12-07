# Persona Tracks: BigQuery + Knowledge Catalog + Gemini Agent

> **Source of Truth Alignment:** All metrics, stage behaviors, and credits strictly adhere to `SOURCE_TRUTH.md`.  
> **Benchmark Caveat:** *Initial benchmark; accuracy can be pushed even higher by running stronger evaluations on actual business data.*  
> **Credits:** Raghvender Arni, Andi Gutmans, Aparna Ramani, Upasana Pati, GoogleFDE

---

## Persona 1: Chief Data Officer (CDO) / Head of Data

### Core Pain & Priority
- **Pain:** AI agents bypass years of governance work, querying raw tables directly—mixing old rules, unverified feeds, and future dates—eroding executive trust in data.
- **Priority:** Turn-one trusted answers, human-in-the-loop governance, and zero leakage of unverified work-in-progress metrics.

### Value Hook
> "Stop AI agents from guessing your business rules. Move from **18.8% accuracy** on raw tables to **81.2% accuracy** and **100% safety compliance**—with human-reviewed rules **updated in seconds** and zero rough notes leaking into shared truth."

### Top Proof Points
- **Stage 1 → Stage 4 Leap:** **18.8% → 81.2% accuracy** (*initial benchmark; higher with evaluations on actual business data*).
- **Human-in-the-Loop Governance (Stage 3):** Data stewards preview and approve rule updates without code rewrites—**68.8% accuracy**, **updated in seconds**.
- **Safe Promotion Gate (Stage 4):** Private Gemini Agent memory keeps rough notes isolated; automated safety + BigQuery checks promote only proven metrics to the shared catalog (**100% safety**).

### Objection Handling
| Objection | Response |
| :--- | :--- |
| *"Our data catalog already exists, but nobody keeps it updated."* | Stage 2 uses a **self-learning Knowledge Catalog powered by Context Sets**, and Stage 3 lets stewards preview and approve proposed rule updates **in seconds** without code rewrites—eliminating manual doc drift. |
| *"How do we prevent analysts' personal experiments from polluting enterprise metrics?"* | Stage 4 separates **private Gemini Agent memory** from the **Shared Catalog**. Analysts test working metrics privately; only metrics passing automated safety + BigQuery checks are promoted. |

---

## Persona 2: CIO / VP of Engineering

### Core Pain & Priority
- **Pain:** LLM-to-warehouse prototypes burn massive token budgets (**54k tokens** per query), run slowly, and create brittle custom glue code whenever business logic changes.
- **Priority:** Predictable unit economics, lower latency, zero-rewrite maintainability, and enterprise-grade safety.

### Value Hook
> "Cut agent token consumption by **90%** and run **2x faster**—while eliminating brittle SQL-agent prompt rewrites through governed Context Sets and steward-approved dynamic rules."

### Top Proof Points
- **Dramatic Efficiency (Stage 2):** **90% fewer tokens** (down from **54k tokens** in Stage 1) and **2x faster** execution by reading governed definitions and joins first.
- **Zero Code Rewrites (Stage 3):** Business rules are **updated in seconds** via steward preview and approval—no engineering sprint required for every metric change.
- **Production Safety (Stage 4):** **100% safety** compliance via automated safety + BigQuery checks before shared catalog promotion.

### Objection Handling
| Objection | Response |
| :--- | :--- |
| *"LLM agents on our warehouse are too slow and expensive at scale."* | Raw BigQuery alone burns **54k tokens** because the agent brute-forces schemas. Reading **Knowledge Catalog & Context Sets** first cuts tokens by **90%** and runs **2x faster** at **43.8% accuracy** in Stage 2 alone, scaling to **81.2%** by Stage 4. |
| *"Every time finance or ops changes a rule, engineering has to patch prompts or pipelines."* | Stage 3 decouples rule updates from code: stewards preview and approve proposed updates **in seconds** without code rewrites. |

---

## Persona 3: Head of AI / ML

### Core Pain & Priority
- **Pain:** Text-to-SQL agents plateau early because prompt engineering alone can't disambiguate enterprise semantics, leading to valid SQL with wrong answers (**18.8% accuracy**).
- **Priority:** Systematic accuracy progression, evaluation rigor, and persistent agent memory that doesn't hallucinate or leak.

### Value Hook
> "Prompt tuning won't fix raw schema guessing (**18.8% accuracy**). Grounding Gemini Agents in **Context Sets**, **Dynamic Rules**, and **Agent Memory** drives a measurable progression to **81.2% accuracy**—and even higher with stronger evaluations on your own data."

### Top Proof Points
- **4-Stage Measurable Progression:** **18.8% → 43.8% → 68.8% → 81.2% accuracy** (*initial benchmark; accuracy can be pushed even higher by running stronger evaluations on actual business data*).
- **Context-First Retrieval (Stage 2):** Reading governed definitions and joins first delivers **90% fewer tokens** and **2x faster** inference.
- **Memory Architecture (Stage 4):** Private Gemini Agent memory + automated safety + BigQuery verification yields **100% safety** on promoted metrics.

### Objection Handling
| Objection | Response |
| :--- | :--- |
| *"81.2% is good, but we need higher accuracy for our domain."* | This is an **initial benchmark**; accuracy can be pushed even higher by running stronger evaluations on your actual business data and iterating through Context Sets and Dynamic Rules. |
| *"Why not just use RAG over our SQL repo?"* | Static SQL RAG still mixes deprecated rules and unverified feeds. Our architecture pairs a **self-learning Knowledge Catalog** with **human-approved dynamic rules** (**updated in seconds**) and **automated BigQuery verification**. |

---

## Persona 4: Analytics Engineering Lead

### Core Pain & Priority
- **Pain:** Endless Slack pings asking "which table has the real revenue number?" and watching AI tools query deprecated tables, unverified feeds, or future-dated partitions.
- **Priority:** Enforcing canonical joins/definitions, fast metric iteration without breaking prod, and instant rule propagation.

### Value Hook
> "Stop agents from writing valid SQL against the wrong tables. Lock in canonical joins with **Context Sets**, approve rule changes **in seconds** without code rewrites, and test new metrics safely in private **Agent Memory**."

### Top Proof Points
- **Eliminates Schema Guesswork (Stage 1 → 2):** Stops agents from guessing cryptic columns or mixing old rules, unverified feeds, and future dates (**18.8% → 43.8% accuracy**, **90% fewer tokens**, **2x faster**).
- **Steward-Controlled Updates (Stage 3):** Preview and approve proposed rule updates without code rewrites—**68.8% accuracy**, **updated in seconds**.
- **Safe Sandbox to Prod (Stage 4):** Test working metrics in private Gemini Agent memory without leaking rough notes; automated safety + BigQuery checks promote proven metrics to the shared catalog (**81.2% accuracy**, **100% safety**).

### Objection Handling
| Objection | Response |
| :--- | :--- |
| *"We already manage definitions in code—will this create a second source of truth?"* | Stage 2–3 anchors the agent directly to governed definitions and joins, and stewards **preview and approve** updates before propagation (**updated in seconds**). Stage 4 validates metrics against **BigQuery** before promoting to the shared catalog. |
| *"My team needs a place to iterate on WIP metrics before they're official."* | That's exactly what **private Gemini Agent memory** in Stage 4 is for—test working metrics safely without leaking rough notes until automated safety + BigQuery checks promote them. |
