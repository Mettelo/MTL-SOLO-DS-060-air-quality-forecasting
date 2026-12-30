# Business Case Study — Air Quality Forecasting

## Setting
Environmental monitoring analyst at a fictional city operations team.

An air-quality monitoring team wants to investigate whether historical readings can provide a useful next-hour PM2.5 forecast. The aim is prioritisation for monitoring, not issuing health warnings.

The organisation and request are a realistic **fictional assignment**; do not represent it as a commissioned client engagement. The supplied dataset provenance is documented independently.

## Current challenge
Forecast next-hour PM2.5 concentration for one monitoring station and compare a lightweight model with persistence using strictly time-ordered evaluation.

## Stakeholder request
Does the model improve on using the most recent observed concentration, and under which conditions does it fail?

## Evidence required
- Reproducible time-series notebook/code with baseline and one model.
- MAE/RMSE comparison and actual-vs-predicted plot plus error review.
- One-page model evaluation and monitoring recommendation.

## Business value and constraints
The deliverable must make the stated decision or review possible using traceable evidence. Report measured outcomes of the prototype/analysis, not invented time savings, revenue, adoption or production impact. The stakeholder has asked for a small, single-person proof, not a transformation programme. No required paid tooling.

## Scope exclusions
No live sensor deployment, health advice, citywide forecasts or production alerting; one station and horizon only.
