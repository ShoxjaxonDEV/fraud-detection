# Credit Card Fraud Detection

Unsupervised anomaly detection for credit card transactions. Detectors are trained without labels; validation labels are used only for tuning and evaluation.

## Methods
- Baselines: random, transaction amount, robust z-score
- PCA reconstruction error
- Isolation Forest (including a feature-selected version)
- Local Outlier Factor
- One-Class SVM
- Autoencoder (scikit-learn `MLPRegressor`)
- Rank-average ensemble

## Features
`log_amount`, cyclical hour of day, zero-amount flag and the norm of V1–V28 are engineered and checked on validation data.

## Evaluation
PR-AUC, ROC-AUC, precision and recall at a 1% review budget.

Note: hyperparameters and features are selected on the validation set, so validation scores are somewhat optimistic.

## How to run
1. Install: `pip install -r requirements.txt`
2. Put `train.csv`, `val.csv` and `test.csv` next to the notebook (data is not included).
3. Run `Fraud_Detection_Mamurjonov.ipynb` from top to bottom.
