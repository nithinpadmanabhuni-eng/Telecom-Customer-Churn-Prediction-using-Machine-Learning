📊 Telecom Customer Churn Prediction
🔍 Project Overview

This project builds a machine learning model to predict whether a telecom customer will churn (leave the company) or not. Customer churn prediction helps companies take preventive actions to improve customer retention and reduce revenue loss.

🎯 Objective

To develop an end-to-end churn prediction system that:

Cleans and preprocesses telecom customer data

Handles class imbalance

Trains multiple ML models

Selects the best model based on performance

Predicts churn for new customer input

📁 Dataset

Telco Customer Churn Dataset

7043 customer records

Features include:

Demographics (Gender, Senior Citizen, Partner)

Service Details (Internet, Streaming, Security)

Billing Information (Monthly Charges, Total Charges)

Account Information (Tenure, Contract Type)

⚙️ Project Workflow

Data Cleaning

Handled blank values in TotalCharges

Converted data types

Encoded categorical variables

Exploratory Data Analysis (EDA)

Churn distribution (Countplot)

Correlation heatmap

Tenure vs Churn analysis

Handling Imbalanced Data

Applied SMOTE to balance churn classes

Model Training

Decision Tree

Random Forest

XGBoost

Model Evaluation

Accuracy

Confusion Matrix

Precision, Recall, F1-score

Final Model Selection

Selected Random Forest based on better recall for churn class

Prediction & Deployment

Manual input prediction

Model saved using Pickle

📈 Results

Achieved strong predictive performance

Improved churn detection using SMOTE

Identified key features influencing churn:

Tenure

Monthly Charges

Contract Type

🛠 Technologies Used

Python

Pandas, NumPy

Matplotlib, Seaborn

Scikit-learn

XGBoost

Imbalanced-learn (SMOTE)

Pickle

🚀 Conclusion

The project demonstrates an end-to-end machine learning pipeline for churn prediction, from data preprocessing to model deployment. The final model can predict customer churn probability and support data-driven retention strategies.
