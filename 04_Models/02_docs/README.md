# Multiple Linear Regression

## Purpose

The purpose of this model is to examine how race/ethnicity, age group, and year are associated with differences in sentenced incarceration rates in Connecticut between 2017 and 2024.

The model builds on the findings from the exploratory data analysis (EDA) to better understand demographic disparities.

## Dataset

The model uses the processed dataset [regression_data.csv](../../01_Data/02_processed/regression_data.csv).

The dataset contains 280 observations representing combinations of year, race/ethnicity, and age group.

Incarceration rates are calculated per 100,000 residents.

## Model Selection

Multiple Linear Regression was selected because it allows multiple independent variables to be analyzed simultaneously while providing interpretable coefficients.

### Dependent Variable

- Incarceration rate per 100,000 residents.

### Independent Variables

- Race/Ethnicity
- Age Group
- Years since 2017

Race/ethnicity and age group were converted into numerical variables using one-hot encoding.

The reference categories are White and age group 25–34.

## Training and Testing

The dataset was divided chronologically to evaluate the model using more recent observations.

| Dataset | Period | Observations |
|---|---|---:|
| Training | 2017–2022 | 210 |
| Testing | 2023–2024 | 70 |
| Total | 2017–2024 | 280 |

The model was trained using the LinearRegression function from Scikit-learn.

## Model Evaluation

The model was evaluated using Mean Absolute Error (MAE), Root Mean Squared Error (RMSE), and the coefficient of determination (R²).

| Metric | Training | Testing |
|---|---:|---:|
| MAE | 199.23 | 214.74 |
| RMSE | 283.18 | 253.36 |
| R² | 0.7000 | 0.5565 |

The model explained approximately 70% of the variation in incarceration rates in the training dataset and 55.65% in the testing dataset.

## Key Findings

- Race/ethnicity and age group were associated with differences in incarceration rates.
- The Black demographic group had the largest positive racial regression coefficient relative to the White reference group.
- The 25–34 age group had the highest estimated rate among the age groups, holding the other predictors constant.
- The negative year coefficient indicated a general decline in estimated incarceration rates over time.
- Demographic disparities remained despite the overall decline in the sentenced inmate population.

## Visualization

The actual versus predicted incarceration rates graph compares the observed rates with the rates estimated by the model.

![Actual vs. Predicted Incarceration Rates](../03_images/actual_vs_predicted.png)

## Limitations

- The model assumes linear and additive relationships between the variables.
- The model produced 27 negative predictions out of 70 testing observations.
- Small demographic population groups may have less stable incarceration rates.
- Differences in racial and ethnic classifications may affect the results.
- Socioeconomic and criminal justice system factors were not included in the model.
- The model identifies associations but does not establish causation.

The model is more appropriate for exploring demographic disparities than for reliable forecasting or individual risk assessment.

## Tools Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Google Colab

## Notebook

The complete implementation is available in [Multiple_Linear_Regression.ipynb](../01_notebooks/Multiple_Linear_Regression.ipynb).

## Conclusion

The multiple linear regression model provides additional insight into demographic disparities in Connecticut's sentenced inmate population.

Although the model has limitations, it demonstrates how demographic characteristics and time are associated with differences in incarceration rates. These findings provide a foundation for further research into incarceration disparities.
