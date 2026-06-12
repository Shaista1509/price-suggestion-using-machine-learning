# Price Suggestion using Machine Learning

## Project Overview

This project develops a machine learning-based price prediction system using the Mercari Price Suggestion Challenge dataset. The objective is to estimate the selling price of products from structured marketplace information such as brand, category, item condition, shipping details, and other engineered features.

A LightGBM regression model was trained and evaluated using cross-validation. The project includes data preprocessing, feature engineering, model training, performance evaluation, and feature importance analysis to understand the factors influencing product prices.

## Dataset
Mercari Price Suggestion Challenge Dataset

Features include:
- Brand name
- Category
- Item condition
- Shipping
- Numerical features

## Machine Learning Model
- LightGBM Regressor
## Machine Learning Approach
- Data preprocessing and cleaning
- Feature engineering
- Categorical feature encoding
- LightGBM Regressor
- 5-Fold Cross-Validation
- Feature Importance Analysis
## Evaluation
Cross-validation was used to evaluate model performance.

Metrics:
- MAE (Mean Absolute Error)
- SMAPE (Symmetric Mean Absolute Percentage Error)

## Feature Importance
The project includes feature importance analysis to identify the most influential variables.

## Project Structure

```text
price-suggestion-using-machine-learning/
├── price-suggestion-using-machine-learning.ipynb
├── README.md
├── requirements.txt
└── output/
```

## Results

The LightGBM model achieved competitive performance on the Mercari Price Suggestion dataset. Cross-validation was used to evaluate model robustness and reduce overfitting.

Feature importance analysis showed that item condition, shipping information, brand name, and product category were among the most influential predictors of product price.

## Future Improvements

- Hyperparameter optimization
- Ensemble learning approaches
- Advanced feature engineering
- Deep learning-based price prediction models

## Author

**Shaista Khanam**

Machine Learning Engineer | AI Researcher

GitHub: https://github.com/Shaista1509
