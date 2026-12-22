# England & Wales Housing Stock vs. Sales Analysis

## Project Overview
An analysis of regional housing turnover by property type across England and Wales, comparing total dwelling stock against sales transactions.

## Dashboard Preview
![Dashboard Preview](images/Dashboard Preview 1.png)

## Key Insights
- **[Insight 1]:** South West Leads Regional Turnover: The South West has the highest overall turnover rate at 0.107% (2,594 sales across 2,430,250 dwellings), outperforming the national average of 0.086% and leading all regions in Detached (0.103%), Flat (0.090%), and Terraced (0.146%) turnover rates.
- **[Insight 2]:** Terraced Homes Sell Fastest Nationally: Across England & Wales, Terraced properties have the highest turnover rate at 0.115% (6,589 sales across 5,739,470 dwellings)—more than double the turnover rate of Flats at 0.057% (3,052 sales across 5,376,040 dwellings).
- **[Insight 3]:**  London’s Flat-Heavy Stock Drives Low Overall Turnover: London has the lowest overall turnover rate at 0.056% (1,912 sales across 3,419,480 dwellings). Because Flats make up 54.0% of London’s housing stock (1,847,650 dwellings) and turn over slowly (0.048%), they pull down the region's overall rate despite its large total stock.

## Methodology
1. **Data Sources:** ONS 2021 Census (TS044 Housing Stock) and October 2026 Sales Transactions.
2. **Data Preparation:** Cleaned and aligned regional dwelling counts and sales figures by property type (Detached, Semi-Detached, Terraced, Flat).
3. **Metrics Calculated:** Computed turnover rates (`% Sold`) per property type and overall regional turnover (`Total Sales / Total Dwellings`).

## Repository Structure
- `data/` — Cleaned dataset exported from Google Sheets.
- `images/` — Visual preview of the analysis dashboard.
