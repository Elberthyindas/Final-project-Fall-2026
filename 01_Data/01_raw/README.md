# Raw Data

This folder contains the original datasets used in the Connecticut Sentenced Inmate Population capstone project.

## Data Sources

| Dataset | Source | Format |
|---|---|---|
| Sentenced Inmate Population | Connecticut Open Data | API |
| Correctional Facility Daily Population Count | Connecticut Open Data | CSV |
| Population Estimates 2010–2019 | Connecticut Department of Public Health | CSV |
| Population Estimates 2020–2024 | Connecticut Department of Public Health | CSV |

## API Dataset

The sentenced inmate population dataset was collected using the Connecticut Open Data API.

- Dataset: https://data.ct.gov/d/um73-fxm4
- API endpoint: https://data.ct.gov/resource/um73-fxm4.json
- Study period: September 2017 – December 2024
- Monthly snapshots: 88
- Total observations: 652,754

The extracted CSV file is not included in this repository because of its large file size.

The Python code used to retrieve the API data will be provided in the `02_Ingestion` folder.

## Notes

The raw datasets are preserved before data cleaning and transformation. Processed datasets are stored in the `02_processed` folder.
