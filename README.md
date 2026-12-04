# Bank Customer Churn Prediction

An end-to-end analysis of bank customer churn using statistical methods and machine learning to identify churn patterns, predict at-risk customers, and support customer retention strategies.

## Project Overview

The project investigates customer characteristics associated with churn and develops predictive models to identify customers at risk of leaving the bank.

**Key questions:**
- Which customer characteristics are associated with churn?
- How do age, geography, and product usage relate to customer retention?
- Can machine learning identify customers at high risk of churn?

## Methodology

- **Exploratory Data Analysis:** Customer demographics, financial characteristics, and engagement patterns.
- **Statistical Analysis:** Hypothesis testing and logistic regression.
- **Predictive Modeling:** Logistic Regression, Random Forest, and XGBoost.
- **Model Evaluation:** Stratified train-test split, hyperparameter tuning, and nested cross-validation.
- **Model Interpretation:** SHAP analysis and customer-level risk segmentation.

## Key Findings

- Age, customer activity, product usage, and country are important churn-related characteristics.
- Customers aged 45–64 and inactive members show notably higher churn risk.
- Customers with two products generally have lower churn risk, while those with three or more products show substantially higher risk.
- The tuned XGBoost model achieved **0.86 ROC-AUC** and **0.69 Average Precision** in nested cross-validation.

## Tools & Technologies

Python · Pandas · NumPy · Matplotlib · Seaborn · Scikit-learn · XGBoost · SHAP · Statsmodels

## Visualizations

### 1. Customer Churn Distribution

![Customer Churn Distribution](visuals/churn_distribution.png)

### 2. Model Performance Comparison

![Model Performance Comparison](visuals/model_comaprison.png)

### 3. SHAP Feature Importance

![SHAP Summary Plot](visuals/shap_beeswarm.png)

### 4. Customer Risk Segmentation

![Customer Risk Segmentation](visuals/risk_segmentation.png)

### 5. Model Calibration

![Model Calibration Curve](visuals/calibration_curve.png)


## Project Structure

```text
bank-customer-churn-prediction/
├── data/
├── notebooks/
│   └── bank_churn_project.ipynb
├── .gitignore
└── README.md
```

## How to Run

1. Clone this repository.
2. Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn xgboost shap statsmodels scipy
```

3. Open `notebooks/bank_churn_project.ipynb` and run the cells.

**Note:** The dataset is stored in the `data/` directory. Ensure its use and redistribution comply with its license.

---

*This project is intended for educational and portfolio purposes. Predictive associations should not be interpreted as causal relationships.*
