# Banking Loan Repayment Difficulty Prediction

## Problem Statement

A financial institution wants to identify borrowers who are likely to experience difficulty repaying their loans so that early support can be provided.

The objective of this project is to analyze borrower repayment patterns and build a machine learning model to predict whether a borrower is likely to experience repayment difficulty.

## Dataset

The project uses the **Default of Credit Card Clients Dataset**.

The dataset contains information such as:

- Credit limit
- Age
- Education
- Marriage
- Previous repayment status
- Bill amounts
- Payment amounts
- Default payment status

The target variable is **`default payment next month`**:
- 0 = No Default
- 1 = Default / Repayment Difficulty

## Data Preprocessing

The following steps were performed:

- Checked missing values and duplicate records
- Removed the unnecessary ID column
- Separated features and target variable
- Split the data into 80% training and 20% testing
- Handled class imbalance using balanced class weights

## Exploratory Data Analysis

The following visualizations were created:

- Default Distribution
- Credit Limit by Repayment Difficulty
- Age by Repayment Difficulty
- Repayment History vs Default
- Bill Amount by Repayment Difficulty
- Payment Amount by Repayment Difficulty
- Correlation Heatmap

## Machine Learning Model

A **Decision Tree Classifier** was used to predict repayment difficulty.

Model parameters:

- Maximum Depth: 5
- Class Weight: Balanced
- Random State: 42

## Model Performance

| Metric | Score |
|---|---:|
| Accuracy | 77.08% |
| Precision | 48.41% |
| Recall | 55.16% |
| F1-Score | 51.57% |

## Key Findings

- Previous repayment behaviour was strongly associated with repayment difficulty.
- **PAY_0** was the most important factor in the Decision Tree.
- Other important factors included payment history, bill amounts, payment amounts and credit limit.
- The model achieved **77.08% accuracy** and **55.16% recall**.

## Business Application

Predictive analytics can help financial institutions:

- Identify potentially at-risk borrowers early.
- Provide timely repayment guidance and support.
- Prioritize borrowers who may need assistance.
- Support responsible borrower assistance.

The model should be used as a **decision-support tool** along with human judgement.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Project Files

- `Banking_Loan_Repayment_Prediction.ipynb` – Complete Python implementation, analysis, visualizations and machine learning model.

## Conclusion

The project demonstrates how predictive analytics can help identify borrowers who may experience repayment difficulties. Previous repayment behaviour was found to be a major factor, and the Decision Tree model can support early and responsible borrower assistance.

## Author

**Chinmayee K Raj**
