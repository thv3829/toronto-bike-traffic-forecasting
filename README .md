# Planning Bike Lane Maintenance in Toronto

When should crews schedule maintenance to disrupt fewer cyclists? This R project compares three tree-based methods for predicting daily bicycle counts and identifying quieter days on Bloor, Yonge, and Sherbourne streets.

**November 29 and 30 were the strongest candidates for the week of November 24–30, 2025.** On both dates, the boosted classifier predicted quiet traffic at all 22 directional counters. These are forecast recommendations. The forecast file contains no observed counts to confirm them.

[Read the full report](report.pdf) · [Explore the R and Quarto analysis](analysis.qmd)

## What counts as quiet?

One observation represents one location, one direction, and one date. The analysis answers two questions for each observation.

| Question | Model output | Scheduling use |
| --- | --- | --- |
| How many bikes will pass? | Predicted daily count | Estimate how many cyclists a closure could affect. |
| Will traffic exceed its usual level? | Quiet or Busy | Compare each counter with its own seasonal pattern. |

A **Quiet** day has a count at or below the historical median for that location, direction, and calendar month. A quiet day at a busy site can still involve more cyclists than a busy day at a smaller site. Crews can use the predicted counts to compare sites within a recommended date.

## Model performance

Gradient boosting reduced test RMSE by **4.6 bikes per counter per day** compared with the random forest. Its precision for quiet predictions improved by **3.2 percentage points**.

| Model | Five-fold CV RMSE ↓ | Test RMSE ↓ | Test precision for Quiet ↑ |
| --- | ---: | ---: | ---: |
| Random forest | 167.6 | 160.8 | 76.3% |
| Gradient boosting | **159.2** | **156.2** | **79.5%** |

RMSE is measured in bikes per counter per day. The pruned decision tree had a cross-validation RMSE of 212.0. The [report](report.pdf) includes the full comparison with the single tree, training-mean baseline, and majority-class baseline.

**Why precision matters for scheduling.** Among counter-days that boosting classified as quiet on the test set, 79.5% were actually quiet. That leaves roughly one in five quiet predictions where crews could encounter busier traffic than expected.

## Maintenance schedule

A date qualified when more than half of its 22 counters were predicted quiet, requiring at least 12 quiet predictions.

| Dates in November 2025 | Recommendation | Evidence |
| --- | --- | --- |
| 29 and 30 | First choice | All 22 counters were predicted quiet each day. |
| 24, 25, 27, and 28 | Alternatives | Each date passed the threshold. November 25 had the narrowest margin. |
| 26 | Defer | The date fell short of the threshold. |

Across the six qualifying dates, the model made 102 quiet predictions. If test precision carries over to that week, about **81 of 102** would be correct. This estimate applies to individual counter-days. The probability that an entire date qualifies remains unknown.

## Data and methods

- **Coverage.** The historical data span October 27, 2022 through November 23, 2025. Of 19,931 records, 72 had both a zero count and a missing traffic label. Removing these ambiguous records left 19,859 observations.
- **Predictors.** Location, direction, year, month, weekday, holiday status, temperature, precipitation, and wind speed were available for both tasks.
- **Validation.** A random split assigned approximately 80% of dates to training and 20% to testing. All counters from each date stayed together. Five-fold cross-validation grouped by date guided tuning within the training set.
- **Model selection.** The regression tree used the one-standard-error pruning rule. The classification tree used a fixed penalty. Random forests varied the number of candidate predictors per split. XGBoost varied tree count and learning rate. Regression tuning minimized RMSE, and classification tuning maximized accuracy.
- **Forecasting.** After the held-out comparison, both selected XGBoost models were refitted on all cleaned records with their chosen settings. They produced 154 counter-day forecasts across seven dates.

## Reproduce the analysis

Use R, Quarto CLI, and a LaTeX distribution such as TinyTeX. Install the R packages in the R console.

```r
install.packages(c(
  "tidymodels", "readr", "tidyr", "knitr", "rmarkdown",
  "rpart", "rpart.plot", "ranger", "vip", "xgboost"
))
```

Supply the two CSV inputs alongside `analysis.qmd`, matching the relative paths in the source.

| Input | Required contents |
| --- | --- |
| `toronto_bike_counts.csv` | Historical counter records with daily counts and busy-day labels |
| `toronto_bike_forecast_week.csv` | Calendar, location, direction, and weather inputs for the forecast week |

If you keep the CSV files in `data/`, prefix both filenames in the source with `data/`. From the directory containing `analysis.qmd`, run the following command in a terminal.

```bash
quarto render analysis.qmd --to pdf --output report.pdf
```

The analysis sets the random seed to `3561`. The PDF includes the full forecast by date, location, and direction in Appendix A.

## How well would this work a week ahead?

The test split measures performance on held-out dates drawn from the historical period. A stronger evaluation would train on earlier dates and test on the following week, repeating this process across several weeks.

Three changes would make that evaluation more realistic.

1. Calculate monthly traffic thresholds using only records available before each forecast. The supplied labels use medians across the full historical period.
2. Use weather forecasts available at the time of scheduling. The historical evaluation used observed weather.
3. Score the daily majority rule against actual counts and track how often recommended dates turned out to be busy.

## Acknowledgments

ChatGPT and Qwen assisted with drafting R code, troubleshooting, and editing the report. Numerical results were generated in R.
