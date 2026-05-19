# Sanitary Pad Distribution Tracking Dashboard

## Project Overview
This project is a Power BI dashboard designed to monitor and analyze sanitary pad distribution activities across different schools and subcounties in Bomet County. The dashboard helps organizations track beneficiaries, stock levels, distribution trends, and operational costs.

---

## Objectives
The main objectives of this project are:

- Track sanitary pad distribution records
- Monitor stock availability
- Analyze beneficiary coverage
- Evaluate transport and operational costs
- Improve reporting and decision-making

---

## Tools and Technologies Used

- Microsoft Power BI
- CSV Dataset
- DAX (Data Analysis Expressions)
- Power Query Editor

---

## Dataset Description

The dataset contains the following fields:

| Column Name | Description |
|---|---|
| Distribution_ID | Unique distribution identifier |
| Distribution_Date | Date of distribution |
| School_Name | School receiving sanitary pads |
| Subcounty | Distribution location |
| Beneficiaries | Number of beneficiaries |
| Pads_Distributed | Total pads distributed |
| Stock_Received | Total stock received |
| Remaining_Stock | Stock remaining after distribution |
| Program_Coordinator | Coordinator in charge |
| Transport_Cost_KES | Distribution transport cost |

---

## Dashboard Features

### KPI Cards
- Total Pads Distributed
- Total Beneficiaries
- Remaining Stock
- Total Transport Cost

### Visualizations
- Monthly Distribution Trend
- Pads Distributed by School
- Beneficiaries by Subcounty
- Remaining Stock Analysis
- Transport Cost Comparison

### Interactive Features
- Date slicers
- School filters
- Subcounty filters
- Coordinator filters

---

## Data Cleaning Process

The following data cleaning steps were performed:

- Converted dates into proper date format
- Removed blank rows
- Checked for duplicate records
- Verified numeric columns
- Applied correct data types

---

## DAX Measures Used

```DAX
Total Pads Distributed = SUM('sanitary_pad_distribution_data'[Pads_Distributed])

Total Beneficiaries = SUM('sanitary_pad_distribution_data'[Beneficiaries])

Total Transport Cost = SUM('sanitary_pad_distribution_data'[Transport_Cost_KES])

Average Pads per Beneficiary =
DIVIDE(
    SUM('sanitary_pad_distribution_data'[Pads_Distributed]),
    SUM('sanitary_pad_distribution_data'[Beneficiaries])
)
