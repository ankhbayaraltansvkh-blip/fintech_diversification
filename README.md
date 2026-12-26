# Do European fintech stocks diversify a traditional portfolio?

## Short answer:
Not in this test. I replaced 10% of a STOXX Europe 600 fund with Adyen, Nexi or Wise. Replacing with Nexi and Adyen raised the volatility from 14.5% to 15.3% and 16.3%, respectively. Replacing with Wise raised the volatility to 15.3%, while only slightly improving the return.
![Risk vs return](chart4_risk_return.png)

## Data and method
    Source: Yahoo Finance, downloaded with yfinance
    Period: 1 December 2021 to 24 December 2026
    Sample: 1,261 trading days with a price for all five tickers
    Fintech stocks: Adyen (ADYEN.AS), Nexi (NEXI.MI), Wise (WISE.L)
    Benchmarks: STOXX Europe 600 fund (EXSA.DE), FTSE MIB index (FTSEMIB.MI)
    Measures: compound annual growth rate, annualised volatility and correlation of daily returns

## Findings:

## 1. The fintech stocks had more risk and less return
| Ticker | Annual return % | Volatility % | Biggest one-day move % |
|---|---:|---:|---:|
| Adyen | ≈ −19 | ≈ 52 | 38.98 |
| Nexi | ≈ −18 | ≈ 36 | 16.63 |
| Wise | ≈ 5 | ≈ 41 | 16.37 |
| Europe fund | 9.79 | 14.54 | 5.26 |
| FTSE MIB | ≈ 14 | ≈ 19 | 6.95 |

![Price performance](chart1_performance.png)

## 2. Risk changed a lot over time
The fintech stocks were more volatile than the benchmarks for most of the period. Adyen stood out: its 60-day volatility went above 100% for a short time in late 2023.

![Rolling volatility](chart3_rolling_volatility.png)

## 3. Correlations were moderate
| Stock | With Europe fund | With FTSE MIB |
|---|---:|---:|
| Adyen | 0.50 | 0.43 |
| Nexi | 0.52 | 0.52 |
| Wise | 0.42 | 0.39 |

![Correlation](chart2_correlation.png)

Wise had the weakest link to both benchmarks. The two benchmarks moved closely together (0.89).

## 4. A 10% fintech slice did not reduce risk
   
| Portfolio | Annual return % | Volatility % | Return ÷ volatility |
|---|---:|---:|---:|
| 100% Europe | 9.79 | 14.54 | 0.67 |
| 90% Europe + 10% Adyen | 7.60 | 16.34 | 0.47 |
| 90% Europe + 10% Nexi | 7.10 | 15.27 | 0.46 |
| 90% Europe + 10% Wise | 10.00 | 15.27 | 0.65 |
| 90% Europe + 10% mix of all three | 8.27 | 15.39 | 0.54 |

## Conclusion
A moderate correlation was not enough, because the fintech stocks were far more volatile than the fund. 

## Limitations
Only three fintech stocks, one slice size (10%) and one period.
FTSE MIB is a price index, so it leaves out dividends.
Days with a missing price were dropped, so some returns cover more than one trading day.
Portfolio weights are reset daily, with no trading costs or taxes.
Wise is priced in British pence, and the GBP/EUR exchange rate is ignored.
Correlations change over time and may differ with weekly or monthly returns.

## Files and how to run

- `fintech_diversification.ipynb`: the analysis
- `fintech_results.xlsx`: the results

```
pip install yfinance pandas numpy matplotlib openpyxl
```

Open the notebook in Jupyter and run all cells.

## Disclaimer

Past data is not a forecast. This is an educational analysis, not investment advice.
