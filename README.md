# telecom_cutomer_churn


# Telecom Customer Churn Analysis & Prediction

An end-to-end data analytics and machine learning project analyzing telecom customer churn drivers and predicting at-risk customers using **Python**, **SQL**, and **Scikit-learn**.

## Project Workflow
1. **Data Loading & Cleaning (Python / Pandas):** Handled missing values in `TotalCharges`, removed duplicates, dropped non-predictive identifiers, and encoded target labels.
2. **Exploratory Data Analysis (SQL & Seaborn):** Used SQL `GROUP BY` queries to quantify churn rates across contract types, tenure, and monthly billing, paired with visual distributions.
3. **Feature Engineering & Preprocessing:** Created `AvgMonthlySpend` and `TenureGroup` variables; built a leakage-free `ColumnTransformer` pipeline with `StandardScaler` and `OneHotEncoder`.
4. **Model Benchmarking:** Trained and evaluated **Logistic Regression** and **Random Forest** classifiers using `class_weight='balanced'`, comparing **Accuracy**, **Precision**, **Recall**, and **ROC-AUC**.

## Key Business Takeaways
* **Contract Type:** Month-to-month subscribers show significantly higher churn rates than customers on 1-year or 2-year contracts.
* **Tenure & Billing:** Newer customers with lower tenure and higher monthly charges are the highest-risk segment for early churn.

## Tech Stack
* **Languages:** Python, SQL (SQLite)
* **Libraries:** Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn
