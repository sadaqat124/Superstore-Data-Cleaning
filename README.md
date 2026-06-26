# Superstore Data Cleaning Project

## Overview
Cleaned a 9994-row Superstore sales dataset using 
Microsoft Excel for professional data analysis use.

## Dataset
- Source: Kaggle - Sample Superstore Dataset
- Rows: 9994
- Columns: 21

## Problems Found in Raw Data
- Column widths too small (### signs in date columns)
- Postal Code in number format (should be text)
- Sales column had 4+ decimal places
- Profit column had 4+ decimal places
- Discount in decimal format (0.2 instead of 20%)
- Duplicate rows present
- No header formatting
- No table structure

## Solutions Applied
- AutoFit all columns (fixed ### signs)
- Changed Postal Code to Text format
- Fixed Sales to 2 decimal places
- Fixed Profit to 2 decimal places
- Changed Discount to Percentage format
- Removed duplicate entries
- Applied professional header styling (Dark Blue)
- Applied table format with zebra stripes
- Froze top row for easy scrolling

## Tools Used
- Microsoft Excel
- Format as Table
- AutoFit Columns
- Number Formatting
- Freeze Panes

## Files
- Sample_-_Superstore.csv = Original raw data
- Superstore_Clean.xlsx = Cleaned final data
- Superstore_Before.png = Screenshot before cleaning
- Superstore_After.png = Screenshot after cleaning