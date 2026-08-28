# E-Commerce Sales & Customer Analysis Using Python

## Project Overview

This project focuses on exploratory data analysis of an e-commerce dataset using Python.

The analysis explores sales performance, customer behavior, payment methods, delivery performance, discounts, profit margins, and return rates.

The project includes data cleaning, data transformation, aggregation, and visualization to identify patterns and insights from the dataset.

## Tools & Libraries Used

- Python
- Pandas
- NumPy
- Matplotlib
- Jupyter Notebook

## Data Cleaning & Preparation

The following data preparation steps were performed:

- Loaded the e-commerce dataset using Pandas.
- Inspected the dataset using basic DataFrame methods.
- Checked for missing values and duplicate records.
- Converted date-related columns into appropriate datetime format.
- Extracted year, month, and day-related information from the date column.
- Created additional columns required for analysis.
- Organized categorical values where necessary for meaningful analysis and visualization.

## Analysis Performed

The project explores the following business questions:

1. Which region has the highest total profit margin?
2. Which region has the highest number of returned orders?
3. Which region has the highest total amount spent?
4. Which category generates the highest total amount?
5. Which category generates the highest profit margin?
6. Which category has the highest quantity sold?
7. Which month has the highest total amount?
8. Which day of the week has the highest total amount?
9. Which day of the week has the highest profit margin?
10. Which gender has the highest total amount?
11. Which age group has the highest total amount?
12. What is the relationship between discount and profit margin?
13. Which payment method is used most frequently?
14. Does payment-method preference vary across regions?
15. Which region has the highest average delivery time?
16. Is delivery time associated with return rate?
17. Which region has the highest return rate?
18. Which category has the highest return rate?

## Key Insights

- The South region has the highest total profit margin among the regions analyzed.
- The South region also records the highest total amount spent.
- Electronics generates the highest total amount among all product categories.
- Electronics also has the highest profit margin, while Grocery shows a negative profit margin.
- Electronics has the highest quantity sold, closely followed by Fashion.
- December records the highest total amount among the months analyzed, while April and September also show strong sales.
- Tuesday has the highest total amount among the days of the week.
- Monday records the highest profit margin among the days analyzed.
- Female customers account for slightly higher total spending than male customers.
- Older Adults have the highest total amount spent among the age groups.
- The discount vs profit margin analysis suggests that higher discounts are generally associated with lower profit margins.
- Credit Card is the most frequently used payment method.
- Credit Card is also the preferred payment method across all regions.
- East has the highest average delivery time at approximately 6 days.
- The delivery-time vs return-rate analysis shows noticeable variation in return rates across different delivery times.
- East has the highest return rate among the regions.
- Fashion has the highest return rate among the product categories.

## Project Structure

```text
Project 2/
│
├── dataset e commerce sales.csv
├── project2(2).ipynb
└── README.md ```

## How to Run

1. Clone or download this repository.
2. Open the `.ipynb` file using Jupyter Notebook or VS Code.
3. Install the required Python libraries.
4. Make sure the dataset path is correct.
5. Run the notebook cells from top to bottom.

## Requirements

```bash
pip install pandas numpy matplotlib jupyter