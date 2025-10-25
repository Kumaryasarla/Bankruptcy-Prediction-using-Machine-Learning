# Bankruptcy Prediction using Machine Learning

## 📘 Project Overview

This project predicts whether a company will go bankrupt using its financial and operational data.  
Machine Learning algorithms are used to identify early warning signals of bankruptcy risk.

The notebook includes:

- Data loading and cleaning
- Handling missing values and correlated features
- Data balancing with SMOTE
- Feature scaling using StandardScaler
- Model training and evaluation using multiple classifiers
- Visualization of performance metrics (Confusion Matrix, ROC–AUC curves, etc.)

## Requirements

## Python Version

- Python 3.8 or higher

## Required Libraries

Install all required dependencies before running the notebook:
Libraries Used
    - pandas - Data loading and preprocessing
    - numpy - Numerical computation  
    - matplotlib, seaborn - Data visualization  
    - scikit-learn - Model building, feature scaling, metrics, and GridSearchCV  
    - imbalanced-learn (SMOTE) - Handling imbalanced datasets  
    - shap - Model interpretability (optional)  
    - joblib - Saving trained models (optional)

## Models Implemented

1. Logistic Regression  
2. Random Forest Classifier  
3. Support Vector Machine (SVM)  
4. Gaussian Naive Bayes

## How to Run the Notebook

Step 1 — Place the files together : Ensure the following files are in the same folder.
save the notebook file as .ipynb file.
Step 2 — Open a terminal or command prompt : Navigate to the project folder.
like cd project_folder
Step 3 — Install dependencies.
cmd: pip install pandas numpy matplotlib seaborn scikit-learn imbalanced-learn shap joblib
Step 4 — Run the notebook file.
