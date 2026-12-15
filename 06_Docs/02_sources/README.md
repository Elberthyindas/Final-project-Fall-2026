# Data Sources

## Overview

This project uses four publicly available datasets from Connecticut Open Data and the Connecticut Department of Public Health to analyze sentenced inmate population trends and demographic disparities between 2017 and 2024.

## Dataset Summary

| Dataset | Provider | Format |
|---|---|---|
| Sentenced Inmate Population | Connecticut Open Data | JSON/API |
| Correctional Facility Daily Population Count By Facility | Connecticut Open Data | CSV |
| State Population Estimates, 2010–2019 | Connecticut Department of Public Health | CSV |
| State Population Estimates, 2020–2024 | Connecticut Department of Public Health | CSV |

## Dataset 1: Sentenced Inmate Population

**Provider:** Connecticut Open Data / Connecticut Department of Correction

**Dataset ID:** um73-fxm4

**Source:** [Sentenced Inmate Population](https://data.ct.gov/d/um73-fxm4)

**API:** https://data.ct.gov/resource/um73-fxm4.json

**Study period:** September 2017 – December 2024

**Sample size:** 652,754 observations

**Number of monthly snapshots:** 88

**Number of original columns:** 11

### Description

This is the primary dataset used in the project. It contains point-in-time records describing Connecticut's sentenced inmate population.

### Main Variables

- Snapshot date
- Latest admission date
- Race/ethnicity
- Gender
- Age
- Recorded offense
- Correctional facility
- Sentence-end date
- Sentence length

### Purpose

This dataset is used to analyze population trends, demographic distributions, offenses, facility characteristics and recorded sentence-end dates.

### Collection Method

The data was retrieved using the Connecticut Open Data API. Monthly snapshots were selected to reduce the amount of data while maintaining consistent coverage throughout the study period.

Three unavailable first-of-month dates were replaced with nearby available dates.

### Limitations

- Monthly observations do not represent unique individuals.
- Individuals may appear in multiple snapshots.
- Recorded sentence-end dates do not necessarily represent actual release dates.
- Race and ethnicity are not provided as separate variables.

## Dataset 2: Correctional Facility Daily Population Count By Facility

**Provider:** Connecticut Open Data / Connecticut Department of Correction

**Dataset ID:** n8x6-s299

**Source:** [Correctional Facility Daily Population Count By Facility](https://data.ct.gov/d/n8x6-s299)

**Original file:** `Correctional_Facility_Daily_Population_Count_By_Facility_20261117.csv`

**Original observations:** 265,770

**Study-period observations:** 41,912

**Number of columns:** 5

**Number of reported facility labels:** 23

### Description

This dataset contains official daily population counts for Connecticut correctional facilities.

### Main Variables

- Date
- Facility name
- Accused/other status count
- Sentenced status count
- Total facility population count

### Purpose

The dataset is used to identify facilities with the largest average sentenced populations and validate statewide inmate population counts against the primary dataset.

### Limitations

- Facility reporting periods may differ.
- Facility names may change over time.
- Facility-level counts do not provide individual demographic information.

## Dataset 3: State Population Estimates, 2010–2019

**Provider:** Connecticut Department of Public Health

**File name:** `a1sr6h_state_pcen1019.csv`

**Coverage:** 2010–2019

**Source:** [Annual State and County Population Estimates](https://portal.ct.gov/DPH/Health-Information-Systems--Reporting/Population/Annual-State-County-Population-Estimates)

### Description

This dataset provides Connecticut resident population estimates by demographic characteristics, including age, sex, race and Hispanic origin.

### Purpose

The population estimates for 2017–2019 provide the denominators used to calculate demographic incarceration rates during the first part of the study period.

## Dataset 4: State Population Estimates, 2020–2024

**Provider:** Connecticut Department of Public Health

**File name:** `a1sr6h_state_pcen2024.csv`

**Coverage:** 2020–2024

**Source:** [Annual State and County Population Estimates](https://portal.ct.gov/DPH/Health-Information-Systems--Reporting/Population/Annual-State-County-Population-Estimates)

### Description

This dataset provides more recent Connecticut resident population estimates using demographic characteristics similar to the previous population dataset.

### Purpose

The population estimates for 2020–2024 provide the denominators used to calculate demographic incarceration rates during the remaining study period.

## Combined Population Estimates

Datasets 3 and 4 were combined using their shared columns.

| Characteristic | Value |
|---|---|
| Combined observations | 30,960 |
| Shared columns | 20 |
| Original coverage | 2010–2024 |
| Analytical coverage | 2017–2024 |

### Main Variables

- YEAR
- AGE
- SEX
- RACE6
- RACE6_LABEL
- HISP2
- HISP2_LABEL
- POP

### Limitations

- Population estimates may differ from actual population counts.
- Demographic classifications may differ from those used in the inmate dataset.
- Small population groups may produce less stable incarceration rates.
- The two population datasets represent different estimate vintages.

## Incarceration Rate Calculation

Incarceration rates were calculated using the following formula:

**Incarceration Rate = (Average Monthly Sentenced Inmate Population / General Resident Population) × 100,000**

This calculation allows demographic groups of different population sizes to be compared more meaningfully than using raw inmate counts alone.

## Data Validation

The statewide sentenced inmate counts were compared with the official correctional facility population counts on all 88 selected snapshot dates.

All 88 snapshot totals matched.

## Data Storage

- [Raw Data](../../01_Data/01_raw/)
- [Processed Data](../../01_Data/02_processed/)
- [Data Ingestion](../../02_Ingestion/)
- [Exploratory Data Analysis](../../03_EDA/)
- [Multiple Linear Regression](../../04_Models/)

The primary inmate dataset is retrieved through the API rather than stored as a large raw file in the repository.

## Responsible Data Use

This project uses public data for educational and research purposes. The analysis focuses on population-level patterns and demographic disparities rather than identifying individuals or predicting individual behavior.

The findings describe statistical patterns and associations and should not be interpreted as evidence of causation.
