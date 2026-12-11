# AGENTS.md — Replication Specification for Saito & Tsugawa (2026)

**Project owner:** Antis Wang — ECON148B, Brandeis University  
**Primary deliverable:** Reproducible Python/Jupyter replication of the Reddit Inflation Score (RIS) framework in Saito & Tsugawa (2026), *ICWSM 2026*, pp. 1974–1992.  
**Out of scope for this track:** Core PCE/CPI nowcasting extension. Keep `ris_monthly.csv` and post-level prediction caches clean per `docs/EXTENSION_INTERFACE.md`, but **do not** implement extension modeling until Phases A–F are complete.

---

## 0. Non-Negotiable Rules & Resource Guardrails

### Hard Rules (Always Enforce)
1. **No fabrication:** Never invent data, labels, metrics, checkpoints, citations, or completed runs. Never tune the pipeline to force the published $r = 0.91$. Report missing inputs, failures, and negative results transparently.
2. **Real execution over planning:** Produce computed results, executable notebooks, tested code, and a replication audit—not summaries or proposals.
3. **Privacy & Git hygiene:** Configure and verify `.gitignore` in Phase A so raw Reddit text, usernames, `.jsonl`/`.zst` archives, `data/raw/`, `data/annotations/`, and any post-text caches are never staged or committed.
4. **Preserve paper semantics in the replication track:** Use `CPIAUCNS` (not `CPIAUCSL`), keep the `-1 / 0 / +1` perception ontology, and explicitly test the `+1` scale-offset discrepancy.
5. **Do not stall on blocked inputs:** If original labels from Dr. Saito are unavailable, proceed in parallel with data recovery, FRED ingestion, index aggregation, validation, and `method_replication` baselines.
6. **Verify before assuming:** Inspect the local workspace, paper PDF, author notebooks, Python environment, and hardware before writing or running code.

### Resource, Compute & Approval Thresholds
Proceed autonomously on reversible, low-cost work. **Stop and ask the project owner** before crossing any threshold below:

| Constraint | Default Threshold / Policy |
|---|---|
| **Paid API spend** | **\$0 default.** Do not call any paid external API or send raw Reddit text to third-party APIs without explicit owner approval (and a 200-post cost estimate first). |
| **Disk / Downloads** | Ask before any single download **> 2 GB** or cumulative downloaded archives **> 10 GB**. Never download all of Reddit; fetch only target subreddits/date slices. |
| **Local Compute** | Probe environment first (`nvidia-smi` / `torch.cuda.is_available()` / MPS). If running on the local Windows workstation GPU (e.g., RTX 4070 Super, 12 GB VRAM), use quantized or lightweight local models/DeBERTa with cached inference. If CPU-only or lacking GPU access, validate end-to-end on a balanced pilot sample (e.g., 50–100 posts/subreddit-month) or TF-IDF baseline before scaling up. |
| **Environment** | Prefer an existing `uv` environment if present; do not overwrite existing environments or destroy existing files without approval. |
| **Scope changes** | Ask before altering research objectives, externally sharing data, or overwriting immutable raw inputs. |

---

## 1. What the Original Paper Actually Does

The paper estimates a proxy for public price perceptions—not a directly measured numerical inflation expectation—via two distinct operations:
1. **Text classification:** Input = one Reddit post/comment; target = `inflation`, `deflation`, or `neither`.
2. **Aggregation & economic validation:** Input = classified posts within a month; output = monthly RIS; compare smoothed RIS against NSA headline CPI index levels (`CPIAUCNS`) and Michigan 1-year expectations (`MICH`).

The paper does **not** regress individual comments on monthly core PCE, nor does it run a held-out core PCE forecast evaluation. Granger causality is not out-of-sample forecast validation.

**Paper page map:** pp. 3–4 (datasets & annotation), pp. 5–6 (methods), pp. 7–9 (main results), p. 14 (ethical statement), pp. 15–19 (appendix).

---

## 2. Sources & Known Starting State

| Source | Location / Identifier | Role |
|---|---|---|
| Original paper | `61113-SaitoR(1).pdf` or `61113-SaitoR.pdf` | Ground truth for published methodology and results |
| Author repository | https://github.com/RyuichiSaito1/inflation-reddit-usa | Metadata, notebooks, and scripts |
| Original archive | https://the-eye.eu/redarcs/ | Original source (returned HTTP 404 previously) |
| Alternative archive | https://github.com/ArthurHeitmann/arctic_shift/blob/master/download_links.md | Recover historical Reddit text |
| Arctic Shift tool | https://arctic-shift.photon-reddit.com/download-tool | Small targeted downloads |
| CPI | https://fred.stlouisfed.org/series/CPIAUCNS | Headline CPI, NSA, index level |
| MICH | https://fred.stlouisfed.org/series/MICH | Michigan 1-year inflation expectations (%) |

**Known local inputs** (locate actual paths dynamically; do not hard-code roots):
* `RealEstate_comments_2010_2011.tsv`: original metadata (`created_date`, `subreddit_id`, `id`, `parent_id`).
* `r_realestate_comments.jsonl`: Arctic Shift archive with comment text in `body`.
* `check_annotation_result_file.ipynb`, `deberta_large_fine_tuning_main.ipynb`, `split_to_training_and_validation_data.ipynb`: obtained author notebooks.

**Previously verified slice (recompute whenever inputs change):** 6,041 archive records; 1,440 distinct metadata IDs; 1,438 matched with nonempty, non-deleted/non-removed text (99.86%); missing IDs `c3cp1he`, `c3cprr0`. This proves feasibility for this slice only.

**Restricted author files:** Author notebooks reference private Drive paths (`/content/drive/MyDrive/world-inflation/data/reddit/production/`, including `annotation_result.tsv`, `2-main-prod-1039.csv`, `test-data-200.csv`; classifier consumes `body` and `inflation`). Per p. 14, raw posts, handles, and post-level labels are not distributed. Check with the project owner regarding Dr. Saito's reply status; never attempt unauthorized Drive access.

---

## 3. Replication Modes

Record a single explicit `run_mode` in `config/replication.yaml` and all output tables/manifests:
* `original_sample`: Verified original sampled IDs, original labels/splits (or authorized checkpoint), equivalent text and macro series.
* `method_replication`: Reconstructed/recovered text + independent human labels or clearly labeled substitute classifier.
* `pilot`: Limited corpus, small sample, or incomplete historical window (feasibility demonstration only).

Never claim exact reproduction merely because metadata IDs match. Prioritize a valid `method_replication` if original labels are unavailable. Six-model benchmarks, learning curves, changepoints, and lexical analyses are optional after the main pipeline passes.

---

## 4. Data Acquisition & Recovery

### 4.1 Paper Design
* **Model creation period:** `2010-01` through `2011-12` (human-labeled train/val/test).
* **Observation period:** `2012-01` through `2022-12` (classified to construct monthly RIS).
* **Communities:** `food`, `cars`, `RealEstate`, `travel`, `Frugal` (submissions + comments).
* **Filtering & caps:** Price-related keywords (e.g., `price`, `cost`, `inflation`, `deflation`, `expensive`, `cheap`, `purchase`, `sale`) plus U.S. geographic keywords for `r/travel` (Figure A1). Check original collection code for exact regex, case handling, and sampling order; document any approximations. Observational caps: **200 submissions** and **800 comments** per subreddit-month (random sample when exceeded).

**Table 2 reference counts (observation period):**

| Subreddit | Submissions | Comments |
|---|---:|---:|
| food | 1,639 | 95,729 |
| cars | 23,952 | 105,600 |
| RealEstate | 25,031 | 103,380 |
| travel | 15,012 | 54,269 |
| Frugal | 26,167 | 105,600 |
| **Total** | **91,801** | **464,578** |

### 4.2 Engineering Requirements
* Prefer matching author observation metadata IDs over random resampling when available; otherwise replicate filtering/caps with a fixed seed (`42`) and flag as reconstructed.
* Stream JSONL and `.zst` archives incrementally. Explicitly handle malformed JSON, timestamp parsing, UTC month boundaries, duplicates, and missing/deleted/removed text. Confirm submission `title` + `selftext` concatenation against author code or document the chosen rule.
* Join strictly on `(record_type, normalized_id)` stripping only matching `t1_`/`t3_` prefixes—never on date or row order. Log unmatched IDs, invalid text, and duplicates separately. Keep raw files immutable.
* Audit coverage by month, subreddit, and record type. **Missing months stay missing** (never fill with 0 or interpolate RIS to manufacture a full series). If full 2012–2022 coverage is impractical, use the longest feasible contiguous window and mark restricted-period or comments-only runs explicitly.

**Internal cleaned schema:**
```text
record_id, record_type, subreddit, created_utc, month, text,
source_archive, source_file, matched_original_id
```

---

## 5. NLP Classification

### 5.1 Label Ontology (Figure 1 & Table A3)

| Training Label | RIS Score | Definition in Original Study |
|---:|---:|---|
| `0` | `-1` | Deflationary/affordability narrative: inexpensive offers, falling prices, sales, buyer's market |
| `1` | `0` | Neither: no qualifying directional stance, questions, neutral remarks, promo/irrelevant content |
| `2` | `+1` | Inflationary/cost pressure narrative: high/unreasonable costs, affordability difficulty, shortages, asset-bubble mentions |

For mixed stances, assign the stronger stance; if equal, assign `neither`. Do not silently substitute a strict future-expectations or price-change ontology in the replication track. Original study: 1,239 posts (782 train / 257 val / 200 test), 3 annotators with majority vote (all-disagree $\rightarrow$ neither), Krippendorff's $\alpha = 0.48$ (Table A1).

### 5.2 Execution Paths
* **If original labels are available:** Verify provenance, permissions, unique IDs, valid label values, and split counts; keep the 200-post test set strictly untouched during tuning. Run at least one feasible paper model (paper benchmarks Gemini 2.0 Flash Lite SFT/zero-shot, Llama 3.2 3B, Phi-2 2.7B, GPT-4.1 mini, DeBERTaV3 Large, RoBERTa Large; verify hyperparameters against Table A2 and author notebooks).
* **If original labels are NOT available:**
  1. Build a reproducible, price-filtered annotation pool (preferably 2010–2011) with **blank** label columns for owner review; never auto-fill "human" labels.
  2. When human labels are obtained (recommended target: 300–500 items with a held-out test set), document class balance and inter-rater disagreement.
  3. Build a transparent **TF-IDF + multinomial logistic regression** baseline (fit TF-IDF on training data only), then optionally fine-tune a small local transformer/LLM within hardware limits.
  4. To unblock the pipeline immediately, support a local zero-shot classifier using the paper's rubric. Label its RIS as **exploratory** if no human test set exists. Never treat machine pseudo-labels as ground truth or mix them into human test splits.
  5. Audit temporal transfer on an independently annotated subset of 2012–2022 posts when feasible.

### 5.3 Classifier Logging, Caching & Evaluation
* Log model ID/revision, prompt or training config, seed, runtime, label provenance, and error handling. Use deterministic decoding/seeds where supported.
* Invalid predictions must be logged/retried or marked failed—**never silently coded as `neither` (`1`)**.
* Cache post-level predictions locally (gitignored if text is attached) so inference can resume and aggregation can rerun without re-inferring.
* Report accuracy, macro-F1, per-class precision/recall/F1, supports, and confusion matrix. Verify the authors' F1 averaging convention before comparing to Table 4.

**Published Table 4 reference (benchmarks only, not acceptance gates):**

| Model | Setting | Accuracy | Reported F1 |
|---|---|---:|---:|
| Gemini 2.0 Flash Lite | Zero-shot | 0.72 | 0.73 |
| Gemini 2.0 Flash Lite | SFT | 0.78 | 0.78 |
| Llama 3.2 3B | SFT | 0.77 | 0.77 |
| DeBERTaV3 Large | SFT | 0.73 | 0.73 |
| RoBERTa Large | SFT | 0.73 | 0.73 |

---

## 6. Monthly RIS Construction

Map valid label $l \in \{0, 1, 2\}$ to $score = l - 1 \in \{-1, 0, +1\}$.

* **Subreddit-level index:** $RIS_{s,t} = \frac{1}{N_{s,t}} \sum_{i=1}^{N_{s,t}} score_{i,s,t}$
* **Pooled index (post-weighted, NOT unweighted mean of subreddits):** $RIS_t = \frac{\sum_s \sum_i score_{i,s,t}}{\sum_s N_{s,t}}$
* **Trailing 3-month moving average:** $RIS^{MA3}_t = (RIS_t + RIS_{t-1} + RIS_{t-2}) / 3$ (require 3 valid consecutive months; otherwise `NaN`; verify alignment against author code; comparison starts March 2012).

**Mandatory scale-offset audit:** Methods and Table A3 specify `[-1, +1]`, whereas published figures/subreddit means appear shifted by `+1` (`[0, 2]`). Verify author aggregation/plotting code. Export **both** `ris_centered` and `ris_label_scale = ris_centered + 1`, document which matches the paper plots, and never silently shift values to fit a figure. (Sanity check: 550 inflationary, 150 deflationary, 300 neither $\Rightarrow$ `ris_centered = 0.40`.)

**Required output schemas (`outputs/ris_monthly.csv`, `outputs/ris_by_subreddit.csv`):**
```text
month, [subreddit], n_total, n_valid, n_inflation, n_deflation,
n_neither, n_failed, ris_centered, ris_ma3, ris_label_scale, model_id, run_mode
```

**Automated assertions (must be covered by `tests/`):**
* `n_valid == n_inflation + n_deflation + n_neither`
* `ris_centered` $\in [-1, 1]$; zero denominator $\Rightarrow$ `NaN`
* Pooled `ris_centered` equals direct post-level mean across all subreddits

---

## 7. Economic Validation

### 7.1 Macro Series (Do Not Substitute Inflation Rates Here)
* **`CPIAUCNS`**: Headline CPI, all urban consumers, U.S. city average, **NSA**, index level. Do **not** use `CPIAUCSL`.
* **`MICH`**: Monthly median 1-year expected price change (%).
* Primary window: `2012-03` to `2022-12` (130 months before missingness). Save a separate macro snapshot with download date, release vintage (if available), raw units, and transformations.

### 7.2 Required Analyses
1. **Figures:** Recreate Figure 4 (`RIS` vs. `CPIAUCNS`) and Figure 5 (`RIS` vs. `MICH`) with time-series and scatter plots.
2. **Correlations:** Pearson $r$, Spearman $\rho$, $p$-values, $N$, and exact date ranges.
3. **Granger causality:** Bidirectional tests (`RIS <-> CPIAUCNS`, `RIS <-> MICH`) at lags 1, 2, and 3 via `statsmodels`. Double-check column order: `grangercausalitytests(df[[target, predictor]], ...)` tests whether `predictor` Granger-causes `target`. Save SSR $F$-statistic, degrees of freedom, and $p$-value.
4. **Econometric diagnostics (critical):**
   * Run **ADF and KPSS** stationarity tests and autocorrelation checks on levels; if nonstationarity/spurious-trend risks are present, explicitly flag the original levels-based Granger results as potentially unreliable and report a companion check on differenced/stationary series.
   * Run a **smoothing sensitivity check**: compare Granger results using **unsmoothed `ris_centered`** vs. **trailing `ris_ma3`**, since 3-month moving-average filtering induces mechanical MA(2) autocorrelation that can distort lag tests.
5. **Baselines (if feasible):** Replicate keyword-volume-share and VADER sentiment baselines over identical dates/smoothing. If pre-filter total subreddit post counts are unavailable, mark volume share `blocked` rather than dividing by sampled counts.
6. **Optional after Phase E passes:** PELT changepoints ($L_2$ cost, penalty $c \cdot \log(n) \cdot \sigma^2$ with $c=1$, min segment 2) and pre/post TF-IDF bigram analysis.

### 7.3 Published Targets for Comparison (Verify Against Table 5)

| Statistic | Published Value |
|---|---:|
| Pearson RIS vs. CPI level | 0.91 |
| Spearman RIS vs. CPI level | 0.89 |
| Pearson RIS vs. MICH | 0.75 |
| Spearman RIS vs. MICH | 0.20 |

| Granger Direction | Lag 1 $F$ ($p$) | Lag 2 $F$ ($p$) | Lag 3 $F$ ($p$) |
|---|---|---|---|
| RIS $\rightarrow$ CPI | 14.64 ($<0.001$) | 6.33 (0.002) | 3.72 (0.014) |
| CPI $\rightarrow$ RIS | 0.07 (0.790) | 1.44 (0.240) | 1.06 (0.369) |
| RIS $\rightarrow$ MICH | 14.10 ($<0.001$) | 4.81 (0.001) | 3.06 (0.030) |
| MICH $\rightarrow$ RIS | 1.21 (0.272) | 1.34 (0.266) | 1.90 (0.133) |

Compute independently and report exact numerical deviations plus evidence-backed explanations.

---

## 8. Engineering Standards & Reproducibility

* **Python stack:** Python 3.11 or 3.12 (after checking local environment), `pandas`, `numpy`, `scikit-learn`, `scipy`, `statsmodels`, `matplotlib`, `zstandard`. Keep `torch`/`transformers` optional.
* **Paths & config:** Relative paths only; fixed seed (`42` unless author code specifies otherwise); explicit `config/replication.yaml`; pinned lockfile; zero hard-coded credentials or Drive paths.
* **Data manifest (`outputs/run_manifest.json`):** Source URLs, snapshot dates, checksums where feasible, file counts/sizes, observed date ranges, match/coverage rates, pinned author-code commit hash, and redistribution restrictions.
* **Testing:** Unit tests may use small synthetic fixtures solely for testing code invariants—never reported as empirical results.
* **Notebooks:** Execute `01` through `04` sequentially from a clean kernel and capture execution status.
* **Progress log (`docs/progress.md`):** Keep outside `outputs/` so regenerating `outputs/` never wipes milestone history. Update at every phase with: commands run, files created, observed metrics, deviations from paper, blockers, and the single next executable step.

---

## 9. Execution Phases & Acceptance Criteria

| Phase | Required Evidence of Completion |
|---|---|
| **A — Inventory & Setup** | Workspace/paper/author notebooks inspected; `.gitignore` configured and verified against raw data; hardware & storage checked; RealEstate slice join reproduced; `docs/progress.md` initialized; missing inputs & download budget estimated |
| **B — Corpus** | Observational text recovered/reconstructed; `outputs/data_audit.csv` with coverage by month/subreddit/type; limitations disclosed |
| **C — Classifier** | Verified label provenance or explicit fallback; cached inference working; `outputs/classification_metrics.csv` on held-out human test data if available (zero invented accuracy) |
| **D — RIS** | `outputs/ris_monthly.csv` & `outputs/ris_by_subreddit.csv` generated; count identities, bounds, MA3 alignment, and `+1` scale check verified by passing tests |
| **E — Economics** | `CPIAUCNS` & `MICH` snapshots saved and aligned; Figures 4–5 recreated; `outputs/replication_metrics.csv`, `outputs/granger_results.csv` (including stationarity & unsmoothed-vs-MA3 checks), and `outputs/replication_report.md` completed |
| **F — Reproducibility** | Notebooks executed cleanly end-to-end; dependencies/config pinned; `pytest` passing; `README.md` headline table updated; final handoff inventory & scientific conclusion written |

**Parallel start:** Begin Phase A and FRED macro downloads immediately; do not block Phase B on Phase C.

**Definition of done:** A reader can rerun the documented pipeline on stated inputs and reproduce the reported RIS, figures, and tables—or see exact documented provenance explaining which restricted inputs prevent exact reproduction. Unexecuted notebooks, a README alone, or an unaudited correlation do **not** count as done.