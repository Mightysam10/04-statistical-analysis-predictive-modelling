# Project 4: Statistical Analysis and Predictive Modelling

## Project Overview

This project explores the Diabetes dataset using Python, statistical analysis and predictive modelling. The objective is to investigate relationships between patient features and disease progression, perform statistical tests, and develop regression models using Scikit-learn.

## Tools and Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Statsmodels

## Project Objectives

- Explore and understand the Diabetes dataset.
- Perform exploratory data analysis and correlation analysis.
- Conduct statistical tests and regression analysis.
- Examine heteroscedasticity and multicollinearity.
- Apply HC3 heteroscedasticity-robust standard errors.
- Build and evaluate predictive regression models.
- Compare original and reduced multiple linear regression models.

## Statistical Analysis

Multiple linear regression was used to examine the relationship between patient characteristics and disease progression.

The analysis identified evidence of heteroscedasticity through the Breusch–Pagan test. HC3 robust standard errors were subsequently applied to improve the reliability of statistical inference.

Variance Inflation Factor (VIF) analysis identified multicollinearity among several predictors. A reduced predictor set was developed, bringing all retained predictors' VIF values below 3.3.

## Predictive Modelling

Two regression algorithms were evaluated using the test dataset:

| Model | MAE | RMSE | R-squared |
|---|---:|---:|---:|
| Multiple Linear Regression | 42.79 | 53.85 | 0.4526 |
| Random Forest Regression | 44.09 | 54.35 | 0.4425 |
Multiple Linear Regression performed slightly better than Random Forest Regression across all three evaluation metrics.

### Reduced Regression Model

The reduced multiple linear regression model was evaluated to assess the effect of reducing multicollinearity.

- R-squared: 0.4498
- MAE: 43.62
- RMSE: 53.99
- All retained predictors had VIF values below 3.3.

The reduced model improved multicollinearity diagnostics, although its predictive performance was marginally weaker than the original model.

## Key Findings

- The original Multiple Linear Regression model performed slightly better than the Random Forest model.
- The Breusch–Pagan test identified evidence of heteroscedasticity.
- HC3 robust standard errors were applied for statistical inference.
- The reduced model substantially improved multicollinearity diagnostics.
- The analysis demonstrated the practical application of statistical testing, regression modelling and model evaluation.

## Conclusion

This project demonstrates the application of exploratory data analysis, statistical testing, multiple linear regression, Random Forest modelling, model evaluation, residual diagnostics and robust statistical inference.

Multiple Linear Regression was the better-performing predictive model in this experiment, although both models showed moderate predictive performance.

Further improvements could explore alternative algorithms, feature engineering and hyperparameter tuning.

## Author

Samuel Udefi