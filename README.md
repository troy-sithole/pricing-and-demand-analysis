# Pricing and Demand Analysis

## Overview

This project examines the relationship between product pricing and sales volume using
supermarket transaction data. The goal is to assess whether unit price alone provides
meaningful insight into quantities sold.

## Dataset

The dataset consists of supermarket sales transactions and includes variables such as
unit price, quantity sold, product category, and payment method. For this analysis,
only unit price and quantity were used to maintain a clear and focused scope.

## Methodology

- Exploratory data inspection and summary statistics.
- Visual analysis using a scatter plot.
- Simple linear regression (OLS) to summarize the relationship between price and quantity.

## Key Findings

- The relationship between unit price and quantity sold is weak and noisy.
- Unit price alone does not significantly explain variation in sales volume.
- Retail demand is influenced by multiple factors beyond pricing.

## Tools Used

- Python
- Pandas
- Matplotlib
- Statsmodels

## How to Run

1. Clone the repository
2. Install dependencies using `requirements.txt`
3. Open the notebook in Jupyter and run all cells

## Program Structure

```
pricing-and-demand-analysis/
├── data/
│   └── supermarket_sales.csv
├── notebooks/
│   └── pricing_demand_analysis.ipynb
├── .gitignore
├── README.md
└── requirements.txt
```

## Author

Troy Sithole
