# Model and robustness outputs

Notebook 02 writes the following files to the local `crypto_hedging_outputs/` folder after execution. The corresponding reported robustness tables are committed in this repository under `outputs/`.

## Main model outputs

- `hedge_strategy_comparison.csv`: out-of-sample observations, hedge effectiveness, hedged/unhedged volatility, 95% VaR and CVaR, and mean hedged return by asset and strategy.
- `BTCUSDT_dynamic_hedge_ratios.csv`: rolling OLS, Random Forest and (if estimation succeeds) GARCH-DCC hedge-ratio series.
- `ETHUSDT_dynamic_hedge_ratios.csv`: corresponding ETH hedge-ratio series.

## Committed robustness tables

- [robustness_full_test_sample.csv](robustness_full_test_sample.csv): 763-observation holdout metrics for the 1:1 benchmark and four model strategies.
- [robustness_subperiods.csv](robustness_subperiods.csv): metrics across three chronological portions of the holdout.
- [transaction_cost_sensitivity.csv](transaction_cost_sensitivity.csv): illustrative 1, 5 and 10 bps costs applied to absolute futures hedge-notional turnover.
- [paired_block_bootstrap_vs_1to1.csv](paired_block_bootstrap_vs_1to1.csv): paired moving-block bootstrap intervals for differences in squared hedged returns versus the 1:1 hedge.

The committed tables contain the rounded values reported from the executed Colab run. Rerunning the notebooks may produce slightly different values if the exchange revises historical data or the sample endpoint changes.

## Reproducibility status

The committed numerical CSVs were generated before the DCC likelihood-timing correction now present in Notebook 02. Rerun Sections 1–7 and replace the main comparison, hedge-ratio and robustness CSVs before citing the updated DCC or robustness results. On rerun, the notebook also saves BTC and ETH cumulative hedged-return charts to `crypto_hedging_outputs/figures/` in the Colab runtime; commit those PNG files to this repository to publish them.

## Interpretation and limitations

The 1:1 hedge is a strong benchmark because spot and perpetual-futures returns are exceptionally highly correlated in this sample. Rolling OLS and Random Forest are close to the benchmark; the reported bootstrap intervals do not establish a clear difference for either. Static OLS and GARCH-DCC have higher squared-return differences than 1:1 with intervals above zero in the reported bootstrap.

The transaction-cost sensitivity is illustrative, not a complete trading-cost simulation. It excludes spot entry/exit costs, actual bid-ask spreads, market impact, slippage and funding. Funding-rate data are not incorporated. Do not interpret these tables as evidence of net perpetual-futures profitability.

The bootstrap comparison is conditional on this test sample and resampling design; it is not proof of out-of-sample superiority in other market regimes.
