# Getting started — Air Quality Forecasting

This guide is designed for a participant who has completed a course or bootcamp and is starting their first independently delivered professional project. It provides a path, not a completed solution.

## Before you start

- Read the [main README](../README.md) and [business case](BUSINESS_CONTEXT.md).
- Basic prerequisites: familiarity with files, Git/GitHub, and the tools named below. It is fine to learn one unfamiliar tool during the assignment.
- Create your own delivery repository; preserve the specification and document the master commit you used. Keep data local and never publish secrets.
- Python, pandas, scikit-learn, matplotlib and optional Jupyter. No live API is required.
- For Python work, create an isolated environment (`python -m venv .venv`); activate it on your OS, install the packages your chosen method requires and record tested versions in `requirements.txt` or equivalent. For GUI tools, record product/version and save an editable project file.
- Learning references: [UCI variable definitions](https://archive.ics.uci.edu/dataset/501/beijing+multi+site+air+quality+data) · [Scikit-learn lagged features example](https://scikit-learn.org/stable/auto_examples/applications/plot_time_series_lagged_features.html).

## Milestone 1 — First working session (30–90 minutes, excluding large downloads/installation)

1. Open the [UCI Beijing Multi-Site Air-Quality dataset](https://archive.ics.uci.edu/dataset/501/beijing+multi+site+air+quality+data). Read the variable definitions and historical coverage.
2. This repository contains a candidate [raw ZIP](data/raw/beijing+multi+site+air+quality+data.zip). Alternatively use the publisher-listed [official ZIP](https://archive.ics.uci.edu/static/public/501/beijing%2Bmulti%2Bsite%2Bair%2Bquality%2Bdata.zip). Compare archive contents and record SHA-256; do not assume the repo copy matches the official version without checking.
3. Open the nested `PRSA2017_Data_20130301-20170228.zip` if present and select one station CSV (e.g. Aotizhongxin if present). Choose a contiguous 6–12 months; record filename, station and dates. Inspect year/month/day/hour, PM2.5 and available weather measurements.

1. Confirm your file can be opened (or queried) and inspect the first few rows or records.
2. Write down the field names, units, source date, data grain and apparent quality issues. Record source provenance in the [data source documentation](../data/README.md).
3. Confirm your first checkpoint: **You can inspect the ZIP, open one station CSV, build an hourly timestamp, and see PM2.5 values for that station.** If this fails, resolve it before building.

## Milestone 2 — Decide the scope and success measures (day 1–2)

Write `docs/01-discovery/requirements.md` in your own repository. In plain language, record the decision, stakeholder, scope, inputs, outputs and how you will verify them.

- Decision: Decide whether the next-hour model improves sufficiently over persistence for a monitored station-specific trial; keep persistence if model fails. No public health warnings.
- Bounded scope: One named Beijing station, one contiguous 6–12 month period within published historical data, fixed next-hour horizon, baseline persistence + 1 model. Existing repository ZIP is an available candidate but its bytes must be verified against provider documentation.
- Required questions:
  - How accurately can next-hour PM2.5 be predicted at a single station?
  - Does one simple forecasting model improve on using the current PM2.5 value as the next-hour prediction?
  - How does error change for higher-concentration observations, and is a monitored trial justified?
- Record KPI definitions before analysis, using [success metrics](SUCCESS_METRICS.md). Freeze sample/split choices before scoring where applicable.

## Milestone 3 — Build and investigate (days 2–5, extend within timebox if needed)

### Step 1: Prepare data
Construct hourly timestamps, sort and check gaps, duplicates and missing values. Set next-hour PM2.5 as target and preserve real missingness.

### Step 2: Freeze splits
Choose chronological train/validation/test periods; ensure the target timestamp does not cross split boundaries. Use weather and lags known at prediction time only.

### Step 3: Build persistence and model
Predict the current observed PM2.5 as the next-hour baseline; compare a single regression model with past/current features. Fit transformations on training only.

Save reproducible code, queries or editable report files and intermediate evidence. Keep a short log of decisions and issues; don't copy an existing fully completed solution.

## Milestone 4 — Validate the result (days 5–7)

Score both on identical observable test hours; report MAE/RMSE, coverage, high-concentration MAE using a stated training-derived threshold, and plot one test week.

Run and record these project-specific checks:

- **T1 Hourly alignment:** Check issue/target timestamps and known missing slots. Expected: Target exactly one hour later; missing rows not silently shifted.
- **T2 Leakage:** Inspect feature timestamp maxima and preprocessing fit. Expected: None later than issue time; no test-derived parameters.
- **T3 Persistence:** Independently check five baseline values against last observation at t. Expected: Matches declared policy; missing handled consistently.
- **T4 Metrics:** Recompute MAE/RMSE on identical observed timestamps with independent formula. Expected: Agrees within declared display precision; same n.
- **T5 Rerun:** From archive/member hash, frozen station/dates and split, re-run. Expected: Same valid evaluation rows and deterministic metrics or documented model variation.

A failure is a finding, not something to hide. Record exact observations, remediation and retest or mark the check blocked with an explanation. Keep source facts, fixtures and assumptions visibly separate.

## Milestone 5 — Communicate and submit (final days)

Report actual performance and five independently checked baseline rows. Explain when forecasts are unreliable; no health-risk or live operational claim.

- D1: `data/metadata/SOURCE_MANIFEST.md`, `config/time_split.json` — archive/member hashes, station/time scope, split and feature policy.
- D2: `analysis/pm25_forecast.ipynb` or equivalent scripts — preprocessing, persistence, trained regression and reproducible run.
- D3: `evaluation/forecasts.csv`, `outputs/metrics.csv`, `outputs/forecast_week.png` — same timestamps, units and error counts.
- D4: `docs/03-validation/test_results.csv` — T1–T5, missing-target ledger and 5 independent baseline comparisons.
- D5: `docs/04-handover/recommendation.md` — evidence-based decision with high-concentration error and scope limits.
- D6: complete the final submission and contribution record, with reviewer access.

Re-run from your documented setup, confirm links open, and apply the [assessment rubric](ASSESSMENT_RUBRIC.md). Submit following the [submission guide](../submission/SUBMISSION_GUIDE.md).

## Common difficulties

If archive members differ, compare with UCI and document differences. Missing target hours are not scored; never interpolate future target values or use future weather. Use real consecutive hours, not just next available row.

If a publisher changes a download, document the original link, observed change and approved alternative before continuing. The source links are provider pointers, not a guarantee that every environment can download or restore the data. Do not manufacture missing source records.

## Worked interpretation (illustrative, not project output)

At two scored hours actual=[20,40], prediction=[25,30]: MAE=7.5 µg/m³ and RMSE≈7.91 µg/m³. If baseline MAE is 10 and model 7.5, relative reduction=25%; the values are illustrative.

Your submission should contain your own observed values and a clear decision based on them.
