# Business Case Study — Air Quality Forecasting

## Simulated commission
Environmental monitoring analyst at a fictional city operations team.

An air-quality monitoring team wants to investigate whether historical readings can provide a useful next-hour PM2.5 forecast. The aim is prioritisation for monitoring, not issuing health warnings.

**Problem:** Forecast next-hour PM2.5 concentration for one monitoring station and compare a lightweight model with persistence using strictly time-ordered evaluation.

**Sponsor decision:** Decide whether the next-hour model improves sufficiently over persistence for a monitored station-specific trial; keep persistence if model fails. No public health warnings.

## How the finished work will be used
The sponsor needs evidence to decide, not a generic dashboard, model or prototype demonstration. The project must produce one named beijing station, one contiguous 6–12 month period within published historical data, fixed next-hour horizon, baseline persistence + 1 model. existing repository zip is an available candidate but its bytes must be verified against provider documentation. The reviewer should be able to trace a reported figure or recommendation to an artefact and specific observed data. The case is fictional; the source data is separately identified as public or synthetic by its provider.

## Stakeholder needs and decision boundaries
| Stakeholder (simulated role) | Need | Evidence / guardrail |
|---|---|---|
| Primary user | Clear answer to commissioned problem | D3 outputs and K1–K4 with units, scope and denominators |
| Delivery practitioner (solo participant) | Manageable reproducible workflow | D1–D2 frozen inputs, model/data/code and documented choices |
| Operational sponsor | Actionable evidence and uncertainty | D5 recommendation, one next step and one condition preventing roll-out |
| Mettelo reviewer | Verify quality without relying on screenshots | D4 executed tests and D6 final-commit evidence index |

## Scenario / interpretation example
At two scored hours actual=[20,40], prediction=[25,30]: MAE=7.5 µg/m³ and RMSE≈7.91 µg/m³. If baseline MAE is 10 and model 7.5, relative reduction=25%; the values are illustrative.

Illustrative values are not findings and must not enter production data or final results. Use the existing source dataset for analysis; lightweight test fixtures are permitted only to test logic and must be labelled.

## Scope and limits
One named Beijing station, one contiguous 6–12 month period within published historical data, fixed next-hour horizon, baseline persistence + 1 model. Existing repository ZIP is an available candidate but its bytes must be verified against provider documentation.

No live sensor deployment, health advice, citywide forecasts or production alerting; one station and horizon only.

No invented client value, financial benefits, deployed impact or business testimonials. State what remains unknown and what evidence would be needed next.