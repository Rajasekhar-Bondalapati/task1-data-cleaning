# task1-data-cleaning
Data cleaning and preprocessing of the Customer Personality Analysis dataset using Python and Pandas. Includes handling missing values, checking duplicates, cleaning text data, converting date formats, and exporting the cleaned dataset.
# Task 1: Data Cleaning and Preprocessing

## Project Overview
This project focuses on cleaning and preprocessing the Customer Personality Analysis dataset obtained from Kaggle.

## Dataset Information
- Dataset: Customer Personality Analysis
- Original file: marketing_campaign.csv
- Total records: 2,240
- Total columns: 29
- Tool used: Python (Google Colab)
- Libraries: Pandas

## Data Cleaning Steps

1. Loaded the CSV dataset using Pandas.
2. Inspected the dataset structure and data types.
3. Identified 24 missing values in the Income column.
4. Replaced missing Income values with the median (51,381.5).
5. Checked for duplicate records. No duplicates were found.
6. Removed extra spaces from text columns.
7. Standardized text capitalization.
8. Converted Dt_Customer into datetime format.
9. Checked the dataset for remaining missing values and duplicates.
10. Exported the cleaned dataset as a CSV file.

## Final Results
- Records: 2,240
- Columns: 29
- Missing Income values after cleaning: 0
- Duplicate rows: 0
- Output file: customer_personality_cleaned.csv

## Conclusion
The dataset was successfully cleaned and prepared for further analysis.
