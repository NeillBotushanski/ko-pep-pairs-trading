# KO/PEP Pairs Trading

A Monte Carlo study of one pairs trade: short USD 100,000 of Coca-Cola (KO), long USD 100,000 of PepsiCo (PEP), with USD 100,000 in cash earning 5% a year. Course project for MMF2021H (Numerical Methods in Finance), University of Toronto.

**Question:** what is the trade expected to make, how bad can it get, and at what KO/PEP ratio should it be entered and closed?

## Method

- **Data:** daily adjusted prices for KO and PEP from Yahoo Finance
- **Calibration:** volatility and correlation from the last 3 years of returns; mean reversion of the log price ratio fitted by regression
- **Model A:** geometric Brownian motion with correlated shocks
- **Model B:** Model A plus Ornstein-Uhlenbeck mean reversion in the KO/PEP ratio
- **Simulation:** 1,000,000 daily paths over 60 trading days, with the same shocks used in both models

## Results

P&L in USD, per USD 100,000 on each side:

| Trade | Model | Expected P&L | 5th percentile | 95th percentile |
|---|---|---:|---:|---:|
| Enter 9 Oct, value 16 Oct 2026 | A | 99 | -3,745 | 3,977 |
| Enter 9 Oct, value 16 Oct 2026 | B | 349 | -3,485 | 4,217 |
| Enter 12 Oct 2026, value on day 60 | A | 1,191 | -12,354 | 15,260 |
| Enter 12 Oct 2026, value on day 60 | B | 4,281 | -8,753 | 17,883 |

| Level | KO/PEP ratio |
|---|---:|
| Take profit (long-run mean) | 0.500 |
| Enter at or above (one standard deviation above the mean) | 0.654 |
| Ratio at entry, 12 Oct 2026 | 0.709 |
| Stop-loss | 0.804 |

- Mean reversion is slow: the half-life is about 1.8 years, so only about 9% of the gap is expected to close in 60 trading days.
- Without mean reversion, the only expected profit is the interest on the cash.

![Entry, exit and stop levels](results/entry_exit.png)

![P&L distributions](results/pnl_histograms.png)

## Files

| Path | Contents |
|---|---|
| `ko_pep_pairs_trading.ipynb` | Full analysis with code, charts and commentary |
| `results/` | Result tables and charts from the run above |

## Run it

```bash
pip install -r requirements.txt
jupyter notebook ko_pep_pairs_trading.ipynb
```

The notebook downloads prices when it runs. Adjusted prices are revised over time, so a new run can differ slightly from the tables above.

## Limits

- Shocks are normal, but the return difference between the two stocks has fatter tails than that.
- Trading costs, stock-borrow fees and margin are not included in the results.

For coursework and research only, not investment advice.
