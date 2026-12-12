Project Overview: Boston House Price Prediction
This project focuses on predicting house prices (MEDV) using the classic Boston Housing Dataset.

Key Steps Performed:
Data Loading & Exploration: Imported the dataset, checked for missing values, and generated visualizations (heatmaps, pairplots, and distribution plots) to understand the relationships between the features.
Feature Analysis (Skewness): Evaluated structural skewness across all features using histograms and boxplots.
Data Transformation: Applied a logarithmic transformation (np.log1p) to highly skewed features (e.g., crim, zn, dis) to make the data distributions closer to normal.
Model Development: Trained and evaluated a Linear Regression model before and after applying the logarithmic transformations to assess how reducing skewness impacts prediction accuracy ($R^2$$R^2$ Score and RMSE).

a shorter versio
Boston House Price Prediction
This project predicts Boston house prices (MEDV) using Linear Regression.

EDA & Skewness Check: Explored features with visualizations and identified highly skewed distributions (e.g., crim, zn, dis).
Log Transformation: Applied np.log1p to highly skewed features to normalize their distribution.
Evaluation: Evaluated model performance before and after transformations to observe improvements in prediction accuracy (R^2 Score and RMSE).
