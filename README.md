# Bundesliga Betting Market Efficiency Analysis

A machine learning project investigating whether historical Bundesliga match statistics can produce probability forecasts comparable to bookmaker predictions.

## Overview

This project evaluates the ability of machine learning models to predict Bundesliga match outcomes and estimate the probabilities of **home wins, draws, and away wins**.

Rather than focusing only on classification accuracy, the analysis emphasizes **probability forecasting** and compares machine learning predictions with bookmaker-derived probabilities.

The project evaluates whether models trained on historical team performance can approximate the information already incorporated into betting markets.

## Objectives

* Predict Bundesliga match outcomes using machine learning.
* Engineer features representing team strength and recent form.
* Generate probability forecasts for home win, draw, and away win.
* Compare machine learning probability estimates with bookmaker probabilities.
* Evaluate models using classification and probability-based metrics.
* Analyse probability calibration.
* Investigate potential favourite-longshot bias in Bundesliga betting markets.

## Dataset

The analysis uses historical Bundesliga match results and bookmaker betting odds from publicly available football statistics data.

The final dataset contains **1,985 Bundesliga matches** covering multiple seasons from **2019 to 2026**.

The dataset includes:

* Match date
* Home team
* Away team
* Full-time home goals
* Full-time away goals
* Match result
* Betting odds from multiple bookmakers

### Engineered Features

Team-performance features were calculated using information available **before each match**, including:

* Points per game over the previous 5 matches
* Points per game over the previous 10 matches
* Season-to-date points per game
* Recent goal difference
* Rest days between matches

Bookmaker odds were converted into implied probabilities and normalized so that the probabilities for home win, draw, and away win sum to one.

## Machine Learning Models

The following models were evaluated:

* Logistic Regression
* Random Forest
* Extra Trees
* Gradient Boosting
* XGBoost
* Support Vector Machine (SVM)

Logistic Regression was used as a baseline because of its relatively simple structure and probabilistic interpretation, while tree-based ensemble models and SVM were evaluated to capture potentially nonlinear relationships.

## Methodology

### Feature Engineering

Rolling statistics were calculated from previous matches to represent recent team performance.

Importantly, the feature engineering process uses only information that would have been available **before the corresponding match**, reducing the risk of information leakage.

### Train-Test Strategy

The data was split chronologically rather than randomly.

* **80%** of the earliest matches → training
* **20%** of the most recent matches → testing

This time-based approach better represents a real forecasting scenario, where models are trained on historical matches and evaluated on future matches.

## Evaluation

Two groups of metrics were used.

### Classification Metrics

* Accuracy
* Precision
* Recall
* F1 Score

### Probability Forecasting Metrics

* Log Loss
* Brier Score

Because the primary objective is probability forecasting, **Log Loss and Brier Score** are particularly important in evaluating the quality of the predicted probabilities.

## Results

### Classification Performance

Logistic Regression achieved the highest classification accuracy among the evaluated machine learning models, with an accuracy of approximately **51.6%**.

Gradient Boosting and Support Vector Machine followed, while Random Forest, Extra Trees, and XGBoost produced slightly lower performance.

The results indicate that a relatively simple model such as Logistic Regression can perform competitively against more complex machine learning approaches for this dataset.

### Probability Forecasting

Bookmaker probabilities produced the strongest probability forecasts.

| Forecast            |  Log Loss |
| ------------------- | --------: |
| Pinnacle            | **0.970** |
| Market Average      | **0.973** |
| Logistic Regression | **~1.01** |

Logistic Regression produced the best probability forecasts among the machine learning models, with a Brier Score of approximately **0.604**.

The results suggest that machine learning models can capture meaningful information from historical team performance, but bookmaker probabilities remain more accurate overall.

## Calibration Analysis

Calibration analysis was performed for:

* Home win probabilities
* Draw probabilities
* Away win probabilities

Bookmaker probabilities remained close to the ideal calibration line across most probability ranges.

Logistic Regression produced probability estimates that followed bookmaker probabilities relatively closely for home and away outcomes, while draw probabilities showed greater deviations.

This reflects the greater difficulty and uncertainty associated with predicting draws.

## Favourite-Longshot Bias

The project also examines **favourite-longshot bias** by grouping predicted probabilities into probability bins and comparing predicted probabilities with observed outcome frequencies.

The results indicate that the Bundesliga betting market is generally well calibrated.

Some small deviations were observed:

* Low-probability outcomes were slightly overestimated in some probability ranges.
* Strong favourites occasionally occurred slightly more frequently than predicted.

However, the deviations were relatively small, suggesting that the market is broadly efficient.

## Key Findings

1. **Bookmaker probabilities outperformed all tested machine learning models** in probability forecasting.
2. **Logistic Regression was the strongest machine learning model** in the analysis.
3. Historical team-performance statistics contain meaningful predictive information.
4. More complex ensemble models did not provide a substantial improvement over Logistic Regression.
5. Draw probabilities were more difficult to calibrate than home and away probabilities.
6. Bookmaker probabilities were generally well calibrated.
7. The analysis found only relatively small deviations consistent with favourite-longshot bias.
8. The results support the view that Bundesliga betting markets efficiently aggregate information relevant to match outcomes.

## Project Structure

```text
bundesliga-ml-betting-market-analysis/
│
├── README.md
│
├── ML_Bundesliga_Analysis.ipynb
│
├── Project_Report.pdf
│
└── Data/
    └── Bundesliga datasets
```

## Technologies

The analysis was implemented in Python using:

* **Python**
* **pandas** – data manipulation and preprocessing
* **NumPy** – numerical computing
* **scikit-learn** – machine learning and evaluation
* **XGBoost** – gradient boosting
* **Matplotlib** – visualization
* **Jupyter Notebook** – analysis and experimentation

## Analysis Workflow

```text
Historical Bundesliga Data
          │
          ▼
Data Cleaning & Preprocessing
          │
          ▼
Feature Engineering
          │
          ▼
Chronological Train/Test Split
          │
          ▼
Machine Learning Models
          │
          ├── Logistic Regression
          ├── Random Forest
          ├── Extra Trees
          ├── Gradient Boosting
          ├── XGBoost
          └── SVM
          │
          ▼
Probability Forecasting
          │
          ├── Log Loss
          └── Brier Score
          │
          ▼
Calibration Analysis
          │
          ▼
Favourite-Longshot Bias Analysis
          │
          ▼
Comparison with Bookmaker Probabilities
```

## Future Improvements

Potential extensions of the analysis include incorporating additional information such as:

* Player availability
* Injuries
* Advanced team performance metrics
* Additional match-level statistics
* More seasons and competitions
* More sophisticated probability calibration methods
* Additional market information

These extensions could help investigate whether richer feature sets can further improve machine learning forecasts relative to bookmaker probabilities.

## Report

A detailed report describing the methodology, results, calibration analysis, and conclusions is included in the repository.

## Data Source

Historical football results and betting odds were obtained from publicly available football statistics data provided by **Football-Data.co.uk**.

## Author

**Gokul Kanna Durairaj**

## License

The source code in this repository is available under the **MIT License**.

The project report and other original written materials are provided for viewing and reference and are not intended to be separately licensed under the MIT License.

