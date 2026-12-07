# inventory-turnover-doh-analysis
Supply Chain Analytics project analyzing inventory turnover, Days on Hand (DOH), stock coverage and excess inventory.
# Inventory Turnover & Days of On Hand (DOH) Analysis

## Project Overview
This project analyzes inventory performance across warehouses, regions, and products using sales and inventory data.

The objective is to identify inventory inefficiencies, measure stock coverage, and highlight products with excess inventory.

## Business Questions
- How efficiently is inventory moving across regions and warehouses?
- Which products have the highest and lowest inventory turnover?
- Which product-warehouse pairs hold stock above the 61-day target?
- Where should management prioritize inventory reduction?

## Key Metrics
- **Inventory Turnover:** Cost of Goods Sold / Average Inventory Value.
- **Days on Hand (DOH):** 365 / Inventory Turnover.
- **Days of Supply:** Units in Stock / Average Daily Sales.
- **Value Above Target:** Financial value of inventory exceeding the target stock level.

## Key Findings
Two examples from the excess inventory analysis:

| Product and Warehouse | Days of Supply | Value Above Target |
|---|---:|---:|
| Midrange laptop — Madrid Centro | 100 | ~€55,000 |
| Electric kettle — Alicante | 270 | ~€10,000 |

The laptop was prioritized for management review because it represented the larger financial exposure.

## Recommendation
Prioritize the Midrange laptop in Madrid Centro for review, while keeping the Electric kettle in Alicante on the excess inventory watchlist.

Validate demand forecasts and upcoming sales plans before implementing stock reductions.

## Tools & Technologies
- Python
- Pandas
- NumPy
- SQL / SQLite
- Matplotlib
- Jupyter Notebook
- Excel

## Project Structure
- `inventory_turnover_doh.ipynb`: Analysis and calculations.
- `TECHNICAL_README.md`: Technical methodology.
- `inventory_turnover_report_spain.xlsx`: Summary reports.
- `images/`: Project visualizations.

## Learning Outcomes
- Inventory performance analysis.
- SQL data extraction and aggregation.
- Data manipulation with Pandas.
- Inventory KPI calculations.
- Business-oriented analytical recommendations.
