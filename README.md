# Loan Approval Prediction using Machine Learning

A supervised machine learning classification project that predicts whether a loan application is likely to be approved or rejected using applicant, income, loan, and credit-history attributes.

## Project overview

Loan approval decisions involve several applicant attributes. This project explores how classification models can learn patterns from historical loan application data and compares multiple approaches.

**Problem type:** Binary classification  
**Target:** `Loan_Status` (approved / rejected)

## Dataset

The project README describes a dataset with **614 records and 13 attributes**.

| Feature | Description |
|---|---|
| Loan_ID | Application identifier |
| Gender | Applicant gender |
| Married | Marital status |
| Dependents | Number of dependents |
| Education | Education level |
| Self_Employed | Employment status |
| ApplicantIncome | Applicant income |
| CoapplicantIncome | Co-applicant income |
| LoanAmount | Requested loan amount |
| Loan_Amount_Term | Repayment term |
| Credit_History | Credit history indicator |
| Property_Area | Property area |
| Loan_Status | Target label |

## Machine learning workflow

1. Load and inspect the dataset.
2. Explore distributions and relationships using EDA.
3. Handle missing values.
4. Engineer a combined `Total_Income` feature.
5. Transform skewed numerical features where appropriate.
6. Encode categorical variables.
7. Address class imbalance using random oversampling.
8. Train and compare classification models.
9. Evaluate using accuracy, precision, recall, and F1-score.

```text
Loan Dataset
     |
     v
EDA & Data Cleaning
     |
     v
Feature Engineering
     |
     v
Encoding & Preprocessing
     |
     v
Class-Imbalance Handling
     |
     v
Model Training
     |
     v
Evaluation & Comparison
```

## Models explored

- Logistic Regression
- Decision Tree
- Random Forest

The existing project notes report **87.68% accuracy for Random Forest on a resampled test dataset**. Treat this as the project's reported result, not as a verified estimate of real-world performance. For a reliable final metric, split the data before applying oversampling, fit preprocessing/resampling only on training data (ideally through an imbalanced-learn pipeline), and evaluate once on an untouched, stratified test set. Also compare precision, recall, F1-score, and the confusion matrix.

## Repository contents

- [Loan_Approval_Prediction (1).ipynb](./Loan_Approval_Prediction%20(1).ipynb) — project notebook
- [README.md](./README.md) — project documentation

## Run the notebook

1. Clone or download this repository.
2. Open the notebook in Jupyter Notebook or Google Colab.
3. Install the Python libraries imported by the notebook if they are not already available.
4. Run the cells in order and review the evaluation output.

## Skills demonstrated

Python · Data preprocessing · Exploratory Data Analysis · Feature Engineering · Classification · Imbalanced Data Handling · Model Evaluation · Scikit-learn

## Future improvements

- Add a `requirements.txt` with tested package versions.
- Add a clear train/validation/test evaluation protocol.
- Report per-class precision, recall, F1-score, and confusion matrix.
- Add model explainability and a reproducible prediction example.
- Consider a small demo only after validating the final model.

---

Built as a machine learning practice project.
