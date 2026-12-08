# Excel Data Cleaning and Formatting

## Project Overview
This project focuses on cleaning, organizing, and formatting a product dataset using Microsoft Excel. Various Excel functions and tools were used to improve data quality, maintain consistency, and make the dataset easier to analyze.

## Tasks Completed

### 1. Handling Missing Values
- Identified missing values in the **Price** column.
- Used the **Median method** to handle missing price values.
- Calculated the median price as **130**.
- Considered suitable strategies for handling missing product categories.

### 2. Correcting Inconsistent Data
- Identified inconsistent text formats in the **Product Name** column.
- Identified and corrected spelling mistakes and inconsistencies in the **Category** column.
- Used **Find and Replace (Ctrl + H)** to standardize the data.

### 3. Removing Duplicates
- Identified duplicate rows based on all columns.
- Removed **3 duplicate rows** from the dataset.

### 4. Splitting and Merging Data
- Split the **Product ID** column into:
  - Manufacturing Date
  - Country Code – using the RIGHT() function.
- Used **Text to Columns** to separate the data.
- Merged **Brand Name** and **Product Name** into a new column named **Product Brand** using the CONCATENATE function.
- Removed the original columns after merging.

### 5. Number Formatting
- Applied **Currency Format** to the Price column.
- Changed the Manufacturing Date display format to **DD-MM-YYYY**.

### 6. Conditional Formatting
- Applied **Data Bars** to the Price column for visual comparison.
- Highlighted cells containing **Electronics** in the Category column using custom conditional formatting.


## Outcome
Successfully performed data cleaning, duplicate removal, data splitting and merging, number formatting, and conditional formatting to improve the overall quality and consistency of the product dataset.
