# Telco Customer Churn Prediction

Comparison of five classifiers to predict whether a telecom customer will leave, using the IBM Telco Customer Churn dataset.

## Summary
| Item | Result |
|------|--------|
| Dataset | IBM Telco Customer Churn, 7,043 customers, 21 columns |
| Models compared | Naive Bayes, Decision Tree, KNN, SVM, Random Forest |
| Validation | 80/20 stratified split, 5-fold stratified CV, GridSearchCV |
| Selection metric | Cross-validated F1-score on the training data |
| Selected model | Naive Bayes (`var_smoothing = 1e-9`), CV F1 = 0.5974 |
| Test accuracy | 0.69 |
| Churn recall | 0.84 (313 of 374 leavers found) |
| Churn precision | 0.46 |

Cross-validation scores for the top three models were close: Naive Bayes 0.597, SVM 0.585, Random Forest 0.583.

## Interpretation
The model finds most customers who leave, which is useful when missing a leaver is costly. Its low precision means many flagged customers would not have left, so it suits a first screening step rather than a final decision.

## Improvements to try
- Tune the decision threshold on training data to reduce false alarms.
- Widen the hyperparameter search (the current search is small).
- Check performance across customer groups, and retrain regularly as behaviour changes.

## Methodology notes
- The test set was used only once, for the final evaluation.
- Preprocessing (imputation, encoding, scaling) lives inside the training pipeline to avoid data leakage.
- The report's bar chart shows test-set scores for reference. Model selection was based on cross-validation.

## Files
| Path | Description |
|------|-------------|
| `report/report.pdf` | Project report |

## Notebook
The Telco notebook is not included yet. Add the notebook for this project here before publishing.

## Data
The dataset is not redistributed here. Download the IBM Telco Customer Churn CSV (available on Kaggle) and place it where the notebook expects it.

## Environment
Python 3, pandas, scikit-learn, matplotlib, seaborn, Jupyter.
