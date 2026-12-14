# Data Ingestion and Cleaning

## Purpose

The purpose of this step is to collect, clean, and prepare the datasets used to study demographic disparities in Connecticut's sentenced inmate population from 2017 to 2024.

## Data Collection

Four datasets were used in this project:

- Connecticut Sentenced Inmate Population (API).
- Correctional Facility Daily Population Count (CSV).
- Connecticut Population Estimates 2010–2019 (CSV).
- Connecticut Population Estimates 2020–2024 (CSV).

The inmate dataset was collected through the Connecticut Open Data API using 88 monthly snapshots from September 2017 to December 2024. Three unavailable first-of-month dates were replaced with nearby available dates.

## Data Cleaning

The main cleaning steps included:

- Converting date columns to datetime format.
- Converting numerical columns to the correct data types.
- Checking for missing values and duplicate records.
- Renaming facility dataset columns.
- Filtering facility data to the study period.
- Combining the two general population datasets.
- Checking data consistency and validity.

Identical inmate records were retained because individual identifiers were not collected, making it impossible to determine whether they represented the same person.

## Dataset Summary

| Dataset | Number of records |
|---|---:|
| Sentenced inmate observations | 652,754 |
| Cleaned facility data | 41,912 |
| Combined population estimates | 30,960 |

## Tools Used

- Python
- Pandas
- Requests
- Google Colab

## Notebook

The data collection and cleaning code is available in [Data_Ingestion.ipynb](../01_notebooks/Data_Ingestion.ipynb).

To reproduce the process, upload the three original CSV files to Google
