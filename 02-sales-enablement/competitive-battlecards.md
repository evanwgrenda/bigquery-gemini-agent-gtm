# Competitive Battlecards: BigQuery + Knowledge Catalog Context Sets + Gemini Agent Memory

> **Source of Truth & Attribution:** Grounded in the GoogleFDE benchmark published by Raghvender Arni (Builder at Google) — [LinkedIn Post](https://www.linkedin.com/feed/update/urn:li:activity:7535349290244935680/). Credits: Raghvender Arni, Andi Gutmans, Aparna Ramani, Upasana Pati, GoogleFDE.
> **Benchmark Caveat:** Initial benchmark; accuracy can be pushed even higher by running stronger evaluations on actual business data.
> **Competitive Integrity Rule:** Comparisons below are strictly architectural and operational. Zero fabricated customer logos, zero fake quotes, and zero unverified competitor claims.

---

## Executive Positioning Summary

Most enterprise data-agent deployments stall at the **"Valid SQL, Wrong Answer"** problem: the LLM generates syntactically valid SQL against raw tables, but guesses cryptic column names, mixes deprecated business rules, pulls unverified feeds, or includes future-dated records.

In the initial GoogleFDE benchmark, **BigQuery + Knowledge Catalog Context Sets + Gemini Agent Memory** progressed across four architectural stages:

| Stage | Architecture | Accuracy | Efficiency / Speed | Governance / Safety |
| :--- | :--- | :--- | :--- | :--- |
| **Stage 1** | Raw BigQuery Alone | **18.8%** | **54k tokens** | Guesses cryptic columns; mixes old rules, unverified feeds, future dates |
| **Stage 2** | Knowledge Catalog & Context Sets | **43.8%** | **90% fewer tokens** \| **2x faster** | Self-learning catalog; agent reads governed definitions & joins first |
| **Stage 3** | Dynamic Rules + Human Review | **68.8%** | **Updated in seconds** | Steward previews & approves updates without code rewrites |
| **Stage 4** | Agent Memory + Shared Catalog | **81.2%** | Turn-one trusted answers | **100% safety**; private-to-shared promotion via automated safety + BigQuery checks |

*Note: Initial benchmark; accuracy can be pushed even higher by running stronger evaluations on actual business data.*

---

## Battlecard 1: vs. Raw Text-to-SQL / DIY RAG

### Architectural Reality
Engineering teams often start by pointing an LLM at raw `INFORMATION_SCHEMA` metadata or stuffing table DDLs and wiki snippets into a custom vector-RAG prompt. Without governed Context Sets, a dynamic steward loop, or structured memory promotion, the agent is forced to infer business semantics from raw schema structure on every turn.

### Why Our Stack Wins
1. **Eliminates Schema Guessing & Token Bloat (Stage 1 → Stage 2):** Instead of dumping 54k tokens of raw schema and hoping the model guesses the right join, the agent reads governed Knowledge Catalog Context Sets first—cutting token usage by **90%**, running **2x faster**, and lifting initial benchmark accuracy from **18.8% to 43.8%**.
2. **Steward Updates in Seconds Without Code Rewrites (Stage 3):** DIY RAG pipelines require re-indexing vector stores, editing prompt templates, and redeploying code whenever a business rule changes. Knowledge Catalog lets a data steward preview and approve rule updates **in seconds** with human sign-off, lifting accuracy to **68.8%**.
3. **Private-to-Shared Memory Promotion (Stage 4):** DIY RAG either has no persistent user memory or risks leaking unverified analyst scratchpads into shared prompts. Gemini Agent Memory isolates private working metrics and promotes proven definitions to the shared catalog only after passing automated safety + BigQuery validation checks (**81.2% accuracy**, **100% safety**).

### Where They Win / How to Counter
- **Where They Win:** Fast initial weekend prototype; zero upfront catalog setup; full flexibility for teams that already maintain a bespoke internal semantic layer and custom evaluation harness.
- **How to Counter:** Acknowledge the speed of a raw prototype, then pivot to the **18.8% accuracy / 54k tokens** wall. Ask how they handle a Monday-morning definition change (e.g., promo exclusion or fiscal calendar shift) without an engineer rewriting prompts or re-chunking RAG embeddings, and how they prevent analysts' rough notes from polluting shared answers.

### Landmines to Plant
- *"Syntactically valid SQL is easy; semantically correct SQL against evolving enterprise tables is the hard part."*
- *"Every time you stuff raw schemas into a RAG context window, you pay a 10x token tax and still risk mixing unverified feeds or future dates."*
- *"If a business rule changes today, does a business steward fix it in seconds with an audit trail, or does it sit in an engineering sprint backlog?"*

### Trap-Setting Discovery Questions
1. *"When your current Text-to-SQL prototype writes valid SQL that returns the wrong business number, how do you trace whether it picked an unverified table, an old rule, or a bad join?"*
2. *"How many tokens per query are you burning right now just passing schema definitions and example SQL into the prompt?"*
3. *"If an analyst discovers a working edge-case filter in a chat session, how does that insight safely become a governed, team-wide standard without leaking their rough notes?"*

---

## Battlecard 2: vs. Snowflake Cortex Analyst

### Architectural Reality
Snowflake Cortex Analyst pairs Snowflake's managed LLM inference with file-based **Semantic Views / YAML semantic models** stored in Snowflake stages. It is tightly coupled to Snowflake-resident data and requires maintaining declarative semantic model specifications alongside Snowflake's platform governance.

### Why Our Stack Wins
1. **Self-Learning Catalog vs. Static YAML Maintenance:** Knowledge Catalog Context Sets are built for continuous learning and governance across BigQuery. Rather than relying solely on manually authored static YAML files to bridge schema gaps, Context Sets work alongside dynamic steward review (**43.8% → 68.8% accuracy**) so rules evolve as business logic changes.
2. **Human-in-the-Loop Rule Updates in Seconds:** When business logic shifts, stewards can preview and approve proposed updates in Knowledge Catalog **in seconds** without rewriting application code or waiting on Git/YAML release cycles.
3. **Structured Private-to-Shared Agent Memory:** Gemini Agent's memory model separates **private exploration** (where individual analysts test working metrics safely without leaking rough notes) from **shared catalog truth** (promoted only after automated safety + BigQuery verification checks, reaching **81.2% accuracy** and **100% safety**).
4. **Token & Latency Discipline:** Grounding the agent in governed Context Sets first cuts token consumption by **90%** (from **54k tokens**) and delivers answers **2x faster**, avoiding bloated schema-context passes.

### Where They Win / How to Counter
- **Where They Win:** Existing Snowflake-first enterprises with heavy investment in Snowflake Horizon, Cortex-native SQL workflows, and teams already comfortable authoring and versioning Snowflake Semantic Views / YAML specs.
- **How to Counter:** Avoid arguing about Snowflake's SQL engine. Focus on **operational agility and memory governance**: ask how quickly a non-engineering data steward can preview, approve, and propagate a changed business rule without a YAML/code deployment cycle, and how individual analysts safely iterate on experimental metrics before promoting them to org-wide truth.

### Landmines to Plant
- *"Static semantic files age the moment the business changes a definition; you need a steward loop that previews and approves updates in seconds."*
- *"Without a private-to-shared memory promotion gate backed by automated safety and BigQuery checks, teams either block self-service iteration or risk unvetted metric drift."*
- *"Evaluate accuracy on your actual messy business questions—including deprecated rules, unverified feeds, and date-boundary traps—not clean demo schemas."*

### Trap-Setting Discovery Questions
1. *"When a finance or ops definition changes mid-quarter, who updates your semantic YAML—and how long does preview, approval, and rollout take?"*
2. *"Where do your analysts test unverified metric hypotheses today, and what automated safety and SQL checks gate those metrics before the rest of the company relies on them?"*
3. *"How are you measuring token cost, latency, and semantic accuracy across multi-table joins as your catalog grows?"*

---

## Battlecard 3: vs. Databricks Genie

### Architectural Reality
Databricks Genie provides a conversational BI experience over **Unity Catalog** tables, relying on curated table/column metadata, sample SQL queries, and space-level instructions within Databricks AI/BI workspaces. Its governance and execution model is centered on Databricks SQL warehouses and Unity Catalog assets.

### Why Our Stack Wins
1. **End-to-End 4-Stage Progression on BigQuery:** Organizations standardized on BigQuery and Google Cloud get native integration across **BigQuery + Knowledge Catalog Context Sets + Gemini Agent Memory**, eliminating the need to replicate or federate BigQuery datasets into a separate lakehouse workspace just to enable conversational analytics.
2. **Automated Private-to-Shared Promotion Gate (100% Safety):** Rather than relying purely on manual workspace curation or ad-hoc space instructions that can drift across rooms, Gemini Agent Memory enforces a clear boundary: private working memory for safe experimentation, and automated safety + BigQuery validation checks before any metric is promoted to the shared catalog (**81.2% accuracy**, **100% safety**).
3. **Steward Preview & Instant Propagation:** Knowledge Catalog's Stage 3 workflow lets stewards preview proposed rule updates and approve them **in seconds** with human sign-off—keeping pace with fast-changing business logic (**68.8% accuracy**).
4. **90% Token Reduction & 2x Speedup:** Reading governed definitions and joins from Context Sets first avoids raw-schema guesswork (**18.8% / 54k tokens → 43.8% / 90% fewer tokens / 2x faster**).

### Where They Win / How to Counter
- **Where They Win:** Lakehouse-centric organizations whose primary analytical workloads, Delta tables, and governance already live in Databricks Unity Catalog and Databricks SQL.
- **How to Counter:** Do not force a lakehouse migration debate. Position BigQuery + Knowledge Catalog + Gemini Agent where the enterprise's **BigQuery analytical data and Google Workspace/Cloud workflows already live**. Emphasize that replicating governed BigQuery tables into another platform just for an AI chat interface creates governance duplication and latency—whereas Context Sets + Agent Memory deliver turn-one trusted answers directly on BigQuery.

### Landmines to Plant
- *"Every extra copy or federation hop between your data warehouse and your AI agent introduces stale logic and governance drift."*
- *"Space-level prompt instructions don't scale like a governed Context Set with steward preview/approval and automated safety + BigQuery promotion checks."*
- *"Ask to see how experimental analyst notes are kept private until verified—not mixed into shared workspace instructions."*

### Trap-Setting Discovery Questions
1. *"If your core operational and reporting datasets already live in BigQuery, what is the governance and latency cost of syncing them into an external BI space?"*
2. *"When an AI space accumulates dozens of ad-hoc instructions over six months, how do you prevent conflicting rules and verify 100% safety before users act on turn-one answers?"*
3. *"Can your business stewards preview the exact impact of a rule change and approve it in seconds without touching code?"*
