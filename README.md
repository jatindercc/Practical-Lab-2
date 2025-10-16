# Practical Lab 2 — Diabetes Progression (Summary)

This repository contains the deliverable notebook for Practical Lab 2, which explores models for predicting diabetes disease progression using the scikit-learn Diabetes dataset.

Primary notebook
- `Practical_Lab2_Final_Updated.ipynb` — the main notebook used to produce the analysis, figures and results summarized here.

What this notebook does
- Loads the scikit-learn Diabetes dataset (442 samples, 10 features) and performs exploratory data analysis (EDA).
- Implements and compares multiple regression approaches to predict the one-year disease progression target.
- Builds a simple binary screening classifier (Logistic Regression) to separate "high" vs "low" progression for demonstration.
- Provides utility functions for evaluation (R², MAE, a safe MAPE implementation) and model evaluation helpers.

Sections you'll find in the notebook
- Data loading and EDA: summary statistics, histograms and pairwise views of important features.
- Univariate polynomial regression: degree search using BMI as the single predictor, plots and parameter counts.
- Multivariate polynomial regression: degree-2 and degree-3 experiments and discussion of overfitting.
- Decision tree regression: shallow vs deeper trees and their validation behaviour.
- KNN regression: comparisons for different k values and the effect of scaling.
- Logistic regression screening classifier: thresholding the regression target to build a classification example (evaluation with accuracy, precision, recall, ROC-AUC).
- Utility code: `mape_safe`, `eval_regression`, and an `evaluate_pipeline` helper used throughout the notebook.

How to run
1. Open `Practical_Lab2_Final_Updated.ipynb` in Jupyter Notebook, JupyterLab, or VS Code and run the cells sequentially.
2. The notebook uses common scientific Python packages. If you do not have them installed, install the minimal set:

```powershell
pip install numpy pandas matplotlib scikit-learn seaborn
```

Notes on results (from the notebook)
- Univariate polynomial regression on BMI captures an interpretable signal; degree selection balances bias/variance.
- Multivariate polynomial degree-3 models showed strong signs of overfitting compared to degree-2.
- Decision trees with shallow depth generalize better on this dataset; deeper trees overfit.
- KNN benefits from scaling (StandardScaler); larger k (e.g., 15) generally produced better generalization than small k (e.g., 5).
- Logistic regression (when used as a screening classifier after binarizing the target) favored recall for clinical screening tasks. The notebook reports accuracy, precision, recall and ROC-AUC for the classifier experiments.

Implementation & utility details
- `mape_safe`: a stable MAPE implementation that protects against division-by-zero issues in targets close to 0.
- `eval_regression`: returns evaluation metrics including R², MAE and MAPE(%) used to compare regressors.
- `evaluate_pipeline`: convenience wrapper that fits a scikit-learn Pipeline and returns evaluation results for train/validation/test splits.

Limitations and next steps
- The Diabetes dataset is small (~442 samples). Results are illustrative and may not generalize to larger or external clinical cohorts.


