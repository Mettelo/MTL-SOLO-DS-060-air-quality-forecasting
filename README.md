# MTL-IND-DS-010 — Air Quality Forecasting

**Mettelo Individual Project** | Data Science / Machine Learning | Intermediate | 7–10 days | 1 participant

## Challenge
An air-quality monitoring team wants to investigate whether historical readings can provide a useful next-hour PM2.5 forecast. The aim is prioritisation for monitoring, not issuing health warnings.

Forecast next-hour PM2.5 concentration for one monitoring station and compare a lightweight model with persistence using strictly time-ordered evaluation.

## Business decision
Does the model improve on using the most recent observed concentration, and under which conditions does it fail?

## Core objectives
1. Select station and contiguous period; construct hourly index, inspect gaps/duplicates, describe missing-value policy. Do not fill test targets or interpolate using future observations.
2. Define next-hour target and lag features (current/previous observed values, past-only rolling means; current weather optional); verify feature timestamps precede target.
3. Chronological train/validation/test split; implement persistence baseline (next = most recent PM2.5), fit one regression model using training only; tune on validation.
4. Evaluate on identical observed test timestamps using MAE and RMSE in µg/m³, show predicted vs actual over a representative week and inspect performance during elevated concentrations with a declared threshold/quantile.
5. Explain forecast error, missing observations, historical nature of dataset and whether monitored trial is justified. Do not present forecast as public health guidance.

## Official / published dataset
[UCI Beijing Multi-Site Air-Quality Data, ID 501 (hourly station observations)](https://archive.ics.uci.edu/dataset/501/beijing+multi+site+air+quality+data)

CC BY 4.0; credit creators as listed on UCI dataset card and DOI; describe station/time filtering and adaptations.

Raw data is sourced from the provider using the acquisition instructions, not bundled in this specification repo. Use the specified manageable subset. Source metadata must be captured before analysis.

## Core deliverables
- Reproducible time-series notebook/code with baseline and one model.
- MAE/RMSE comparison and actual-vs-predicted plot plus error review.
- One-page model evaluation and monitoring recommendation.

## Recommended stack
Python, pandas, scikit-learn, matplotlib, Jupyter.

The core solution must be achievable without a required paid API, cloud subscription or production deployment. A local/free equivalent is acceptable. Timebox optional extensions; do not expand the scope.

## Start here
- [Business case study](project/BUSINESS_CONTEXT.md)
- [Project brief](project/PROJECT_BRIEF.md)
- [Required deliverables](project/DELIVERABLES.md)
- [Acceptance criteria](project/ACCEPTANCE_CRITERIA.md)
- [Repository structure](project/REPOSITORY_STRUCTURE.md)
- [Data acquisition and source licence](data/README.md)
- [Individual contribution standard](CONTRIBUTIONS.md)
- [Submission guide](submission/SUBMISSION_GUIDE.md)
- [Final submission template](submission/FINAL_SUBMISSION.md)

## Individual submission
This repository is the challenge specification. Create your own delivery repository named `MTL-IND-DS-010-<your-handle>` (or equivalent), invite your designated Mettelo reviewer, follow the repository structure, complete the final submission template, tag `v1.0-mettelo-submission`, and submit its URL. Work independently and declare external or AI-assisted contributions. Do not submit credentials or large raw files.

## Scope boundary
No live sensor deployment, health advice, citywide forecasts or production alerting; one station and horizon only.

---
**Mettelo — Built for What’s Next**
