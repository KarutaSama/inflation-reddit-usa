# Replicating Saito & Tsugawa (2026): Reddit Inflation Score

**Author:** Antis Wang — ECON148B, Brandeis University  
**Reference:** Saito, R., & Tsugawa, S. (2026). *Learning Inflation Narratives from Reddit: How Lightweight LLMs Reveal Forward-Looking Economic Signals*. ICWSM 2026, pp. 1974–1992.

## Overview

This repository provides a reproducible Python/Jupyter replication of the central empirical pipeline in Saito & Tsugawa (2026). The pipeline classifies historical Reddit submissions and comments into directional price-perception narratives (*inflation*, *deflation*, or *neither*), aggregates them into a monthly **Reddit Inflation Score (RIS)** across five communities (`food`, `cars`, `RealEstate`, `travel`, `Frugal`), and evaluates its relationship with U.S. headline CPI (`CPIAUCNS`) and University of Michigan 1-year inflation expectations (`MICH`).

A separate, decoupled interface for a downstream core PCE/core CPI nowcasting extension is documented in [`docs/EXTENSION_INTERFACE.md`](docs/EXTENSION_INTERFACE.md).

> **For Coding Agents:** Full implementation specifications, execution guardrails, and Phase A–F acceptance criteria live in [`AGENTS.md`](AGENTS.md).

## Replication Scope & Run Modes

Every pipeline run declares an explicit `run_mode` in its configuration and output metadata:

| Mode | Requirements | Permitted Claim |
|---|---|---|
| `original_sample` | Verified original sampled IDs, original labels/splits or authorized model, equivalent text and macro series | Sample-level or result-level replication, strictly as documented |
| `method_replication` | Reconstructed/recovered text and independently labeled data or clearly identified substitute classifier | Independent replication of methodology with documented deviations |
| `pilot` | Limited corpus, small sample, or incomplete historical coverage | End-to-end feasibility demonstration only |

## Current Status & Headline Results

*Status: In progress — update this table once Phase E completes (see [`docs/progress.md`](docs/progress.md)).*

| Metric | Published (Saito & Tsugawa, 2026) | Replicated (Observed) | Run Mode / Notes |
|---|---:|---:|---|
| Pearson $r$ (RIS vs. CPIAUCNS) | 0.91 | *Pending* | — |
| Spearman $\rho$ (RIS vs. CPIAUCNS) | 0.89 | *Pending* | — |
| Pearson $r$ (RIS vs. MICH) | 0.75 | *Pending* | — |
| Spearman $\rho$ (RIS vs. MICH) | 0.20 | *Pending* | — |
| Granger RIS $\rightarrow$ CPI (Lag 1 $F$, $p$) | 14.64 ($<0.001$) | *Pending* | — |
| Granger RIS $\rightarrow$ MICH (Lag 1 $F$, $p$) | 14.10 ($<0.001$) | *Pending* | — |

## Pipeline Architecture

```mermaid
flowchart TD
    A[Historical Reddit submissions & comments] --> B[Recover original IDs or filter/sample text]
    B --> C[Train & evaluate inflation classifier]
    B --> D[Observational corpus 2012-2022]
    C --> E[Classify observational text]
    D --> E
    E --> F[Monthly subreddit & pooled RIS]
    F --> G[Trailing 3-month moving average]
    H[FRED CPIAUCNS & MICH] --> I[Align by calendar month]
    G --> I
    I --> J[Correlation, stationarity & Granger tests]
    J --> K[Replication report & reusable monthly features]
```

## Repository Structure

```text
README.md
AGENTS.md                           # Coding-agent specification & execution checklist
pyproject.toml / requirements.txt
config/replication.yaml
docs/
  EXTENSION_INTERFACE.md            # Separate core PCE/CPI nowcasting interface
  progress.md                       # Milestone execution log
references/                         # Paper & pinned author-code reference
src/
  recover.py                        # Archive streaming, ID matching & filtering
  prepare.py                        # Cleaning, schema normalization & dataset splits
  classify.py                       # Classifier training, inference & prediction caching
  aggregate.py                      # Monthly RIS, MA3 smoothing & bounds checks
  macro.py                          # FRED series retrieval & vintage logging
  validate.py                       # Correlations, stationarity diagnostics & Granger tests
notebooks/
  01_data_recovery.ipynb
  02_text_classification.ipynb
  03_ris_construction.ipynb
  04_economic_validation.ipynb
  05_core_inflation_extension.ipynb # Optional separate track
data/                               # Local only (raw text & restricted labels gitignored)
outputs/                            # Reproducible tables, figures & run manifest
tests/                              # Unit & integration tests
```

## Quickstart

*(Commands will be pinned to exact scripts once Phase F is complete.)*

```bash
# 1. Create / sync environment (prefer uv if installed)
uv sync

# 2. Run unit & integration tests
pytest

# 3. Execute pipeline notebooks in order from a clean kernel
#    01_data_recovery -> 02_text_classification -> 03_ris_construction -> 04_economic_validation
```

## Data Sources & Privacy Notice

* **Author repository:** [RyuichiSaito1/inflation-reddit-usa](https://github.com/RyuichiSaito1/inflation-reddit-usa)
* **Reddit text recovery:** [Arctic Shift archives](https://github.com/ArthurHeitmann/arctic_shift/blob/master/download_links.md) (original `the-eye.eu/redarcs/` links returned HTTP 404)
* **Macroeconomic indicators:** FRED [`CPIAUCNS`](https://fred.stlouisfed.org/series/CPIAUCNS) and [`MICH`](https://fred.stlouisfed.org/series/MICH)

Consistent with the original paper's ethical statement (p. 14), **raw Reddit posts, usernames, and restricted post-level annotations are never committed to Git or redistributed**. Local raw archives remain under `data/raw/` (gitignored), and only aggregate indices, audit tables, and reconstruction instructions are exported.