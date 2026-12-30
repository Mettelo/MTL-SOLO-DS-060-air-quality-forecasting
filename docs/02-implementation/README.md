# Implementation and output contract

`analysis/pm25_forecast.ipynb` or equivalent scripts — preprocessing, persistence, trained regression and reproducible run.

`evaluation/forecasts.csv`: station, issue_timestamp, target_timestamp, actual_pm25, persistence_prediction, model_prediction, abs_error_baseline, abs_error_model; target=issue+1h. `outputs/metrics.csv`: method, subset, n, mae_ug_m3, rmse_ug_m3.

Record exact runnable commands or report refresh instructions, tested versions, inputs, method, output lineage and any deviations. All paths refer to the participant's delivery repository.