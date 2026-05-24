# Student Pass/Fail Prediction 🎓

A Machine Learning project that predicts whether a student will **Pass or Fail** based on academic performance factors such as attendance, homework completion, midterm score, and study hours.

---

# 📌 Project Overview

This project uses a Classification Machine Learning model to predict student performance.

The model analyzes:

- Attendance Percentage
- Homework Percentage
- Midterm Score
- Study Hours Per Week

and predicts:

- **Pass (1)**
- **Fail (0)**

---

# 🚀 Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib

---

# 📂 Dataset Features

| Feature | Description |
|---|---|
| attendance_pct | Student attendance percentage |
| homework_pct | Homework completion percentage |
| midterm_score | Midterm exam score |
| study_hours_per_week | Weekly study hours |
| pass | Target variable (0 = Fail, 1 = Pass) |

---

# 📊 Exploratory Data Analysis

The following visualizations were performed:

- Heatmap
- Pairplot
- Boxplot
- Countplot
- Scatterplot

These helped understand:

- Feature correlation
- Data distribution
- Relationship between variables

---

# 🤖 Machine Learning Model

The following algorithm was used:

- K-Nearest Neighbors (KNN)

Model training included:

- Train-Test Split
- Hyperparameter tuning using GridSearchCV
- Accuracy evaluation
- ROC-AUC Score evaluation

---

# 📈 Model Performance

| Metric | Score |
|---|---|
| Accuracy Score | 1.0 |
| ROC-AUC Score | Excellent |

> Note: Very high accuracy may indicate highly correlated or simplified dataset patterns.

---

# 👨‍💻 Author

Subrat Sahoo