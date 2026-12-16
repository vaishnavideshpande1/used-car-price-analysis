# What Drives the Price of a Car?

## Project Overview

This project analyzes a dataset of approximately 426,000 used-car listings to identify the vehicle characteristics associated with listing prices and develop regression models to estimate used-car prices.

The analysis follows the CRISP-DM framework, covering business understanding, data understanding, data preparation, modeling, evaluation, and deployment.

## Key Findings

- Used-car listing prices are strongly right-skewed, with extreme values affecting the mean.
- Vehicle manufacturer, year, condition, fuel type, and odometer reading provide useful information for estimating listing prices.
- Newer vehicles generally have higher listing prices, while higher mileage is associated with lower listing prices.
- Manufacturer and vehicle specifications contribute to differences in predicted prices.

## Model Performance

Three regression models were evaluated: Linear Regression, Ridge Regression, and Lasso Regression.

Lasso achieved marginally better test-set performance, while Ridge performed almost identically.

Ridge Regression was selected as the final model because its hyperparameter tuning used the full training dataset with three-fold cross-validation.

Final Ridge model results:

- MAE: 6,544.36
- RMSE: 9,708.34
- R²: 0.562

## Business Recommendations

- Consider manufacturer differences when evaluating inventory.
- Account for vehicle age and mileage when setting listing prices.
- Consider vehicle specifications and title status.
- Evaluate local market conditions and comparable listings.
- Use model predictions as a pricing reference rather than a replacement for dealership judgment.

## Limitations and Future Improvements

The dataset contains advertised listing prices rather than confirmed transaction prices. Missing information and excluded features may also limit predictive accuracy.

Future improvements could include vehicle model, accident history, more detailed condition information, and local market demand.

## Notebook

See [`prompt_II.ipynb`](prompt_II.ipynb) for the complete analysis, visualizations, model development, evaluation, and recommendations.
