# Home Affordability in Kentucky: Analyzing Housing Prices Against Household Income, 2000-2024

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.21048857.svg)](https://doi.org/10.5281/zenodo.21048857)

## Overview

This project investigates whether housing in Kentucky has become more or less affordable over the past 25 years by comparing home values directly against household income and the cost of borrowing. It answers three practical questions: what were the best years to have bought a house in Kentucky, is now a good time to buy, and do current market conditions resemble the patterns that preceded the 2008 housing crash.

## Data Sources

| Source | Series | Frequency | Range Used |
|---|---|---|---|
| [Zillow Research](https://www.zillow.com/research/data/) | Home Value Index (ZHVI), Kentucky | Monthly | 2000-2024 |
| [FRED](https://fred.stlouisfed.org/series/MEHOINUSKYA646N) | Median Household Income, Kentucky (MEHOINUSKYA646N) | Annual | 2000-2024 |
| [FRED](https://fred.stlouisfed.org/series/MORTGAGE30US) | 30-Year Fixed Mortgage Rate (MORTGAGE30US) | Weekly | 2000-2024 |
| [FRED](https://fred.stlouisfed.org/series/CPIAUCSL) | CPI, All Urban Consumers (CPIAUCSL) | Monthly | 2000-2024 |

Zillow data is provided by Zillow Research; FRED series are provided by the Federal Reserve Bank of St. Louis. All sub-annual series (monthly/weekly) were aggregated to yearly averages so every dataset could be joined on a shared `year` column.

## Project Structure

```
├── notebooks/
│ ├── 01_data_cleaning.ipynb # Load, clean, and merge all 4 raw datasets
│ ├── 02_feature_engineering.ipynb # Derived metrics + builds the SQLite database
│ └── 03_analysis_visuals.ipynb # Required visualizations, ranking analysis, findings
├── data/
│ ├── State_zhvi_uc_sfrcondo_tier_0.33_0.67_sm_sa_month.csv # Raw Zillow ZHVI
│ ├── MEHOINUSKYA646N.csv # Raw FRED household income
│ ├── MORTGAGE30US.csv # Raw FRED mortgage rate
│ ├── CPIAUCSL.csv # Raw FRED CPI
│ ├── combined_cleaned.csv # Output of notebook 01 (input to 02)
│ ├── combined_final.csv # Output of notebook 02 (input to 03)
│ └── kentucky_housing.db # SQLite database (3 tables, joined on year)
├── figures/
│ ├── ERD/ # Entity-relationship diagram for the database
│ ├── figure1_price_to_income_ratio.png
│ ├── figure2_years_ranked_affordability.png
│ ├── figure3_yoy_pct_change.png
│ ├── figure4_ratio_yoy_change.png
│ └── figure5_real_vs_nominal.png
├── README.md
├── data_dictionary.md
└── requirements.txt
```

## Methodology

1. **Cleaning** (`notebooks/01_data_cleaning.ipynb`) — Filtered Zillow data to Kentucky, reshaped wide-to-long, aggregated monthly values to yearly averages. Renamed and filtered FRED income, CPI, and mortgage rate series to 2000-2024 and aggregated to yearly using a reusable `clean_fred_series()` function. Checked for and confirmed no duplicate or missing rows. Merged all four yearly series into a single table on `year`.
2. **Feature engineering** (`notebooks/02_feature_engineering.ipynb`) — Calculated price-to-income ratio, inflation-adjusted (real dollar) home value and income (via a custom `adjust_for_inflation()` function), year-over-year % change, rolling 3-year volatility, months of income required to buy, year-over-year change in the affordability ratio, and an outlier flag based on YoY change relative to the 25-year average. Loaded the final table into a SQLite database with three tables — `Home_Values`, `Household_Income`, and `Affordability_Metrics` — all joined on `year`. See `figures/ERD/` for the database schema diagram.
3. **Analysis** (`notebooks/03_analysis_visuals.ipynb`) — Queried the SQLite database directly using joins, grouping/aggregation, and a HAVING clause with a subquery to identify the best/worst years and decades relative to the 25-year average. Produced all required visualizations using a reusable `save_chart()` helper, ranked all 25 years by affordability, identified the top 3 best and worst years to buy, and compared the recent (2020-2024) price run-up to the pre-2008 (2003-2007) run-up.

## Key Findings

- **Best years to buy:** 2000, 2001, and 2013 — each with a price-to-income ratio under 2.6.
- **Worst years:** 2022, 2023, and 2024 — the least affordable years in the dataset, with ratios near 3.4-3.6.
- **Current vs. pre-2008:** Home values grew at an average of **8.12%/year** from 2020-2024, more than double the **3.18%/year** average growth from 2003-2007 leading into the last crash. The average price-to-income ratio is also higher today (3.30) than it was pre-2008 (2.95).
- This suggests current affordability conditions are not just elevated, but structurally more extreme than the run-up that preceded the 2008 crash — though the underlying drivers differ (2008: lending practices; 2020s: low rates and inventory shortage).

## Limitations

- Zillow's ZHVI is a smoothed estimate, not actual transaction prices, while income data is survey-based — a methodological difference worth keeping in mind when comparing the two directly.
- Mortgage rate and CPI data are national-level figures applied uniformly across Kentucky, since state-level series aren't available for those two variables.
- Scoped to the state level; county-level affordability is not captured.

## How to Run

1. Clone the repository (the `data/` folder already includes all four raw CSVs).
2. Create and activate a virtual environment: 
 **Windows (Git Bash):**
    python -m venv .venv
    source .venv/Scripts/activate
**macOS/Linux:**
    python3 -m venv .venv
    source .venv/bin/activate
3. Install dependencies: pip install -r requirements.txt
4. Run the notebooks in order (each depends on the output of the previous one):
   - `notebooks/01_data_cleaning.ipynb` — generates `data/combined_cleaned.csv`
   - `notebooks/02_feature_engineering.ipynb` — generates `data/combined_final.csv` and `data/kentucky_housing.db`
   - `notebooks/03_analysis_visuals.ipynb` — generates all required visualizations into `figures/` and produces the findings writeup

   All file paths are relative, assuming notebooks are run from inside the `notebooks/` folder.

5. When finished, deactivate the virtual environment: deactivate

See `data_dictionary.md` for full field definitions.




## Acknowledgements

- Built with [pandas](https://pandas.pydata.org/) and [matplotlib](https://matplotlib.org/).
- Database built with Python's built-in `sqlite3` module.
- [Claude](https://claude.ai) (Anthropic) was used to help enhance the matplotlib visualizations and to generate the Mermaid.js code for the ERD diagram.