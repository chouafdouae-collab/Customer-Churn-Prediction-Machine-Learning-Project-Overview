# Customer Churn Prediction | Machine Learning

## Project Overview

This project focuses on predicting customer churn using Machine Learning techniques.

Customer churn occurs when customers stop using a company's products or services. Predicting churn helps businesses identify customers at risk of leaving and develop effective retention strategies.

The objective is to build and evaluate classification models that predict whether a customer is likely to leave.

## Business Problem

Customer retention is essential for business growth and profitability.

This project aims to answer the following questions:

- Which customers are more likely to churn?
- Which factors may be associated with customer churn?
- Which Machine Learning model provides the best predictive performance?
- How can predictive analytics support customer retention strategies?

## Dataset

The project uses a telecommunications customer churn dataset.
## Project Visualizations

### Churn Distribution
![Churn Distribution](churn_distribution.png)

### Churn by Contract
![Churn by Contract](churn_by_contract.png)

### Feature Importance
![Feature Importance](feature_importance.png)

### Confusion Matrices
![Confusion Matrices](confusion_matrices.png)

### Model Performance Comparison
![Model Performance](model_performance_comparison.png)
- Total observations: 7,043
- Original input features: 19
- Target variable: `Churn`
- Classification task: Binary classification

Target classes:
- `0`: No Churn
- `1`: Churn

## Project Workflow

### 1. Data Exploration and Preprocessing
- Dataset inspection
- Missing value analysis
- Data cleaning
- Categorical and numerical feature identification
- Feature encoding
- Train-test splitting

### 2. Exploratory Data Analysis (EDA)

The analysis explores customer characteristics and churn patterns through visualizations.

### 3. Machine Learning Models

Three classification algorithms were implemented:

1. Logistic Regression
2. Decision Tree
3. Random Forest

### 4. Model Evaluation

Models were evaluated using the following metrics:

- Accuracy
- Precision
- Recall
- F1-score

Confusion matrices were also generated to analyze classification errors.

## Visualizations

The `visualizations/` folder contains:

| File | Description |
|---|---|
| model_performance_comparison.png | Performance comparison |
| confusion_matrices.png | Confusion matrix comparison |
| feature_importance.png | Random Forest feature importance |
| churn_distribution.png | Customer churn distribution |
| churn_by_contract.png | Churn rate by contract |
| model_comparison.csv | Evaluation results |

**Note:** Feature importance currently uses anonymous feature indices because the encoded feature names were not recovered.

## Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Project Structure

```text
customer-churn-prediction/
│
├── visualizations/
│   ├── churn_by_contract.png
│   ├── churn_distribution.png
│   ├── confusion_matrices.png
│   ├── feature_importance.png
│   ├── model_comparison.csv
│   └── model_performance_comparison.png
│
├── customer_churn_prediction.ipynb
├── README.md
└── requirements.txt
```

## Key Takeaways

This project demonstrates the application of Machine Learning classification techniques to a real-world business problem.

It provides practical experience in data preprocessing, exploratory data analysis, model training, performance evaluation, and data visualization.

## Author

**Douae Chouaf**

Aspiring Data Analyst | Machine Learning Enthusiast

## Model Performance

The models were evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score

The best-performing model achieved an accuracy of approximately 79%.

The model showed better performance in predicting customers who do not churn than customers who churn.

## Key Findings

- Customer churn is influenced by contract type and customer tenure.
- Customers with shorter tenure are more likely to churn.
- Model evaluation highlights the importance of balancing precision and recall.
