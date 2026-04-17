# Fraud Detection & False Positive Optimization Dashboard

## 📌 Overview

This project focuses on detecting fraudulent transactions while minimizing false positives — a critical challenge in financial systems where incorrect fraud alerts can impact customer experience.

The solution combines data analysis, machine learning, and dashboard visualization to deliver actionable insights.

---

## 🎯 Problem Statement

Financial institutions must detect fraud in real-time while avoiding unnecessary transaction blocks.
High false positives lead to customer dissatisfaction and revenue loss.

This project aims to:

* Improve fraud detection accuracy
* Reduce false positives
* Provide business insights through visualization

---

## 📊 Key Metrics

* **Total Transactions:** 56,962
* **Fraud Rate:** 0.17%
* **Recall (Fraud Detection Rate):** 83%
* **False Positive Rate:** 0.016%

---

## 🛠️ Tools & Technologies

* **Python** – Data preprocessing & modeling
* **Pandas, NumPy** – Data handling
* **Scikit-learn** – Logistic Regression, Random Forest
* **Power BI** – Dashboard visualization

---

## ⚙️ Approach

### 1. Data Processing

* Handled missing values
* Managed imbalanced dataset (SMOTE / class weighting)
* Removed duplicates

### 2. Feature Engineering

* Transaction behavior patterns
* Spending frequency
* Time-based trends
* Sudden transaction spikes
* User deviation from normal behavior

### 3. Model Building

* Logistic Regression
* Random Forest

### 4. Optimization

* Threshold tuning to balance recall and false positives

---

## 📈 Dashboard Features

* KPI cards (Fraud Rate, Recall, FPR, Total Transactions)
* Fraud trend analysis by hour
* Fraud analysis by transaction amount
* Confusion matrix for model evaluation
* Business insights for decision-making

---

## 📷 Dashboard Preview

![Dashboard](dashboard.png)

---

## 🔍 Key Insights

* Fraud is concentrated in lower transaction ranges
* Fraud spikes during specific time windows
* Model achieves high recall while maintaining minimal false positives
* Threshold tuning significantly improves performance

---

## 💡 Business Impact

* Reduces unnecessary transaction blocks
* Improves customer trust
* Enhances fraud detection efficiency
* Supports data-driven decision making

---

## 🚀 How to Use

1. Open the `.pbix` file in Power BI Desktop
2. Load dataset if required
3. Explore dashboard and insights

---

## 📌 Future Improvements

* Real-time fraud detection integration
* Advanced models (XGBoost, Deep Learning)
* Deployment using APIs
* Streaming dashboards

---


