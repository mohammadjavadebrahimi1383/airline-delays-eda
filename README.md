# Airline Delays and Cancellations — Exploratory Data Analysis

## Project Overview

This project presents an exploratory data analysis of U.S. domestic airline flights using the **Airline Delay and Cancellation Data, 2009–2018** dataset.

The analysis focuses on understanding flight activity, delays, cancellations, airlines, airports, routes, time patterns, and major causes of delays.

## Dataset

The original dataset is available on Kaggle and contains one CSV file for each year from 2009 to 2018.

Due to the large size of the original files, the dataset is not included directly in this repository. More information is available in the [`data`](data/) folder.

## Analysis Objectives

The main objectives of this project were:

* Understand the structure and quality of the flight data
* Identify missing values and explain how they were handled
* Analyze arrival and departure delay distributions
* Examine flight counts by year and month
* Compare airlines based on delays and cancellation rates
* Identify the busiest airports and routes
* Study delay patterns by day, month, year, and departure time
* Explore relationships between numerical variables
* Analyze the main causes of airline delays

## Data Preparation

The preparation process included:

* Inspecting the dataset using descriptive summaries
* Selecting relevant flight, delay, airline, airport, and time variables
* Handling missing values based on the purpose of each analysis
* Converting date and time fields into suitable formats
* Creating derived variables for later analysis
* Combining multiple yearly flight datasets

## Exploratory Analysis

The project includes:

* Flight counts by year and month
* Arrival and departure delay distributions
* Flight distance analysis
* Top airlines by number of flights
* Top origin and destination airports
* Cancellation and diversion analysis
* Delay patterns by month, year, day of week, and time of day
* Airline delay and cancellation comparisons
* Airport and route-level comparisons
* Departure-delay versus arrival-delay analysis
* Correlation analysis of numerical variables
* Delay-cause summaries

## Tools and Libraries

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Jupyter Notebook

## Project Structure

```text
airline-delays-eda
│
├── data
│   └── README.md
│
├── notebooks
│   └── airline_delays_eda.ipynb
│
├── reports
│   └── airline_delays_eda_report.pdf
│
└── README.md
```

## Files

* [`notebooks/airline_delays_eda.ipynb`](notebooks/airline_delays_eda.ipynb): complete analysis, code, tables, and visualizations
* [`reports/airline_delays_eda_report.pdf`](reports/airline_delays_eda_report.pdf): written project report
* [`data/README.md`](data/README.md): dataset source and access information

## Conclusion

This project demonstrates a structured exploratory data analysis workflow for a large operational dataset.

It covers data understanding, data preparation, visualization, descriptive analysis, comparison of airlines and airports, investigation of time-based patterns, and interpretation of airline delay causes.

