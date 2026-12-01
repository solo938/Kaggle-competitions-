# Credit Card Fraud Detection

**Kaggle Playground Series — Season 6, Episode 11**

A machine learning project focused on detecting fraudulent credit card transactions using tabular data and ensemble learning.

## Competition Overview

- **Task:** Binary Classification
- **Target:** `is_fraud`
- **Evaluation Metric:** ROC-AUC
- **Platform:** Kaggle

## Models & Techniques

Experiments explored several approaches:

- LightGBM
- CatBoost
- Generalized Linear Models (GLM)
- Target Encoding
- Residual Modeling
- Rank-based Ensembling
- Out-of-Fold (OOF) Validation
- Model Blending

## Submissions

| File | Description |
|---|---|
| `submission_1.csv` | LightGBM + CatBoost ensemble |
| `submission_2.csv` | GLM + LightGBM approach |

## Leaderboard Result

- **ROC-AUC:** 0.94753
- **Rank:** 1,407 / 3,769
- **Top percentile:** Approximately top 37.3%

## Key Learnings

1. Strong validation strategies are essential for reliable model evaluation.
2. Ensemble diversity can improve predictive performance.
3. Public leaderboard scores do not guarantee private leaderboard performance.
4. Feature engineering and leakage prevention are critical in synthetic tabular datasets.

## Repository Structure

```text
credit-card-fraud/
├── README.md
├── submission_1.csv
└── submission_2.csv
```

## Competition Link

[Playground Series S6E11 — Kaggle](https://www.kaggle.com/competitions/playground-series-s6e11)

---

*Part of my [Kaggle Competitions](https://github.com/solo938/Kaggle-competitions-) repository.*

## Leaderboard Screenshot

![Kaggle Leaderboard Ranking and Score](r.png)
