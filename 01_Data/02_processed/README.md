# Processed Data

This folder contains the cleaned and transformed datasets used for exploratory data analysis and multiple linear regression.

The datasets were prepared using Python and pandas in Google Colab.

## Dataset Description

| File | Description |
|---|---|
| `facilities_clean.csv` | Cleaned correctional facility population data for the study period. |
| `population_clean.csv` | Combined Connecticut general population estimates from 2010 to 2024. |
| `incarceration_rates.csv` | Annual sentenced incarceration rates by race/ethnicity from 2017 to 2024. |
| `racial_rate_ratios.csv` | Racial incarceration rate ratios using the White population as the reference group. |
| `age_incarceration_rates_2024.csv` | Sentenced incarceration rates by age group in 2024. |
| `gender_incarceration_rates_2024.csv` | Sentenced incarceration rates by gender in 2024. |
| `regression_data.csv` | Final dataset containing 280 observations used for multiple linear regression. |

## Data Processing

The main data processing steps included:

- Converting dates and numerical columns.
- Filtering data to the study period.
- Combining population estimates.
- Creating age groups.
- Matching demographic categories across datasets.
- Calculating incarceration rates per 100,000 residents.
- Preparing the regression dataset.

## Regression Dataset

The regression dataset contains incarceration rates grouped by year, race/ethnicity, and age group.

Incarceration rate is the dependent variable. Race/ethnicity, age group, and year are the independent variables.

## Notes

The large cleaned inmate dataset is not included because of its file size. It can be recreated using the data extraction and cleaning code.

Differences in demographic classifications between the original datasets are a limitation of the analysis.
