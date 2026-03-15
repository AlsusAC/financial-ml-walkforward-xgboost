# Financial ML – XGBoost Walk-Forward Validation

This project implements a machine learning pipeline to explore the predictive power of technical indicators in financial markets.

The workflow includes:

- Feature engineering from technical indicators
- Multicollinearity filtering
- Feature selection using Mutual Information
- Hyperparameter optimization using GridSearchCV
- Walk-Forward validation with rolling training windows
- Out-of-sample evaluation on 2019 data

## Model

The model used is **XGBoost Classifier**, selected for its ability to capture nonlinear relationships and interactions between variables.

## Methodology

Key methodological components:

- Correlation filtering to remove redundant features
- Mutual Information ranking for feature selection
- Hyperparameter optimization with GridSearchCV
- Walk-Forward validation using a rolling 3-year training window

## Results

Out-of-sample evaluation shows that the predictive signal is weak and unstable, which is consistent with the challenges of financial prediction problems.

The project emphasizes **methodological rigor and realistic evaluation rather than performance overfitting**.

## Author

Jesús  
Master in Artificial Intelligence Applied to Finance