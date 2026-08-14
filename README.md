# health-insurance-claim-prediction

# Problem statement: 
Develop a machine learning model to predict individual health insurance claim amounts using demographic, health, and lifestyle attributes, while identifying the factors and modeling approach that best explain claim variation.

# Approach:
The dataset was first explored and analyzed using Exploratory Data Analysis (EDA) to understand data quality, feature distributions, and relationships between customer attributes and insurance claim amounts. Additional features such as age groups and BMI categories were engineered to facilitate deeper analysis.
The data was then preprocessed for machine learning by handling missing observations, encoding categorical variables, standardizing numerical features, and preparing the dataset for supervised regression modeling.
Multiple regression algorithms, including Linear Regression, Polynomial Regression, Random Forest, Support Vector Regression (SVR), and XGBoost, were trained and evaluated using R², Mean Absolute Error (MAE), and Root Mean Squared Error (RMSE). XGBoost emerged as the best-performing model, achieving an R² of 0.814, MAE of $3,839.61, and RMSE of $5,114.70.

# Tools:
Python, Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn, XGBoost

# 
This project provided end-to-end exposure to the data science and machine learning workflow, encompassing exploratory analysis, feature engineering, data preprocessing, predictive modeling, model benchmarking, evaluation, and model selection.
