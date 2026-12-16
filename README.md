# Credit Risk Analysis & Default Prediction

**Author:** Sahil Kumar  
**Domain:** Data Science | FinTech | Machine Learning

## Project Overview

This project analyzes credit card customer data to identify patterns associated with payment default and builds a Logistic Regression model to predict potential defaults.

## Dataset

- Source: UCI Machine Learning Repository
- Dataset: Default of Credit Card Clients
- Records: 30,000
- Features: 23
- Target: Default payment next month

## Technologies Used

- Python
- Pandas and NumPy
- Matplotlib
- Scikit-learn
- Joblib
- Google Colab

## Project Workflow

1. Data loading and inspection
2. Data cleaning and exploratory analysis
3. Customer age and credit-limit analysis
4. Repayment behaviour analysis
5. Data visualization
6. Logistic Regression model training
7. Class imbalance handling
8. Model evaluation and confusion matrix
9. Threshold analysis
10. Model saving using Joblib

## Model Performance

The balanced Logistic Regression model achieved:

| Metric | Result |
|---|---:|
| Accuracy | 67.97% |
| Default Precision | 36.7% |
| Default Recall | 62% |
| Default F1-score | 46% |

The balanced model improved default recall compared with the original model, while increasing false positives.

## Visualizations

### Repayment Behaviour
![Repayment Default Chart](charts/repayment_default_chart.png)

### Age Group Analysis
![Age Default Chart](charts/age_default_chart.png)

### Credit Limit Analysis
![Credit Limit Chart](charts/credit_limit_default_chart.png)

### Confusion Matrix
![Confusion Matrix](charts/confusion_matrix.png)

## Repository Structure

- `Credit_Risk_Analysis.ipynb` — Complete analysis and ML workflow
- `credit_risk_model.pkl` — Saved trained model
- `charts/` — Project visualizations
- `reports/` — Case study PDF

## Limitations

- Logistic Regression may not capture complex nonlinear relationships.
- Class imbalance affects model performance.
- Higher recall comes with more false positives.
- Further validation and fairness testing are needed.
- This educational model is not intended for real lending decisions.

## Future Improvements

- Compare Random Forest and other classification models.
- Perform feature importance analysis.
- Improve model validation and fairness evaluation.
- Build an interactive prediction dashboard.

---

**Created by Sahil Kumar | B.Tech CSE (Data Science)**
