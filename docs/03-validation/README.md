# Validation and assurance

Run all tests in [acceptance criteria](../../project/ACCEPTANCE_CRITERIA.md), complete `test_results.csv` with actual results, and attach independently calculated evidence. Record evaluator, timestamp, environment, defects and retests. Do not convert NOT RUN to PASS without proof.

| Test ID | Procedure | Expected observable result |
|---|---|---|
| T1 Hourly alignment | Check issue/target timestamps and known missing slots. | Target exactly one hour later; missing rows not silently shifted. |
| T2 Leakage | Inspect feature timestamp maxima and preprocessing fit. | None later than issue time; no test-derived parameters. |
| T3 Persistence | Independently check five baseline values against last observation at t. | Matches declared policy; missing handled consistently. |
| T4 Metrics | Recompute MAE/RMSE on identical observed timestamps with independent formula. | Agrees within declared display precision; same n. |
| T5 Rerun | From archive/member hash, frozen station/dates and split, re-run. | Same valid evaluation rows and deterministic metrics or documented model variation. |

Report K1–K4 per [success metrics](../../project/SUCCESS_METRICS.md).