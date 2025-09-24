# Air-Quality-Data-Analysis-Pipeline---Dashboard
This project shows the implementation of a comprehensive data pipeline for air quality analysis using Python, Pandas, PySpark and SparkSQL. The pipeline processes raw air quality data, performs preprocessing and prepares it for analytical insights.

## Objectives
Set up a distributed data processing environment using PySpark

Preprocess and clean air quality data

Perform exploratory data analysis (EDA)

Create an efficient data storage system using Parquet format

Establish a foundation for further data analysis and visualization

## Dataset
The project uses an air quality dataset (Airquality.csv) containing:

Temporal features: Date, Month, Year, Days, Holidays_Count

Pollutant measurements: PM2.5, PM10, NO2, SO2, CO, Ozone

Air Quality Index (AQI)

12 columns total with 1,461 records

## Technical Stack
Python 3 - Core programming language

PySpark - Distributed data processing

SparkSQL - SQL-like operations on distributed data

Pandas - Data manipulation and preprocessing

NumPy - Numerical computations

Matplotlib & Seaborn - Data visualization

## Project Structure
text
├── MAIN_DAT.ipynb          # Main Jupyter notebook with pipeline implementation
├── Airquality.csv          # Raw dataset (input)
├── Airquality_processed/   # Processed data in Parquet format (output)
└── README.md              # Project documentation

## Key Components
### 1. Environment Setup
Creates Spark session for distributed processing

Configures file paths and constants

Defines column mappings and WHO pollutant thresholds

### 2. Data Preprocessing
Loads raw CSV data using Pandas

Handles missing values and data inconsistencies

Renames columns for consistency

Creates data visualizations using pairplots

### 3. PySpark Integration
Sets up Spark configuration

Prepares for distributed processing of large datasets

Implements efficient data storage using Parquet format

### 4. Data Analysis Foundation
Statistical summaries of pollutants

Correlation analysis between pollutants and AQI

WHO threshold comparisons for air quality assessment

## Getting Started
Prerequisites
Python 3.x

Jupyter Notebook

PySpark

Pandas, NumPy, Matplotlib, Seaborn

Installation
bash
pip install pyspark pandas numpy matplotlib seaborn
Usage
Clone the repository

Ensure Airquality.csv is in the project directory

Open and run MAIN_DAT.ipynb in Jupyter Notebook

### The pipeline will:

Set up Spark session

Load and preprocess data

Generate visualizations

Save processed data in Parquet format

## Key Features
### Data Quality
Handles missing values appropriately

Normalizes column names for consistency

Provides comprehensive data profiling

### Visualization
Scatter matrix for pollutant relationships

Distribution analysis using KDE plots

Correlation analysis between variables

### Scalability
PySpark implementation supports large-scale data processing

Parquet format enables efficient storage and querying

## Analytical Insights
The pipeline prepares data for answering critical questions:

Pollutant concentration trends over time

Correlation between different pollutants

AQI patterns and extreme values

Compliance with WHO air quality guidelines

## Expected Outputs
Cleaned and processed dataset in Parquet format

Statistical summaries of all variables

Visualization of relationships between pollutants

Foundation for predictive modeling and trend analysis

## Future Enhancements
Real-time data streaming capabilities

Machine learning models for AQI prediction

Dashboard development for interactive visualization

Integration with additional data sources

Automated reporting and alerting systems


## License
This project is intended for educational and analytical purposes.
