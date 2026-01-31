# Learning Home Pricing Strategies from the Redfin Metro Market Tracker

**Course:** MSAI 349 - Data Science Final Project  
**Group:** Information Architects  
**Members:** Jordan Johnson, Kevin Fortune, Minjun Gao, Allan Tang

---

## Overview

This project uses **Decision Trees** and **Random Forests** to model median sale price from Redfin’s Metro Market Tracker, focusing on single-family residential properties. It identifies which listing-related features (list price, inventory, days on market, etc.) most influence sale price, then uses **Monte Carlo simulation** to explore optimal list-pricing strategies (aggressive vs. conservative). The simulations suggest that sale prices in the test set would have benefited from more conservative pricing.

## Dataset

- **Source:** [Redfin Metro Market Tracker](https://redfin-public-data.s3.us-west-2.amazonaws.com/redfin_market_tracker/redfin_metro_market_tracker.tsv000.gz)
- **Scope:** Single-family residential properties, aggregated at the **metro area** level
- **Granularity:** One row per month per metro (monthly snapshots of market conditions)
- **Features:** Median sale/list price, inventory, homes sold, pending sales, new listings, months of supply, days on market, price drops, and related metrics

Data quality notes: [Redfin Data Quality](https://www.redfin.com/about/data-quality-on-redfin)

## Notebook Structure

| Section | Description |
|--------|-------------|
| **Introduction** | Motivation and goals |
| **Import Packages** | pandas, matplotlib, numpy, seaborn, scikit-learn (DecisionTreeRegressor, RandomForestRegressor, cross_validate, etc.) |
| **Dataset** | Download, load, and inspect the Redfin metro market tracker |
| **EDA & Preprocessing** | Cleaning, filtering to single-family metros, feature engineering, correlation analysis |
| **Analysis and Modeling** | Train/test split, Decision Tree baseline, Random Forest (300 trees), cross-validation (RMSE, MAE, R²) |
| **Simulation** | Monte Carlo over list price to find list prices that maximize expected sale price; tables and figures on optimal vs. actual list/sale prices and strategy by square footage, months of supply, and market velocity |
| **Limitations** | Aggregation (Simpson’s paradox), hidden information in list price |
| **Feedback Responses** | Overfitting, PCA, temporal structure, Random Forest vs. single tree, simulation bounds, inflation |
| **Summary** | Main findings and takeaways |

## Methods

- **Regression:** Supervised regression predicting median sale price from list price, approximate square footage, inventory, and market activity.
- **Models:** Decision Tree (interpretable baseline) and Random Forest (300 trees, min_samples_leaf=2) with 5-fold cross-validation.
- **Simulation:** For each test observation, vary list price in a range and use the trained Random Forest to predict sale price; record the list price that maximizes predicted sale price and compare to actual list/sale prices.

## Main Results

- **Decision Tree:** R² ≈ 0.83, RMSE ≈ 39,000, MAE ≈ 25,000  
- **Random Forest:** R² ≈ 0.92, RMSE ≈ 28,000, MAE ≈ 17,000  
- **Simulation:** Conservative (higher) list prices often yielded higher predicted sale prices, especially in markets with larger homes, lower supply, and higher two-week velocity.

## Requirements

- **Python 3**
- **Libraries:** pandas, matplotlib, numpy, seaborn, scikit-learn

To run the notebook:

1. Install dependencies (e.g. `pip install pandas matplotlib numpy seaborn scikit-learn`).
2. Open `Data_Science_Project.ipynb` in Jupyter or a compatible environment (e.g. VS Code, Google Colab).
3. Run all cells. The first data cell downloads the Redfin metro file via `wget`; ensure you have network access and `wget` (or run an equivalent download in your environment).

## Limitations

- **Aggregation:** Data are at month/metro level; results may not hold at the individual-property level (Simpson’s paradox).
- **List price interpretation:** Some variation in list price may reflect unobserved property quality (e.g. condition, location) rather than pure pricing strategy. A robustness check trains the model without list price (R² ≈ 0.65 vs. 0.92 with list price), indicating list price carries real signal but hidden information may still play a role.

## License & Data

Redfin data is used under its published terms. This repository is for course (MSAI 349) and educational use.
