# Microgrid load forecasting

This is the second version of my first-year project on residential microgrids. Version 1 focused on battery management, with a forecasting model on the side. Here, the focus is on forecasting itself: a household load forecasting study with a proper validation protocol, to be extended from one household to several.

## Limits of version 1
- No naive baseline to compare the models against
- A single train/validation/test split
- A single household

## Scope of this version
- [x] Load and clean the Ausgrid solar home dataset
- [x] Naive baselines (persistence, previous day, previous week, average per time slot)
- [x] Ridge and XGBoost models
- [x] Walk-forward validation
- [ ] Several households, not only client 13
- [ ] Confidence interval on the gain over the baseline (bootstrap)

## Protocol
- **Target:** general consumption (GC) of client 13, in kWh per half-hour, forecast 30 minutes ahead
- **Data:** July 2011 to June 2013 (2 years, 35,088 half-hours)
- **Validation:** walk-forward with 4 consecutive test blocks of 3 months. For each block, models are trained only on data that comes before it
- **Metrics:** MAE and RMSE, both in kWh

**Hypothesis (written before running the baselines):** the version 1 XGBoost beats every naive baseline. Best baseline expected: persistence, because household consumption over the next 30 minutes should depend mostly on what is running right now.

**First result (single test period):** persistence is the best baseline, as expected. The version 1 XGBoost does not beat it on MAE (0.118 vs 0.117), only on RMSE (0.223 vs 0.248). Training XGBoost on absolute error lowers the MAE to 0.111. Walk-forward validation will tell whether this holds over time.

**Final result (walk-forward, 4 blocks):** XGBoost trained on absolute error lowers the MAE by about 4% compared with persistence (95% interval on the gain: 0.002 to 0.006 kWh), but loses on the winter block. With the default squared-error objective, as in version 1, XGBoost does not beat persistence on overall MAE, so the initial hypothesis is rejected.

- **Other households:** 10 customers drawn at random (seed 42) among those with complete GC data over the two years, client 13 excluded. Same features, same settings, same 4 test blocks, no tuning per household

**Second hypothesis (written before running):** XGBoost trained on absolute error beats persistence on MAE for 6 households out of 10.

Status: in progress.