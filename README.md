# Car Price Analysis

Cleaning and analysis of 11,097 car records (Kaggle: Car Features and MSRP).

## Key findings
- Engine HP is the strongest factor linked to price (correlation 0.66).
- Mean MSRP ($41,901) is much higher than the median ($30,600) due to luxury outliers.

## Workflow
1. `car_for_clean_1.ipynb`: cleans the raw data (duplicates, names, missing values) and saves `cars_clean.csv`.
2. `car_for_viz_d5c850.ipynb`: reads `cars_clean.csv`, builds the charts, and generates `car_dashboard.html`.

## Files
- `car_dashboard.html`: dashboard with KPIs and charts
- `cars_clean.csv`: cleaned dataset
- `car_for_clean_1.ipynb`: data cleaning notebook
- `car_for_viz_d5c850.ipynb`: visualization notebook
