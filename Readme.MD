# 🏠 Boston Housing Price Prediction Using Machine Learning

## Project Overview

This project develops a machine learning regression system to predict house prices using the Boston Housing dataset.

The objective is to analyze housing-related features and train multiple regression algorithms to determine which model provides the most accurate predictions.

The target variable is:

**MEDV** — Median value of owner-occupied homes (in $1000s)

---

# Dataset Description

The dataset contains:

- **506 observations**
- **13 input features**
- **1 target variable**

## Input Features

| Feature | Description |
|---|---|
| CRIM | Crime rate per capita by town |
| ZN | Residential land zoning proportion |
| INDUS | Non-retail business land proportion |
| CHAS | Charles River dummy variable |
| NOX | Nitric oxide concentration |
| RM | Average number of rooms per dwelling |
| AGE | Age of owner-occupied homes |
| DIS | Distance to employment centers |
| RAD | Highway accessibility index |
| TAX | Property tax rate |
| PTRATIO | Pupil-teacher ratio |
| B | Population-related index |
| LSTAT | Percentage of lower-status population |

## Target Variable

| Column | Description |
|---|---|
| MEDV | Median house value |

---

# Machine Learning Workflow

## 1. Data Preparation

The dataset was prepared by:

- Separating features and target variable:

```python
X = df.drop(columns="MEDV")
y = df["MEDV"]
```

- Splitting the dataset into training and testing sets:

```python
train_test_split(
    test_size=0.2,
    random_state=42
)
```

- Applying feature scaling using:

```
StandardScaler
```

---

# 2. Exploratory Analysis

Principal Component Analysis (PCA) was applied to reduce the feature space into two dimensions.

Purpose:

- Visualize the distribution of housing patterns
- Understand feature relationships
- Observe how different MEDV values are distributed

---

# 3. Models Implemented

The following regression algorithms were trained and compared:

- Linear Regression
- Random Forest Regressor
- Support Vector Regression (SVR)
- K-Nearest Neighbors Regression
- Decision Tree Regression
- XGBoost Regression

---

# Model Evaluation Metrics

The models were evaluated using:

## Mean Squared Error (MSE)

Measures the average squared difference between actual and predicted prices.

Lower values indicate better performance.

---

## Root Mean Squared Error (RMSE)

Measures prediction error in the same unit as the target.

Lower RMSE means predictions are closer to actual values.

---

## Mean Absolute Error (MAE)

Represents the average absolute prediction error.

---

## R² Score

Shows how much variation in house prices is explained by the model.

Higher values indicate better prediction ability.

---

## Cross Validation Score

A 5-fold cross-validation was performed to measure model stability and generalization.

---

# Model Performance Comparison

| Model | MSE | RMSE | CV R² | Test R² | MAE |
|---|---:|---:|---:|---:|---:|
| Linear Regression | 24.29 | 4.93 | 0.72 | 0.67 | 3.19 |
| Random Forest | 7.91 | 2.81 | 0.83 | 0.89 | 2.04 |
| Support Vector Machine | 11.89 | 3.45 | 0.89 | 0.84 | 2.07 |
| KNN | 20.61 | 4.54 | 0.74 | 0.72 | 2.59 |
| Decision Tree | 10.42 | 3.23 | 0.67 | 0.86 | 2.39 |
| XGBoost | 6.91 | 2.63 | 0.83 | 0.91 | 1.89 |

---

# Best Performing Model

## XGBoost Regressor

The XGBoost model achieved the best overall performance.

Performance:

| Metric | Score |
|---|---:|
| R² Score | 0.91 |
| RMSE | 2.63 |
| MAE | 1.89 |
| Cross Validation R² | 0.83 |

The model explains approximately **91% of the variation in house prices**, showing strong predictive ability.

---

# Prediction Example

The trained model was tested on unseen housing data.

### Actual Values

```
23.6
32.4
13.6
22.8
16.1
20.0
```

### Predicted Values

```
24.3
30.5
18.0
23.0
17.1
22.2
```

The predicted values are close to the actual values, demonstrating good model generalization.

---

# New House Prediction Example

A new house with the following features:

```
CRIM: 0.03
ZN: 0.0
INDUS: 6.5
CHAS: 0
NOX: 0.45
RM: 6.5
AGE: 60
DIS: 4.5
RAD: 5
TAX: 250
PTRATIO: 18
B: 390
LSTAT: 6
```

Prediction:

```
Predicted MEDV: 21.82
```

This means the estimated house value is:

```
$21,820
```

---

# Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- XGBoost
- Matplotlib
- Seaborn

---

# Conclusion

This project demonstrates how machine learning regression algorithms can be used for housing price prediction.

After comparing multiple models, **XGBoost Regression achieved the best performance**, providing the highest R² score and lowest prediction errors.

The final model can estimate house prices based on property characteristics and socioeconomic factors.