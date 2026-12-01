# 🏡 Housing Price Prediction

A machine learning project that predicts house prices using regression algorithms. The main goal of this project is to analyze housing data, understand the relationships between features and house prices, and evaluate different linear regression models.

## 📌 Project Overview

In this project, I worked with a housing dataset containing information about house prices and their features.

The project includes data preprocessing, exploratory data analysis (EDA), feature encoding, correlation analysis, model training, evaluation, and hyperparameter tuning.

## 📂 Dataset

- **Dataset:** Housing.csv
- **Number of rows:** 545
- **Number of original columns:** 13
- **Target variable:** `price`

### Features

| Feature | Description |
|---|---|
| area | House area |
| bedrooms | Number of bedrooms |
| bathrooms | Number of bathrooms |
| stories | Number of floors |
| mainroad | Main road access |
| guestroom | Guest room availability |
| basement | Basement availability |
| hotwaterheating | Hot water heating |
| airconditioning | Air conditioning |
| parking | Number of parking spaces |
| prefarea | Preferred area |
| furnishingstatus | Furnishing status |
| price | House price (target variable) |

## 🛠️ Technologies & Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Statsmodels
- Jupyter Notebook

## 🔍 Project Steps

### 1. Data Understanding and Cleaning

- Inspected the dataset using `head()`, `info()`, and `describe()`.
- Checked missing values and duplicate records.
- Examined unique values in categorical columns.
- No missing values or duplicate records were found.

### 2. Exploratory Data Analysis (EDA)

- Examined numerical feature distributions using histograms.
- Analyzed categorical variables using count plots.
- Used box plots to identify potential outliers.
- Created a correlation heatmap to understand relationships between numerical features.

### 3. Outlier Analysis

The IQR (Interquartile Range) method was used to identify potential outliers in the `price` and `area` columns.

- 15 potential outliers were identified in `price`.
- 12 potential outliers were identified in `area`.
- 25 unique records were identified across both columns.

These observations were kept in the dataset for the initial model training.

### 4. Data Preprocessing

Categorical variables were converted into numerical values using One-Hot Encoding.

`pd.get_dummies()` was used with `drop_first=True` to avoid unnecessary dummy variables.

### 5. Correlation and Multicollinearity Analysis

- A correlation heatmap was used to examine relationships between features.
- Variance Inflation Factor (VIF) was calculated to investigate multicollinearity.
- Some features showed higher VIF values, especially `bedrooms`, `bathrooms`, and `area`.

All features were retained for the initial model experiments.

### 6. Train-Test Split

The dataset was divided into training and testing sets.

- Training data: 80%
- Testing data: 20%
- Random state: 42

### 7. Model Training

The following regression models were trained and evaluated:

- Linear Regression
- Ridge Regression
- Lasso Regression
- ElasticNet Regression

StandardScaler was used with Ridge, Lasso, and ElasticNet models through Scikit-learn Pipelines.

### 8. Model Evaluation

The models were evaluated using four regression metrics:

| Metric | Description |
|---|---|
| MAE | Mean Absolute Error |
| MSE | Mean Squared Error |
| RMSE | Root Mean Squared Error |
| R² Score | Explains how much variation in house prices is explained by the model |

### 9. Hyperparameter Tuning

GridSearchCV with 5-fold cross-validation was used to find better hyperparameters for Ridge, Lasso, and ElasticNet.

The parameter search was performed using the training data.

### 10. Prediction Analysis

Finally, actual house prices were compared with predicted prices.

Error and absolute error values were calculated to examine the prediction differences.

## 📊 Model Results

The following table shows the test results of the trained models.

| Model | MAE | RMSE | R² Score |
|---|---:|---:|---:|
| Linear Regression | 855,203 | 1,179,838 | 0.6327 |
| Ridge (α=1) | 854,792 | 1,179,641 | 0.6328 |
| Lasso (α=1) | 855,203 | 1,179,838 | 0.6327 |
| ElasticNet (α=1) | 819,138 | 1,196,960 | 0.6220 |
| Optimized Ridge (α=100) | 826,009 | 1,177,204 | 0.6344 |
| Optimized Lasso | 854,996 | 1,180,041 | 0.6326 |
| Optimized ElasticNet (α=1, l1_ratio=0.9) | 839,782 | 1,175,124 | **0.6356** |
| Ridge with Log Transformation | 839,293 | 1,221,052 | 0.6066 |

## 🏆 Final Model

The optimized ElasticNet model achieved the highest R² score (0.6356) and the lowest RMSE (1,175,124) among the evaluated models.

The optimized Ridge model achieved the lowest MAE (826,009).

Based on RMSE and R², the optimized ElasticNet model was selected as the final model.

## 📝 Conclusion

In this project, I explored a housing dataset and applied different linear regression techniques to predict house prices.

The results showed that regularization methods such as Ridge and ElasticNet can provide improvements over the basic Linear Regression model.

The final ElasticNet model explained approximately **63.56% of the variance** in house prices on the test dataset.

Although the model produced useful predictions, there is still room for improvement. Further feature engineering, outlier analysis, and model optimization could help improve performance.

This project helped me gain practical experience in data preprocessing, exploratory data analysis, regression models, model evaluation, and hyperparameter tuning.

---

<p align="center">
  <b>Created as a Machine Learning Practice Project</b>
</p>
