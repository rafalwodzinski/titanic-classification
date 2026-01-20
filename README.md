# Titanic Survival Prediction: End-to-End ML Pipeline

![Python](https://img.shields.io/badge/Python-Data_Science-blue)
![Sklearn](https://img.shields.io/badge/Library-Scikit--Learn-orange)

A complete Machine Learning workflow analyzing the famous Titanic dataset to predict passenger survival. This project demonstrates fundamental Data Science skills: from raw data cleaning to model evaluation.

## ⚙️ Project Workflow

### 1. Exploratory Data Analysis (EDA) & Cleaning
* Handling missing values (Imputation).
* Analysis of categorical vs. numerical features.
* Feature Engineering (creating new features based on family size, titles, etc.).

### 2. Modeling
Comparison of linear and tree-based algorithms:
* **Logistic Regression** (Baseline)
* **Decision Trees** (Interpretable non-linear model)
* **Random Forest** (Ensemble method for improved robustness)

### 3. Evaluation
Models were evaluated using comprehensive metrics:
* Accuracy, Precision, Recall, Specificity.
* **ROC Curve & AUC** analysis.
* **Matthews Correlation Coefficient (MCC)** for balanced evaluation.

## 📈 Key Conclusions
The analysis highlighted the trade-offs between interpretability (Logistic Regression/Decision Trees) and performance (Random Forest), discussing overfitting risks in deeper trees.

## 🛠️ Tech Stack
* **Pandas & NumPy:** Data Manipulation
* **Scikit-Learn:** Modeling & Metrics
* **Matplotlib & Seaborn:** Visualization