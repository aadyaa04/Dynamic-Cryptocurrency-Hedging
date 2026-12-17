# Dynamic Cryptocurrency Hedging

An empirical financial-econometrics and machine-learning study of dynamic hedging for Bitcoin and Ethereum spot exposure using Binance USDⓈ-M perpetual futures.

## Research question

Do time-varying hedge ratios estimated with rolling OLS, a GARCH-DCC model, and Random Forest reduce the variance and tail risk of BTC and ETH spot exposure more effectively than a static OLS hedge and a simple 1:1 benchmark?

## Market data and sample

- **Venue:** Binance spot and USDⓈ-M perpetual futures.
- **Instruments:** BTCUSDT and ETHUSDT.
- **Frequency:** Daily OHLCV candles; close-to-close log returns.
- **Start date:** 1 January 2020; end date is the latest completed daily candle available when the notebook is run.
- **Source:** Binance public market-data API and public historical market-data archive documentation.
- **Contract type:** Perpetual futures, not dated CME futures.

Notebook 01 downloads the four market series, aligns their dates, checks missing/duplicate observations, and saves raw and aligned CSV files. See [Binance public data documentation](https://github.com/binance/binance-public-data) and [Binance API documentation](https://binance-docs.github.io/apidocs/).

## Methods

1. **1:1 benchmark:** one unit of futures exposure per unit of spot exposure.
2. **Static OLS:** hedge ratio estimated on the training sample.
3. **Rolling OLS:** trailing 60-observation covariance/variance hedge ratio, lagged one day.
4. **GARCH-DCC:** univariate GARCH(1,1) conditional volatilities combined with a DCC(1,1) conditional correlation process.
5. **Random Forest:** predicts the trailing OLS hedge ratio from lagged returns, rolling volatility, covariance and correlation features.

For a long spot position, hedged return is defined as:

`r^{hedged}_t = r^{spot}_t - \\beta_t r^{futures}_t`

The hedge ratio available before day t is applied to day t's returns. The sample is split chronologically (70% training, 30% test). Evaluation includes hedge effectiveness, hedged volatility, empirical 95% VaR and CVaR.

## Repository structure

```text
Dynamic-Cryptocurrency-Hedging/
├── data/                 # Data notes and provenance
├── notebooks/
│   ├── 01_data_acquisition_and_eda.ipynb
│   └── 02_dynamic_hedging_models.ipynb
├── outputs/               # Exported comparison tables and hedge ratios
└── README.md
```

## How to run

Open the notebooks in Google Colab in order:

1. [01 — Data acquisition and EDA](https://colab.research.google.com/github/aadyaa04/Dynamic-Cryptocurrency-Hedging/blob/main/notebooks/01_data_acquisition_and_eda.ipynb)
2. [02 — Dynamic hedge models and evaluation](https://colab.research.google.com/github/aadyaa04/Dynamic-Cryptocurrency-Hedging/blob/main/notebooks/02_dynamic_hedging_models.ipynb)

Run Notebook 01 first. If using separate Colab sessions, download the generated data ZIP from Notebook 01 and upload it in Notebook 02; the notebook supports the extracted CSVs in the Colab working directory.

## Out-of-sample results

> **Reproducibility note:** Notebook 02 was rerun after correcting DCC likelihood timing: each observation is scored using the prior conditional-correlation state before updating the recursion. The main comparison, hedge-ratio, robustness CSVs and both cumulative hedged-return charts have been refreshed from that run and committed under `outputs/`. The reported test sample contains 763 observations per asset.

The reported run contains 763 test observations for each asset. The 1:1 hedge is a very strong benchmark:

| Asset | Strategy | Hedge effectiveness | Hedged volatility |
|---|---|---:|---:|
| BTC | 1:1 hedge | 0.999968 | 0.000135 |
| BTC | Rolling OLS | 0.999968 | 0.000137 |
| BTC | Random Forest | 0.999967 | 0.000138 |
| BTC | GARCH-DCC | 0.999956 | 0.000159 |
| BTC | Static OLS | 0.999950 | 0.000169 |
| ETH | 1:1 hedge | 0.999977 | 0.000171 |
| ETH | Random Forest | 0.999977 | 0.000170 |
| ETH | Rolling OLS | 0.999977 | 0.000173 |
| ETH | GARCH-DCC | 0.999973 | 0.000185 |
| ETH | Static OLS | 0.999963 | 0.000219 |

### Robustness findings

- **Subperiod analysis:** The three chronological test subperiods broadly preserve the full-sample pattern. The 1:1 hedge, Rolling OLS and Random Forest are close; Static OLS and GARCH-DCC generally show higher hedged volatility.
- **Turnover-cost sensitivity:** Illustrative 1, 5 and 10 bps deductions reduce mean net returns as assumed costs rise. GARCH-DCC has the highest reported total hedge turnover among the model strategies (1.379 for BTC and 1.187 for ETH). This is a simplified turnover-based sensitivity, not a complete execution-cost simulation.
- **Paired moving-block bootstrap:** Rolling OLS and Random Forest do not show a clear difference from the 1:1 benchmark in this sample. Static OLS and GARCH-DCC have positive squared-return differences with reported 95% bootstrap intervals above zero, indicating worse outcomes than 1:1 on this metric in this holdout.

The results do **not** establish that ML or GARCH-DCC materially improves on a simple 1:1 hedge. ETH Random Forest has marginally lower full-sample hedged volatility than 1:1 (0.000170 versus 0.000171), but the difference is very small and the bootstrap comparison does not establish a clear improvement.

Spot and perpetual-futures returns were exceptionally highly correlated (approximately 0.99998), and all estimated hedge ratios were close to one. The near-100% hedge effectiveness is therefore largely associated with the close co-movement of the two instruments; it should not be presented as evidence of extraordinary predictive power.

## Outputs

The `outputs/` directory contains the reported full-sample comparison, subperiod results, transaction-cost sensitivity, paired block-bootstrap comparison, hedge-ratio series and cumulative hedged-return figures. See [outputs/README.md](outputs/README.md) for the file inventory. Figures: [BTC cumulative hedged returns](outputs/figures/BTCUSDT_cumulative_hedged_returns.png) · [ETH cumulative hedged returns](outputs/figures/ETHUSDT_cumulative_hedged_returns.png).

## Limitations

This is a historical backtest, not an executable trading strategy. It excludes actual trading fees, bid-ask spreads, slippage, margin requirements, liquidation risk and (critically for perpetuals) funding payments. The turnover-cost exercise is illustrative and does not model actual order execution, market impact or spot-side costs. Daily bars do not model intraday hedge execution.

The GARCH-DCC implementation is a two-stage estimate. Its likelihood timing has been corrected, but optimizer convergence, initialization and parameter sensitivity still require inspection after rerunning the notebook; it should not yet be treated as a fully validated implementation. Random Forest predicts a rolling statistical hedge target; it does not establish a causal or structural relationship. Bootstrap results are conditional on this holdout and chosen block-bootstrap design; they do not prove generalisable superiority.

**Interpretation caution:** near-perfect hedge effectiveness in this dataset should not be interpreted as net perpetual-futures profitability. Funding payments are not included.

## Reproducibility

The notebooks fix the Random Forest random seed, define the training/test split chronologically, record model assumptions, and export the aligned data and evaluation tables. API data can be updated or corrected by the exchange; preserve the downloaded CSV files used for any reported run.
