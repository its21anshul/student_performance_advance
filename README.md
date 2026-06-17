# 📚 Student Performance Prediction

## Overview

This project uses **Linear Regression** to predict students' final exam scores based on their weekly study hours. The model is built using Python and Scikit-learn and includes data analysis, model training, evaluation, and visualization.

## Technologies Used

* Python
* Pandas
* NumPy
* Scikit-learn
* Matplotlib

## Dataset

The dataset contains:

* **Study_Hours_per_Week** – Number of hours a student studies weekly
* **Final_Score** – Student's final exam score

## Features

* Data loading and preprocessing
* Linear Regression model training
* Score prediction based on study hours
* Model evaluation using MAE, MSE, RMSE, and R² Score
* Histogram visualization of exam scores
* Scatter plot with regression line

## Example Prediction

```python
new_hours = 9
predicted_score = model.predict([[new_hours]])
```

## Author

**Anshul Yadav**
Aspiring Data Scientist | Machine Learning Engineer
