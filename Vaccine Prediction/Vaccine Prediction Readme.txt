H1N1 Vaccine Uptake Prediction
Overview

This project predicts whether an individual will take the H1N1 vaccine based on demographics, health conditions, and behavioral factors. The dataset contains survey responses about awareness, health behavior, and socio-economic status.

We perform data preprocessing, exploratory data analysis, feature engineering, and machine learning model training to classify vaccine uptake.

Tech Stack

Python

Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn, Statsmodels

Dataset

Source: H1N1 Vaccine Prediction Dataset

Shape: 26,707 rows × 34 columns

Features include:

Health behavior (h1n1_worry, contact_avoidance, wash_hands_frequently, etc.)

Doctor’s recommendation (dr_recc_h1n1_vacc, dr_recc_seasonal_vacc)

Demographics (age_bracket, qualification, income_level, sex, race)

Target variable: h1n1_vaccine (0 = No, 1 = Yes)

Project Workflow

Data Preprocessing

Handled missing values using mode imputation

Encoded categorical variables with Label Encoding and One-Hot Encoding

Checked multicollinearity with Variance Inflation Factor (VIF)

Exploratory Data Analysis (EDA)

Visualized null values with heatmaps

Plotted demographic distributions

Compared awareness vs vaccination uptake

Explored relationship between doctor’s recommendation and vaccine adoption

Feature Engineering

Created dummy variables for categorical data → 71 features

Noted class imbalance (~21% vaccinated, ~79% not vaccinated)

Modeling

Models used: Logistic Regression, KNN, Decision Tree

Logistic Regression chosen as baseline model

Model Evaluation

Train Accuracy: 84.1%

Test Accuracy: 84.3%

Precision (Class 0 – No Vaccine): 0.86

Precision (Class 1 – Vaccine Taken): 0.71

Overall F1-score: 0.83

Confusion Matrix showed stronger performance for non-vaccinated prediction

Results and Insights

Doctor’s recommendation strongly influences vaccine uptake

Awareness and education level correlate with vaccination likelihood

Dataset imbalance reduces recall for vaccinated group

Logistic Regression provides a solid baseline, but recall can be improved with SMOTE or ensemble methods

How to Run

Install dependencies:
pip install pandas numpy matplotlib seaborn scikit-learn statsmodels

Run the script:
python h1n1_vaccine_prediction.py

Key Learnings

Handling missing values is critical in survey data

Visualizations reveal important patterns between behavior and vaccination

Logistic Regression works as a strong baseline, but ensemble models and imbalance handling can improve results

Future Improvements

Try Random Forest or XGBoost

Apply SMOTE or class weights to handle imbalance

Extend with time-series or geographic analysis if data available