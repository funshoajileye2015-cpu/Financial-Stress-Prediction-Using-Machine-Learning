# Financial-Stress-Prediction-Using-Machine-Learning
A machine learning project that predicts customer financial stress within the next 30 days using historical mobile money transaction data.
## 1. Project Overview

This project focuses on predicting financial stress among mobile money customers using machine learning techniques.

It uses historical mobile money transaction records to identify patterns that may indicate whether a customer is likely to experience liquidity stress within the next 30 days.

## 2. Project Objectives

The objectives of this project are to:

- Examine and understand the mobile money transaction dataset.
- Perform Exploratory Data Analysis (EDA).
- Clean and prepare the dataset for machine learning.
- Develop machine learning models for predicting financial stress.
- Evaluate and compare model performance.
- Generate predictions for the test dataset.

## 3. Dataset Description

The project uses two datasets:

- Training dataset: 40,000 records and 184 columns.
- Testing dataset: 30,000 records and 183 columns.

The target variable is `liquidity_stress_next_30d`.

- 0 = No liquidity stress.
- 1 = Liquidity stress.

The training dataset contains approximately 85% class 0 and 15% class 1.

## 4. Tools and Technologies

The following tools and libraries were used:

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Scikit-learn

## 5. Machine Learning Models

Three machine learning algorithms were developed and evaluated:

1. Logistic Regression
2. Random Forest
3. HistGradientBoosting

## 6. Model Evaluation

The models were evaluated using the following metrics:

- Accuracy
- Log Loss
- ROC-AUC

### Model Performance Comparison

| Model | Accuracy | Log Loss | ROC-AUC |
|---|---:|---:|---:|
| Logistic Regression | 85.11% | 0.3777 | 0.7507 |
| Random Forest | 86.25% | 0.3530 | 0.7857 |
| HistGradientBoosting | 87.88% | 0.2966 | 0.8657 |

HistGradientBoosting achieved the best validation performance among the three models.

## 7. Project Workflow

The project followed these steps:

1. Data loading and inspection.
2. Data cleaning and preparation.
3. Exploratory Data Analysis.
4. Data preprocessing.
5. Machine learning model development.
6. Model evaluation and comparison.
7. Prediction on the test dataset.

## 8. Conclusion

The project demonstrates how machine learning can be applied to mobile money transaction data to identify customers who may experience financial stress.

The results show that HistGradientBoosting performed best among the models evaluated. The findings demonstrate the potential of machine learning to support early identification of customers who may experience liquidity difficulties.

## 9. Project Team

**Programme:** Data Science and Machine Learning

**Cohort:** 1

**Group:** 5

