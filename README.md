# CreditWise Loan System

A supervised Machine Learning project for predicting loan approval decisions from applicant and financial attributes.

## Project Overview

The CreditWise Loan System treats loan approval as a binary classification problem and compares multiple supervised learning algorithms to predict whether a loan application is approved or rejected.

## Machine Learning Workflow

1. Data loading and inspection
2. Missing-value handling
3. Exploratory Data Analysis (EDA)
4. Categorical encoding and feature preparation
5. Feature engineering
6. Train-test split
7. Feature scaling
8. Model training
9. Model evaluation

## Models Implemented

- Logistic Regression
- K-Nearest Neighbors (KNN)
- Gaussian Naive Bayes

## Feature Engineering

The final modeling workflow includes:
- Squared DTI Ratio
- Squared Credit Score
- Log-transformed Applicant Income

## Model Performance

| Model | Accuracy | Precision | Recall | F1-Score |
|---|---:|---:|---:|---:|
| Logistic Regression | 88.00% | 78.46% | 83.61% | 80.95% |
| KNN | 78.50% | 67.31% | 57.38% | 61.95% |
| Naive Bayes | 86.00% | 81.13% | 70.49% | 75.44% |

**Highest accuracy:** Logistic Regression — 88.00%

**Highest precision:** Naive Bayes — 81.13%

## Technologies

Python, Pandas, NumPy, Scikit-learn, Matplotlib, Seaborn, Jupyter Notebook

## Repository Structure

```text
CreditWise-Loan-System/
├── credit_wise.ipynb
├── requirements.txt
└── README.md
```

## How to Run

1. Install the dependencies from `requirements.txt`.
2. Open `credit_wise.ipynb` in Jupyter Notebook or JupyterLab.
3. Make sure the dataset path matches the notebook.
4. Run the notebook cells from top to bottom.

## Note

This project is intended for educational and portfolio purposes. The model results should not be treated as a real-world lending decision system without further validation, fairness analysis, and domain-specific requirements.
