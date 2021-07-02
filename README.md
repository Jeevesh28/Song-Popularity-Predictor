# Song Popularity Predictor: Classifying for Revenue, Not Accuracy

A five-class popularity classifier for music tracks, where predictions drive royalty bids. The scoring rewards over-predicting popularity and punishes under-predicting it, so the final model is an ensemble deliberately biased one class upward.

> **Open IIT Data Analytics 2020-21**, IIT Kharagpur · **1st runner-up**

**Stack:** Python · scikit-learn · XGBoost · pandas

---

[Open the analysis notebook](Open%20IIT%20Data%20Analytics%202020-21.ipynb)

## Problem

Predict each track's popularity tier from its audio features. Each tier has a royalty bid price and an expected revenue (in $10K):

| Popularity | Bid price | Expected revenue |
|---|---|---|
| Very high | 5 | 10 |
| High | 4 | 8 |
| Average | 3 | 6 |
| Low | 2 | 4 |
| Very low | 1 | 2 |

**Scoring.** A budget of 10,000 is spread across bids on 4,000 tracks, so total bids are capped at 2.5x the number of tracks. A bid **wins only if the predicted tier is at or above the true tier**: overbidding still earns the track's revenue, while underbidding earns nothing.

## Approach

**1. Benchmark broadly.** K-nearest neighbors, decision trees, SVM, Gaussian Naive Bayes, Random Forest, XGBoost, AdaBoost and gradient boosting were compared on accuracy and confusion matrices.

**2. Read the errors, not just the accuracy.** Random Forest, XGBoost and AdaBoost earned nearly the same revenue, and their confusion matrices showed the same pattern: most errors were **under-classifications**, predicting a tier below the truth. Under this scoring, those are exactly the errors that earn zero.

**3. Bias the ensemble upward.** The final prediction takes the **ceiling of the mean** of the three models' predicted tiers:

```
tier = ceil((rf + xgb + ada) / 3)
```

If any one model votes a tier higher than the other two, the ensemble rounds up. For a track that is truly *high*, two models saying *average* and one saying *high* would earn nothing from a single *average* prediction, but the ceiling rounds to *high* and the bid wins.

**4. Stay within the budget.** Rounding up raises total bids, so the ceiling of 2.5x the track count is checked alongside revenue.

## Results

The revenue-aware ensemble earned more than any single model under the competition's scoring, placing **1st runner-up**.

The takeaway: when the cost of errors is asymmetric, the decision rule should be too. Plain accuracy was the wrong objective.

## Repository layout

```
Open IIT Data Analytics 2020-21.ipynb   model comparison, ensemble, revenue scoring
openiit_train_data.csv · openiit_test_data.csv
openiit_submission.csv                 final predictions
Report.pdf · Presentation.pptx          competition write-up and slides
Open IIT Problem Statement.pdf
```

## Limitations

- The upward bias is a fixed rule (ceiling of the mean). A cost-sensitive classifier or thresholds tuned directly on expected revenue would be more principled.
