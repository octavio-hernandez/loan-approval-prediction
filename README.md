# 💳 Loan Approval Prediction — Credit Risk Analysis

Analysis of bank loan applications to identify the factors that determine approval, and comparison of machine learning models to predict whether a loan will be approved or rejected.

## 📋 Dataset
- **Source:** GitHub - prasertcbs/basic-dataset
- **Records:** 614 loan applications
- **Variables:** Gender, marital status, education, income, loan amount, credit history, and others
- **Target:** Loan_Status (Y = Approved, N = Rejected)

## 🔍 Analysis
- Exploratory data analysis: structure, data types, and missing values
- Data cleaning: median imputation for numerical variables, mode imputation for categorical variables
- Label encoding to convert categorical variables to numerical format
- Baseline Logistic Regression model (unscaled data)
- Feature scaling with StandardScaler to improve linear model performance
- Confusion matrix for detailed error analysis
- Random Forest model trained and compared against Logistic Regression
- Feature importance chart to identify the most influential variables

## 📊 Key Findings
- **Credit history is by far the most determinant factor** for loan approval
- Feature scaling improved Logistic Regression performance, confirming the importance of preprocessing
- Random Forest outperformed Logistic Regression, capturing non-linear relationships in the data
- **Next steps:** Apply cross-validation and hyperparameter tuning to further optimize the model

## 🛠️ Technologies
![Python](https://img.shields.io/badge/Python-3.x-blue)
![Pandas](https://img.shields.io/badge/Pandas-green)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-orange)
![Matplotlib](https://img.shields.io/badge/Matplotlib-red)
![Seaborn](https://img.shields.io/badge/Seaborn-purple)

## 📁 File
| File | Description |
|------|-------------|
| `riskcred.ipynb` | Full analysis and classification notebook with markdown documentation |
