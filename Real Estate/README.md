# CFM 301 Project 6: The Canadian Real Estate Market

Should a Canadian pension fund treat real estate as an inflation hedge? This project tests Canadian housing (Teranet–National Bank HPI, CREA MLS® HPI, New Housing Price Index) and listed REITs (XRE) against CPI inflation, T-bills, Real Return Bonds and the TSX, over 2001–2026. It covers:
- inflation hedge (correlation) vs. inflation-beating (mean), break-even inflation vs. the inflation that followed;
- appraisal/repeat-sales smoothing and unsmoothing;
- factor regressions on the TSX and the 10-year yield (plus Canadian size and value);
- the life-cycle check with the Survey of Financial Security and the 2021 Census, and retirement funding from the house;
- human capital and housing, with a worked example;
- leverage under current Canadian mortgage rules;
- a sensitivity analysis.

Audience: the investment committee of a Canadian defined-benefit pension plan with inflation-indexed benefits.

## How to run

1. Keep this folder structure:
   ```
   Real Estate/
   ├── realestate.ipynb   <- all analysis (run this)
   ├── README.md
   ├── requirements.txt
   └── Data/              <- the 15 input files listed below
   ```
2. Install the packages: `pip install -r requirements.txt`.
3. Open `realestate.ipynb` in Jupyter or VS Code. It works from this folder or from the repository root.
4. Run **Restart & Run All**. There is only one file to run.

The notebook reads only the local files in `Data/`, using relative paths. It needs no login, no internet connection and no manual steps. It shows every table and figure inline and also saves them to `output/`, which it creates. Runtime: under a minute.

## Software

- **Python 3.11** (developed with 3.11.9)
- **Packages:** `pandas`, `numpy`, `scipy`, `statsmodels`, `matplotlib`, `ipykernel` (to run the notebook)
- **Versions used:** pandas 2.2.3, numpy 2.4.6, scipy 1.17.1, statsmodels 0.15.0, matplotlib 3.11.2, ipykernel 7.4.0. The first code cell prints these.

## Input data (`Data/`)

All data are free and public. Each file holds only the series, regions and columns the notebook uses.

| File | Source | Series | Used for |
|---|---|---|---|
| `teranet_hpi_monthly.csv` | Teranet–National Bank House Price Index (housepriceindex.ca) | Repeat-sales index: national composite (C11, Feb 1999+), Toronto, Calgary, Vancouver, Victoria, Montréal, Québec City, Winnipeg, Halifax; unadjusted, seasonally adjusted, and Teranet's smoothed SA series | Main housing index (§§6–12) |
| `crea_hpi_monthly.csv` | CREA MLS® Home Price Index | Composite index (SA and NSA), composite and apartment benchmark prices; Canada, Greater Toronto, Calgary; 2005+ | Alternative index; benchmark prices and the rent anchor |
| `nhpi_monthly.csv` | Statistics Canada 18-10-0205 | New Housing Price Index (house and land), Canada, 1981+ | Alternative index; long sample |
| `etf_returns_monthly.csv` | Yahoo Finance (daily prices and distributions) | Monthly total returns of XRE (REITs), ZRE (equal-weight REITs), XIC (S&P/TSX Composite) and XRB (Real Return Bonds), plus Yahoo's adjusted-price return as a check | REITs, equities, RRBs |
| `etf_distribution_checks.csv` | Yahoo Finance | The 4 year-end distributions missing from Yahoo's adjusted price | Cleaning log (§5) |
| `cpi_nsa_monthly.csv` | Statistics Canada 18-10-0004 | CPI all-items and rent, Canada, not seasonally adjusted, 1961+ | Annual inflation; rent yield |
| `cpi_sa_monthly.csv` | Statistics Canada 18-10-0006 | CPI all-items, seasonally adjusted, 1992+ | Monthly and quarterly inflation |
| `cpi_core_monthly.csv` | Statistics Canada 18-10-0256 | CPI-trim, 1989+ | Core-inflation sensitivity |
| `rates_monthly.csv` | Statistics Canada 10-10-0122 (Bank of Canada); Bank of Canada Valet V80691335 | 3-month T-bill, 10-year and long Government of Canada yields, long Real Return Bond yield (1962+), 5-year posted mortgage rate | Cash, break-even, RRB returns, factors, leverage |
| `aqr_canada_factors_monthly.csv` | AQR Capital Management data library | Canadian size (SMB) and value (HML) factors, monthly, USD | Factor regressions |
| `commodities_monthly.csv` | Bank of Canada Commodity Price Index (Valet); FRED MCOILWTICO | BCPI total and energy; WTI oil | Commodity hedge; human capital |
| `earnings_monthly.csv` | Statistics Canada 14-10-0223 | Average weekly earnings and employees (SA): Canada, Ontario, Alberta, BC (all industries) and Alberta oil & gas | Human capital |
| `sfs_assets_debts_by_age.csv` | Statistics Canada 11-10-0016 (Survey of Financial Security) | Canada: principal residence, mortgage and net worth by age group, 1999–2023, 2023 dollars | Life-cycle check |
| `census2021_tenure_by_age.csv` | Statistics Canada 98-10-0232 (2021 Census) | Canada: households and owners by age of primary maintainer | Life-cycle check |
| `life_table_canada.csv` | Statistics Canada 13-10-0114 | Life table 2022/2024, both sexes (lx, qx, ex) | Annuity pricing |

One number is typed in the notebook: CMHC's average two-bedroom rent, October 2023 ($1,359 a month, Rental Market Survey), used to anchor the imputed rent yield.

## Where the data came from

The files in `Data/` were downloaded once from the public sources above (Statistics Canada full-table CSVs, the Bank
of Canada Valet API, CREA's MLS® HPI download, Yahoo Finance via yfinance, AQR, FRED and housepriceindex.ca) and
trimmed to the series, regions and columns the notebook uses. Nothing else is needed to reproduce the results.
Teranet's index sits behind a terms-of-use form on housepriceindex.ca (Index History → Download C11 Data).

## Outputs

The notebook shows all results inline. It also writes them to `output/`, which is not part of the submission because every run recreates it:

| File | Contents |
|---|---|
| `table0_cleaning_log.csv` | Cleaning log: observations affected by each step |
| `table1_inflation_hedge.csv`, `table1b_inflation_hedge_1992.csv` | Hedge vs. inflation-beating, 2001–2025 and long samples |
| `table2_breakeven.csv` | Break-even inflation vs. inflation over the next 5 and 10 years |
| `table3_smoothing.csv`, `table3b_horizon_betas.csv` | Reported, unsmoothed and REIT series: volatility, AR(1), Sharpe, TSX correlation; horizon betas |
| `table4_factor_regressions.csv` | Betas, alpha, t-statistics, tracking error, information ratio |
| `table5_lifecycle_sfs.csv`, `table5b_pseudo_cohorts.csv`, `table5c_census2021_ownership.csv` | Life-cycle evidence |
| `table6_retirement_funding.csv` | Downsizing vs. reverse mortgage |
| `table7_human_capital.csv`, `table8_worked_example.csv` | Pay, house prices, TSX and oil correlations; slide 47-style example |
| `table9_leverage.csv`, `table10c_leverage_sensitivity.csv` | Levered homeowner vs. REIT ETF |
| `table10_sensitivity.csv`, `table10b_hedge_common_sample.csv` | Sensitivity analysis |
| `fig1`–`fig5` | Inflation and returns; break-even; smoothing; life cycle; leveraged buyer |

## Method summary

- **Returns:** house price indices are price-only; we also show them with an imputed net rent yield (CMHC rent ÷ CREA apartment price in 2023, less 35% costs, moved over time with rent CPI ÷ house prices). REITs, equities and RRBs are total returns built from prices and distributions. Before XRB exists (2006), RRB returns come from the long RRB yield, with the duration estimated from XRB.
- **Frequency and seasonality:** monthly and quarterly analyses use seasonally adjusted CPI and house indices; annual analyses use December-to-December unadjusted series.
- **Cleaning:** no duplicates; no gaps inside the main sample; 12 outlier months flagged (|robust z| > 5) and kept as genuine market moves; no winsorizing in the main analysis (1%/99% in the sensitivity analysis).
- **Smoothing:** r_true(t) = [r(t) − ρ r(t−1)] ÷ (1 − ρ) with ρ the quarterly AR(1) coefficient (0.47 for Teranet).
- **Regressions:** OLS with Newey-West standard errors; regression tracking error and information ratio as in Ch. 10, slides 13–18.
