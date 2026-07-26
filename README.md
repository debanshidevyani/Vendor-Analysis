# Vendor Performance Analysis

End-to-end analytics build covering ingestion, SQL warehousing, Python analysis, and a Power BI dashboard.

## Overview

Businesses buy from hundreds of vendors, but not all contribute equally to profitability. This project consolidates procurement, sales, freight, and pricing data into a single analytical view to answer which vendors drive profit, where pricing or promotional levers exist, and where inventory capital is stuck.

## Pipeline

Raw sales, purchase, and inventory data are ingested into a SQLite warehouse, cleaned and joined into a vendor-level summary, and surfaced through a Jupyter notebook and a Power BI dashboard. Ingestion and cleaning scripts live in `scripts/`, the analysis notebook in `notebooks/`, and the dashboard file in `dashboard/`.

## Key findings

- Purchase concentration is heavy — the top 10 vendors account for **65.69%** of purchase dollars.
- Bulk purchasing shows a clear unit-cost advantage, supporting a case for consolidating orders with high-performing vendors.
- StockTurnover surfaces vendors drawing down prior-period stock rather than moving fresh inventory.
- Roughly **$2.71M** sits locked in slow-moving inventory.
- A hypothesis test confirms a statistically significant difference in profit margins between top- and low-performing vendors, pointing to pricing and vendor-mix levers worth pulling.

## Stack

Python (pandas, NumPy, SciPy, matplotlib, seaborn) · SQLite · Power BI · DAX
