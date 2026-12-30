# Discovery and requirements

Forecast next-hour PM2.5 concentration for one monitoring station and compare a lightweight model with persistence using strictly time-ordered evaluation.

Decide whether the next-hour model improves sufficiently over persistence for a monitored station-specific trial; keep persistence if model fails. No public health warnings.

Record source freeze, exact fields and data grain, declared scope: One named Beijing station, one contiguous 6–12 month period within published historical data, fixed next-hour horizon, baseline persistence + 1 model. Existing repository ZIP is an available candidate but its bytes must be verified against provider documentation.

- R1 Freeze original archive/member hash, selected station and contiguous period; construct hourly timestamp index, profile missing and duplicate entries.
- R2 Define t+1 target and lagged features available by t; forbid future weather and backfilled future measurements, exclude missing test labels from scoring transparently.
- R3 Freeze chronological split, fit persistence baseline and one regression model; train only on past, tune on validation.
- R4 Evaluate identical observed test timestamps, MAE/RMSE in µg/m³ and high-concentration subset using training-defined quantile or disclosed cutoff.
- R5 Show actual/predicted series for representative held-out week, errors and clear retain/rework/pilot recommendation.

Deliver D1 with source manifest, requirements and documented assumptions before model or implementation selection.