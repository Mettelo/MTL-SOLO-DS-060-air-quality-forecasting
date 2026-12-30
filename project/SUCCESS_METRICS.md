# Success outcomes and measurement contract

**Business decision:** Decide whether the next-hour model improves sufficiently over persistence for a monitored station-specific trial; keep persistence if model fails. No public health warnings.

**Tested scope:** One named Beijing station, one contiguous 6–12 month period within published historical data, fixed next-hour horizon, baseline persistence + 1 model. Existing repository ZIP is an available candidate but its bytes must be verified against provider documentation.

| Metric | Formula / interpretation | Success target or reporting obligation |
|---|---|---|
| K1 — MAE | Mean absolute error across common observed test timestamps in µg/m³. | Report both; proposed trial ≥5% relative reduction vs persistence if baseline MAE >0. |
| K2 — RMSE | Square root of mean squared errors, same common timestamp set. | Report both; no concealment if worse. |
| K3 — High-concentration MAE | MAE on test observations above frozen training quantile/cutoff, subset n. | Report both and threshold; no health-risk labels. |
| K4 — Evaluation coverage | Common scored valid target timestamps / expected test timeline timestamps. | Report missing exclusions; no filled test target. |

## Worked calculation (illustrative only)
At two scored hours actual=[20,40], prediction=[25,30]: MAE=7.5 µg/m³ and RMSE≈7.91 µg/m³. If baseline MAE is 10 and model 7.5, relative reduction=25%; the values are illustrative.

## Completion versus usefulness
Hard gates: source rights/provenance, required outputs, no fabricated results, test integrity, correct calculations, reproducibility and business recommendation. Proposed prototype performance targets (accuracy, coverage, forecast improvement) test a hypothesis; a miss requires a candid documented outcome, not a manipulated result. No claim of production performance or savings without measured evidence.

Record each K1–K4 in `outputs/metrics.csv` or equivalent with metric_id, scope, method, numerator, denominator, value, unit, target, status, evidence_path. Use blank/NA only where a ratio is undefined or a metric unsupported; state reason. Do not count unavailable data as zero.