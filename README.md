📉 Customer Churn Analysis and Prediction

🔍 Overview
A machine learning-based classification system that analyzes customer churn in a telecom company and predicts which customers are likely to leave. The project explores key churn factors and provides actionable business recommendations to improve customer retention.

🎯 Problem Statement
Customer churn is a major challenge for telecom companies. Losing customers means losing revenue. This project automates churn prediction using historical customer data and ML classification algorithms, helping businesses take proactive steps before customers leave.

🛠️ Tech Stack
Language: Python
Libraries: Pandas, NumPy, Scikit-Learn, Matplotlib, Seaborn
Environment: Jupyter Notebook

📋 Project Workflow
Data Loading & Exploration
Handling Missing Values & Data Cleaning
Categorical Variable Encoding
Exploratory Data Analysis (EDA)
Customer Segmentation
Model Building & Training
Hyperparameter Tuning
Model Evaluation & Interpretation
Business Recommendations

📊 Data Preparation
Loaded the Telco Customer Churn dataset and explored its structure. Fixed missing values in the TotalCharges column and encoded all categorical variables using Label Encoding. Split the data into 80% training and 20% testing sets and applied Standard Scaling on the features.

📈 Exploratory Data Analysis
Found that around 26% of customers have churned. Analyzed churn patterns based on gender, partner status, and dependents. Studied how tenure relates to churn and explored churn behavior across different contract types and payment methods.

👥 Customer Segmentation
Segmented customers based on tenure, monthly charges, and contract type. Calculated churn rate within each segment. Found that new customers with high monthly charges on month-to-month contracts are the most at risk.

🤖 Model Building
Trained and compared three classification models:
Logistic Regression
Decision Tree
Random Forest
Random Forest performed the best. Tuned it using GridSearchCV with the following optimal parameters:
n_estimators = 200
max_depth = 10
min_samples_split = 10
min_samples_leaf = 2

📉 Model Evaluation
Plotted confusion matrix and ROC curves for all models. Identified the top 10 most important features influencing churn — tenure, monthly charges, and contract type were among the highest.

👩‍💻 Author
Swati Swagatika Sahoo

B.Tech CSE@SUIIT

GitHub: https://github.com/swati-0505
