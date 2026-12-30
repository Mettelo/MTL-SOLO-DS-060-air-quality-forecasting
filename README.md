# MTL-SOLO-DS-060 — Air Quality Forecasting

**Mettelo Solo Project** | Data Science / Machine Learning | Intermediate | 7–10 days | 1 participant

## Challenge
An air-quality monitoring team wants to investigate whether historical readings can provide a useful next-hour PM2.5 forecast. The aim is prioritisation for monitoring, not issuing health warnings.

Forecast next-hour PM2.5 concentration for one monitoring station and compare a lightweight model with persistence using strictly time-ordered evaluation.

## Business decision
Does the model improve on using the most recent observed concentration, and under which conditions does it fail?

## Commissioned decision and success outcomes
Decide whether the next-hour model improves sufficiently over persistence for a monitored station-specific trial; keep persistence if model fails. No public health warnings.

**Bounded delivery:** One named Beijing station, one contiguous 6–12 month period within published historical data, fixed next-hour horizon, baseline persistence + 1 model. Existing repository ZIP is an available candidate but its bytes must be verified against provider documentation.

| Metric | Formula / interpretation | Success target or reporting obligation |
|---|---|---|
| K1 — MAE | Mean absolute error across common observed test timestamps in µg/m³. | Report both; proposed trial ≥5% relative reduction vs persistence if baseline MAE >0. |
| K2 — RMSE | Square root of mean squared errors, same common timestamp set. | Report both; no concealment if worse. |
| K3 — High-concentration MAE | MAE on test observations above frozen training quantile/cutoff, subset n. | Report both and threshold; no health-risk labels. |
| K4 — Evaluation coverage | Common scored valid target timestamps / expected test timeline timestamps. | Report missing exclusions; no filled test target. |

These are assignment-level evidence requirements and illustrative pilot targets, not promised performance. The success of the submission is shown by reproducible results, executed checks and a justified decision even if a prototype does not exceed its target.

## Core objectives
1. Select station and contiguous period; construct hourly index, inspect gaps/duplicates, describe missing-value policy. Do not fill test targets or interpolate using future observations.
2. Define next-hour target and lag features (current/previous observed values, past-only rolling means; current weather optional); verify feature timestamps precede target.
3. Chronological train/validation/test split; implement persistence baseline (next = most recent PM2.5), fit one regression model using training only; tune on validation.
4. Evaluate on identical observed test timestamps using MAE and RMSE in µg/m³, show predicted vs actual over a representative week and inspect performance during elevated concentrations with a declared threshold/quantile.
5. Explain forecast error, missing observations, historical nature of dataset and whether monitored trial is justified. Do not present forecast as public health guidance.

## Official / published dataset
[UCI Beijing Multi-Site Air-Quality Data, ID 501 (hourly station observations)](https://archive.ics.uci.edu/dataset/501/beijing+multi+site+air+quality+data)

CC BY 4.0; credit creators as listed on UCI dataset card and DOI; describe station/time filtering and adaptations.

An existing source archive is available in the specification repository; verify the actual archive and extracted member against the publisher documentation before use. Use the specified manageable subset. Source metadata must be captured before analysis.

## Required artefacts (D1–D6)
- **D1:** `data/metadata/SOURCE_MANIFEST.md`, `config/time_split.json` — archive/member hashes, station/time scope, split and feature policy.
- **D2:** `analysis/pm25_forecast.ipynb` or equivalent scripts — preprocessing, persistence, trained regression and reproducible run.
- **D3:** `evaluation/forecasts.csv`, `outputs/metrics.csv`, `outputs/forecast_week.png` — same timestamps, units and error counts.
- **D4:** `docs/03-validation/test_results.csv` — T1–T5, missing-target ledger and 5 independent baseline comparisons.
- **D5:** `docs/04-handover/recommendation.md` — evidence-based decision with high-concentration error and scope limits.
- **D6:** `submission/FINAL_SUBMISSION.md` and `CONTRIBUTIONS.md` — final commit/tag, all D/AC/T/K evidence, setup commands, reviewer access and assistance declaration.

See [deliverable evidence requirements](project/DELIVERABLES.md).

## Recommended stack
Python, pandas, scikit-learn, matplotlib, Jupyter.

The core solution must be achievable without a required paid API, cloud subscription or production deployment. A local/free equivalent is acceptable. Timebox optional extensions; do not expand the scope.

## Start here
- [Business case study](project/BUSINESS_CONTEXT.md)
- [Project brief](project/PROJECT_BRIEF.md)
- [Required deliverables](project/DELIVERABLES.md)
- [Acceptance criteria](project/ACCEPTANCE_CRITERIA.md)
- [Repository structure](project/REPOSITORY_STRUCTURE.md)
- [Data acquisition and source licence](data/README.md)
- [Solo contribution standard](CONTRIBUTIONS.md)
- [Submission guide](submission/SUBMISSION_GUIDE.md)
- [Final submission template](submission/FINAL_SUBMISSION.md)

- [Requirements and traceability](project/REQUIREMENTS_TRACEABILITY.md)
- [Success metrics](project/SUCCESS_METRICS.md)
- [Assessment rubric](project/ASSESSMENT_RUBRIC.md)
- [Local build guide](project/LOCAL_BUILD_GUIDE.md)
- [Data source register](data/SOURCE_REGISTER.md)

## Repository identity

Catalogue ID: `MTL-SOLO-DS-060`. Intended canonical repository name: `MTL-SOLO-DS-060-air-quality-forecasting`. Until the GitHub repository is renamed, its current URL remains valid.

## Solo submission
This repository is the challenge specification. Create your own delivery repository named `MTL-SOLO-DS-060-<your-handle>` (or equivalent), invite your designated Mettelo reviewer, follow the repository structure, complete the final submission template, tag `v1.0-mettelo-submission`, and submit its URL. Work independently and declare external or AI-assisted contributions. Do not submit credentials or large raw files.

## Scope boundary
No live sensor deployment, health advice, citywide forecasts or production alerting; one station and horizon only.

---
**Mettelo — Built for What’s Next**
