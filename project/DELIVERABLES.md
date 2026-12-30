# Required Deliverables — D1–D6

## Mandatory data readiness gate (part of acquisition/discovery deliverable)

Before analysis, include the actual file name(s), source URL/edition, access date, byte size/hash, field mapping, five-row/cell inspection and scope/filter counts in `data/metadata/SOURCE_MANIFEST.md`. Demonstrate the approved source was opened and the required fields exist. Follow [download and access guide](../data/DOWNLOAD_GUIDE.md). If blocked, log the URL, problem and attempted equivalent route and obtain reviewer approval before using a different dataset. No screenshot-only deliverable or fabricated result.


Every output must have an executable or editable artefact where relevant, evidence of the result, date and status. Equivalent formats/paths are accepted only with an explicit mapping in the final evidence index. This is a solo assignment; do not add enterprise or team-sized requirements. No completed values in this master are claimed.

| ID | Required output and minimum contents | Requirement / gate |
|---|---|---|
| D1 | `data/metadata/SOURCE_MANIFEST.md`, `config/time_split.json` — archive/member hashes, station/time scope, split and feature policy. | R1, AC1 |
| D2 | `analysis/pm25_forecast.ipynb` or equivalent scripts — preprocessing, persistence, trained regression and reproducible run. | R2–R3, AC2 |
| D3 | `evaluation/forecasts.csv`, `outputs/metrics.csv`, `outputs/forecast_week.png` — same timestamps, units and error counts. | R3–R4, AC3 |
| D4 | `docs/03-validation/test_results.csv` — T1–T5, missing-target ledger and 5 independent baseline comparisons. | R4, AC4 |
| D5 | `docs/04-handover/recommendation.md` — evidence-based decision with high-concentration error and scope limits. | R5, AC5 |
| D6 | `submission/FINAL_SUBMISSION.md` and `CONTRIBUTIONS.md` — final commit/tag, all D/AC/T/K evidence, setup commands, reviewer access and assistance declaration. | AC6 |

## D1 — Discovery and source freeze
Before implementing, record the problem, R1–R5, decision, exact source/file/version, licence/credit, rights exceptions, scope, grain, data types, missing/suppressed rules, original SHA-256 and count/period, selected fields and predeclared metric or evaluation rules. Provide a source manifest and explain deviations. Do not use undocumented alternative data.

## D2 — Core implementation
`analysis/pm25_forecast.ipynb` or equivalent scripts — preprocessing, persistence, trained regression and reproducible run.

`evaluation/forecasts.csv`: station, issue_timestamp, target_timestamp, actual_pm25, persistence_prediction, model_prediction, abs_error_baseline, abs_error_model; target=issue+1h. `outputs/metrics.csv`: method, subset, n, mae_ug_m3, rmse_ug_m3.

Document actual commands, exact dependency versions, configuration and critical implementation decisions. Keep raw data unchanged. The deliverable must work on normal local equipment and not require paid infrastructure. Include open/refresh instructions for reports.

## D3 — Measurable outputs
`evaluation/forecasts.csv`, `outputs/metrics.csv`, `outputs/forecast_week.png` — same timestamps, units and error counts.

| Metric | Formula / interpretation | Success target or reporting obligation |
|---|---|---|
| K1 — MAE | Mean absolute error across common observed test timestamps in µg/m³. | Report both; proposed trial ≥5% relative reduction vs persistence if baseline MAE >0. |
| K2 — RMSE | Square root of mean squared errors, same common timestamp set. | Report both; no concealment if worse. |
| K3 — High-concentration MAE | MAE on test observations above frozen training quantile/cutoff, subset n. | Report both and threshold; no health-risk labels. |
| K4 — Evaluation coverage | Common scored valid target timestamps / expected test timeline timestamps. | Report missing exclusions; no filled test target. |

Every reported metric must include observed result, unit, scope, denominator where applicable, source/implementation evidence and target status. A screenshot without data lineage and a file with no observed output are insufficient.

## D4 — Validation
Execute T1–T5 in [acceptance criteria](ACCEPTANCE_CRITERIA.md). Use `docs/03-validation/test_results.csv`; fill actual observations, evidence path, status, defect and retest. Include the independent reconciliation specified by the project. Illustrative fixture: At two scored hours actual=[20,40], prediction=[25,30]: MAE=7.5 µg/m³ and RMSE≈7.91 µg/m³. If baseline MAE is 10 and model 7.5, relative reduction=25%; the values are illustrative.

## D5 — Sponsor handover
Provide a one-page recommendation (approximately 300–500 words) and runbook: 3 concrete findings with numbers/denominators or verified outputs, decision (Decide whether the next-hour model improves sufficiently over persistence for a monitored station-specific trial; keep persistence if model fails. No public health warnings.), at least 2 next steps, at least 1 risk/unknown preventing a stronger claim, and actual target achievement/miss. If a target fails, recommend rework or retaining the existing process. Optional 3–5 minute walkthrough; not a prerequisite.

## D6 — Submission
Complete the final template with Git commit/tag, exact artefact paths, evidence for each D/AC/T/K identifier, cost, actual contribution and any external/AI assistance. Mettelo reviewer access required. No forced perfection or invented results.
