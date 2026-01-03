🧠 Workplace Factors Affecting Mental Health Treatment Decisions Among Tech Employees

This project applies machine learning classification techniques to analyze and predict mental health treatment-seeking behavior among employees in the technology sector. Using survey data, the study identifies key workplace and demographic factors that influence whether individuals seek mental health treatment.

📌 Project Overview

Mental health issues are increasingly common in the tech industry due to high workloads, long working hours, and performance pressure. Despite growing awareness, many employees hesitate to seek treatment because of stigma, lack of support, or workplace culture.

This project explores these challenges using data-driven machine learning methods to:

Predict treatment-seeking behavior

Compare multiple classification models

Identify the most influential workplace and personal factors

📊 Dataset

Source: Mental Health in Tech Survey (Kaggle)

Samples: 1,259 respondents

Features: 27 variables

Target Variable: treatment (Yes / No)

Key Features

Age

Gender

Country

Family history of mental health issues

Work interference level

Company size

Mental health benefits

Remote work status

🧹 Data Preprocessing

The following preprocessing steps were applied:

Removed irrelevant columns (timestamps, comments)

Standardized gender categories (male, female, other)

Handled missing values using mode imputation

Corrected unrealistic age values (<18 or >80)

Encoded categorical variables using Label Encoding

Applied feature scaling (StandardScaler) for SVM and KNN

🤖 Machine Learning Models

Five supervised classification algorithms were implemented and evaluated:

Logistic Regression

Decision Tree

Random Forest

Support Vector Machine (SVM)

K-Nearest Neighbors (KNN)

Train-Test Split

80% training

20% testing

Fixed random state (random_state = 42) for reproducibility

📈 Model Performance (Accuracy)
Model	Accuracy
Random Forest	81%
Logistic Regression	80%
Support Vector Machine	79%
Decision Tree	74%
K-Nearest Neighbors	73%

✅ Random Forest achieved the best overall performance.

🔍 Key Findings

Work interference is the most important predictor of treatment-seeking behavior

Family history strongly increases the likelihood of seeking treatment

Company size and mental health benefits also play significant roles

Logistic Regression performed nearly as well as Random Forest, indicating strong linear patterns in the data

📌 Feature Importance (Top Predictors)

Work interference

Family history

Age

Company size

Mental health benefits

These insights can help organizations design targeted mental health policies and reduce barriers to treatment.

🛠️ Technologies Used

Python

Pandas, NumPy

Scikit-learn

Matplotlib, Seaborn

👥 Authors

Umut Tuna

Nazlı Temiz

Department of JCFS
Course: Introduction to Machine Learning
Semester: Fall 2025

📚 References

World Health Organization (2023) – Mental Health at Work

Mental Health America (2024) – Workplace Wellness Report

NAMI (2024) – State of Workplace Mental Health

Smith et al. (2023) – Predictive Modeling for Workplace Mental Health

Kaggle – Mental Health in Tech Survey Dataset
