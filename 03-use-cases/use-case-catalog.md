# Enterprise Use Case Catalog: BigQuery + Knowledge Catalog + Gemini Agent

> **Illustrative Scenarios Notice:** Every vertical scenario below is an **Illustrative Use Case** designed to demonstrate the 4-stage progression on BigQuery + Knowledge Catalog (Context Sets) + Gemini Agent Memory. Zero fabricated customer logos or fake quotes are used.

## Benchmark Foundation & Attribution

- **Core Thesis:** Connecting an intelligent data catalog (Knowledge Catalog + Context Sets) and Gemini Agent's memory to BigQuery takes AI agents from guessing raw tables (**18.8% accuracy**) to trusted, shared answers (**81.2% accuracy**, **90% fewer tokens**, **100% safety compliance**).
- **4-Stage Progression Benchmarks:**
  - **Stage 1 — Raw BigQuery Alone:** `18.8%` Accuracy | `54k tokens`
  - **Stage 2 — Knowledge Catalog & Context Sets:** `43.8%` Accuracy | `90% fewer tokens` | `2x faster`
  - **Stage 3 — Dynamic Rules + Human Review:** `68.8%` Accuracy | `Updated in seconds`
  - **Stage 4 — Agent Memory + Shared Catalog:** `81.2%` Accuracy | `100% safety`
- **Benchmark Caveat:** Initial benchmark; accuracy can be pushed even higher by running stronger evaluations on actual business data.
- **Credits:** Raghvender Arni (Builder at Google), Andi Gutmans, Aparna Ramani, Upasana Pati, GoogleFDE.
- **Source Post:** [LinkedIn — BigQuery + Knowledge Catalog + Gemini Agent](https://www.linkedin.com/feed/update/urn:li:activity:7535349290244935680/)

---

## UC-01: FinServ Risk & Regulatory Reporting *(Illustrative Use Case)*

**Persona:** Risk Analytics Lead / Regulatory Reporting Steward  
**Business Question:** *"What is our net Basel-eligible Tier-1 credit exposure across active commercial counterparties as of yesterday's close?"*  
**Why Raw SQL Fails:** Financial data warehouses contain legacy exposure tables (`exp_raw_v1`), unverified intraday feeds (`feed_stage_intraday`), pending/reversed postings, and forward-dated maturity hedges. An agent guessing column names writes syntactically valid SQL that mixes unverified feeds and future-dated records.

### Stage 1 — Raw BigQuery Alone (`18.8%` Accuracy | `54k tokens`)
The agent scans dozens of `fin_risk.*` schemas (`54k tokens` of schema metadata), guesses cryptic columns (`amt_usd_eq`, `sts_cd`), and misses the intraday feed filter and reporting cutoff date.

```sql
-- Stage 1: Valid SQL, Wrong Answer
-- Mixes unverified intraday feeds, reversed trades, and future-dated hedges
SELECT
  counterparty_id,
  SUM(amt_usd_eq) AS total_exposure_usd
FROM `fin_risk.exp_raw_v1`
WHERE sts_cd IN ('A', 'P')
GROUP BY counterparty_id;
```
**Failure Mode:** Returns inflated exposure by including `'P'` (pending/unverified intraday feed) and forward-dated settlements (`settlement_dt > CURRENT_DATE()`), producing a plausible-looking regulatory table that fails audit reconciliation.

### Stage 2 — Knowledge Catalog & Context Sets (`43.8%` Accuracy | `90% fewer tokens` | `2x faster`)
The agent reads the governed **FinServ Risk Context Set** in Knowledge Catalog first—cutting prompt bloat by **90% fewer tokens** and running **2x faster**. The Context Set binds `net_tier1_exposure_usd` to the certified view and enforces approved joins.

```yaml
# Knowledge Catalog Context Set: fin_risk.tier1_credit_exposure
metric: net_tier1_exposure_usd
certified_source: fin_risk.v_certified_eod_exposure
join_key: counterparty_id -> fin_ref.v_basel_counterparties.counterparty_id
required_filters:
  - "feed_verification_status = 'VERIFIED_EOD'"
  - "posting_status = 'SETTLED'"
  - "as_of_date = DATE_SUB(CURRENT_DATE('America/New_York'), INTERVAL 1 DAY)"
```

```sql
-- Stage 2: Grounded in Context Set
SELECT
  e.counterparty_id,
  c.basel_tier_class,
  SUM(e.net_exposure_usd) AS net_tier1_exposure_usd
FROM `fin_risk.v_certified_eod_exposure` AS e
INNER JOIN `fin_ref.v_basel_counterparties` AS c
  ON e.counterparty_id = c.counterparty_id
WHERE e.feed_verification_status = 'VERIFIED_EOD'
  AND e.posting_status = 'SETTLED'
  AND e.as_of_date = DATE_SUB(CURRENT_DATE('America/New_York'), INTERVAL 1 DAY)
GROUP BY e.counterparty_id, c.basel_tier_class;
```

### Stage 3 — Dynamic Rules + Human Review (`68.8%` Accuracy | `Updated in seconds`)
Mid-quarter, a new regulatory circular reclassifies sovereign-backed repo collateral haircuts (`haircut_tier = 'SOV_REPO_2026'`). Instead of waiting for a data engineering sprint, the **Regulatory Steward** previews the proposed Context Set rule diff and approves it—propagating **updated in seconds** without code rewrites.

```diff
# Steward Preview & Approval (Updated in seconds, zero code rewrite)
  metric: net_tier1_exposure_usd
  required_filters:
    - "feed_verification_status = 'VERIFIED_EOD'"
    - "posting_status = 'SETTLED'"
    - "as_of_date = DATE_SUB(CURRENT_DATE('America/New_York'), INTERVAL 1 DAY)"
+   - "NOT (instrument_type = 'REPO' AND collateral_class = 'SOVEREIGN' AND haircut_pct < 0.02)"
```

### Stage 4 — Agent Memory + Shared Catalog (`81.2%` Accuracy | `100% safety`)
A risk analyst tests a custom **Stressed Netting Ratio** in **private Gemini Agent memory** without polluting the shared catalog with rough notes. Once validated, an **automated safety + BigQuery dry-run & invariant check** verifies zero PII leakage, row-level security compliance, and schema alignment before promoting it to the shared catalog for turn-one trusted answers.

```sql
-- Stage 4: Promoted from Private Agent Memory -> Shared Catalog (100% safety verified)
-- Automated checks passed: BigQuery dry-run OK | RLS policy enforced | Zero PII columns exposed
SELECT
  counterparty_id,
  SAFE_DIVIDE(
    SUM(CASE WHEN stress_scenario = 'SEVERE_ADVERSE' THEN net_exposure_usd ELSE 0 END),
    NULLIF(SUM(eligible_collateral_usd), 0)
  ) AS stressed_netting_ratio
FROM `fin_risk.v_certified_eod_exposure`
WHERE feed_verification_status = 'VERIFIED_EOD'
  AND posting_status = 'SETTLED'
  AND as_of_date = DATE_SUB(CURRENT_DATE('America/New_York'), INTERVAL 1 DAY)
GROUP BY counterparty_id;
```

---

## UC-02: Retail Promo & Margin Analytics *(Illustrative Use Case)*

**Persona:** Merchandising Finance Director / Pricing Steward  
**Business Question:** *"What was our true net promotional gross margin across omnichannel apparel orders last week?"*  
**Why Raw SQL Fails:** Retail order tables store gross shelf price, separate coupon redemption tables, unposted return authorizations, and overlapping seasonal promo rules. Guessing raw tables mixes pre-return revenue with gross list price.

### Stage 1 — Raw BigQuery Alone (`18.8%` Accuracy | `54k tokens`)
The agent ingests `54k tokens` of `retail_pos.*` and `ecom_orders.*` metadata and writes valid SQL against `orders_raw` that ignores returns, loyalty point burn, and vendor co-op rebates.

```sql
-- Stage 1: Valid SQL, Wrong Answer
-- Overstates margin by ignoring returns, promo discounts, and co-op rebates
SELECT
  category_nm,
  SUM(unit_price * qty - unit_cost * qty) AS gross_margin_usd
FROM `retail_pos.orders_raw`
WHERE order_dt >= DATE_SUB(CURRENT_DATE(), INTERVAL 7 DAY)
GROUP BY category_nm;
```
**Failure Mode:** Includes `order_status = 'CANCELLED'` and future-scheduled subscription orders (`order_dt > CURRENT_DATE()`), and omits `promo_discount_amt`, overstating promotional margin by double digits.

### Stage 2 — Knowledge Catalog & Context Sets (`43.8%` Accuracy | `90% fewer tokens` | `2x faster`)
The **Merchandising Margin Context Set** narrows context by **90% fewer tokens** and executes **2x faster**, pointing the agent to the governed net-sales view and canonical return-adjusted margin formula.

```sql
-- Stage 2: Grounded in Merchandising Margin Context Set
SELECT
  p.category_name,
  SUM(o.net_paid_usd - o.return_refund_usd - (o.net_units * c.landed_unit_cost_usd)) AS net_promo_margin_usd
FROM `retail_core.v_omnichannel_net_orders` AS o
INNER JOIN `retail_core.dim_product_hierarchy` AS p
  ON o.sku_id = p.sku_id
INNER JOIN `retail_fin.v_sku_landed_cost` AS c
  ON o.sku_id = c.sku_id AND o.order_date = c.effective_date
WHERE o.is_promo_order = TRUE
  AND o.order_date BETWEEN DATE_SUB(CURRENT_DATE(), INTERVAL 7 DAY) AND DATE_SUB(CURRENT_DATE(), INTERVAL 1 DAY)
  AND p.division = 'APPAREL'
GROUP BY p.category_name;
```

### Stage 3 — Dynamic Rules + Human Review (`68.8%` Accuracy | `Updated in seconds`)
During a flash clearance event, vendor co-op funding (`coop_rebate_pct`) offsets markdowns on select footwear SKUs. The **Pricing Steward** previews the updated margin rule in Knowledge Catalog and approves it—**updated in seconds** with full audit history.

```diff
# Steward Preview & Approval (Updated in seconds)
  metric: net_promo_margin_usd
- formula: "SUM(o.net_paid_usd - o.return_refund_usd - (o.net_units * c.landed_unit_cost_usd))"
+ formula: "SUM(o.net_paid_usd - o.return_refund_usd + o.vendor_coop_credit_usd - (o.net_units * c.landed_unit_cost_usd))"
```

### Stage 4 — Agent Memory + Shared Catalog (`81.2%` Accuracy | `100% safety`)
A category analyst experiments in **private Gemini Agent memory** with a **Promo Cannibalization Index** (comparing promo lift against baseline full-price velocity). Automated safety + BigQuery checks confirm no customer PII (`customer_email`, `loyalty_card_hash`) is surfaced and SQL cost stays within slot guardrails before promoting the metric to the shared catalog.

```sql
-- Stage 4: Promoted from Private Agent Memory -> Shared Catalog (100% safety verified)
-- Automated checks passed: Zero PII exposure | Partition filter enforced | BigQuery dry-run OK
SELECT
  p.category_name,
  SAFE_DIVIDE(
    SUM(CASE WHEN o.is_promo_order THEN o.net_units ELSE 0 END),
    NULLIF(SUM(CASE WHEN NOT o.is_promo_order THEN o.net_units ELSE 0 END), 0)
  ) AS promo_to_fullprice_unit_ratio
FROM `retail_core.v_omnichannel_net_orders` AS o
INNER JOIN `retail_core.dim_product_hierarchy` AS p
  ON o.sku_id = p.sku_id
WHERE o.order_date BETWEEN DATE_SUB(CURRENT_DATE(), INTERVAL 28 DAY) AND DATE_SUB(CURRENT_DATE(), INTERVAL 1 DAY)
GROUP BY p.category_name;
```

---

## UC-03: Healthcare Operations & Compliance *(Illustrative Use Case)*

**Persona:** Clinical Operations Analytics Lead / HIPAA Data Steward  
**Business Question:** *"What is our 30-day unplanned inpatient readmission rate by facility for discharged Medicare patients last month?"*  
**Why Raw SQL Fails:** EHR extracts mix observation stays with inpatient admissions, include planned chemotherapy readmissions, and expose unmasked patient identifiers if the agent queries raw staging tables.

### Stage 1 — Raw BigQuery Alone (`18.8%` Accuracy | `54k tokens`)
After reading `54k tokens` of raw `ehr_staging.*` schemas, the agent queries `encounters_raw` without excluding observation stays, planned readmissions, or transfers—and risks touching restricted columns.

```sql
-- Stage 1: Valid SQL, Wrong Answer
-- Counts observation stays & planned transfers as unplanned readmissions
SELECT
  fac_id,
  COUNTIF(readmit_flg = 1) / COUNT(*) AS readmission_rate
FROM `ehr_staging.encounters_raw`
WHERE disch_dt >= DATE_TRUNC(DATE_SUB(CURRENT_DATE(), INTERVAL 1 MONTH), MONTH)
GROUP BY fac_id;
```
**Failure Mode:** Counts `encounter_type = 'OBSERVATION'` and planned rehabilitation transfers as unplanned readmissions, while pulling from an unmasked staging table.

### Stage 2 — Knowledge Catalog & Context Sets (`43.8%` Accuracy | `90% fewer tokens` | `2x faster`)
The **Clinical Quality Context Set** cuts metadata overhead by **90% fewer tokens** and runs **2x faster**, routing the agent exclusively to the de-identified, CMS-aligned inpatient view.

```sql
-- Stage 2: Grounded in Clinical Quality Context Set
SELECT
  facility_code,
  SAFE_DIVIDE(
    COUNTIF(is_unplanned_readmission_30d = TRUE),
    COUNT(*)
  ) AS unplanned_readmission_rate_30d
FROM `clin_ops.v_deid_inpatient_index_discharges`
WHERE payer_group = 'MEDICARE'
  AND encounter_class = 'INPATIENT'
  AND discharge_status != 'EXPIRED'
  AND discharge_date >= DATE_TRUNC(DATE_SUB(CURRENT_DATE(), INTERVAL 1 MONTH), MONTH)
  AND discharge_date < DATE_TRUNC(CURRENT_DATE(), INTERVAL 0 MONTH)
GROUP BY facility_code;
```

### Stage 3 — Dynamic Rules + Human Review (`68.8%` Accuracy | `Updated in seconds`)
Updated CMS exclusion criteria require filtering out elective orthopedic staged procedures (`drg_exclusion_flag = TRUE`). The **HIPAA Data Steward** reviews the proposed Context Set rule and approves it—**updated in seconds** across every downstream analyst prompt.

```diff
# Steward Preview & Approval (Updated in seconds)
  metric: unplanned_readmission_rate_30d
  required_filters:
    - "payer_group = 'MEDICARE'"
    - "encounter_class = 'INPATIENT'"
    - "discharge_status != 'EXPIRED'"
+   - "drg_exclusion_flag = FALSE"
```

### Stage 4 — Agent Memory + Shared Catalog (`81.2%` Accuracy | `100% safety`)
An operations analyst develops a **Length-of-Stay Variance vs. CMS Geometric Mean** metric in **private Gemini Agent memory**. Before promotion to the shared catalog, automated safety + BigQuery checks verify **100% safety**—confirming zero PHI columns, k-anonymity cell suppression (`COUNT(*) >= 11`), and authorized view bindings.

```sql
-- Stage 4: Promoted from Private Agent Memory -> Shared Catalog (100% safety verified)
-- Automated checks passed: Zero PHI | k-anonymity (>=11) enforced | BigQuery dry-run OK
SELECT
  facility_code,
  COUNT(*) AS index_discharges,
  AVG(actual_los_days - cms_gmlos_days) AS avg_los_variance_days
FROM `clin_ops.v_deid_inpatient_index_discharges`
WHERE payer_group = 'MEDICARE'
  AND encounter_class = 'INPATIENT'
  AND drg_exclusion_flag = FALSE
  AND discharge_date >= DATE_TRUNC(DATE_SUB(CURRENT_DATE(), INTERVAL 1 MONTH), MONTH)
  AND discharge_date < DATE_TRUNC(CURRENT_DATE(), INTERVAL 0 MONTH)
GROUP BY facility_code
HAVING COUNT(*) >= 11;
```

---

## UC-04: B2B SaaS ARR & Churn Governance *(Illustrative Use Case)*

**Persona:** RevOps / FP&A Analytics Lead  
**Business Question:** *"What is our Net Dollar Retention (NDR) and gross ARR churn by enterprise segment for closed-won cohorts over the trailing 12 months?"*  
**Why Raw SQL Fails:** Billing and CRM tables contain multi-year ramp schedules, one-time implementation services, sandboxes, and future-dated renewal opportunities. Guessing raw tables mixes one-time services into recurring ARR.

### Stage 1 — Raw BigQuery Alone (`18.8%` Accuracy | `54k tokens`)
The agent reads `54k tokens` of `rev_raw.*` tables and sums `contract_value` from `crm_opportunities_raw`, accidentally mixing professional services, test accounts, and future-dated renewals.

```sql
-- Stage 1: Valid SQL, Wrong Answer
-- Mixes one-time services, test accounts, and future-dated renewals into ARR
SELECT
  seg_nm,
  SUM(contract_value) AS total_arr_usd
FROM `rev_raw.crm_opportunities_raw`
WHERE stage_nm = 'Closed Won'
GROUP BY seg_nm;
```
**Failure Mode:** Treats multi-year TCV and one-time onboarding fees as annual recurring revenue, and includes `is_sandbox = TRUE` internal accounts.

### Stage 2 — Knowledge Catalog & Context Sets (`43.8%` Accuracy | `90% fewer tokens` | `2x faster`)
The **SaaS ARR Context Set** reduces token consumption by **90% fewer tokens** and runs **2x faster**, binding ARR strictly to active recurring subscription lines (`revenue_type = 'RECURRING'`) and excluding internal sandboxes.

```sql
-- Stage 2: Grounded in SaaS ARR Context Set
SELECT
  a.enterprise_segment,
  SAFE_DIVIDE(
    SUM(m.ending_arr_usd),
    NULLIF(SUM(m.starting_arr_usd), 0)
  ) AS net_dollar_retention
FROM `rev_core.v_monthly_account_arr_bridge` AS m
INNER JOIN `rev_core.dim_enterprise_accounts` AS a
  ON m.account_id = a.account_id
WHERE a.is_internal_sandbox = FALSE
  AND m.revenue_type = 'RECURRING'
  AND m.snapshot_month = DATE_TRUNC(DATE_SUB(CURRENT_DATE(), INTERVAL 1 MONTH), MONTH)
GROUP BY a.enterprise_segment;
```

### Stage 3 — Dynamic Rules + Human Review (`68.8%` Accuracy | `Updated in seconds`)
Finance updates the revenue policy so usage-overage credits (`product_family = 'CONSUMPTION_TRUEUP'`) count toward expansion ARR only after 90 days of sustained consumption. The **FP&A Steward** previews and approves the rule—**updated in seconds** without engineering tickets.

```diff
# Steward Preview & Approval (Updated in seconds)
  metric: net_dollar_retention
  required_filters:
    - "a.is_internal_sandbox = FALSE"
    - "m.revenue_type = 'RECURRING'"
+   - "(m.product_family != 'CONSUMPTION_TRUEUP' OR m.sustained_days >= 90)"
```

### Stage 4 — Agent Memory + Shared Catalog (`81.2%` Accuracy | `100% safety`)
A RevOps analyst prototypes a **Logo-Weighted Contraction Risk** metric in **private Gemini Agent memory**. Once validated, automated safety + BigQuery checks verify **100% safety** (no unmasked customer contact PII, governed table lineage, dry-run pass) and promote it to the shared catalog for turn-one trusted answers across Finance and GTM.

```sql
-- Stage 4: Promoted from Private Agent Memory -> Shared Catalog (100% safety verified)
-- Automated checks passed: No contact PII | Lineage verified | BigQuery dry-run OK
SELECT
  a.enterprise_segment,
  COUNT(DISTINCT CASE WHEN m.contraction_arr_usd > 0 THEN m.account_id END) AS contracting_logos,
  SAFE_DIVIDE(
    SUM(m.contraction_arr_usd + m.churn_arr_usd),
    NULLIF(SUM(m.starting_arr_usd), 0)
  ) AS gross_arr_churn_rate
FROM `rev_core.v_monthly_account_arr_bridge` AS m
INNER JOIN `rev_core.dim_enterprise_accounts` AS a
  ON m.account_id = a.account_id
WHERE a.is_internal_sandbox = FALSE
  AND m.revenue_type = 'RECURRING'
  AND (m.product_family != 'CONSUMPTION_TRUEUP' OR m.sustained_days >= 90)
  AND m.snapshot_month = DATE_TRUNC(DATE_SUB(CURRENT_DATE(), INTERVAL 1 MONTH), MONTH)
GROUP BY a.enterprise_segment;
```
