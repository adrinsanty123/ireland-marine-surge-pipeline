# Ireland Marine Surge & Harbour Safety Pipeline

## 1. Project Overview

This project focuses on collecting, processing and analysing marine observation data from the Marine Institute Ireland. It uses coastal tide gauge observations and offshore weather buoy measurements to explore changing marine and harbour conditions.

The main objective is to transform raw marine observations into structured datasets and extract meaningful features that can support harbour safety analysis.

## 2. Data Sources

The project uses the following Marine Institute ERDDAP datasets:

- **Irish National Tide Gauge Network:** Coastal sea-level observations.
- **Irish Weather Buoy Network:** Offshore wind, wave and weather observations.
- **IMI Tide Prediction:** Astronomical tide prediction data used by the original collection pipeline.

All datasets are sourced from the Marine Institute Ireland.

## 3. Data Collection

The project uses an automated Python pipeline to retrieve marine observations through the Marine Institute ERDDAP API.

The collected tide and buoy observations are stored as daily CSV files. The original pipeline also uses an SQLite database for processed marine telemetry.

## 4. Data Exploration and Preprocessing

Data exploration was performed using Python, Pandas and Jupyter Notebook.

The preprocessing activities included:

- Inspecting dataset structure and data types.
- Checking missing values and duplicate records.
- Converting timestamps into datetime format.
- Removing tide observations with missing water-level measurements.
- Sorting observations by station and timestamp.
- Examining observation coverage and sampling intervals.

## 5. Tide Feature Engineering

The tide dataset was transformed to generate additional analytical features:

- Date, hour, day of week and month.
- Time difference between consecutive observations.
- Tide change rate in metres per hour.
- Quality flag.
- Potential tide anomaly indicator.

Potential anomalies were flagged using a project-defined tide change-rate threshold.

## 6. Buoy Feature Engineering

The buoy dataset was transformed to generate additional features:

- Date, hour, day of week and month.
- Wind speed categories.
- Wave height categories.
- Numerical wind and wave severity scores.
- Combined wind and wave severity score.
- Three-reading rolling averages for wind speed and wave height.
- Smoothed combined severity score.

The severity categories and scoring system are project-defined analytical methods.

## 7. Visualisation and Analysis

Matplotlib and Seaborn were used to visualise the transformed data.

The analysis includes:

- Tide water-level changes over time.
- Wind speed and wave height variations.
- Combined wind and wave severity distribution.

The visualisations help identify patterns and variations in the collected marine observations.

## 8. Project Outputs

The transformed datasets are saved in:

`analysis/transformed_data/`

- `tide_transformed.csv`
- `buoy_transformed.csv`

The Jupyter Notebook containing the exploration, preprocessing, feature engineering and visualisation work is:

`analysis/01_data_exploration.ipynb`

## 9. Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook
- SQLite
- Marine Institute ERDDAP API
- Git and GitHub

## 10. Project Scope

The current project focuses on data collection, preprocessing, transformation, feature engineering and analysis.

Machine learning prediction and application deployment are outside the scope of the current deliverable.

## 11. Data Attribution and Licences

Marine Institute Ireland data sources:

- Irish National Tide Gauge Network: Creative Commons Attribution 4.0 International (CC BY 4.0).
- Irish Weather Buoy Network: Creative Commons Attribution 4.0 International (CC BY 4.0).
- IMI Tide Prediction: Creative Commons Attribution 4.0 International (CC BY 4.0).