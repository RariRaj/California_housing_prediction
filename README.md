California Housing Price Prediction
This project implements a complete Machine Learning pipeline to predict median house values in California. 
It compares five different regression algorithms and optimizes the best performer using RandomizedSearchCV.

Project Overview
The goal of this project is to predict the MedHouseVal (expressed in $100,000s) based on census data such as median income, 
housing age, and location.

Key Features
Data Cleaning: Handled missing values and removed outliers using the IQR (Interquartile Range) method.

Feature Engineering: Applied Log Transformation to skewed features and used StandardScaler for feature normalization.

Model Comparison: Evaluated five algorithms:

Linear Regression

Decision Tree

Random Forest (Winner)

Gradient Boosting

Support Vector Regression (SVR)

Optimization: Performed K-Fold Cross-Validation and Hyperparameter Tuning via RandomizedSearchCV.

Model,              MSE,    MAE,    R² Score
Random Forest,      0.237,  0.317,  0.819
Gradient Boosting,  0.307,  0.383,  0.766
SVR,                0.313,  0.375,  0.761
Decision Tree,      0.392,  0.416,  0.701
Linear Regression,  0.471,  0.496,  0.641

The Winning Model: Random Forest
The Random Forest Regressor was identified as the best-performing model with an R² of 0.819.

Why it won:
Ensemble Power: By averaging 300 individual decision trees, it reduced variance and avoided the overfitting issues seen in a single Decision Tree.

Non-Linearity: It successfully captured complex geographical patterns (Latitude/Longitude) that Linear Regression missed.

Robustness: Even with outliers in the data, the bagging process ensured stable predictions.

Optimized Hyperparameters:
n_estimators: 300

max_depth: 20

max_features: None (Used all features for each split)

min_samples_split: 2