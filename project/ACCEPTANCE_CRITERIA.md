# Acceptance Criteria and Executed Tests

Use NOT RUN, PASS, FAIL or BLOCKED. Acceptance gates must pass; model/pilot performance targets are evaluation hypotheses, not guaranteed results. A low score can still demonstrate excellent professional work if the evaluation is rigorous and recommendation is to retain baseline or rework. Never mark a check passed without observed evidence.

| Gate | Required pass evidence |
|---|---|
| AC1 / D1 | R1 scope, source URI/version, SHA-256, rights/credit, actual data profile and agreed fields/units recorded. Scope predeclared. |
| AC2 / D2 | R2 and R3 delivered; runnable code or editable report; output contract met; documented data lineage and portable zero-paid-dependency setup. |
| AC3 / D3 | K1–K4 calculated/reported with correct denominators/units or explicit justified unavailable status; output evidence present; independent reconciliation recorded. |
| AC4 / D4 | Required T1–T5 executed, expected/actual and evidence recorded; no failed critical control hidden; any approved source limitation documented. |
| AC5 / D5 | Sponsor question answered, 3 measured findings, 2 next actions and one material uncertainty; proposed performance misses prompt retain/rework recommendation. |
| AC6 / D6 | Final evidence index maps D1–D6, AC1–AC6, T1–T5 and K1–K4; final-commit links, declared assistance, tag and designated reviewer access. |

## Required domain tests
| Test ID | Procedure | Expected observable result |
|---|---|---|
| T1 Hourly alignment | Check issue/target timestamps and known missing slots. | Target exactly one hour later; missing rows not silently shifted. |
| T2 Leakage | Inspect feature timestamp maxima and preprocessing fit. | None later than issue time; no test-derived parameters. |
| T3 Persistence | Independently check five baseline values against last observation at t. | Matches declared policy; missing handled consistently. |
| T4 Metrics | Recompute MAE/RMSE on identical observed timestamps with independent formula. | Agrees within declared display precision; same n. |
| T5 Rerun | From archive/member hash, frozen station/dates and split, re-run. | Same valid evaluation rows and deterministic metrics or documented model variation. |

Populate [test-results template](../docs/03-validation/test_results.csv) with actual values and output paths. For a solo project self-testing is permitted and must be labelled; the designated Mettelo reviewer can reperform checks. Do not invent an independent colleague's sign-off. Fix/retest wrong source attribution, leakage, misleading metrics, incorrect calculations, untraceable outputs and broken setup before an accepted result. If a provider blocks source access, mark affected work BLOCKED, do not use an unapproved substitute.

## Final quality threshold
See [rubric](ASSESSMENT_RUBRIC.md). Pass requires mandatory gates and threshold score; pilot targets are separately reported.