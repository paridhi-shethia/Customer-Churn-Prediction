# Customer Churn Prediction

A binary classification project to predict whether a telecom customer will churn, using the IBM Telco Customer Churn dataset from Kaggle.

---

## Problem Statement

Customer churn is when a user stops using a service. Telecom companies lose significant revenue due to churn, and identifying at-risk customers early allows for targeted retention strategies. This project builds and compares multiple ML models to predict churn based on customer demographics, account info, and service usage patterns.

---

## Dataset

- **Source:** [IBM Telco Customer Churn — Kaggle](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)
- **Size:** ~7,000 records, 21 features
- **Target:** `Churn` (Yes / No)

---

## Tech Stack

| Category | Tools |
|---|---|
| Language | Python |
| Data Processing | Pandas, NumPy |
| Visualization | Matplotlib, Seaborn |
| Machine Learning | Scikit-learn, XGBoost |
| Imbalance Handling | SMOTE (imbalanced-learn) |
| Environment | Jupyter Notebook, Google Colab |

---

## Project Structure

```
customer-churn-prediction/
│
├── data/
│   └── telco_churn.csv
│
├── notebooks/
│   └── churn_prediction.ipynb
│
├── requirements.txt
└── README.md
```

---

## Workflow

1. **EDA** — Explored churn patterns across contract type, tenure, monthly charges
2. **Preprocessing** — One-hot encoding for categoricals, StandardScaler for numerics
3. **Imbalance Handling** — Applied SMOTE to address skewed class distribution
4. **Modeling** — Trained and compared Logistic Regression, Random Forest, and XGBoost
5. **Evaluation** — Used ROC-AUC, F1-score, Precision-Recall, and Confusion Matrix

---

## Results

| Model | ROC-AUC | F1-Score |
|---|---|---|
| Logistic Regression | - | - |
| Random Forest | - | - |
| XGBoost | - | - |

> Results will be updated after model training.

---

## Setup

```bash
git clone https://github.com/your-username/customer-churn-prediction.git
cd customer-churn-prediction
pip install -r requirements.txt
```

---

## Author

**Paridhi Shethia** — [GitHub](https://github.com/your-github) · [LinkedIn](https://linkedin.com/in/your-linkedin)
