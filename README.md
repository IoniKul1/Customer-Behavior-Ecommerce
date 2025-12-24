# 📉 Customer Churn Prediction — Gradient Boosting Model

## 📌 Overview
This project builds a **customer churn prediction model** using supervised machine learning.  
The goal is not only to predict churn, but to **prioritize customers by risk** and support **business-driven retention decisions**.

The final solution balances:
- churn detection (recall),
- decision accuracy,
- cost of unnecessary retention actions.

---

## 🎯 Problem Statement
Customer churn is a major business cost. Instead of applying retention strategies indiscriminately, this project aims to:

> **Identify customers with a high probability of churn and prioritize them for targeted retention actions.**

---

## 📊 Dataset & Target
- Each row represents a customer.
- Target variable:
  - **`Churned`**
    - `1` → customer churned
    - `0` → customer retained

### Dataset characteristics
- Moderate class imbalance
- Mix of behavioral, transactional, and demographic variables
- No direct leakage features

---

## 🧠 Modeling Approach

### 1️⃣ Feature Selection
Feature importance analysis shows that churn is mainly driven by **behavioral patterns**, not demographics.

Top contributing features:
- `Lifetime_Value`
- `Customer_Service_Calls`
- `Age`
- `Discount_Usage_Rate`
- `Cart_Abandonment_Rate`

Low-impact and noisy variables were removed to improve generalization.

---

### 2️⃣ Missing Values Handling
- Columns with high missing rates and low importance were dropped
- Remaining missing values were imputed using **median strategy**
- No rows were removed to avoid information loss

---

### 3️⃣ Model Selection
The final model is a **Gradient Boosting Classifier**, chosen for its ability to:
- capture non-linear relationships,
- model feature interactions,
- perform well on tabular churn data.

Key characteristics:
- controlled tree depth,
- low learning rate,
- subsampling to reduce overfitting.

---

### 4️⃣ Evaluation Strategy
Primary metric:
- **ROC-AUC**

Secondary metrics:
- Recall (churn class),
- Precision,
- Accuracy (used as a sanity check).

Final performance:
- **AUC ≈ 0.88**
- Strong ranking capability
- Stable generalization

---

## ⚖️ Decision Threshold Optimization
Instead of the default threshold (0.5), multiple thresholds were evaluated.

### Final choice
```text
Threshold = 0.4
