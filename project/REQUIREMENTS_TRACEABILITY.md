# Requirements traceability

| Requirement (MUST) | Deliverable | Acceptance gate | Domain test / evidence |
|---|---|---|---|
| R1 Freeze original archive/member hash, selected station and contiguous period; construct hourly timestamp index, profile missing and duplicate entries. | D1 | AC1 | T1 plus observed result |
| R2 Define t+1 target and lagged features available by t; forbid future weather and backfilled future measurements, exclude missing test labels from scoring transparently. | D2 | AC2 | T2 plus observed result |
| R3 Freeze chronological split, fit persistence baseline and one regression model; train only on past, tune on validation. | D2 | AC2 | T3 plus observed result |
| R4 Evaluate identical observed test timestamps, MAE/RMSE in µg/m³ and high-concentration subset using training-defined quantile or disclosed cutoff. | D3 | AC3 | T4 plus observed result |
| R5 Show actual/predicted series for representative held-out week, errors and clear retain/rework/pilot recommendation. | D5 | AC5 | T5 plus observed result |

D4 must include all T1–T5 executed evidence, D6 indexes final commit and reviewer access. Add any approved deviation and affected metrics, artefacts and tests.