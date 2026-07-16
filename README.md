# Aviation Accident Analysis
# Aviation Accident Safety Analysis

## Project Overview

This project analyzes aviation accident data from 1948–2023 to identify aircraft makes and models associated with lower rates of aircraft destruction and lower rates of fatal or serious passenger injuries. The analysis was performed from the perspective of an airline/aircraft insurance consultant evaluating aircraft safety performance.

## Objective

The goal of this analysis is to:

* Identify safer aircraft manufacturers for small aircraft and large passenger aircraft.
* Compare aircraft safety based on destruction rates and fatal/serious injury rates.
* Investigate additional factors that may influence accident severity.

## Dataset

The dataset contains aviation accident records collected between 1948 and 2023. The analysis was restricted to aircraft from 1983 onwards to represent aircraft that could potentially still be active, assuming a maximum aircraft lifetime of 40 years.

## Data Preparation

The data cleaning process included:

* Removing columns with very many missing values.
* Cleaning inconsistent categorical values.
* Creating safety metrics:

  * Fatal/Serious Injury Rate: fraction of passengers experiencing fatal or serious injuries.
  * Aircraft Destruction Rate: fraction of accidents resulting in total destruction.
* Separating aircraft into:

  * Small Aircraft (20 passengers or fewer)
  * Large Passenger Aircraft (more than 20 passengers)

## Analysis Performed

The project included:

* Exploratory data analysis using summary statistics and visualizations.
* Comparison of safety metrics between small and large aircraft.
* Analysis of aircraft manufacturers based on:

  * Fatal/serious injury rates.
  * Aircraft destruction rates.
* Investigation of additional factors:

  * Weather conditions.
  * Phase of flight.

## Key Findings

* Large passenger aircraft generally showed lower fatal/serious injury rates and lower destruction rates compared to small aircraft.
* Several manufacturers showed relatively favorable safety outcomes based on the selected metrics, including Bombardier, Airbus, Boeing, and Aerospatiale.
* Accident severity was also influenced by external factors such as weather conditions and flight phase.

## Limitations

* Accident records do not represent all aircraft operations or flight hours.
* Some aircraft makes/models had fewer accident records, making comparisons less reliable.
* Safety outcomes are influenced by multiple factors beyond aircraft manufacturer alone.

## Tools Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn


