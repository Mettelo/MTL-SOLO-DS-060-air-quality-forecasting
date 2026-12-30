# Air Quality Forecasting

**MTL-SOLO-DS-060 · Mettelo Solo Project · Data Science / Machine Learning · Intermediate · 7–10 days · One participant**

## 1. What you are building

An air-quality monitoring team wants to investigate whether historical readings can provide a useful next-hour PM2.5 forecast. The aim is prioritisation for monitoring, not issuing health warnings.

Your task: **Forecast next-hour PM2.5 concentration for one monitoring station and compare a lightweight model with persistence using strictly time-ordered evaluation.**

**Who needs your work?** Environmental monitoring analyst at a fictional city operations team. At the end, your evidence should help them answer: Does the model improve on using the most recent observed concentration, and under which conditions does it fail?

This is a bounded, simulated professional assignment using published data. You are not expected to build a production system, and you do not need a team or a paid service.

## 2. Start here: get the data

**Download first:** [Data download and access guide](data/DOWNLOAD_GUIDE.md) — direct file links, alternate publisher routes, exact file choices, large-file handling and first data check.

- [UCI ZIP](https://archive.ics.uci.edu/static/public/501/beijing%2Bmulti%2Bsite%2Bair%2Bquality%2Bdata.zip)
- [UCI data card and downloader](https://archive.ics.uci.edu/dataset/501/beijing+multi+site+air+quality+data)



**Dataset:** [UCI Beijing Multi-Site Air-Quality Data, ID 501 (hourly station observations)](https://archive.ics.uci.edu/dataset/501/beijing+multi+site+air+quality+data).

1. Open the [UCI Beijing Multi-Site Air-Quality dataset](https://archive.ics.uci.edu/dataset/501/beijing+multi+site+air+quality+data). Read the variable definitions and historical coverage.
2. This repository contains a candidate [raw ZIP](data/raw/beijing+multi+site+air+quality+data.zip). Alternatively use the publisher-listed [official ZIP](https://archive.ics.uci.edu/static/public/501/beijing%2Bmulti%2Bsite%2Bair%2Bquality%2Bdata.zip). Compare archive contents and record SHA-256; do not assume the repo copy matches the official version without checking.
3. Open the nested `PRSA2017_Data_20130301-20170228.zip` if present and select one station CSV (e.g. Aotizhongxin if present). Choose a contiguous 6–12 months; record filename, station and dates. Inspect year/month/day/hour, PM2.5 and available weather measurements.

**What to look for:** year, month, day, hour, station, PM2.5, optionally other pollutant/weather observations available by prediction time; missing values as documented. Forecast target = observed PM2.5 at t+1, not t.

**Data scope:** One named Beijing station, one contiguous 6–12 month period within published historical data, fixed next-hour horizon, baseline persistence + 1 model. Existing repository ZIP is an available candidate but its bytes must be verified against provider documentation.

**Licence and attribution:** CC BY 4.0; credit creators as listed on UCI dataset card and DOI; describe station/time filtering and adaptations. Record the exact file, version, acquisition date, licence, hash where applicable and original source in your source manifest. Keep raw files locally; do not automatically publish them. See the [data guide](data/README.md) and [source register](data/SOURCE_REGISTER.md).

## 3. Questions your work must answer

1. How accurately can next-hour PM2.5 be predicted at a single station?
2. Does one simple forecasting model improve on using the current PM2.5 value as the next-hour prediction?
3. How does error change for higher-concentration observations, and is a monitored trial justified?

These questions guide the analysis or build; the final recommendation should answer each with measured evidence, not assumed results.

## 4. How to complete the project

| Stage | What to do |
|---|---|
| 1. Prepare data | Construct hourly timestamps, sort and check gaps, duplicates and missing values. Set next-hour PM2.5 as target and preserve real missingness. |
| 2. Freeze splits | Choose chronological train/validation/test periods; ensure the target timestamp does not cross split boundaries. Use weather and lags known at prediction time only. |
| 3. Build persistence and model | Predict the current observed PM2.5 as the next-hour baseline; compare a single regression model with past/current features. Fit transformations on training only. |
| 4. Evaluate | Score both on identical observable test hours; report MAE/RMSE, coverage, high-concentration MAE using a stated training-derived threshold, and plot one test week. |
| 5. Recommend | Report actual performance and five independently checked baseline rows. Explain when forecasts are unreliable; no health-risk or live operational claim. |

**First checkpoint:** You can inspect the ZIP, open one station CSV, build an hourly timestamp, and see PM2.5 values for that station.

**Tools:** Python, pandas, scikit-learn, matplotlib and optional Jupyter. No live API is required. If you are new to the tools, start with the [guided walkthrough](project/GETTING_STARTED.md), which includes setup, checkpoints and troubleshooting. Learn the relevant concepts using [UCI variable definitions](https://archive.ics.uci.edu/dataset/501/beijing+multi+site+air+quality+data) · [Scikit-learn lagged features example](https://scikit-learn.org/stable/auto_examples/applications/plot_time_series_lagged_features.html).

## 5. What you must submit

- **D1:** `data/metadata/SOURCE_MANIFEST.md`, `config/time_split.json` — archive/member hashes, station/time scope, split and feature policy.
- **D2:** `analysis/pm25_forecast.ipynb` or equivalent scripts — preprocessing, persistence, trained regression and reproducible run.
- **D3:** `evaluation/forecasts.csv`, `outputs/metrics.csv`, `outputs/forecast_week.png` — same timestamps, units and error counts.
- **D4:** `docs/03-validation/test_results.csv` — T1–T5, missing-target ledger and 5 independent baseline comparisons.
- **D5:** `docs/04-handover/recommendation.md` — evidence-based decision with high-concentration error and scope limits.
- **D6:** `submission/FINAL_SUBMISSION.md` and `CONTRIBUTIONS.md` — final commit/tag, evidence links, run instructions and assistance disclosure.

The [deliverables guide](project/DELIVERABLES.md) specifies the contents and evidence required for each deliverable. An editable report or runnable code is required where specified; screenshots alone are not enough.

## 6. How you know you have finished

- Time index, forecast horizon, station and period stated; no future data leakage.
- Persistence and model compared on identical labelled test timestamps; missing targets excluded transparently.
- MAE/RMSE report units, test size and comparison; elevated-concentration errors reviewed.
- Recommendations explicitly limited to historical station experiment, not deployed warnings.
- All five specified validation tests have recorded results (pass, fail or blocked with evidence).
- All required metrics have measured values and denominators, and the recommendation follows the evidence.
- Another person can reproduce the work from your instructions.

**Metrics to report:** MAE; RMSE; High-concentration MAE; Evaluation coverage. See [success metrics and targets](project/SUCCESS_METRICS.md) for exact formulas and proposed decision thresholds. A model that misses a proposed target can still be a good submission if evidence is honest and the decision is justified; do not invent results.

**Illustrative example (not actual data):** At two scored hours actual=[20,40], prediction=[25,30]: MAE=7.5 µg/m³ and RMSE≈7.91 µg/m³. If baseline MAE is 10 and model 7.5, relative reduction=25%; the values are illustrative.

## 7. Where to find the detailed instructions

| Read when | Document |
|---|---|
| Before you begin | [Guided walkthrough](project/GETTING_STARTED.md) • [Business case study](project/BUSINESS_CONTEXT.md) |
| Planning your work | [Project brief](project/PROJECT_BRIEF.md) • [Requirements and traceability](project/REQUIREMENTS_TRACEABILITY.md) • [Repository structure](project/REPOSITORY_STRUCTURE.md) |
| Building | [Local build guide](project/LOCAL_BUILD_GUIDE.md) • [Deliverables](project/DELIVERABLES.md) |
| Testing your work | [Success metrics](project/SUCCESS_METRICS.md) • [Acceptance criteria](project/ACCEPTANCE_CRITERIA.md) |
| Before submitting | [Assessment rubric](project/ASSESSMENT_RUBRIC.md) • [Submission guide](submission/SUBMISSION_GUIDE.md) |

## 8. Submit your own work

This is the master challenge repository. Create your own delivery repository named `MTL-SOLO-DS-060-<your-handle>` (or equivalent), follow the repository structure, invite your designated Mettelo reviewer, complete the [final submission template](submission/FINAL_SUBMISSION.md), tag `v1.0-mettelo-submission` and submit its URL. Follow the [solo contribution standard](CONTRIBUTIONS.md); declare assistance and do not commit credentials, environments or large raw files.

**Scope boundary:** No live sensor deployment, health advice, citywide forecasts or production alerting; one station and horizon only.

---
**Mettelo — Built for What’s Next**
