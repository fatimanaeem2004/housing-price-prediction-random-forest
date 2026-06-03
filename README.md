# Housing Price Prediction with Random Forest

This repository contains a supervised machine learning project for predicting housing prices from a tabular dataset. The objective was to predict the `price_doc` target value and generate a competition-style submission file.

## Project Overview

The assignment explored multiple regression approaches for a high-dimensional dataset with missing values, categorical features, and a large test set. The final submitted notebook uses a Random Forest Regressor after preprocessing the data with one-hot encoding and median imputation.

## Repository Structure

```text
.
├── docs/
│   └── Assignment02_Instructions.pdf
├── notebooks/
│   └── randomforest.ipynb
├── outputs/
│   └── submission.csv
├── reports/
│   └── Models_Analysis.docx
├── .gitignore
├── README.md
└── requirements.txt
```

## Methods Compared

The written model analysis discusses:

- Linear Regression
- Polynomial Regression
- K-Nearest Neighbors Regression
- Decision Tree Regression
- Random Forest Regression
- AdaBoost Regression
- Gradient Boosting Regression
- XGBoost Regression
- Stacking Regression
- Neural Networks

## Final Model

The final notebook uses:

- `RandomForestRegressor`
- 1,300 estimators
- Median imputation for missing values
- One-hot encoding for categorical variables
- Feature alignment between train and test sets

Random Forest was selected because it gave the strongest standalone performance in the analysis, even though it required more runtime than simpler models.

## Output

The final prediction file is available at:

```text
outputs/submission.csv
```

It contains 77,789 predictions with the required columns:

- `row ID`
- `price_doc`

## How to Run

Install the required Python packages:

```bash
pip install -r requirements.txt
```

Open and run the notebook:

```text
notebooks/randomforest.ipynb
```

The notebook was originally configured for the Kaggle dataset path used in the course assignment:

```text
/kaggle/input/iml-fall-2024-challenge-2/
```

If running locally, update the train and test CSV paths in the notebook before execution.

## Notes

This project is organized as a portfolio-ready version of the original course submission. The assignment instructions, model analysis document, notebook, and final CSV output are included for reproducibility and review.
