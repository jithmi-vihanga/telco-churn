# telco-churn
# Telco Customer Churn Prediction
CM2604 Machine Learning, Coursework Part 01

Predicts whether a telecom customer will leave, comparing KNN, Logistic Regression
and Random Forest, with and without SMOTE.

## Dataset
Telco Customer Churn (Kaggle): https://www.kaggle.com/datasets/blastchar/telco-customer-churn

## How to run
1. Open telco_churn.ipynb in Google Colab.
2. Run all cells and upload the dataset CSV when asked.

## Files
- telco_churn.ipynb: all the code
- fig1 to fig7: exploratory and evaluation figures
- results.csv: test-set scores for the six models
- requirements.txt: libraries used

## Result
Best model: Random Forest with SMOTE (test F1 0.631, recall 0.765, ROC-AUC 0.844)
