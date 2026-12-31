# Microgrid load forecasting

Can a machine learning model really beat a naive forecast of household electricity consumption, 30 minutes ahead?

This is the second version of my first-year project on residential microgrids. Version 1 focused on battery management, with a forecasting model on the side. It had no naive baseline, a single train/validation/test split and a single household. This version fixes these three points.

## Key results
- **A simple baseline is hard to beat.** On the version 1 test period, the version 1 XGBoost does not beat persistence ("same value as 30 minutes ago") on MAE: 0.118 vs 0.117 kWh.
- **The training objective matters.** Trained on absolute error instead of squared error, XGBoost lowers the MAE by about 4% on client 13 (95% bootstrap interval on the gain: 0.002 to 0.006 kWh).
- **It holds on other households.** With the same settings, it beats persistence on 10 randomly drawn households out of 10 (median MAE gain: 9.5%, from 1.4% to 17.3%).

## Data
[Ausgrid](https://www.ausgrid.com.au) solar home electricity data: 300 Australian households, half-hourly values in kWh. This project uses general consumption (GC) from July 2011 to June 2013. The data is not included in this repository.

## Protocol
- **Validation:** walk-forward with 4 consecutive test blocks of 3 months. Models are trained only on data that comes before each block
- **Baselines:** persistence, previous day, previous week, average per time slot
- **Models:** Ridge, XGBoost (squared error), XGBoost (absolute error)
- **Features:** lags (30 minutes, 1 day, 1 week), mean of the last 24 hours, calendar variables
- **Confidence interval:** bootstrap on whole weeks, because neighbouring errors are correlated
- **Other households:** 10 customers drawn at random (seed 42) among those with complete data, client 13 excluded, with no tuning per household

## Results on client 13
| Model | MAE (kWh) | RMSE (kWh) |
|---|---|---|
| Persistence | 0.101 | 0.230 |
| Ridge | 0.109 | **0.214** |
| XGBoost, squared error | 0.112 | 0.217 |
| XGBoost, absolute error | **0.097** | 0.216 |

XGBoost trained on absolute error has a higher MAE than persistence on the winter block (July to September 2012).

## Hypotheses written before running
| Hypothesis | Outcome |
|---|---|
| Persistence is the best baseline | Confirmed |
| The version 1 XGBoost beats every naive baseline | Rejected on MAE |
| XGBoost (absolute error) beats persistence on 6 households out of 10 | 10 out of 10 |

## Limits
- The absolute-error objective was chosen after looking at a period that overlaps the last test block of client 13
- No confidence interval per household
- Only one horizon (30 minutes), and point forecasts only

## Future work
Probabilistic forecasts, solar production forecasting, and measuring the effect of better forecasts on battery management.

## Run it
1. `pip install -r requirements.txt`
2. Put the 2011-2012 and 2012-2013 Ausgrid CSV files in `data/`
3. Run the notebooks in order, from 01 to 05