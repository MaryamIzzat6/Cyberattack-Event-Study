# Stock Price Reactions to Cyberattack Disclosures

**Maryam Izzat · University of Connecticut · December 2026**

[Read the four-page report](Research_Report.pdf) · [Explore the Python notebook](Cyberattack_Event_Study.ipynb)

How unusual were the returns on JPMorgan Chase and Capital One shares after investors learned about cyberattacks? I compared the next trading session after each report with a benchmark estimated from historical market and financial sector returns.

## Findings

| Trading session | Actual close | Model price | Gap per share | Abnormal log return | Two-sided p-value |
|---|---:|---:|---:|---:|---:|
| JPMorgan · Aug 28, 2014 | $59.16 | $59.31 | −$0.15 | −0.25% | 0.662 |
| JPMorgan · Oct 3, 2014 | $60.30 | $59.79 | +$0.51 | +0.85% | 0.144 |
| Capital One · Jul 30, 2019 | $91.21 | $96.58 | −$5.37 | −5.72% | <0.001 |

Capital One's one-day shortfall was statistically significant across all three benchmark choices. The cumulative result through day five was less conclusive (p = 0.212). Neither JPMorgan return fell outside its 95% prediction interval.

## Method

I fitted separate OLS regressions of daily log returns on SPY and XLF. Both JPMorgan events use the same 175 observations before the August report. Capital One uses 200 observations ending six sessions before its disclosure session. I also fitted single-benchmark models and compared cumulative abnormal returns across overlapping windows.

The price gaps measure deviations from a historical benchmark. Other news could influence the same returns, so these figures cannot establish economic damages.

## Reproduce the analysis

Download the notebook and open it in JupyterLab. Install pandas, NumPy, SciPy, statsmodels and Matplotlib if needed. Restart the kernel and run all cells in order. The embedded Yahoo Finance snapshot contains 454 bank-date records and requires no live download. The notebook links to the disclosure sources and documents how prices and event dates were selected.

This analysis extends a University of Connecticut course project.
