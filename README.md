# Melbourne Housing Market: EDA, Cleaning, Feature Engineering

Individual project for the 2nd midterm.

**Dataset:** [Melbourne Housing Market](https://www.kaggle.com/datasets/anthonypino/melbourne-housing-market) (`Melbourne_housing_FULL.csv`, 34,857 rows, 21 columns).

## What was done
1. **EDA:** structure, missing values, price distribution, correlations, categorical features, top suburbs.
2. **Cleaning:** duplicates, types, rows without `Price` removed (7,609), impossible values set to NaN, outliers capped at the 99th percentile, NaN filled with group medians. 34,857 -> 27,244 rows, no NaN left.
3. **Feature Engineering:** `SaleYear`, `SaleMonth`, `HouseAge`, `BathPerRoom`, `HasGarage`, `LogPrice`, `PricePerSqm`, `DistToCBD_km`, `SuburbMedianPrice`, `_known` flags; one-hot encoding for `Type`, `Method`, `Regionname`.

## Key findings
- Price is right-skewed (skewness 2.59); log transform makes it nearly symmetric.
- Location (region, suburb) and property type affect price the most; rooms correlate with price (r = 0.47).
- `SuburbMedianPrice` (r = 0.55) and `HouseAge` (r = 0.28) are the most useful new features.

## Limitations
`BuildingArea` and `YearBuilt` are mostly imputed (only 39% and 44% of rows are real values). `SuburbMedianPrice` is computed from price and would cause leakage in a prediction model.

## How to run
Open `melbourne_housing_eda.ipynb` in Google Colab, upload `Melbourne_housing_FULL.csv`, run all cells.
