# Customer-Churn-Prediction-
# Telecom Customer Churn Prediction

![Churn Prediction](https://img.shields.io/badge/Purpose-Predictive%20Analytics-blue.svg)
![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![Scikit-learn](https://img.shields.io/badge/scikit--learn-1.0%2B-orange)

**A machine learning project to predict customer churn in the telecommunications industry.**

---

## 📋 Table of Contents
- [Overview](#overview)
- [Problem Statement](#problem-statement)
- [Dataset](#dataset)
- [Key Insights from EDA](#key-insights-from-eda)
- [Technologies Used](#technologies-used)
- [Project Workflow](#project-workflow)
- [Models & Performance](#models--performance)
- [Visualizations](#visualizations)
- [Setup & Installation](#setup--installation)
- [Usage](#usage)
- [Future Improvements](#future-improvements)
- [Author](#author)

---

## Overview

This project focuses on **predicting customer churn** for a telecom company using historical customer data. By identifying customers likely to leave, the business can take proactive retention measures, ultimately reducing revenue loss.

The model achieves approximately **80% accuracy** with strong performance on the majority class.

---

## Problem Statement

Customer churn is a major challenge for subscription-based businesses. In this project, we analyze various customer attributes such as tenure, contract type, payment method, internet service, and monthly charges to build a predictive model that classifies whether a customer will churn (`Yes` / `No`).

---

## Dataset

- **Source**: Telecom Customer Churn Dataset (Kaggle-inspired)
- **Rows**: 7,043
- **Columns**: 21
- **Target Variable**: `Churn` (binary)
- **Key Features**:
  - Demographic: `gender`, `SeniorCitizen`, `Partner`, `Dependents`
  - Service: `PhoneService`, `MultipleLines`, `InternetService`, `OnlineSecurity`, etc.
  - Contract & Billing: `Contract`, `PaperlessBilling`, `PaymentMethod`, `MonthlyCharges`, `TotalCharges`
  - Tenure: `tenure` (in months)

**Note**: Records with zero tenure (and missing `TotalCharges`) were dropped during preprocessing.

---

## Key Insights from EDA

- **Churn Rate**: ~26.5% of customers churned.
- Senior citizens have a **higher churn rate**.
- Customers with **month-to-month contracts** churn significantly more than those on 1-year or 2-year contracts.
- Fiber optic internet users show higher churn compared to DSL.
- Higher monthly charges are associated with increased churn probability.
- Customers with partners or dependents tend to stay longer.

---

## Technologies Used

- **Language**: Python
- **Data Manipulation**: pandas, numpy
- **Visualization**: matplotlib, seaborn, plotly, missingno
- **Preprocessing**: scikit-learn (LabelEncoder, StandardScaler)
- **Modeling**: 
  - Random Forest Classifier
  - AdaBoost Classifier
  - Gradient Boosting Classifier
- **Evaluation**: scikit-learn metrics, ROC curves, confusion matrices

---

## Project Workflow

1. **Data Loading & Exploration**
2. **Handling Missing Values** (dropped 11 invalid rows)
3. **Exploratory Data Analysis** (univariate, bivariate, correlation analysis)
4. **Feature Engineering** (Label Encoding for categorical variables)
5. **Data Splitting** (70-30 train-test split)
6. **Feature Scaling** (StandardScaler on numerical features)
7. **Model Training & Evaluation**
8. **Visualization of Results**

---

## Models & Performance

| Model                    | Accuracy   | Precision (Churn) | Recall (Churn) | F1-Score (Churn) |
|--------------------------|------------|-------------------|----------------|------------------|
| **Random Forest**        | **0.7986** | 0.67              | 0.48           | 0.56             |
| **Gradient Boosting**    | **0.7986** | 0.65              | 0.52           | 0.58             |
| **AdaBoost**             | 0.7948     | 0.63              | 0.54           | 0.58             |

**Best Model**: Random Forest / Gradient Boosting (tied)

---

## Visualizations

The notebook includes rich visualizations such as:
- Donut charts for churn distribution by demographics
- Stacked bar plots for categorical features
- Correlation heatmap
- Distribution plots (before & after scaling)
- Confusion matrices
- ROC curves

---

## Setup & Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/yourusername/telecom-customer-churn.git
   cd telecom-customer-churn
