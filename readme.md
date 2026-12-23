# Air Quality Data Analysis

## Project Overview
This project focuses on analyzing air quality data from different cities in India. The main purpose is to understand air pollution levels, identify pollution patterns, and predict PM2.5 values using machine learning.

## Dataset
The project uses the Air Quality Dataset containing daily pollution readings from different cities in India. It includes information about PM2.5, PM10, NO2, NOx, NH3, CO, SO2, O3, AQI, and other air pollutants.

## Objectives
- Load and explore the air quality dataset.
- Identify and handle missing values.
- Perform numerical analysis using NumPy.
- Calculate average PM2.5 levels for different cities.
- Identify cities with higher pollution levels.
- Visualize pollution data using charts.
- Build a Linear Regression model to predict PM2.5 levels.

## Tools and Technologies
- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Scikit-learn

## Project Tasks

### 1. Data Loading and Exploration
Loaded the dataset and examined its rows, columns, data types, and statistical summary.

### 2. Data Cleaning
Checked missing values, removed columns with more than 50% missing data, and replaced missing PM2.5 values with the median.

### 3. NumPy Analysis
Calculated the mean, maximum, and standard deviation of PM2.5 values. Also applied Boolean filtering and Min-Max Scaling.

### 4. Data Analysis
Compared average PM2.5 levels across cities and identified cities with higher pollution levels.

### 5. Data Visualization
Created four visualizations:
- Daily PM2.5 Line Chart
- Top Five Polluted Cities Bar Chart
- PM2.5 vs PM10 Scatter Plot
- PM2.5 Distribution Histogram

### 6. Machine Learning
Implemented a Linear Regression model using PM10, NO2, CO, SO2, and O3 to predict PM2.5 values. Evaluated the model using R-squared and Mean Absolute Error (MAE).

## Conclusion
This project provides an overview of air pollution patterns in different Indian cities. Data analysis and visualization help understand pollution levels, while the Linear Regression model provides an approach to predicting PM2.5 values.

