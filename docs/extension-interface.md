# Extension Interface: Core PCE / Core CPI Nowcasting Track

> **Boundary Notice:** This track addresses the broader ECON148B research question—whether Reddit price-perception narratives improve short-term predictions of underlying U.S. inflation. It is **strictly separate** from the Saito & Tsugawa (2026) replication claim and must not delay Phases A–F in `AGENTS.md`.

## 1. Required Interfaces to Preserve During Replication

Keep the replication pipeline clean enough to feed this track without refactoring:
* Stable post-level identifiers (`record_id`, `record_type`, `subreddit`, `created_utc`, `month`) in the cleaned corpus and prediction cache.
* Monthly aggregate export (`outputs/ris_monthly.csv`) with explicit `ris_centered`, `ris_ma3`, valid post counts, and `model_id`.

## 2. Category Taxonomy & Official Basket Mapping

When extending to core vs. noncore indices, **do not use subreddit names alone as category labels**. Classify posts into explicit spending/narrative categories and map them separately to CPI and PCE definitions:

| Category | Core CPI Mapping | Core PCE Mapping | Economic Note |
|---|---|---|---|
| Groceries (food at home) | Noncore | Noncore | Excluded from both core indices |
| Energy (gasoline, utilities) | Noncore | Noncore | Excluded from both core indices |
| **Restaurant services (food away from home)** | **Noncore** | **Core services** | Critical CPI vs. PCE divergence |
| Housing services (rent) | Core services | Core services | Direct consumer shelter service |
| Core goods | Core goods | Core goods | — |
| Other core services | Core services | Core services | — |
| **Asset / financing costs** (home purchase prices, mortgage interest) | **Excluded / separate** | **Excluded / separate** | Not a direct measure of consumer housing services |
| Ambiguous / mixed | Tracked separately | Tracked separately | Do not silently force into core |

Export `RIS_all`, `RIS_core_cpi`, `RIS_core_pce`, and `RIS_noncore` alongside valid post counts. Never claim exact weight equivalence to official BLS/BEA consumption baskets.

## 3. Macro Targets & Release Vintages

* **Primary target:** Seasonally adjusted monthly core PCE inflation from FRED `PCEPILFE`, computed as:
  $$\pi_t = 100 \times \left(\frac{P_t}{P_{t-1}} - 1\right)$$
* **Comparison targets:** Headline PCE (`PCEPI`) and core CPI (`CPILFESL`), leaving the original replication's `CPIAUCNS` levels untouched.
* **Timing & vintages:** At month-end $t$, nowcast month-$t$ inflation (and optionally forecast $t+1$). Use only data and release vintages available at the forecast origin (e.g., ALFRED vintages). If latest revised FRED series are used instead, explicitly label the evaluation **pseudo-out-of-sample**.

## 4. Forecasting Evaluation Protocol

* **Benchmarks:** Compare persistence (random walk), AR($p$), AR + `RIS_all`, and AR + `RIS_core` on **identical held-out months** using an **expanding window**. (Note: an AR model is a statistical benchmark, not a New Keynesian structural model.)
* **Loss metrics:** Out-of-sample RMSE and MAE in percentage points.
* **Leakage prevention:** Fit all text preprocessing, classifiers, lag selection, and hyperparameters strictly on data prior to each forecast origin.
* **Scientific standard:** If claiming practical forecasting utility, benchmark against stronger standard macro predictors. Both positive and null/negative predictive results are valid if the evaluation design is leak-free. Correlation with a trending CPI level is **not** evidence of inflation-rate forecasting skill.