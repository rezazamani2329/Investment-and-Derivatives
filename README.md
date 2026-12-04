# Investments and Asset Pricing: Factor Portfolios, Value Premium and Duration

UC Berkeley MFE **230A Investments** project, done with Shivesh Prakash, Jack Duncan and Paraj Goyal. It studies classic questions from the empirical asset-pricing literature using the Fama–French size/value portfolios, the market portfolio and the T-bill, July 1926 to December 2025.

**Notebook:** [`Investment_and_asset_pricing__230A_A3.ipynb`](Investment_and_asset_pricing__230A_A3.ipynb). Data: `Factors.csv` (Ken French data library, not included).

## Assets

| Asset | Description |
|---|---|
| Small-Low | Small growth stocks (low book-to-market) |
| Small-High | Small value stocks (high book-to-market) |
| Big-Low | Large growth stocks |
| Big-High | Large value stocks |
| Market | Value-weighted NYSE, AMEX and NASDAQ portfolio |
| T-bill | 30-day Treasury bill (risk-free rate) |

## Questions and methods

| Part | Question | Method |
|---|---|---|
| (c-i) | How efficient are the factor portfolios? | Sample means and covariance of excess returns; ex-post mean–variance frontier with and without the risk-free asset; tangency vs. market Sharpe ratios |
| (c-ii) | Does CAPM price them? | Expected return vs. beta (security market line) and CAPM alphas |
| (d-iii) | Has the value premium changed? | One-year moving average of small HML (small value minus small growth), 1964–1994 vs. 1995–2025 |
| (d-iv) | Risk and reward by era | Mean, volatility and Sharpe ratio of the market excess return and small HML in each subperiod |
| (d-v) | Style momentum and reversal? | Quarterly small HML autocorrelation function up to 12 quarters |
| (e) | Does duration explain value? | Cumulative returns and CAPM alphas of a short- minus long-duration portfolio (cash-flow duration, following Lettau) |

Samples: the whole period (1926–2025) and two subsamples (1926–1963 and 1964–2025).

## Workflow

```mermaid
flowchart LR
    D["Factors.csv<br/>monthly, 1926–2025"] --> X["Excess returns<br/>over T-bill"]
    X --> MV["Mean–variance frontier<br/>tangency portfolio, Sharpe ratios"]
    X --> CAPM["CAPM betas and alphas<br/>security market line"]
    X --> HML["Small HML<br/>moving average, subperiod stats"]
    HML --> ACF["Quarterly autocorrelations<br/>style momentum and reversal"]
    X --> DUR["Duration factor<br/>cumulative return and alpha"]
```

## Key formulas

- **Tangency portfolio:** $w^{*} \propto \Sigma^{-1}\mu$, Sharpe ratio $\sqrt{\mu^\top \Sigma^{-1} \mu}$
- **Frontier constants:** $A = \mathbf{1}^\top\Sigma^{-1}\mathbf{1}$, $B = \mathbf{1}^\top\Sigma^{-1}\mu$, $C = \mu^\top\Sigma^{-1}\mu$
- **CAPM alpha:** $R_i - R_f = \alpha_i + \beta_i (R_m - R_f) + \varepsilon_i$

## Tools

Python · NumPy · pandas · statsmodels · Matplotlib

---
Reza Zamani · [Website](https://rezazamani2329.github.io/) · [GitHub](https://github.com/rezazamani2329)
