# Module-End-Assignment-1-Excel
# Healthcare Data Analysis and Insights

Excel project on healthcare data: cleaning, transformation, analysis and dashboard.

## Dataset
- Customer Names
- Medical Examinations
- Hospitalization Details

## What I Did

**1. Data Cleaning**
- Counted missing values (`?`) in each column
- Filled `month` with Sep and `year` with the rounded average
- Filled `smoker`, `Hospital tier`, `City tier` with the most frequent value
- Filled missing `State ID` with Unknown

**2. Data Transformation**
- Split names into Title, First Name, Last Name
- Converted `NumberOfMajorSurgeries` to numbers
- Fixed inconsistencies in `Heart Issues` and `smoker`
- Added `Weight Status` (from BMI) and `Diabetes Status` (from HbA1C)
- Merged year, month, date into `Date of Birth` (DD-MMM-YYYY)
- Calculated `Age` as of 8 June 2023
- Formatted `charges` as $ currency

**3. Analysis**
- Combined all tables into the `Healthcare` sheet using VLOOKUP
- Donut charts: cancer history by smoker, surgeries and HbA1C by transplant
- Column/bar charts: charges by weight and diabetes status, charges by hospital tier and state
- Scatter plots: age vs BMI, HbA1C and charges

**4. Dashboard**
- Interactive dashboard with slicers for Weight Status and Diabetes Status

## Tools
Microsoft Excel (VLOOKUP, IF, COUNTIF, Pivot Tables, Charts, Slicers)

## Author
Adhithya A M
