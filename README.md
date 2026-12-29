# Telco Customer Churn & Revenue Risk Analysis

Exploratory data analysis of the IBM Telco Customer Churn dataset (7,043 customers), focused on identifying churn drivers and quantifying the revenue at risk from churn.

## Business Problem
Customer acquisition typically costs 5–7x more than retention. This project analyzes which customer segments churn most, and how much monthly recurring revenue is at risk, to support a retention strategy.

## Dataset
[IBM Telco Customer Churn](https://www.kaggle.com/datasets/blastchar/telco-customer-churn) — 7,043 rows, 21 columns (demographics, account info, services subscribed, churn label). See [`data_dictionary.md`](./data_dictionary.md) for a full column-by-column reference.

## Tools
Python, Pandas, NumPy, Matplotlib, Seaborn, Jupyter Notebook

## Process
1. **Data cleaning** — resolved the `TotalCharges` column (stored as text with blank-string values for new customers), checked for duplicates and nulls.
2. **Univariate / bivariate analysis** — churn rate distribution, and churn broken down by gender, senior citizen status, partner status, contract type, internet service, and online security.
3. **Outlier review** — boxplots for `MonthlyCharges`, `tenure`, and `TotalCharges`.
4. **Correlation analysis** — heatmap across numeric fields (tenure, MonthlyCharges, SeniorCitizen).
5. **Revenue-at-risk quantification** — total monthly revenue vs. revenue from churned customers, broken down by contract type and internet service type.
6. **Tenure & pricing analysis** — median tenure and average monthly charges compared between churned and retained customers.

## Key Findings
- Overall churn rate: ~26.5%.
- Fiber optic subscribers account for a disproportionate share of at-risk monthly revenue relative to their share of the customer base.
- Month-to-month contract customers churn at a much higher rate than one- or two-year contract customers.
- Churned customers tend to have shorter tenure and pay higher average monthly charges than retained customers.

*(See the notebook for exact figures — the two analysis cells at the end compute the tenure and pricing comparisons directly from the data.)*

## Repository Contents
- `churn_analysis.ipynb` — full analysis notebook
- `data_dictionary.md` — column-level reference for the dataset (types, values, notes)
- `requirements.txt` — Python dependencies
- `WA_Fn-UseC_-Telco-Customer-Churn.csv` — dataset (or see the Kaggle link above if not included)

## How to Run
```bash
pip install -r requirements.txt
jupyter notebook churn_analysis.ipynb
```
