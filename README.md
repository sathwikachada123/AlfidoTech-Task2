# AlfidoTech-Task2

Name: Chada.Sathwika

Company:AlfidoTech

ID:BS/REG/124415

Domain:Data Science 

Duration:July to August 2026

Mentor:Akash Dube

Overview of the Project

Project: Loan Approval Prediction

Objective:

The objective of this project is to build a supervised machine learning model that predicts whether a loan application  

be approved based on applicant information. The project demonstrates complete data science workflow, include data

preprocessing, feature engineering, handling missing values, addressing class imbalance, model training, evaluation,

interpretation of results.

Problem Statement:

Financial institutions receive numerous loan applications every day. Manually reviewing every application is timeconsuming.

This may lead to inconsistent decisions. This project aims to develop a predictive model that helps banks identify 

whether loan should be approved using applicant details income, loan amount, credit history, employment status,

education, and property area.

Dataset Description:

we used the Loan Approval Prediction from kaggle dataset.

Technologies Used:

Python, Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn, Imbalanced-learn (SMOTE).

Project Workflow:

Loaded the loan prediction dataset.

Explored the dataset and checked for missing values.

Created new features:

Total_Income

EMI

Balance_Income

Handled missing values using median and mode imputation.

Encoded categorical variables using Label Encoding.

Standardized numerical features using StandardScaler.

Split the dataset into training and testing sets.

Balanced the training data using SMOTE.

Trained three machine learning models:

Logistic Regression

Decision Tree

Random Forest

Evaluated the models using Accuracy, Precision, Recall, F1-score, and ROC-AUC.

Visualized the Confusion Matrix, ROC Curve, and Feature Importance.

Interpreted the results from a business perspective.

Results:

Among the three models, Logistic Regression achieved the best overall performance on the test data with approximately:

Accuracy: 84.55%

ROC-AUC: 0.833

F1-score: 0.894

The Decision Tree showed lower performance, while the Random Forest performed well but did not outperform Logistic Regression

Key Findings:

Credit History is the most important factor influencing loan approval.

Applicant Income and Total Income significantly affect the prediction.

Loan Amount and EMI also contribute to the approval decision.

Applying SMOTE improved the model's ability to handle class imbalance.

Logistic Regression provided the best balance between accuracy and generalization.

Conclusion:

This project successfully demonstrates an end-to-end machine learning solution for loan approval prediction.

it includes data preprocessing, feature engineering, handling imbalanced data, model comparison, evaluation,business.

Based on the evaluation metrics, Logistic Regression is recommended as the final model for deployment due to

its superior predictive performance on the given dataset.

<img width="359" height="275" alt="Screenshot 2026-07-12 212043" src="https://github.com/user-attachments/assets/1557733a-9fcb-4e05-afab-793418c8f66f" />

<img width="272" height="241" alt="Screenshot 2026-07-12 211834" src="https://github.com/user-attachments/assets/684a1e2f-3eb8-43ba-8cad-716b3bde218d" />

<img width="568" height="284" alt="Screenshot 2026-07-12 212152" src="https://github.com/user-attachments/assets/7c0bca0f-029d-4a22-882f-64ba55a49b32" />





