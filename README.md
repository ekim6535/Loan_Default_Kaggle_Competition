# Loan Default Prediction: Kaggle Competition

Individual entry in an in-class Kaggle competition for BA576 (Machine Learning for Business Analytics) at Boston University. Predicts the probability that a borrower defaults on a loan. Submissions were scored by Brier score (lower is better).

**Final Brier score: 0.0885**, compared with 0.1032 for a baseline that predicts the same default rate for everyone.

## Approach

- **Feature engineering:** affordability features such as loan-to-income ratio and an estimated monthly payment (from the standard amortization formula), plus interactions among financial features and among employment features.
- **Models:** logistic regression and XGBoost, each tuned with [Optuna](https://optuna.org/) and evaluated with stratified cross-validation.
- **Ensemble:** the final predictions are the average of the logistic regression and XGBoost predictions.

## Cross-Validation Results

| Model | Brier score | Log loss | ROC-AUC |
|---|---|---|---|
| Constant (base rate) | 0.1032 | 0.3606 | 0.500 |
| Logistic regression | 0.0896 | 0.3062 | 0.772 |
| XGBoost | 0.0897 | 0.3065 | 0.771 |
| **Average of both** | **0.0896** | **0.3060** | **0.772** |

## How to Run

The competition data is not included. Place `train-2026.csv` and `test-2026.csv` next to [`Loan_Default_Prediction.ipynb`](Loan_Default_Prediction.ipynb) and run all cells. Requires pandas, NumPy, SciPy, scikit-learn, XGBoost, Optuna, matplotlib, and seaborn.
