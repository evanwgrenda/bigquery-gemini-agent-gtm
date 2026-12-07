# Enterprise Discovery Framework & Objection Handling

> **Source of Truth & Attribution:** Grounded in the GoogleFDE benchmark published by Raghvender Arni (Builder at Google) — [LinkedIn Post](https://www.linkedin.com/feed/update/urn:li:activity:7535349290244935680/). Credits: Raghvender Arni, Andi Gutmans, Aparna Ramani, Upasana Pati, GoogleFDE.
> **Benchmark Caveat:** Initial benchmark; accuracy can be pushed even higher by running stronger evaluations on actual business data.
> **Proof & Scenario Rule:** Zero fabricated customer logos or fake quotes. Any vertical scenario used as an example below is explicitly labeled **Illustrative Use Case**.

---

## Part 1: High-Signal Discovery Call Framework

### 1.1 Qualification Questions (Mapped to the 4-Stage Progression)

| Discovery Dimension | High-Signal Question | What You Are Listening For | Stage Mapping |
| :--- | :--- | :--- | :--- |
| **Current Baseline** | *"When you point an LLM or BI copilot at your BigQuery tables today, what percentage of answers are truly trustworthy without an analyst double-checking the SQL?"* | Symptoms of **18.8% accuracy** / raw schema guessing, high retry rates, manual SQL auditing | Stage 1 |
| **Token & Latency Pain** | *"How much schema metadata, DDL, and example SQL are you stuffing into each prompt, and what is that doing to latency and token spend?"* | Context-window bloat (**54k tokens**), slow multi-turn responses, prompt-engineering fragility | Stage 1 → Stage 2 |
| **Semantic Governance** | *"Where do your canonical table joins, deprecated-column exclusions, and metric definitions live—in a governed catalog, or in tribal knowledge and Slack threads?"* | Need for **Knowledge Catalog + Context Sets** so agents read governed definitions first (**43.8%**, **90% fewer tokens**, **2x faster**) | Stage 2 |
| **Velocity of Rule Changes** | *"When finance, risk, or merchandising changes a business rule mid-quarter, how long does it take for your AI agent to reflect that change—seconds, or an engineering sprint?"* | Bottlenecked code/prompt deploys vs. **Steward preview & approval in seconds** (**68.8% accuracy**) | Stage 3 |
| **Memory & Safety** | *"How do individual analysts iterate on new metrics with an AI agent today without leaking rough notes or unverified logic to the rest of the org?"* | Fear of data/logic leakage vs. **Private-to-Shared Gemini Agent Memory** with automated safety + BigQuery checks (**81.2% accuracy**, **100% safety**) | Stage 4 |

---

### 1.2 Red Flags (Disqualifiers & Risk Signals)

- **No Golden Eval Set or Willingness to Build One:** If the prospect refuses to define 15–25 real business questions with known ground-truth answers during a pilot, you cannot prove the jump from Stage 1 (**18.8%**) to Stage 4 (**81.2%**).
- **Zero Steward Ownership:** If nobody from data governance, analytics engineering, or domain ops is willing to spend 15 minutes reviewing/approving proposed rule updates, Stage 3 (**Updated in seconds**) will stall.
- **"Magic Wand" Expectations:** Prospect expects **100%** accuracy on Day 1 without building Context Sets or running evaluations on their actual business data (violates the core initial-benchmark reality).
- **Purely Static Dashboarding:** Prospect only wants pre-canned pixel-perfect PDF reports with zero ad-hoc or conversational querying—no need for agentic SQL or Agent Memory.

---

### 1.3 The "Valid SQL, Wrong Answer" Diagnostic

Use this 5-minute live diagnostic on discovery calls to expose why raw Text-to-SQL fails in production:

1. **Ask for one notorious metric:** *"Pick one KPI that always causes arguments between two departments."*
2. **Trace the 4 failure modes of Stage 1 (Raw BigQuery Alone):**
   - **Cryptic Column Names:** Does the table have `amt_net_v2`, `rev_adj`, and `gross_total`? Raw agents guess.
   - **Old / Deprecated Rules:** Did the business change how refunds, trials, or write-offs are excluded last quarter? Raw agents mix old and new rules.
   - **Unverified Feeds:** Are staging, sandbox, or uncertified ingestion tables sitting in the same dataset? Raw agents query them indiscriminately.
   - **Future Dates / Partition Traps:** Do forecast rows or scheduled transactions share the same table with `dt > CURRENT_DATE()`? Raw agents sum future rows into actuals.
3. **Diagnosis Close:** *"That is why raw BigQuery alone scored **18.8% accuracy** at **54k tokens** in the initial GoogleFDE benchmark—not because the LLM forgot SQL syntax, but because syntax without governed Context Sets, live steward rules, and verified Agent Memory produces **valid SQL and the wrong answer**."*

*(Illustrative Use Case: In a retail promo margin query, raw SQL may compile cleanly against `sales_daily` while silently including an unverified staging feed and future-dated promo schedules—returning a plausible-looking margin number that fails finance reconciliation.)*

---

## Part 2: Executive-Ready Responses to Top 8 Enterprise Objections

### 1. Governance: *"We can't let an AI agent invent its own metric definitions."*
**Executive Response:**
We agree—and that is exactly why our architecture does not rely on raw LLM guesswork. In Stage 2, the agent reads governed **Knowledge Catalog Context Sets** (approved definitions and joins) before generating SQL. In Stage 3, any proposed rule update requires a **human data steward to preview and approve** it before propagation, which happens in **seconds** without code rewrites. In Stage 4, individual experimentation stays in **private Gemini Agent Memory** and only promotes to the shared catalog after passing **automated safety and BigQuery validation checks**, achieving **100% safety** in the initial benchmark.

### 2. Hallucinated SQL: *"We already tried Text-to-SQL and it hallucinated columns and wrong numbers."*
**Executive Response:**
That matches what the initial GoogleFDE benchmark measured at Stage 1: raw BigQuery alone achieved only **18.8% accuracy** because the model guessed cryptic columns, mixed old rules, queried unverified feeds, and pulled future dates. By layering **Context Sets** (43.8%), **Steward-approved dynamic rules** (68.8%), and **verified Agent Memory** (81.2%), you systematically eliminate the four root causes of "Valid SQL, Wrong Answer" rather than hoping a bigger prompt fixes bad context.

### 3. Token Cost: *"Sending our entire warehouse schema to an LLM on every question will blow up our token budget."*
**Executive Response:**
Raw schema dumping is expensive—Stage 1 averaged **54k tokens** per query in the initial benchmark. Connecting **Knowledge Catalog & Context Sets** (Stage 2) lets the agent read only the relevant governed definitions and joins first, cutting token usage by **90%** and running **2x faster**. You get higher accuracy at a fraction of the token footprint.

### 4. Stale Business Logic: *"Our business rules change every month—our semantic layer is always behind."*
**Executive Response:**
Traditional semantic layers fail when every definition tweak requires an engineering ticket, code rewrite, and deployment pipeline. With **Dynamic Rules + Human Review** (Stage 3), proposed rule updates are **previewed and approved by a steward in seconds**—no code rewrites, instant propagation with human sign-off, lifting initial benchmark accuracy from **43.8% to 68.8%**.

### 5. Data Leakage from Agent Memory: *"If the agent has memory, won't one analyst's rough notes or sensitive assumptions leak to everyone else?"*
**Executive Response:**
No—because **Gemini Agent Memory** enforces a strict boundary between **private memory** and the **shared catalog**. Analysts can test working metrics safely in private memory without leaking rough notes. A metric is promoted to the shared catalog for turn-one trusted answers only after passing **automated safety and BigQuery checks**, which delivered **100% safety** in the initial benchmark.

### 6. Migration Effort: *"We don't have six months to rebuild our entire data warehouse before seeing value."*
**Executive Response:**
You do not migrate BigQuery or rewrite pipelines. You layer **Knowledge Catalog Context Sets** and **Gemini Agent Memory** onto your existing BigQuery datasets. In a focused **2-week GoogleFDE pilot**, teams start with one high-value domain (15–25 real business questions), stand up Context Sets, wire the steward approval loop, and measure accuracy, token reduction, and safety directly on live BigQuery tables.

### 7. Multi-Cloud: *"We have data outside Google Cloud—does this lock us into a single-cloud island?"*
**Executive Response:**
BigQuery + Knowledge Catalog + Gemini Agent Memory is designed to deliver turn-one trusted answers where your BigQuery analytical workloads live today, without forcing you to rip-and-replace upstream systems. For multi-cloud environments, the right architectural question is where your governed analytical datasets reside and where your stewards manage canonical definitions—and we can scope a pilot around your BigQuery-resident domains first while evaluating federation or catalog integration boundaries cleanly.

### 8. Benchmark Skepticism: *"81.2% sounds good on paper, but how do we know those numbers aren't cherry-picked for a demo?"*
**Executive Response:**
We treat the **18.8% → 43.8% → 68.8% → 81.2%** progression transparently as an **initial benchmark**—and we explicitly note that **accuracy can be pushed even higher by running stronger evaluations on actual business data**. We never ask you to take a benchmark on faith: our 2-week pilot puts your own messy questions, cryptic columns, and changing rules into a side-by-side eval harness on Day 1 so you see your exact Stage 1 baseline vs. Stage 4 lift in your own environment.
