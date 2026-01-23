# Medical_cost_prediction(insurance-dataset)
This project aims to predict individual medical insurance costs based on demographic and lifestyle factors such as age, BMI, gender, smoking status, number of children, and region. The dataset used is the Medical Cost Personal Dataset from Kaggle, which represents a real-world insurance pricing scenario. Categorical variables were encoded.

📌 Overview
This project predicts individual medical insurance costs based on demographic and lifestyle factors using Multiple Linear Regression. The goal is to understand how different features influence healthcare expenses and build a regression model that can estimate insurance charges from real-world data.

The dataset used is the Medical Cost Personal Dataset from Kaggle, commonly used for regression and healthcare analytics problems.

🎯 Problem Statement

Medical insurance costs vary significantly based on personal and lifestyle factors. Accurately predicting these costs can help insurance companies with pricing, risk assessment, and decision-making.
This project aims to model the relationship between multiple independent variables and medical insurance charges.

📂 Dataset

Source: Kaggle – Medical Cost Personal Dataset

Features:

#age: Age of the individual

#sex: Gender (male/female)

bmi: Body Mass Index

children: Number of dependents

smoker: Smoking status

region: Residential region

Target Variable:

charges: Medical insurance cost

🔧 Technologies Used

Python

Pandas, NumPy

Matplotlib, Seaborn

Scikit-learn

🔍 Exploratory Data Analysis

Analyzed the distribution of medical charges

Studied the impact of smoking, age, and BMI on insurance costs

Visualized relationships using scatter plots, box plots, and correlation heatmaps

🧠 Model Used
Multiple Linear Regression

Categorical variables were encoded and numerical features were scaled

The dataset was split into training and testing sets

A Multiple Linear Regression model was trained to predict medical charges

📊 Model Evaluation

The model was evaluated using standard regression metrics:

Mean Absolute Error (MAE)

Root Mean Squared Error (RMSE)

R² Score

These metrics were used to assess prediction accuracy and model performance.

📈 Results & Insights

Smoking status has the strongest impact on medical insurance costs

BMI and age also significantly influence healthcare expenses

Multiple Linear Regression is effective for understanding linear relationships between features and insurance charges

▶️ How to Run the Project

Clone the repository

git clone https://github.com/your-username/medical-cost-prediction.git


Navigate to the project directory

cd medical-cost-prediction


Install required libraries

pip install -r requirements.txt


Run the Jupyter Notebook or Python script

📌 Future Improvements

Try polynomial regression for better non-linear fitting

Compare with advanced models like Random Forest or XGBoost

Deploy the model using Streamlit for interactive predictions

🙌 Conclusion

This project demonstrates the application of Multiple Linear Regression on real-world healthcare data and highlights how demographic and lifestyle factors affect medical insurance costs. It serves as a strong foundational machine learning project for beginners and aspiring data scientists.
