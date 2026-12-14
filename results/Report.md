# PS6 report

## Real and synthetic markets

Each correlation column gives the average correlation of the daily growth rates over every pair of stocks of one kind: two different stocks in the same sector, two stocks in different sectors, or one stock in each sector of a pair. The row **real market** gives one value in each column. Each other row is one model, and gives the lowest and the highest value over 10 synthetic markets of 2766 days, the length of the data. A model matches the real market in a column when the real value falls inside that model's range.

| Market or model | Average correlation, same sector | Average correlation, different sectors | Average correlation, Real Estate and Utilities | Average correlation, Consumer Staples and Information Technology | Average correlation, Energy and Information Technology |
|:--|--:|--:|--:|--:|--:|
| real market | 0.474 | 0.345 | 0.460 | 0.248 | 0.310 |
| single index model | 0.315 to 0.382 | 0.286 to 0.350 | 0.218 to 0.275 | 0.250 to 0.305 | 0.287 to 0.360 |
| market and sectors | 0.453 to 0.524 | 0.290 to 0.374 | 0.239 to 0.323 | 0.256 to 0.324 | 0.296 to 0.377 |
| market and sectors, with the Cholesky step | 0.450 to 0.518 | 0.308 to 0.386 | 0.437 to 0.504 | 0.212 to 0.283 | 0.285 to 0.345 |
| market and FRED series, with the Cholesky step | 0.313 to 0.443 | 0.278 to 0.404 | 0.230 to 0.343 | 0.239 to 0.355 | 0.281 to 0.413 |
| market, sectors, and FRED series, with the Cholesky step | 0.455 to 0.530 | 0.320 to 0.396 | 0.427 to 0.482 | 0.225 to 0.284 | 0.284 to 0.376 |

## FRED series

Each row averages over the stocks of one sector. R² is the fraction of the variance of a stock's daily growth rates that fitting step 1 explains, with SPY alone or with SPY and the FRED series. Each loading column gives the average loading of fitting step 1 on one FRED series: the change in a stock's growth rate (1/yr) when the economic factor of that series changes by one unit. The economic factors have different units, so compare loadings only within a column, across sectors.

| Sector | Average R² with SPY | Average R² with SPY and the FRED series | Average loading on the 10-year Treasury yield | Average loading on the 10-year breakeven inflation | Average loading on the Brent oil price | Average loading on the US dollar index |
|:--|--:|--:|--:|--:|--:|--:|
| Communication Services | 0.29 | 0.30 | -0.88 | 0.10 | -0.01 | -0.04 |
| Consumer Discretionary | 0.31 | 0.32 | -2.61 | 5.19 | -0.01 | -0.16 |
| Consumer Staples | 0.20 | 0.21 | -1.55 | -4.56 | -0.01 | 0.01 |
| Energy | 0.27 | 0.37 | 5.01 | 27.31 | 0.21 | -0.49 |
| Financials | 0.45 | 0.47 | 8.99 | 3.95 | 0.01 | -0.16 |
| Health Care | 0.29 | 0.30 | -0.91 | -1.89 | -0.01 | 0.04 |
| Industrials | 0.39 | 0.40 | 2.47 | 3.65 | 0.00 | -0.14 |
| Information Technology | 0.43 | 0.43 | -0.65 | -1.16 | -0.01 | -0.03 |
| Materials | 0.33 | 0.36 | 2.03 | 7.59 | 0.01 | -0.57 |
| Real Estate | 0.30 | 0.33 | -10.77 | 0.53 | 0.00 | -0.24 |
| Utilities | 0.21 | 0.24 | -10.50 | -0.05 | 0.00 | -0.06 |

