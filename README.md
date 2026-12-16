# Credit Risk Analysis – Exploratory Data Analysis

**Author:** Sahil Kumar  
**Domain:** Data Science | Exploratory Data Analysis | FinTech

## Project Overview

This project analyzes credit card customer data to identify patterns associated with credit default.

The goal is to explore customer characteristics, repayment behavior, and credit limits to understand how they relate to default risk.

This project demonstrates practical skills in Python, data analysis, data cleaning, and data visualization.

## Dataset

- **Dataset:** Default of Credit Card Clients
- **Source:** UCI Machine Learning Repository
- **Dataset ID:** 350
- **Total Records:** 30,000
- **Target Variable:** `Y`
  - `0` – No default
  - `1` – Default

## Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Google Colab
- GitHub

## Analysis Performed

1. Dataset loading and exploration.
2. Understanding columns and data structure.
3. Credit default distribution analysis.
4. Repayment status vs. default rate.
5. Age group vs. default rate.
6. Credit limit group vs. default rate.
7. Data visualization using Matplotlib.

## Key Findings

### 1. Overall Default Rate

- Customers without default: 23,364
- Customers with default: 6,636
- Overall default rate: **22.12%**

### 2. Repayment Behavior

Customers with certain delayed repayment statuses showed higher default rates.

For example:
- Repayment status 1: 33.95% default rate.
- Repayment status 2: 69.14% default rate.

### 3. Age Group Analysis

The observed default rates varied across age groups:

- 21–29: 22.44%
- 30–39: 20.43%
- 40–49: 23.30%
- 50–59: 25.24%
- 60+: 26.84%

### 4. Credit Limit Analysis

Customers in lower credit-limit groups showed higher observed default rates.

- 0–50K: 31.79%
- 50K–100K: 25.80%
- 100K–200K: 19.48%
- 200K–500K: 14.80%
- 500K+: 11.17%

## Project Visualizations

The charts generated during the analysis are available in the `charts/` folder.

- Repayment Status vs. Default Rate
- Age Group vs. Default Rate
- Credit Limit vs. Default Rate

## Project Structure

```text
Credit-Risk-Analysis/
│
├── Credit_Risk_Analysis.ipynb
├── README.md
│
├── charts/
│   ├── README.md
│   ├── repayment_default_chart.png
│   ├── age_default_chart.png
│   └── credit_limit_default_chart.png
│
└── reports/
    ├── README.md
    └── Sahil_Kumar_Credit_Risk_Analysis_Case_Study.pdf
```

## Limitations

- The analysis identifies associations, not causal relationships.
- Some repayment-status groups have very small sample sizes.
- The results are exploratory and should not be used directly for real lending decisions.
- Further validation and fairness analysis are needed before building a real credit-risk system.

## Future Improvements

- Perform deeper statistical analysis.
- Build a Logistic Regression classification model.
- Evaluate model performance using precision, recall, F1-score, and ROC-AUC.
- Explore model interpretability and fairness.

## Author

**Sahil Kumar**

B.Tech CSE – Data Science

- GitHub: https://github.com/Sahil00096
- LinkedIn: https://www.linkedin.com/in/sahil-kumar-753480430/

---

*This project was developed as a practical learning project to strengthen my skills in data science and exploratory data analysis.*
