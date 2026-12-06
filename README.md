# Bundesliga match forecasts vs bookmaker odds

Can a model that only sees past team results estimate home-win, draw and away-win probabilities as well as a bookmaker? In the saved holdout evaluation, **both bookmaker references had lower log loss and Brier scores than all six models**. Logistic regression was the strongest model on those two measures.

[Read the original analysis notebook](ML%20Bundesliga%20Analysis.ipynb) · Gokul Kanna Durairaj

## Study design

| Item | Implementation |
| --- | --- |
| Data | [Football-Data.co.uk, Germany](https://www.football-data.co.uk/germanym.php): match results and odds. The retained sample has 1,985 Bundesliga matches, from 16 August 2019 to 14 January 2026. |
| Model inputs | Lagged points per game and goal difference over 5 and 10 matches, expanding team averages and venue-specific match gaps. No odds are passed to the models. |
| Holdout | 1,588 earlier rows for training and 397 later rows for testing, after sorting by date. This is a fixed split, not rolling-origin validation. |
| References | Pinnacle **closing** odds and Football-Data market-average odds in the `AvgH/AvgD/AvgA` fields. The two references use different source fields; only Pinnacle is identified here as closing. |
| Models | Logistic regression as an interpretable baseline; random forest, Extra Trees, gradient boosting, XGBoost and SVM as nonlinear comparisons. |

For each set of odds, inverse odds are divided by their sum to get three probabilities that add to one. Each model and reference is scored on the same holdout rows. Log loss penalises confident misses; the multiclass Brier score here is the mean of the **sum** of squared probability errors across the three outcomes. Both are lower-is-better. One-vs-rest reliability plots in the notebook illustrate where forecasts track observed frequencies.

## Results in the saved notebook

| Forecast | Log loss | Multiclass Brier |
| --- | ---: | ---: |
| Pinnacle closing | 0.9700 | 0.5767 |
| Market average | 0.9727 | 0.5786 |
| Logistic regression | 1.0106 | 0.6036 |
| Random forest | 1.0329 | 0.6166 |
| SVM | 1.0382 | 0.6234 |
| Extra Trees | 1.0462 | 0.6226 |
| Gradient boosting | 1.0560 | 0.6277 |
| XGBoost | 1.1342 | 0.6621 |

These are the figures stored in the notebook, not a result for a different model or a claim that the market is efficient. In particular, a comparison with closing prices asks whether this limited feature set can match a reference that may incorporate more recent information.

## What to keep in mind

- The columns named `*_season` are expanding team averages in the retained dataset; the code does not reset them each season. The “rest” features are time since that team last appeared in the same home/away role, not time since its last competitive match. Early missing feature values are filled with zero.
- The row split falls within 19 October 2024. The lagged form features exclude each current result, but the holdout does not enforce a strictly earlier **calendar date** for every training row. A stronger follow-up would put the entire boundary date on one side and evaluate several forward windows at a clearly specified forecast time.
- The sample excludes matches missing the required odds. Reliability plots use descriptive bins; they do not establish favourite–longshot bias, profitability or statistical significance.

## Re-run from a fresh checkout

Use Python 3.12. From the repository root, create and activate a virtual environment, then run:

```bash
python -m pip install -r requirements.txt
jupyter lab
```

Open `ML Bundesliga Analysis.ipynb` and run the cells in order. The notebook reads the supplied `Data/*.csv` files and writes three intermediate CSVs at the repository root. Start a fresh kernel to avoid using stale variables. The original cell outputs are preserved for comparison; fitted models can differ by package version and the unseeded SVM calibration.

The notebook keeps the original modeling and split choices. The execution fixes handle mixed date formats, read the feature filename the earlier cell actually writes, and move dependency installation out of the notebook.

### Verification of this update

On a fresh run with the pinned analysis dependencies under Python 3.12 on Linux, all code cells completed, and the 1,588/397 split and the three leading forecasts were unchanged. The regenerated log losses were **0.9698** (Pinnacle), **0.9725** (market average) and **1.0107** (logistic regression). These do not exactly match the saved outputs above. The original run environment and the ordering at its same-date boundary were not recovered.

## License and data

The original repository states that its source code is available under the MIT License and excludes the original report and written materials from that grant. See [Football-Data.co.uk](https://www.football-data.co.uk/) for the source data.
