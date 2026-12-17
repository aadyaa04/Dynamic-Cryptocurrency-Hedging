# Dynamic Cryptocurrency Hedging

An empirical financial-econometrics and machine-learning study of dynamic hedging for Bitcoin and Ethereum spot exposure using Binance USDⓈ-M perpetual futures.

## Research question

Do time-varying hedge ratios estimated with rolling OLS, a GARCH-DCC model, and Random Forest reduce the variance and tail risk of BTC and ETH spot exposure more effectively than a static OLS hedge?

## Market data and sample

- **Venue:** Binance spot and USDⓈ-M perpetual futures.
- **Instruments:** BTCUSDT and ETHUSDT.
- **Frequency:** Daily OHLCV candles; close-to-close log returns.
- **Start date:** 1 January 2020; end date is the latest completed daily candle available when the notebook is run.
- **Source:** Binance public market-data API and public historical market-data archive documentation.
- **Contract type:** Perpetual futures, not dated CME futures.

Notebook 01 downloads the four market series, aligns their dates, checks missing/duplicate observations, and saves raw and aligned CSV files. See [Binance public data documentation](https://github.com/binance/binance-public-data) and [Binance API documentation](https://binance-docs.github.io/apidocs/).

## Methods

1. **Static OLS:** hedge ratio estimated on the training sample.
2. **Rolling OLS:** trailing 60-observation covariance/variance hedge ratio, lagged one day.
3. **GARCH-DCC:** univariate GARCH(1,1) conditional volatilities combined with a DCC(1,1) conditional correlation process.
4. **Random Forest:** predicts the trailing OLS hedge ratio from lagged returns, rolling volatility, covariance and correlation features.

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

Run Notebook 01 first. Keep the generated `crypto_hedging_data/` folder in the same Colab session before running Notebook 02.

## Limitations

This is a historical backtest, not an executable trading strategy. It excludes trading fees, bid-ask spreads, slippage, margin requirements, liquidation risk and (critically for perpetuals) funding payments. Daily bars do not model intraday hedge execution. The GARCH-DCC implementation is a two-stage estimate and should be subjected to convergence and parameter-sensitivity checks. Random Forest predicts a rolling statistical hedge target; it does not establish a causal or structural relationship.

**No performance results are claimed until the notebooks have been executed and outputs inspected.** Do not interpret the methodology outline as empirical findings.

## Reproducibility

The notebooks fix the Random Forest random seed, define the training/test split chronologically, record model assumptions, and export the aligned data and evaluation tables. API data can be updated or corrected by the exchange; preserve the downloaded CSV files used for any reported run.
