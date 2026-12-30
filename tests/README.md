# Validation tests

Implement or document checks with expected results, actual results and evidence paths:
- Time index, forecast horizon, station and period stated; no future data leakage.
- Persistence and model compared on identical labelled test timestamps; missing targets excluded transparently.
- MAE/RMSE report units, test size and comparison; elevated-concentration errors reviewed.
- Recommendations explicitly limited to historical station experiment, not deployed warnings.