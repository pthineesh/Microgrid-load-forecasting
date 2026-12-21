# Microgrid load forecasting

This is the second version of my first-year project on residential microgrids. Version 1 was focused on battery management, with a forecasting model on the side. Here, the focus is on forecasting itself: a household load forecasting study with a proper validation protocol, extended from one household to several.

## Limits of version 1
- No naive baseline to compare the models against
- A single train/test split
- A single household

## Scope of this version
- [ ] Load and clean the Ausgrid solar home dataset
- [ ] Naive baselines (persistence, previous day, previous week, average per time slot)
- [ ] Ridge and XGBoost models
- [ ] Walk-forward validation
- [ ] Several households, not only client 13
- [ ] Confidence interval on the gain over the baseline (bootstrap)

Status: in progress.