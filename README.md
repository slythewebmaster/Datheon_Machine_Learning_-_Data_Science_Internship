# Datheon Machine Learning & Data Science Internship

This repository contains four end-to-end machine learning projects completed for the Datheon internship task pack. Each project is delivered as a Jupyter notebook with data preparation, model training, evaluation metrics, and visualizations.

## Projects

| Task | Notebook | Summary |
| --- | --- | --- |
| 1 | `iris_classification_pipeline.ipynb` | Multi-class Iris classification using Logistic Regression and Decision Tree models, with classification reports, confusion matrices, and PCA decision regions. |
| 2 | `housing_regression_pipeline.ipynb` | California housing price regression comparing OLS, Ridge, and Lasso with GridSearchCV, residual diagnostics, and error metrics. |
| 3 | `telco_churn_ensemble_pipeline.ipynb` | Telco churn prediction using SMOTE-balanced Random Forest and XGBoost models, ROC-AUC analysis, confusion matrices, and feature importance. |
| 4 | `sentiment_classification_pipeline.ipynb` | TF-IDF customer-review sentiment classification comparing Multinomial Naive Bayes and Logistic Regression, including a live prediction helper. |

## Setup

1. Create and activate a virtual environment.
2. Install the dependencies:

   ```bash
   pip install -r requirements.txt
   ```

3. Launch Jupyter:

   ```bash
   jupyter notebook
   ```

4. Open the notebook for the task you want to run and execute its cells from top to bottom.

## Data Files

The notebooks use the supplied datasets. For a portable clone of this repository, place these files beside their respective notebooks before running:

| Task | Expected file | Required columns / source |
| --- | --- | --- |
| 1 | None | Uses scikit-learn's built-in Iris dataset. |
| 2 | `housing.csv` | California housing data, including `median_house_value` and `ocean_proximity`. |
| 3 | `telco_churn.csv` | Telco churn data, including `customerID`, `TotalCharges`, and `Churn`. |
| 4 | `sentiment_reviews.csv` | Review data containing `review_text` and `sentiment`. |

The provided CSV files are intentionally ignored by Git so locally supplied data is not published unintentionally. The notebooks show a clear error message if a required file is absent.

## Tools Used

- Python, Pandas, NumPy, Matplotlib, and Seaborn
- scikit-learn and imbalanced-learn
- XGBoost
- NLTK
- Jupyter Notebook

## Submission Checklist

- [x] Task 1 completed
- [x] Task 2 completed
- [x] Task 3 completed
- [x] Task 4 completed
- [ ] Create a **public** GitHub repository named `Datheon_Machine_Learning_&_Data_Science_Internship`
- [ ] Push this repository to GitHub
- [ ] Paste the public repository URL into the Datheon submission form

