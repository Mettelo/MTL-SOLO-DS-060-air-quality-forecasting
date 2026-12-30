# Project Brief — MTL-IND-DS-010

## 1. Business context
An air-quality monitoring team wants to investigate whether historical readings can provide a useful next-hour PM2.5 forecast. The aim is prioritisation for monitoring, not issuing health warnings.

## 2. Problem statement
Forecast next-hour PM2.5 concentration for one monitoring station and compare a lightweight model with persistence using strictly time-ordered evaluation.

## 3. Primary user and decision
Environmental monitoring analyst at a fictional city operations team.

Does the model improve on using the most recent observed concentration, and under which conditions does it fail?

## 4. Data scope and grain
UCI Beijing Multi-Site Air-Quality Data, ID 501 (hourly station observations) — [source](https://archive.ics.uci.edu/dataset/501/beijing+multi+site+air+quality+data).

Download the ZIP from UCI Files tab or `ucimlrepo.fetch_ucirepo(id=501)`; use one named station (e.g. Aotizhongxin if present). Retain timestamp components, PM2.5 and optional recorded meteorological fields. Use one complete year or a documented contiguous 6–12 month period; do not use future weather observations as if forecast-available.

year, month, day, hour, station, PM2.5, optionally other pollutant/weather observations available by prediction time; missing values as documented. Forecast target = observed PM2.5 at t+1, not t.

## 5. Required work
### 1. Work package 1
Select station and contiguous period; construct hourly index, inspect gaps/duplicates, describe missing-value policy. Do not fill test targets or interpolate using future observations.

### 2. Work package 2
Define next-hour target and lag features (current/previous observed values, past-only rolling means; current weather optional); verify feature timestamps precede target.

### 3. Work package 3
Chronological train/validation/test split; implement persistence baseline (next = most recent PM2.5), fit one regression model using training only; tune on validation.

### 4. Work package 4
Evaluate on identical observed test timestamps using MAE and RMSE in µg/m³, show predicted vs actual over a representative week and inspect performance during elevated concentrations with a declared threshold/quantile.

### 5. Work package 5
Explain forecast error, missing observations, historical nature of dataset and whether monitored trial is justified. Do not present forecast as public health guidance.

## 6. Technology and delivery constraints
Python, pandas, scikit-learn, matplotlib, Jupyter. Use free/local tooling for the core. Record versions and local setup instructions, keep raw inputs unchanged, make configuration portable and limit data to the specified scope. Explain any deviations before interpreting results.

## 7. Out of scope
No live sensor deployment, health advice, citywide forecasts or production alerting; one station and horizon only.

## 8. Definition of success
- Time index, forecast horizon, station and period stated; no future data leakage.
- Persistence and model compared on identical labelled test timestamps; missing targets excluded transparently.
- MAE/RMSE report units, test size and comparison; elevated-concentration errors reviewed.
- Recommendations explicitly limited to historical station experiment, not deployed warnings.
A new reviewer can follow your instructions to obtain the same permitted data/subset, reproduce the evidence and understand its relevance to the decision. See [acceptance criteria](ACCEPTANCE_CRITERIA.md).

## 9. Suggested timeline
Days 1–2: source and discovery; days 3–5: implementation; days 6–8: validation and analysis; remaining time: documentation and submission. Keep total effort within 7–10 days.
