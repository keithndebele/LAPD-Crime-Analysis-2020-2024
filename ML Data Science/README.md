# LAPD Crime 2020–2024: Data Science and Machine Learning

**Data science problems on 1M+ real police reports: predicting arrests, testing trends with confidence intervals, forecasting volume, detecting unusual days and packaging a model, with time-based validation and a baseline for every model.**

`Python` · `scikit-learn` · `statsmodels` · `pandas` · `Gradient boosting` · `Time-series forecasting` · `Parquet` · `joblib`

---

## At a glance

| | |
| --- | --- |
| **Data** | 1,004,894 LAPD crime reports, Jan 2020 – Dec 2024, from a 44-column Parquet file built in the [cleaning notebook](README_Python_Analysis.md) |
| **Problems** | 10: statistical inference, classification, regression with uncertainty, forecasting, anomaly detection, model packaging |
| **Validation** | Time-based split: train 2020–21, validate 2022, test 2023. Never a random split |
| **Models** | Logistic regression, gradient boosting (classification and quantile regression), damped exponential smoothing |
| **Deliverables** | Notebook · saved model (`joblib`) with metadata and a `predict` function · figures |


---

## Results

| # | Problem | Method | Result |
| --- | --- | --- | --- |
| 1 | **Will a report end in an arrest?** | Logistic regression vs gradient boosting, PR-AUC | Gradient boosting: PR-AUC **0.274** (3.1× the 0.089 base rate), ROC-AUC 0.790. Logistic regression: 0.257 / 0.776 |
| 2 | **Is the year-over-year change real?** | Weekly bootstrap 95% CI, Mann-Whitney test | 2021: **+5.5%** (CI +2.7% to +8.4%) · 2022: **+12.0%** (+8.7% to +15.4%) · 2023: **−1.3%, not significant** (p = 0.55) |
| 3 | **Is violent crime more likely at night?** | Adjusted odds ratio (logistic regression) | Crude OR 1.20, **adjusted OR 1.19** (95% CI 1.17–1.21), controlling for area and year |
| 4 | **Can violent vs non-violent be predicted from context alone?** | Gradient boosting, no crime description | ROC-AUC **0.712**, PR-AUC 0.505 vs a 0.280 random baseline |
| 5 | **Can the crime category be predicted from context?** | Multiclass gradient boosting, macro-F1 | Accuracy **53.6%** vs 28.0% majority baseline, macro-F1 0.417 |
| 6 | **Which areas' arrest rates differ from their crime mix?** | Indirect standardisation (observed / expected) | Lowest: **Southeast 0.59**, Central 0.70, 77th Street 0.77, Newton 0.77. All significantly below 1 |
| 7 | **Can monthly volume be forecast?** | Rolling-origin backtest: seasonal naive vs ETS vs damped ETS | Damped ETS WAPE 25.2% vs 67.2% seasonal naive (see limitations on 2024) |
| 8 | **Which days were genuinely unusual?** | Rolling median and MAD robust z-score | 66 unusual days of 1,825 (3.6%); 8 of the top 10 fall on the 1st of a month (see limitations) |
| 9 | **How long until a crime is reported, and how uncertain?** | Quantile gradient boosting on log delay | MAE **8.1 days** vs 8.2 baseline. The 80% interval covers 89.7% (conservative) |
| 10 | **Can someone else use the model?** | `joblib` pipeline, risk bands, predict function | Reloaded model reproduces predictions exactly. Retrained on 2020–22: PR-AUC 0.262, ROC-AUC 0.792, Brier 0.073 (baseline 0.081) |

---

## Key takeaways

1. **Arrests are hard to predict, but the signal is real.** Crime type, area, premises, timing and reporting delay lift PR-AUC to about 3× the base rate. That supports triage and ranking, not individual decisions.
2. **Volume rose through 2022 and then levelled off.** 2021 and 2022 are significant increases; 2023 is statistically flat.
3. **Busy areas are not the highest-arrest areas.** After adjusting for crime mix, Southeast and Central have the largest shortfall of arrests against expectation (0.59 and 0.70).
4. **Night-time violence has about 19% higher odds,** and the crude and adjusted estimates are almost identical, so area and year do not explain it away.
5. **Context adds little beyond crime type for reporting delay** (8.1 vs 8.2 days of error). A simple baseline is a strong competitor, and the notebook says so.

---

## What makes the analysis trustworthy

- **Time-based splits.** Train on earlier years, test on a later one, so the future never leaks into the past.
- **A baseline in every problem:** dummy classifier, majority class, seasonal naive, median by crime type.
- **Label maturity.** Arrest rates fall from 10.7% (2020) to 6.1% (2024) because recent cases have had less time to close. Supervised models use 2020–2023 only.
- **No outcome leakage.** Status fields are targets, never features. Victim demographics are not used as model features.
- **Uncertainty everywhere:** bootstrap and odds-ratio confidence intervals, prediction intervals, observed/expected CIs.
- **Limitations written per problem,** including "association, not causation".

---

## Limitations and honest caveats

- **2024 is incomplete or structurally different** (127,567 reports against 232,345 in 2023). Significance tests include it, but the −44.9% change is treated as a data-completeness issue, not a real decline. The forecasting backtest window contains this drop, so the seasonal-naive error (67.2%) partly reflects the break, and the 6-month forecast should not be read as a prediction of real crime.
- **Date artefacts.** Eight of the ten largest "unusual" days fall on the first of a month, which suggests unknown dates being recorded as the 1st. Holiday and event explanations in the notebook are hypotheses, not findings.
- **Reports, not rates.** No population adjustment.
- **Arrest is a case status, not a conviction,** and reflects reporting and policing practices.
- **No geographic modelling yet.** Coordinates in the source data were lost in cleaning (decimal commas), so hotspot clustering is not included.
- Predictions describe patterns in historical records. They do not establish criminal behaviour or individual risk.

## Next steps

Probability calibration and a lift table, class-imbalance and threshold analysis, hyperparameter tuning with time-series cross-validation, permutation importance on the arrest model, area clustering, DBSCAN hotspots (once coordinates are restored), and a fairness audit across victim groups.

---


## Skills demonstrated

| Skill | Where |
| --- | --- |
| Statistical inference | Bootstrap CIs, Mann-Whitney, adjusted odds ratios, standardised rates (2, 3, 6) |
| Supervised learning with proper validation | Time-based splits, baselines, PR-AUC for imbalance (1, 4, 5, 9) |
| Uncertainty quantification | Quantile regression with interval coverage (9) |
| Time-series forecasting | Rolling-origin backtest, ETS (7) |
| Anomaly detection | Robust z-score (8) |
| Model delivery | Saved pipeline, metadata, predict function (10) |
| Critical thinking | Label maturity, 2024 data break, date artefacts, honest "no real improvement" results |

---

