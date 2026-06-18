# 🌲 Random Forest Classification & Hyperparameter Tuning

![Python](https://img.shields.io/badge/Python-3.x-blue?style=for-the-badge\&logo=python)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-ML-orange?style=for-the-badge\&logo=scikitlearn)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-purple?style=for-the-badge\&logo=pandas)
![NumPy](https://img.shields.io/badge/NumPy-Scientific%20Computing-blue?style=for-the-badge\&logo=numpy)
![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)

---

## 🚀 Project Overview

This project demonstrates the implementation of **Random Forest Classification** along with **Hyperparameter Tuning using GridSearchCV** on the Heart Disease Dataset.

The goal is to optimize model performance by searching for the best combination of hyperparameters and evaluating the model on unseen test data.

---

## 🎯 Objectives

✅ Understand Random Forest Algorithm

✅ Apply Train-Test Split

✅ Perform Hyperparameter Tuning

✅ Use Cross Validation

✅ Evaluate Model Performance

✅ Build an End-to-End Classification Workflow

---

## 📊 Dataset

The project uses the **Heart Disease Dataset**.

### Features Include:

* Age
* Sex
* Chest Pain Type
* Resting Blood Pressure
* Cholesterol
* Fasting Blood Sugar
* ECG Results
* Maximum Heart Rate
* Exercise Induced Angina
* ST Depression
* Thalassemia

### Target

* 0 → No Heart Disease
* 1 → Heart Disease Present

---

## 🛠️ Technologies Used

| Technology   | Purpose              |
| ------------ | -------------------- |
| Python       | Programming          |
| Pandas       | Data Manipulation    |
| NumPy        | Numerical Operations |
| Matplotlib   | Visualization        |
| Seaborn      | Data Analysis        |
| Scikit-Learn | Machine Learning     |

---

## 🔄 Project Workflow

```text
Dataset
   ↓
Data Preprocessing
   ↓
Train-Test Split
   ↓
Random Forest Classifier
   ↓
GridSearchCV
   ↓
Best Parameters
   ↓
Model Evaluation
```

---

## ⚙️ Hyperparameters Tuned

```python
rf_params = {
    'n_estimators': [100, 200, 300],
    'max_depth': [None, 5, 10, 20],
    'min_samples_split': [2, 5, 10],
    'min_samples_leaf': [1, 2, 4]
}
```

---

## 📈 Evaluation Metrics

* Accuracy Score
* Cross Validation Score
* Best Hyperparameters

---

## 🧠 Machine Learning Concepts Covered

* Classification
* Ensemble Learning
* Bagging
* Bootstrap Sampling
* Random Forest
* Cross Validation
* Hyperparameter Tuning
* GridSearchCV
* Model Evaluation

---

## 📂 Repository Structure

```text
📦 random-forest-classification-and-hyperparameter-tuning
│
├── Day_109.ipynb
├── Day_112.ipynb
├── heart.csv
└── README.md
```

---

## 🚀 Future Improvements

* Feature Selection
* RandomizedSearchCV
* XGBoost Comparison
* Model Deployment with Streamlit
* Performance Visualization Dashboard

---

## 👨‍💻 Author

### Raj Kumar Gupta

B.Tech CSE (AI & ML)
Amity University Jharkhand

⭐ If you found this project useful, consider giving it a star!
