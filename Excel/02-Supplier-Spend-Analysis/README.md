# Supplier Spend Analysis

## Project Overview

This project uses Microsoft Excel to analyze fictional purchasing data and identify supplier spending patterns and potential supplier concentration risks.

The goal was to practice using Excel to perform procurement analysis and turn raw purchasing data into useful information for decision-making.

## Workbook Preview

### Supplier Spend Analysis

![Supplier Spend Chart](02-Supplier-Spend-Analysis/screenshots/supplier-spend-chart.png)

### Supplier Spend Summary and Purchase Order Lookup

![Supplier Spend Summary and Lookup](02-Supplier-Spend-Analysis/screenshots/supplier-spend-summary-and-lookup.png)

### Purchase Order Data

![Purchase Order Table](02-Supplier-Spend-Analysis/screenshots/purchase-order-table.png)

## Procurement Questions

- How much does the company spend with each supplier?
- How many purchase orders does each supplier have?
- What percentage of total spending goes to each supplier?
- Which suppliers represent the greatest concentration of company spending?
- How can purchase order information be quickly retrieved?

## Excel Skills Demonstrated

- Excel Tables
- `SUMIF`
- `COUNTIF`
- `IF`
- `XLOOKUP`
- Absolute cell references
- Percentage calculations
- Data validation and dropdown lists
- Conditional formatting
- Currency and percentage formatting
- Charts and data visualization

## Analysis Performed

### Supplier Spend Analysis

Calculated total spending for each supplier using `SUMIF`.

### Category Spend Analysis

Calculated total spending across purchasing categories.

### Purchase Order Counts

Used `COUNTIF` to determine how many purchase orders were associated with each supplier.

### Supplier Concentration

Calculated each supplier's percentage of total company spending and classified concentration risk.

### Purchase Order Lookup Tool

Created an interactive dropdown using data validation. Users can select a purchase order and automatically retrieve its:

- Supplier
- Item
- Total Spend

using `XLOOKUP`.

## Key Finding

Evergreen Industrial represented the largest share of total supplier spending at approximately 30%, making it the supplier with the highest concentration classification in this analysis.

However, spending was relatively distributed across the four suppliers, with no single supplier representing a majority of total spending.

## Tools & Technologies

- Microsoft Excel
- GitHub

## Dataset

The purchasing data used in this project is fictional and was created for educational and portfolio purposes.

## Project Purpose

This project is part of a series of Excel projects designed to demonstrate practical spreadsheet, data analysis, and procurement skills.
