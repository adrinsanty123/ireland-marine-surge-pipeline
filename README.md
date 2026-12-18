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




## AI Assistance Declaration

### Use of Generative AI

**Student Name:** Adrin Santy

**Project Title:** Ireland Marine Surge & Harbour Safety Pipeline

ChatGPT (OpenAI) was used as an AI assistance tool during the development of this project, *Ireland Marine Surge & Harbour Safety Pipeline*.
https://chatgpt.com/c/6b243d61-fed4-83eb-8ba4-ca2e219c711b

The assistance included:

- **Project understanding:** Support in understanding the project objectives, data sources and pipeline structure.
- **Programming assistance:** Explanations and suggestions relating to Python, Pandas, NumPy and data-processing operations.
- **Data preprocessing:** Guidance on handling missing values, checking duplicates and preparing the tide and buoy datasets.
- **Feature engineering:** Suggestions and explanations for calculating tide change rates, identifying suspicious readings, creating wind and wave severity scores, and calculating rolling averages.
- **Troubleshooting:** Assistance in understanding errors, checking outputs and interpreting data-quality results.
- **Documentation:** Assistance in organising and preparing the project README.

### Student Responsibility

I was responsible for running the code, examining the outputs, reviewing the transformations and checking the resulting datasets. AI-generated suggestions were treated as assistance and were reviewed in the context of the project requirements and I takes responsibility for the final submitted code, analysis, results and documentation.

##  Contribution in Project

My main contribution to this project focused on data exploration, preprocessing, transformation and feature engineering.

The work carried out included:

1. Exploring the collected tide gauge and offshore buoy datasets.
2. Examining missing values, duplicate records and observation intervals.
3. Cleaning and preparing the datasets for analysis.
4. Creating tide-related features, including tide change rates and suspicious-reading indicators.
5. Developing wind and wave categories and numerical severity scores.
6. Calculating rolling averages to examine changes in wind speed and wave height.
7. Creating visualisations and summary statistics to interpret the transformed marine data.
8. Validating and saving the final transformed datasets.

ChatGPT was used as a supporting tool for programming guidance, explanations, troubleshooting and documentation. I ran the code, examined the outputs and reviewed the resulting transformations.

https://chatgpt.com/c/6b243d61-fed4-83eb-8ba4-ca2e219c711b