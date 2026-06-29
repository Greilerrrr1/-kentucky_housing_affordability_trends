# Data Dictionary

## Home_Values

| Field | Type | Description |
|---|---|---|
| `year` | int | Calendar year, 2000-2024 |
| `home_value` | float | Average Zillow Home Value Index (ZHVI) for Kentucky, yearly average of monthly smoothed/seasonally-adjusted values, in dollars |
| `home_value_real` | float | `home_value` adjusted to constant 2000 dollars using CPI |

## Household_Income

| Field | Type | Description |
|---|---|---|
| `year` | int | Calendar year, 2000-2024 |
| `avg_yearly_household_income` | float | Median household income in Kentucky, annual, in dollars (source: FRED/Census) |
| `income_real` | float | `avg_yearly_household_income` adjusted to constant 2000 dollars using CPI |

## Affordability_Metrics

| Field | Type | Description |
|---|---|---|
| `year` | int | Calendar year, 2000-2024 |
| `price_to_income_ratio` | float | `home_value / avg_yearly_household_income`. Lower = more affordable. |
| `home_value_growth_pct` | float | Cumulative % growth in home value since 2000 |
| `income_growth_pct` | float | Cumulative % growth in household income since 2000 |
| `home_value_yoy_pct` | float | Year-over-year % change in home value. `NaN` for 2000 (no prior year to compare). |
| `months_of_income_to_buy` | float | `(home_value / avg_yearly_household_income) * 12` — number of months of income theoretically required to cover one year's home value |
| `home_value_volatility_3yr` | float | Rolling 3-year standard deviation of `home_value_yoy_pct`. `NaN` for the first 2 years (insufficient data for a 3-year window). |
| `is_outlier_year` | bool (0/1) | Flags years where `home_value_yoy_pct` deviates more than 1.5 standard deviations from the 25-year average YoY change. Outlier years are kept in the dataset, not removed. |
| `cpi` | float | Consumer Price Index (All Urban Consumers), yearly average, used as the inflation-adjustment basis |
| `avg_mortgage_rate` | float | 30-year fixed mortgage rate, yearly average, percent |
| `ratio_yoy_change` | float | Year-over-year change in `price_to_income_ratio` (not the % change, the raw difference). Positive = affordability got worse; negative = affordability improved. `NaN` for 2000. |

## Notes on Methodology

- **Inflation adjustment base year:** 2000. All "real" dollar figures are expressed in constant 2000 dollars: `value * (cpi_2000 / cpi_year)`.
- **Outlier handling:** Per the project proposal, extreme years (e.g. 2008, 2021-2022) are flagged via `is_outlier_year` rather than removed, since they are central to the analysis rather than noise.
- **Missing values:** No missing values were found in any of the four cleaned yearly series after aggregation (2000-2024); no interpolation was required.
- **Join key:** All three tables share `year` as the join key and can be combined with a simple `JOIN ... ON year`.
