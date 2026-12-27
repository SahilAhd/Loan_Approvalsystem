# CreditWise – Loan Approval Prediction System

## Project Overview
CreditWise is a Machine Learning-based loan approval prediction system that analyzes applicant financial and personal information to predict whether a loan application is likely to be approved or rejected.

The project focuses on understanding applicant profiles, identifying important patterns in financial data, and building a predictive classification model using Python.

## Technologies & Libraries
- Python
- Jupyter Notebook
- Pandas & NumPy – Data manipulation and preprocessing
- Matplotlib & Seaborn – Data visualization and exploratory data analysis
- Scikit-learn – Machine Learning and model evaluation

## Project Workflow

1. **Data Collection & Exploration:** Loaded and explored the loan approval dataset using Pandas.
2. **Data Preprocessing:** Identified missing values and handled them using `SimpleImputer` (mean strategy for numerical features and most-frequent strategy for categorical features).
3. **Exploratory Data Analysis (EDA):** Analyzed data distributions, class balance, outliers using box plots, and relationships between numerical features using a correlation heatmap.
4. **Feature Engineering:** Created additional features such as squared Credit Score and DTI Ratio to capture potentially useful patterns.
5. **Data Preparation:** Separated input features and target variable, performed an 80:20 train-test split, and applied StandardScaler.
6. **Model Training:** Implemented a Gaussian Naive Bayes classification model.
7. **Model Evaluation:** Evaluated performance using Accuracy, Precision, Recall, F1-score, and Confusion Matrix.

## Model Performance

**Gaussian Naive Bayes**

| Evaluation Metric | Score |
|---|---:|
| Accuracy | 86% |
| Precision | 81.13% |
| Recall | 70.49% |
| F1-Score | 75.44% |

**Confusion Matrix:**
```text
[[129  10]
 [ 18  43]]
```

## Dataset Features
The dataset contains applicant-related information, including:
- Applicant Income
- Co-applicant Income
- Employment Status
- Age
- Marital Status
- Dependents
- Credit Score
- Existing Loans
- Debt-to-Income (DTI) Ratio
- Savings
- Collateral Value
- Loan Amount
- Loan Term
- Education Level

## Project Objective
The main objective is to explore how Machine Learning can assist in loan approval analysis by identifying patterns in applicant data and predicting loan approval outcomes.

## Future Improvements
- Experiment with additional classification algorithms.
- Perform hyperparameter tuning and model comparison.
- Deploy the trained model using FastAPI.
- Develop a user-friendly interface for submitting applicant details and viewing predictions.
current model's test-set performance rather than claiming the model is 86% accurate in every real-world situation.

---

**Note:** This project is developed for educational and learning purposes. Its predictions should not be treated as actual financial or loan approval decisions.
