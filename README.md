Heart Disease Prediction Using Machine Learning
Overview

Heart disease is one of the leading causes of death worldwide. Early prediction of heart disease can help in timely medical intervention and reduce health risks.

This project uses Machine Learning algorithms to predict whether a patient is likely to have heart disease based on various health-related attributes.

Objectives
Perform data preprocessing and cleaning
Conduct Exploratory Data Analysis (EDA)
Visualize important health-related factors
Handle class imbalance using SMOTE
Train multiple machine learning models
Compare model performances
Identify the best-performing algorithm
Predict heart disease using patient input data
Dataset Features
Feature Name	Description
Age	Age of patient
Gender	Male/Female
BMI	Body Mass Index
Smoking	Smoking habit
Alcohol_Intake	Alcohol consumption level
Physical_Activity	Physical activity level
Diet	Dietary habit
Stress_Level	Stress level
Hypertension	Blood pressure condition
Diabetes	Diabetes status
Hyperlipidemia	High cholesterol condition
Family_History	Family history of heart disease
Previous_Heart_Attack	Previous heart attack history
Systolic_BP	Systolic blood pressure
Diastolic_BP	Diastolic blood pressure
Heart_Rate	Heart rate
Blood_Sugar_Fasting	Fasting blood sugar
Cholesterol_Total	Total cholesterol level
Age_Group	Categorized age group
Technologies Used
Python
Pandas
NumPy
Matplotlib
Seaborn
Scikit-learn
XGBoost
Jupyter Notebook
Machine Learning Algorithms Used
Logistic Regression
Decision Tree Classifier
K-Nearest Neighbors (KNN)
Support Vector Machine (SVM)
XGBoost Classifier
Exploratory Data Analysis

The following visualizations were performed:

Class Distribution
Age vs Heart Disease
BMI Analysis
Blood Pressure Analysis
Cholesterol Analysis
Diabetes Analysis
Smoking Analysis
Correlation Heatmap
Model Comparison Bar Chart
Model Performance Comparison
Model	Accuracy
Logistic Regression	88%
Decision Tree	91%
KNN	89%
SVM	92%
XGBoost	96%
Best Model
XGBoost Classifier
Why XGBoost Performed Best
Achieved the highest accuracy of 96%
Handled complex feature relationships effectively
Reduced overfitting compared to Decision Tree
Delivered strong ROC-AUC performance
Provided better generalization capability
Generated more stable and reliable predictions
Key Insights
Age, cholesterol, blood pressure, diabetes, and smoking strongly influence heart disease prediction.
Data preprocessing improved overall model performance.
SMOTE effectively handled class imbalance in the dataset.
Ensemble learning techniques like XGBoost produced superior results.
Future Improvements
Deploy the model using Flask or Streamlit
Build a web application interface
Add real-time prediction functionality
Use larger healthcare datasets
Improve model interpretability using SHAP values
Conclusion

This project successfully demonstrated the use of Machine Learning techniques for predicting heart disease. Multiple classification algorithms were compared, and XGBoost emerged as the best-performing model with the highest accuracy and stable predictions.

The project highlights the importance of data preprocessing, feature engineering, and model evaluation in building effective healthcare prediction systems.

Author

Priyanka

Final Year Computer Science Engineering Student
Aspiring Data Scientist and AI Enthusiast
