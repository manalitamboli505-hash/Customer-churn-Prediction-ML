# Customer-churn-Prediction-ML
Customer churn prediction using Python and machine learning.
# Customer Churn Prediction Using Machine Learning

## Project Overview

Customer Churn Prediction is a machine learning classification project that aims to identify customers who are likely to discontinue a company's services.

The project analyses customer information, identifies patterns associated with churn, and develops machine learning models to predict customer churn.

## Problem Statement

Customer churn is a major challenge for businesses because losing existing customers can affect revenue and business growth.

The objective of this project is to analyse customer data and build machine learning models that can predict whether a customer is likely to leave.

## Dataset

- Dataset: IBM Telco Customer Churn
- Total Records: 7,032
- Target Variable: Churn
- Problem Type: Binary Classification

The target variable contains two classes:
- 0 – Customer did not leave
- 1 – Customer left

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Project Workflow

### 1. Data Cleaning and Preprocessing

- Inspected the dataset and its structure.
- Removed unnecessary customer ID information.
- Converted TotalCharges into a numerical format.
- Handled missing values.
- Encoded categorical variables.
- Scaled numerical features.
- Divided the dataset into training and testing sets.

### 2. Exploratory Data Analysis (EDA)

Analysed customer churn patterns using visualisations and comparisons, including:

- Customer churn distribution.
- Churn based on contract type.
- Churn based on payment method.
- Monthly charges distribution.
- Customer tenure distribution.
- Internet service analysis.

### 3. Machine Learning Models

Two classification algorithms were implemented:

**Logistic Regression**

Used as a classification model to predict whether customers are likely to leave.

**Random Forest Classifier**

Used as an ensemble learning algorithm to identify customer churn patterns and make predictions.

### 4. Model Evaluation

Models were evaluated using:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

## Model Performance

| Evaluation Metric | Logistic Regression | Random Forest |
|---|---:|---:|
| Accuracy | 80.34% | 78.89% |
| Precision | 64.76% | 63.23% |
| Recall | 57.49% | 49.20% |
| F1-score | 60.91% | 55.34% |

Logistic Regression achieved better performance across all four evaluation metrics.

It also achieved higher recall, making it more effective than Random Forest at identifying customers who actually churned in this evaluation.

## Confusion Matrices

### Logistic Regression

```text
[[916, 117],
 [159, 215]]
```

### Random Forest

```text
[[926, 107],
 [190, 184]]
```

## Business Insights

The dataset contains 7,032 customers, of which 1,869 customers left the company.

The overall customer churn rate is **26.58%**.

### Top Five Important Features

| Feature | Importance |
|---|---:|
| TotalCharges | 0.174454 |
| Tenure | 0.164773 |
| MonthlyCharges | 0.154132 |
| Contract_Two year | 0.059141 |
| PaymentMethod_Electronic check | 0.038563 |

These features were identified as the five most important features by the Random Forest model.

## Conclusion

This project demonstrates how machine learning can be applied to customer churn prediction.

Both Logistic Regression and Random Forest were implemented and evaluated.

Logistic Regression achieved an accuracy of 80.34% and an F1-score of 60.91%, outperforming Random Forest on the reported evaluation metrics.

The analysis also identified important customer-related features that can help businesses better understand churn patterns and develop customer retention strategies.

## Project Structure

```text
Customer-Churn-Prediction/
│
├── Customer_Churn_Prediction.ipynb
├── images/
│   ├── churn_distribution.png
│   ├── confusion_matrix.png
│   └── feature_importance.png
│
├── README.md
└── requirements.txt
```

## How to Run the Project

1. Clone or download this repository.
2. Install the required Python libraries.
3. Open the Jupyter Notebook.
4. Run the notebook cells sequentially.
5. Explore the analysis, model training, and evaluation results.

## Future Improvements

- Hyperparameter tuning to improve model performance.
- Experiment with additional classification algorithms.
- Optimise prediction thresholds to improve churn detection.
- Develop a customer churn prediction dashboard.
