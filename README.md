# 📊 Telecom Customer Churn Prediction & Profit Optimization

## 🔍 Project Overview

Customer churn is a major challenge in the telecom industry. Losing high-value customers directly impacts revenue, while blindly contacting all customers increases operational costs.

This project builds an end-to-end churn analytics solution that:

- Predicts customer churn using Machine Learning
- Optimizes churn detection to reduce missed churners
- Applies profit-based decision logic to decide who should be contacted
- Visualizes business-ready insights using Power BI

The final outcome is a portfolio-ready, business-focused analytics project.

---

## 🎯 Business Problem

**Which customers are likely to churn, and which of them should we actually contact to maximize profit?**

### Key Challenges

- Churners are a minority class
- High accuracy models still miss many churners
- Retention actions cost money — not every churner is worth saving

---

## ✅ Project Objectives

- Predict churn probability for each customer
- Reduce missed churners (false negatives)
- Estimate profit impact of retention actions
- Identify actionable customers only
- Present insights in a manager-friendly Power BI dashboard

---

## 🧠 Machine Learning Approach

### 1️⃣ Data Preparation

- Cleaned missing values
- Converted categorical variables using encoding
- Scaled numerical features
- Created churn label (ChurnFlag)

---

### 2️⃣ Exploratory Data Analysis (EDA)

- Churn vs tenure, contract type, services
- Identified high-risk segments
- Found class imbalance in churn data

---

### 3️⃣ Baseline Model

**Model:** Logistic Regression  
**Purpose:** Establish reference performance

**Observation**

- High accuracy
- Low recall for churners

➡️ Many churners were missed (business risk)

---
### 7️⃣ Profit-Based Decision Logic

Not all churners are worth saving.

#### Key Columns Created

- ChurnProbability
- HighRiskCustomer
- ExpectedProfit

#### Logic

- High churn risk
- Positive expected profit
- High customer lifetime value

This leads to an actionable decision flag.
## 📈 Power BI Dashboard

### 🟦 Section 1 — Overall Business Health (KPIs)

**Visuals:** Card visuals

- Total Customers
- Churn Rate
- Customers to Contact
- Total Expected Profit

**Manager Insight**

“Churn exists, but smart targeting can generate profit.”

---

### 🟦 Section 2 — Churn Risk Distribution

**Visual:** Column Chart

- X: Churn Probability Bins
- Y: Customer Count

**Insight**

“Most customers are low risk, but a critical high-risk segment exists.”

---

### 🟦 Section 3 — Profit Analysis

**Visuals**

- Expected Profit by Decision
- Profit impact of targeted retention

**Insight**

“Targeted retention converts potential losses into profit.”

---

### 🟦 Section 4 — Actionable Customer List

**Visual:** Table

- customerID
- ChurnProbability
- ExpectedProfit
- HighRiskCustomer

**Usage**

Downloaded and shared with call center teams.

---

## 📁 Repository Structure

├── notebooks/
│ ├── Churn_analysis.ipynb
│ ├── PowerBI_Csv.ipynb (notebook creates the CSV used in Power BI.)
│
├── data/
│ ├── Csv_for_PowerBI.csv
│ ├── Telco-customer-churn.csv
│
├── POWER BI DASHBOARD/
│ ├── Telecom_churn.pbix
│
├── images/
│ ├── telecom_churn_dashboard.jpg
│
├── README.md



---

## ⚠️ About Profit Decision CSV (Not Uploaded)

The profit decision dataset is not uploaded because:

- File size exceeds GitHub limit
- It is derived from ML outputs

### How to Generate It

Run: Churn_analysis.ipynb



---

## 🧠 Key Skills Demonstrated

- Data Cleaning & EDA
- Logistic Regression
- Threshold Optimization
- Profit-Driven Decision Modeling
- Power BI Dashboard Design
- Business Storytelling

---
## 🚀 Tools Used

- Python (Pandas, NumPy, Scikit-learn)
- Jupyter Notebook
- Power BI
- GitHub




