# AI-ML-internship-task-2
# Heart Disease Prediction using Logistic Regression

This project predicts the presence of heart disease based on patient health data.  
The dataset contains both **numerical** and **categorical** health indicators.
# Dependencies
numpy , pandas , matplotlib , seaborn , scikit-learn

## 📌 Dataset
**File:** `HeartDiseaseTrain-Test.csv`  
The dataset contains the following columns:

- **Numerical Features:** age, resting_blood_pressure, cholestoral, Max_heart_rate, oldpeak  
- **Categorical Features:** sex, chest_pain_type, fasting_blood_sugar, rest_ecg, exercise_induced_angina, slope, vessels_colored_by_flourosopy, thalassemia  
- **Target:** 0 = No Disease, 1 = Disease

---

## 🛠 Methods Used
- **Exploratory Data Analysis (EDA)**:
  - Distribution plots
  - Count plots for categorical variables
  - Box plots vs target
- **Preprocessing**:
  - Label Encoding for categorical variables
- **Model**:
  - Logistic Regression
- **Evaluation Metrics**:
  - Accuracy Score
  - Confusion Matrix
  - ROC Curve
  - Feature Importance

---

## 📊 Results
- **Accuracy:** `0.8292` (82.92%)
- **Feature Importance:** Most influential features identified using logistic regression coefficients.

---

## 📷 Visualizations
- Target distribution
- Feature distributions (numerical & categorical)
- Box plots vs target
- Confusion matrix
- Feature importance chart

