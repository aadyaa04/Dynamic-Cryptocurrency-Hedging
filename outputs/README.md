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

The committed CSVs contain the exported results from the corrected Notebook 02 run (763 out-of-sample observations per asset). Rerunning the notebooks may produce different values if the exchange revises historical data or the sample endpoint changes. The BTC and ETH cumulative hedged-return figures are committed in [`figures/`](figures/).

## Reproducibility status

Notebook 02 was rerun after the DCC likelihood-timing correction. The seven CSV outputs and both cumulative hedged-return PNG figures from that corrected run have been uploaded and committed here. The figures are generated in the Colab runtime under `crypto_hedging_outputs/figures/` and are versioned in this repository under `outputs/figures/`.

## Interpretation and limitations

The 1:1 hedge is a strong benchmark because spot and perpetual-futures returns are exceptionally highly correlated in this sample. Rolling OLS and Random Forest are close to the benchmark; the reported bootstrap intervals do not establish a clear difference for either. Static OLS and GARCH-DCC have higher squared-return differences than 1:1 with intervals above zero in the reported bootstrap.

The transaction-cost sensitivity is illustrative, not a complete trading-cost simulation. It excludes spot entry/exit costs, actual bid-ask spreads, market impact, slippage and funding. Funding-rate data are not incorporated. Do not interpret these tables as evidence of net perpetual-futures profitability.

The bootstrap comparison is conditional on this test sample and resampling design; it is not proof of out-of-sample superiority in other market regimes.
