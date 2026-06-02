# 🚗 Cross-Selling Insurance

> Predictive model to identify health insurance customers likely to purchase additional vehicle insurance — supporting targeted marketing and improving conversion rates.

---

## 📌 Overview

An insurance company holding **health insurance customer data** wants to predict which clients would be interested in purchasing **vehicle insurance** as well. This cross-selling opportunity, if well targeted, can significantly increase revenue and customer lifetime value.

This project builds a binary classification pipeline from raw customer data to a deployable prediction model.

---

## 🎯 Business Objective

Build a model that:
- **Identifies** customers with high propensity for vehicle insurance
- **Supports** targeted marketing campaigns (reducing wasted outreach)
- **Improves** conversion rate and customer lifetime value

---

## 📁 Dataset

The dataset contains customer profiles with:

| Feature | Description |
|---|---|
| `Age`, `Gender` | Demographics |
| `Vehicle_Age`, `Vehicle_Damage` | Vehicle history |
| `Annual_Premium`, `Policy_Sales_Channel` | Insurance info |
| `Previously_Insured` | Whether already has vehicle insurance |
| `Response` | **TARGET** — 1 = interested, 0 = not interested |

⚠️ **Class imbalance**: the positive class (interested customers) is a minority — addressed with **SMOTE** oversampling.

---

## 🏗️ Pipeline

```
Raw Data
   │
   ▼
Preprocessing (encoding, scaling, missing values)
   │
   ▼
EDA (distributions, correlations, class balance)
   │
   ▼
Feature Engineering (variable transformations)
   │
   ▼
SMOTE (class imbalance handling)
   │
   ▼
Modeling (Logistic Regression / Random Forest)
   │
   ▼
Evaluation (ROC-AUC, F1, Precision/Recall)
```

---

## 🛠️ Tech Stack

| Area | Tools |
|---|---|
| Modeling | `scikit-learn` (LR, Random Forest) |
| Imbalanced Data | `imbalanced-learn` (SMOTE) |
| Data Manipulation | `pandas`, `numpy` |
| Visualization | `matplotlib`, `seaborn` |

---

## 📊 Approach

### 1. Data Preprocessing
- Missing value handling
- Categorical encoding (Label Encoding / One-Hot)
- Feature scaling (StandardScaler)
- Class imbalance management via **SMOTE**

### 2. Exploratory Data Analysis (EDA)
- Feature distributions (histograms, countplots)
- Correlation heatmap
- Target variable analysis by feature

### 3. Feature Engineering
- Transformations on key variables
- Feature importance analysis (Random Forest)

### 4. Modeling & Evaluation

| Metric | Description |
|---|---|
| Accuracy | Overall correctness |
| Precision / Recall | Trade-off for business decisions |
| F1-Score | Harmonic mean |
| **ROC-AUC** | Primary metric for ranking customers by propensity |

---

## 📝 Notes

Developed as part of the **Master in Data Science @ ProfessionAI** (2025–2026).  
Inspired by a real Kaggle dataset from Health Insurance Cross Sell Prediction.

---

## 📫 Author

**Nicolò Discotto** · [LinkedIn](https://www.linkedin.com/in/nicolo-discotto/) · [GitHub](https://github.com/NicoloDiscotto)
