# Air Quality Index (AQI) Data Cleaning and Preprocessing using Python

## Project Overview

This project focuses on cleaning, preprocessing, and transforming a real-world Air Quality Index (AQI) dataset using Python and Pandas. The goal is to prepare raw environmental pollution data for further analysis and reporting.

## Objective

To clean inconsistent air pollution data, handle missing values, standardize features, and create structured datasets that can be used for environmental analysis and decision making.

## Tools & Technologies

* Python
* Pandas
* Jupyter Notebook

## Key Operations Performed

### Data Preparation

* Imported dataset from Excel file
* Converted Date column to datetime format
* Checked dataset structure and missing values

### Data Cleaning

* Removed extra spaces from city names
* Identified unique city values
* Handled missing values using:

  * Forward fill (city-wise)
  * Mean and Median imputation
  * Zero replacement (for specific pollutants)

### Missing Value Handling

* CO column → forward fill + median replacement
* O3, NO2, NO, PM10, PM2.5 → mean imputation
* Benzene & Toluene → median replacement
* Xylene → replaced missing values with 0

### Feature Engineering

* Created new column **NOx = NO + NO2**
* Classified AQI values into AQI_Bucket categories
* Ensured all pollutant values were non-negative

### Data Transformation

Created structured datasets for analytics:

* AQI_Factfile.csv → pollution measurements
* AQI_Location_Time.csv → location & time information
* Cleaned master dataset exported to CSV

## AQI Classification

AQI values categorized into:

* Good (0–50)
* Satisfactory (51–100)
* Moderate (101–200)
* Poor (201–300)
* Very Poor (301–400)
* Severe (401–500)

## Business / Practical Impact

* Helps environmental monitoring agencies analyze pollution levels
* Enables city-wise air quality comparison
* Supports public health decision making
* Prepares dataset for dashboarding (Power BI/Tableau)
