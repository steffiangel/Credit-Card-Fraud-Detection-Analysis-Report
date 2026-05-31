# Financial Risk & Fraud Detection Dashboard

## Overview

This project presents an end-to-end fraud detection and risk analytics solution developed using Python, Machine Learning, and Power BI. The objective was to identify fraudulent credit card transactions within a highly imbalanced dataset and transform model outputs into actionable business intelligence through an interactive dashboard.

The solution combines predictive analytics, risk segmentation, temporal fraud analysis, and model performance monitoring to support data-driven fraud prevention strategies.

---

## Tools & Technologies

- Python
- Power BI
- Logistic Regression
- Scikit-learn
- Pandas
- NumPy
- Matplotlib
- SMOTE
- Statistical Analysis
- Data Visualization

---

## Business Problem

Credit card fraud results in billions of dollars in financial losses annually. The challenge lies in identifying fraudulent transactions within highly imbalanced datasets where fraud represents only a small fraction of total transactions.

Traditional accuracy metrics become misleading in such scenarios, making fraud detection dependent on metrics such as Recall, Precision, and threshold optimization.

---

## Dashboard Highlights

- Fraud Detection KPI Monitoring
- Fraud Value Analysis
- Precision and Recall Performance Tracking
- Feature Importance Analysis
- Confusion Matrix Visualization
- Risk Tier Segmentation
- Fraud Trend Analysis by Hour
- Threshold Optimization Analysis
- Interactive Risk Analytics Dashboard

---

## Dashboard Preview

### Financial Risk & Fraud Detection Dashboard

![Financial Risk Dashboard](credit_risk.PNG)


## Key Results

### Fraud Cases Detected

The Logistic Regression model successfully identified **90 fraudulent transactions** from a dataset containing **284,807 transactions**, demonstrating effective detection of rare fraud events.

### Financial Exposure Identified

The detected fraud transactions represented approximately **$9,990** in fraudulent value, translating model predictions into measurable business impact.

### High Fraud Detection Capability

The model achieved a **Recall of 0.92**, successfully identifying 92% of actual fraud cases and minimizing costly missed fraud events.

### Precision-Recall Trade-off

The model achieved a **Precision of 0.06**, reflecting the intentional prioritization of fraud detection sensitivity over false-positive reduction in a highly imbalanced environment.

### Feature Importance Insights

Feature analysis identified **V4, V28, and V5** as the most influential variables contributing to fraud detection performance.

### Risk-Based Transaction Segmentation

Transactions were categorized into:

- Minimal Risk
- Low Risk
- Medium Risk
- High Risk

This framework enables operational teams to prioritize investigations and allocate resources effectively.

### Fraud Activity Patterns

Fraud activity peaks were observed during late-night and early-morning hours, particularly between midnight and 2 AM, indicating higher fraud risk during off-peak monitoring periods.

### Threshold Optimization

Threshold analysis demonstrated the trade-off between Precision, Recall, and F1 Score, providing risk managers with flexibility to adjust fraud detection sensitivity according to business requirements.

---

## Business Insights

### Risk Prioritization

The risk-tier framework allows organizations to move beyond binary fraud classification and implement scalable fraud review processes.

### Time-Based Fraud Monitoring

Identified hourly fraud patterns can be leveraged to implement dynamic fraud rules and enhanced monitoring during high-risk periods.

### Explainable Fraud Detection

Feature importance analysis provides transparency into model decision-making, supporting regulatory compliance and stakeholder trust.

### Operational Efficiency

The dashboard enables analysts and risk managers to focus investigations on high-priority transactions, reducing manual review effort and improving response times.

---

## Business Impact

This solution demonstrates how machine learning and business intelligence can be combined to:

- Detect fraudulent transactions in real time
- Quantify financial exposure
- Prioritize fraud investigations
- Support risk-based decision making
- Improve operational efficiency
- Reduce financial losses

Key outcomes include:

- 92% Fraud Detection Recall
- $9,990 Fraud Value Identified
- Risk-Based Transaction Segmentation
- Time-Based Fraud Pattern Discovery
- Interactive Executive Risk Dashboard

---


---

## Author

Steffi Angel

Data Analytics | Business Intelligence | Machine Learning
