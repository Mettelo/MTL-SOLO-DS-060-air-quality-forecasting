# Local build and reproducibility guide

## Recommended workflow
Repository already contains `data/raw/beijing+multi+site+air+quality+data.zip`; do not overwrite it. Check actual SHA-256 and archive members against UCI source before using; if mismatched, stop and record. Extract one station CSV, preserve timestamp components, index hourly, fit past-only features. Local Python/pandas/scikit-learn; no external weather API.

## A practical two-week schedule
Day 1–2: verify source terms, record source freeze, profile and approve fixed scope. Day 3–5: implement R2–R3 and verify core artefact. Day 6–8: evaluate/validate T1–T5, reconcile K1–K4; remaining days: fix critical defects, clean rerun and complete sponsor recommendation. No new infrastructure requirements.

## Participant run contract
Record OS, local hardware where relevant, Python/runtime and exact dependency versions after testing (do not fabricate version pins). In your delivery README document exact commands or GUI steps for source acquire/restore, setup, transform/train/load, produce outputs, test/reconcile and reproduce/refresh. If script-based, include a command that runs the core task from the approved input/config and a separate evaluation/check command. Free equivalents allowed if all evidence reproduced.

## Output contract
`evaluation/forecasts.csv`: station, issue_timestamp, target_timestamp, actual_pm25, persistence_prediction, model_prediction, abs_error_baseline, abs_error_model; target=issue+1h. `outputs/metrics.csv`: method, subset, n, mae_ug_m3, rmse_ug_m3.

## Recovery
Missing input or incompatible schema: fail visibly, record error, recheck source and approved fallback. Do not overwrite raw files. Fix calculation/validation defects and rerun affected output. For model projects do not tune on held-out results; if changes follow review, declare post-test revision and new evaluation as appropriate. Record runtime actually observed, not promised service levels.