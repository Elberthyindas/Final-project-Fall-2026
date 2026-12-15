# Connecticut Sentenced Inmate Population: Demographic Patterns and Trends

## Project Information

- **Author:** Elberth Ndounou-Yindas
- **Institution:** Montgomery College
- **Course:** DATA 205
- **CRN:** 23917
- **Professor:** Mais Alraee
- **Semester:** Fall 2026

## Project Overview

This data science capstone project examines population trends and demographic disparities in Connecticut's sentenced inmate population between September 2017 and December 2024.

The project combines exploratory data analysis, demographic incarceration rates and multiple linear regression to better understand how race/ethnicity, age and time are associated with differences in sentenced incarceration rates.

## Project Objectives

- Examine changes in the sentenced inmate population over time.
- Identify demographic patterns across age, gender and race/ethnicity.
- Analyze correctional facility populations and recorded offenses.
- Calculate and compare demographic incarceration rates.
- Validate population counts using independent official datasets.
- Develop a multiple linear regression model to examine demographic disparities.

## Data Sources

| Dataset | Provider |
|---|---|
| [Sentenced Inmate Population](https://data.ct.gov/d/um73-fxm4) | Connecticut Open Data |
| [Correctional Facility Daily Population Count By Facility](https://data.ct.gov/d/n8x6-s299) | Connecticut Open Data |
| State Population Estimates, 2010–2019 | Connecticut Department of Public Health |
| State Population Estimates, 2020–2024 | Connecticut Department of Public Health |

The primary dataset contains 652,754 observations across 88 monthly snapshots. These observations represent repeated population snapshots rather than unique individuals.

Additional information is available in the [Data Sources Documentation](06_Docs/02_sources/README.md).

## Project Methodology

1. Data collection using public CSV files and an API.
2. Data cleaning, preprocessing and validation.
3. Exploratory data analysis.
4. Calculation of demographic incarceration rates.
5. Multiple linear regression.
6. Interpretation and documentation of results.

## Key Findings

- The sentenced inmate population decreased by 34.45% between September 2017 and December 2024.
- Adults aged 25–44 accounted for approximately 60% of inmate observations.
- In 2024, the estimated Black incarceration rate was 8.96 times the White incarceration rate.
- The male incarceration rate was 14.31 times the female incarceration rate in 2024.
- Adults aged 25–44 had the highest age-specific incarceration rates.
- All 88 monthly population totals matched the official facility population counts.

The findings indicate that demographic disparities persisted despite the overall decline in the sentenced inmate population.

## Selected Visualizations

### Sentenced Inmate Population Over Time

![Population Trend](03_EDA/03_images/population_trend.png)

### Racial Incarceration Rates

![Racial Incarceration Rates](03_EDA/03_images/racial_incarceration_rates.png)

## Multiple Linear Regression

A multiple linear regression model was developed to examine the relationship between demographic characteristics, time and incarceration rates.

**Dependent variable:** Incarceration rate per 100,000 residents.

**Independent variables:**

- Race/Ethnicity
- Age Group
- Years since 2017

The model was trained using data from 2017–2022 and tested using data from 2023–2024.

### Model Performance

| Metric | Training | Testing |
|---|---:|---:|
| MAE | 199.23 | 214.74 |
| RMSE | 283.18 | 253.36 |
| R² | 0.7000 | 0.5565 |

![Actual vs. Predicted Incarceration Rates](04_Models/03_images/actual_vs_predicted.png)

The model explained approximately 55.65% of the variation in the testing dataset. However, it produced 27 negative testing predictions, making it more appropriate for exploring demographic associations than for reliable forecasting.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Google Colab
- REST API
- GitHub

## Repository Structure

| Folder | Description |
|---|---|
| [01_Data](01_Data/) | Raw and processed datasets |
| [02_Ingestion](02_Ingestion/) | Data collection, cleaning and preprocessing |
| [03_EDA](03_EDA/) | Exploratory data analysis and visualizations |
| [04_Models](04_Models/) | Multiple linear regression and model evaluation |
| [05_Reports](05_Reports/) | Project planning, interim and final reports |
| [06_Docs](06_Docs/) | References and data source documentation |

## Running the Project

1. Download the required CSV files from the data folder.
2. Open the notebooks using Google Colab.
3. Run the data ingestion notebook to retrieve and prepare the data.
4. Run the exploratory data analysis notebook.
5. Load `regression_data.csv` and run the multiple linear regression notebook.

## Project Deliverables

- [Exploratory Data Analysis Notebook](03_EDA/01_notebooks/Exploratory_Data_Analysis.ipynb)
- [EDA Documentation](03_EDA/02_docs/README.md)
- [EDA Visualizations](03_EDA/03_images/)
- [Multiple Linear Regression Notebook](04_Models/01_notebooks/Multiple_Linear_Regression.ipynb)
- [Model Documentation](04_Models/02_docs/README.md)
- [Final Written Report (PDF)](05_Reports/03_final/Final_Report.pdf)
- [References and Acknowledgments](06_Docs/01_references/README.md)

## Limitations

- Monthly inmate observations do not represent unique individuals.
- Demographic classifications may differ between data sources.
- Small population groups may produce less stable incarceration rates.
- Recorded sentence-end dates do not necessarily represent actual release dates.
- The regression model does not include all social, economic or criminal justice factors that may influence incarceration rates.
- Statistical associations do not establish causation.

## Conclusion

Connecticut's sentenced inmate population declined substantially between 2017 and 2024. However, significant demographic disparities remained.

This project demonstrates how publicly available data, exploratory analysis, statistical modeling and data visualization can support a better understanding of correctional population trends and demographic disparities.

## Acknowledgments

I would like to thank Professor Mais Alraee, Pr. Saidi, Pr. Perine, Pr. Muhammad and Pr. Mohamed for their guidance and contributions to my academic development.

I also acknowledge Connecticut Open Data and the Connecticut Department of Public Health for providing the datasets used in this project.

---

Montgomery College | DATA 205 | Fall 2026
