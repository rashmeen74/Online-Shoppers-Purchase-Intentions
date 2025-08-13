# 🛒 Online Shoppers Purchase Intention Prediction

## 📌 Project Overview
This project analyzes **user browsing behavior** and **session-level data** from an e-commerce website to **predict whether a user will complete a purchase** during their online shopping session.

The work combines:
- **Exploratory Data Analysis (EDA)** to uncover patterns
- **XGBoost machine learning** for prediction
- **Power BI dashboard** for interactive insights

Dataset: [UCI Online Shoppers Purchasing Intention Dataset](https://archive.ics.uci.edu/ml/datasets/Online+Shoppers+Purchasing+Intention+Dataset)  
Rows: 12,330 | Features: 18 behavioral + 1 target variable (`Revenue`)

---

## 🎯 Objectives
- Analyze user session data to find purchase behavior patterns
- Build and tune an **XGBoost** binary classification model
- Evaluate the model with multiple metrics
- Create a **Power BI dashboard** summarizing key findings and predictions

---

## 📂 Dataset Features
- **Administrative / Administrative_Duration** – Visits & time on admin-related pages
- **Informational / Informational_Duration** – Visits & time on informational pages
- **ProductRelated / ProductRelated_Duration** – Interaction with product pages
- **BounceRates / ExitRates** – Session abandonment behavior
- **PageValues** – Value assigned to visited pages
- **SpecialDay** – Closeness to a special day/holiday
- **OperatingSystems / Browser / Region / TrafficType** – Technical info
- **VisitorType** – New, Returning, or Other
- **Weekend** – Whether the session was on a weekend
- **Revenue** *(Target)* – 1 if purchase completed, else 0

---

## 🛠 Project Workflow
### **1. Data Cleaning & Preprocessing**
- Removed missing values
- Encoded categorical variables (`Month`, `VisitorType`, `Weekend`, etc.)
- Feature scaling with **StandardScaler** (for EDA visuals)
- Split dataset into features (`X`) and target (`y`)

### **2. Exploratory Data Analysis (EDA)**
- Purchase vs. No Purchase distribution
- Behavior patterns: time spent, bounce rates, page values
- Correlation analysis
- Boxplots & heatmaps for feature comparison

### **3. Modeling with XGBoost**
- Train-test split (80%-20%)
- XGBoost classifier training
- Hyperparameter tuning with **GridSearchCV**
- Feature importance extraction

### **4. Model Evaluation**
- **Metrics:** Accuracy, Precision, Recall, F1-Score, ROC-AUC
- Confusion matrix (raw + heatmap representation)
- ROC Curve

### **5. Power BI Dashboard**
**One-Page Layout:**
- **KPI Cards:** Total Sessions, Total Purchases, Conversion Rate, Model Accuracy
- **Charts:**  
  - Stacked Column – Purchases by VisitorType  
  - Line – Avg PageValues vs. Month  
  - Bar – Top 10 Feature Importances  
- **Table:** Confusion matrix values

---

## 📊 Key Results
- **Top Predictors:** `PageValues`, `ExitRates`, `ProductRelated_Duration`, `BounceRates`, `SpecialDay`
- **Best Model Performance:**
  - Accuracy: ~0.89
  - ROC-AUC: ~0.92
- Returning visitors with high `PageValues` and low `BounceRates` have the highest purchase likelihood.

---

## 📁 Files in This Repository
- `Online_Shoppers_Purchase_Intentions.ipynb` – Jupyter/Colab notebook with EDA, preprocessing, modeling
- `online_shoppers_with_predictions.csv` – Cleaned dataset + model predictions
- `feature_importance.csv` – Feature importance scores from XGBoost
- `confusion_matrix.csv` – Confusion matrix values for Power BI
- `dashboard.pbix` – Power BI dashboard file *(if included)*

---

## 🚀 How to Run
**Requirements:** Python 3.x, Jupyter/Colab, Power BI Desktop

