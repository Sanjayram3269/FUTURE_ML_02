📊 Customer Churn Prediction — FUTURE ML Task 2

This project is part of my Machine Learning Internship at Future Interns.
The goal is to build a customer churn prediction system using ML models and to create a Power BI insights dashboard for business decision-making.

🚀 Project Overview

Customer churn occurs when a customer discontinues a service.
Using the Telco Customer Churn Dataset, this project predicts which customers are likely to churn and why.

Deliverables:

Churn prediction model (Logistic Regression)

Churn probability for each customer

Power BI dashboard with insights

Business recommendations based on data

🧠 Machine Learning Workflow
1️⃣ Data Preprocessing

Removed customerID

Handled missing values in TotalCharges

Encoded categorical variables using One-Hot Encoding

Split dataset into train/test sets

2️⃣ Models Trained
Model	Accuracy	F1-score	ROC-AUC
Logistic Regression	0.80	0.60	0.836
Random Forest	0.78	0.55	0.814
XGBoost	0.78	0.56	0.819

💡 The best model was Logistic Regression (highest ROC-AUC).

📈 Power BI Dashboard Components

The dashboard includes:

✔ Predicted Churn Rate (KPI)

Shows the overall churn percentage.

✔ Churn by Contract Type

Month-to-month users show highest churn.

✔ Monthly Charges vs Churn Probability

Higher billing → higher churn likelihood.

✔ Churn by Internet Service

Fiber optic users churn more.

✔ Customer-Level Table

Shows each customer’s churn probability.

📁 Project Structure
FUTURE_ML_02/
│
├── data/
│   └── telco_churn.csv
│
├── notebook/
│   └── churn_model.ipynb
│
├── outputs/
│   └── churn_output.csv
│
├── powerbi_dashboard.pbix
└── README.md

🔍 Business Insights

Based on the analysis:

Month-to-month contracts have a significantly higher churn rate.
👉 Offer long-term discounts or loyalty benefits.

Customers with high Monthly Charges tend to churn.
👉 Introduce flexible or modular pricing.

Fiber optic users churn more than DSL users.
👉 Improve service reliability or onboarding.

📬 Conclusion

This project successfully builds an end-to-end churn prediction system combining:

Machine Learning

Data Visualization

Business Analytics

It can help telecom companies identify at-risk customers and take action early.