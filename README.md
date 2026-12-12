# Titanic Dataset – Data Exploration and Visualization

## Project Overview
This project explores the Titanic dataset using Python. The objective is to understand passenger information, identify missing values, examine statistical summaries, and discover patterns through data visualization.

## Tools and Libraries Used
- Python
- Google Colab
- Pandas
- Matplotlib
- Seaborn

## Dataset Information
- Total records: 891
- Total columns: 15
- Dataset: Titanic passenger dataset

## Data Exploration
The dataset was explored using Pandas functions such as:
- `head()` – Displays the first five rows.
- `shape` – Displays the number of rows and columns.
- `dtypes` – Displays column data types.
- `isnull().sum()` – Identifies missing values.
- `describe()` – Provides statistical summaries.
- `info()` – Displays dataset information.

## Visualizations
Four visualizations were created:
1. Histogram – Distribution of passenger ages.
2. Bar Chart – Passenger survival count.
3. Boxplot – Ticket fares by passenger class.
4. Heatmap – Correlation between numerical variables.

## Key Findings
- 549 passengers did not survive, while 342 survived.
- The dataset contains missing values, particularly in the age and deck columns.
- First Class passengers generally paid higher fares.
- Passenger class showed a negative correlation with survival.

## Google Colab Notebook
[Open the Titanic Dataset Exploration Notebook](https://colab.research.google.com/drive/1GZkVH0AOji5l5gLBehH_fqcQQMPDodWG?usp=sharing)

## Conclusion
This project provided practical experience in loading, exploring, analyzing, and visualizing a dataset using Python libraries.
