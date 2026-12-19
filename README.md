# Bike Sharing Dataset — Temperature and Cycling Comfort Analysis

## Project Overview

This project analyzes the relationship between temperature conditions and daily bike rental patterns using the Bike Sharing Dataset. The analysis explores how actual temperature, feeling temperature, and weather conditions relate to average daily bike rentals.

The analysis is divided into three business cases, covering rental patterns across temperature ranges, feeling temperature ranges, and combinations of temperature and weather conditions.

## Business Objectives

### Business Case 1: Actual Temperature and Bike Rentals

**Objective:** Identify the actual temperature range associated with the highest average daily bike rentals.

### Business Case 2: Feeling Temperature and Bike Rentals

**Objective:** Examine how average daily bike rentals vary across different feeling temperature ranges.

### Business Case 3: Temperature and Weather Conditions

**Objective:** Analyze variations in average daily bike rentals across combinations of temperature ranges and weather conditions.

## Dataset

This project uses the **Bike Sharing Dataset**, specifically the `day.csv` file, which contains daily bike rental records along with weather and environmental information.

**Main Tables Used:**
- `day.csv` — Daily bike rental data, including rental counts, temperature, feeling temperature, and weather conditions.

**Data Scope:**
- Total Records: 731 daily observations
- Period: 2011–2012
- Data Granularity: Daily

## Tools & Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook
- Tableau

## Analysis Workflow

1. **Import Libraries** — Import the required Python libraries for data analysis and visualization.
2. **Data Gathering** — Load the Bike Sharing Dataset.
3. **Data Understanding** — Examine the dataset structure, columns, and data types.
4. **Data Quality Assessment** — Check for missing values, duplicate records, and data consistency.
5. **Data Cleaning** — Convert date columns and prepare the dataset for analysis.
6. **Data Preparation** — Transform temperature values, map categorical variables, and create temperature range categories.
7. **Exploratory Data Analysis (EDA)** — Analyze average daily rentals across actual temperature, feeling temperature, and weather conditions.
8. **Key Insights** — Summarize the main findings from each business case.
9. **Business Implications** — Translate the analytical findings into operational considerations.

## Key Findings

### Business Case 1: Actual Temperature and Bike Rentals

- Average daily bike rentals generally increase across higher actual temperature ranges.
- The `Hot` category records the highest average daily rentals at approximately **5,632 rentals**, followed by `Warm` at approximately **5,577 rentals**.
- The `Very Cold` category records the lowest average at approximately **1,678 rentals per day**.

### Business Case 2: Feeling Temperature and Bike Rentals

- Average daily bike rentals increase across higher feeling temperature ranges.
- The `Hot` category records the highest average at approximately **5,645 rentals per day**.
- The `Very Cold` category records the lowest average at approximately **1,593 rentals per day**.

### Business Case 3: Temperature and Weather Conditions

- Average daily rentals vary across combinations of temperature ranges and weather conditions.
- The highest average occurs under `Clear` weather and `Warm` temperature conditions, at approximately **6,092 rentals per day**.
- The lowest average occurs under `Light Rain / Snow` and `Very Cold` conditions, at approximately **1,039 rentals per day**.

## Dashboard Preview

### Interactive Dashboard

**[View the Interactive Dashboard on Tableau Public](https://public.tableau.com/app/profile/adin4572/viz/TemperatureandCyclingComfortAnalysisBikeshareDataset/TemperatureandCyclingComfortAnalysisBikeshareDataset)**

### Dashboard Screenshot

![Temperature and Cycling Comfort Analysis Dashboard](Dashboard/Temperature_and_Cycling_Comfort_Analysis_Bikeshare_Dataset.png)

## Business Implications

1. **Optimize Bike Availability Based on Temperature:** Consider increasing bike availability during warmer temperature conditions, when average daily rentals tend to be higher.
2. **Consider Both Actual and Feeling Temperature:** Use both temperature measures as supporting indicators when planning bike availability and operational capacity.
3. **Integrate Weather Conditions into Demand Planning:** Consider temperature and weather conditions together when estimating rental demand.
4. **Prepare for Less Favorable Weather Conditions:** Review operational strategies during colder and rainy conditions, where average daily rentals tend to be lower.

## Repository Structure

```text
Temperature-and-Cycling-Comfort-Analysis/
├── README.md
├── Temperature and Cycling Comfort Analysis.ipynb
└── Dashboard/
    └── Temperature_and_Cycling_Comfort_Analysis_Bikeshare_Dataset.png
```

## Conclusion

This analysis shows that average daily bike rentals vary across actual temperature, feeling temperature, and weather conditions. Warmer temperature ranges generally correspond to higher average rentals, while the combination of colder temperatures and less favorable weather conditions records lower averages.

These findings can support demand planning and operational decisions by helping identify how environmental conditions relate to bike rental patterns.

## Project Category

Data Analysis | Exploratory Data Analysis (EDA) | Business Intelligence

**Dataset:** [Bike Sharing Dataset — UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/275/bike+sharing+dataset)
