# Shop Inventory and Pricing Analysis

Exploratory analysis of product inventory, pricing, categories and suppliers.

## Requirements

Python 3, pandas, matplotlib and seaborn.

## Getting started

```bash
git clone https://github.com/MisaghMomeniB/shop-revenue-analysis.git
cd shop-revenue-analysis
pip install pandas matplotlib seaborn
python analysis.py
```

## Features and usage

Place sales-data.csv in the repository root with columns Category, Supplier, Price and Stock. The script prints product counts, averages and extremes; displays price histograms, category/supplier counts, price-stock correlation, box plots, scatter plots and a category pie chart.

## Project structure

analysis.py — data summaries and charts; sales-data.csv — expected input.

## Limitations and operational notes

The current code analyzes inventory and price, not realized revenue. Validate numeric values and missing data; correlation does not imply causation.

## Contributing

Open an issue with reproduction steps or submit a focused pull request describing the change and how it was validated. Follow the repository's existing licensing terms.
