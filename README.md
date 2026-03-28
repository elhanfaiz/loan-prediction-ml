# Loan Prediction using Machine Learning

##  Project Overview
This project predicts whether a loan application will be approved or not based on applicant details using machine learning techniques.

---

## Dataset
- Source: Kaggle Loan Prediction Dataset
- Target Variable: Loan_Status (0 = Not Approved, 1 = Approved)

---

## Data Preprocessing
- Handled missing values
- Cleaned 'Dependents' column (converted '3+' to numeric)
- Converted categorical variables into numeric using encoding
- Created a new feature: Total_Income

---

## Exploratory Data Analysis (EDA)
- Loan approval distribution
- Gender vs Loan approval
- Correlation analysis

---

## Models Used
- Logistic Regression
- Decision Tree
- Random Forest

---

## Model Performance
- Logistic Regression performed best among all models

---

## Evaluation Metrics
- Accuracy Score
- Confusion Matrix
- Classification Report

---

## Feature Importance
- Credit_History was the most important feature
- Total_Income was the second most important feature

---

## Key Insights
- Applicants with good credit history are more likely to get loan approval
- Higher income increases the chances of loan approval
- Simple models can sometimes outperform complex models

---

##  Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib & Seaborn
- Scikit-learn

---

## Future Improvements
- Hyperparameter tuning
- Try advanced models like XGBoost
- Deploy the model using Streamlit

---

