# Model outputs

Notebook 02 writes the following files to the local `crypto_hedging_outputs/` folder after execution:

- `hedge_strategy_comparison.csv`: out-of-sample observations, hedge effectiveness, hedged/unhedged volatility, 95% VaR and CVaR, and mean hedged return by asset and strategy.
- `BTCUSDT_dynamic_hedge_ratios.csv`: rolling OLS, Random Forest and (if estimation succeeds) GARCH-DCC hedge-ratio series.
- `ETHUSDT_dynamic_hedge_ratios.csv`: corresponding ETH hedge-ratio series.

These are generated outputs, not pre-filled results. Run both notebooks before reporting empirical performance.

## New robustness outputs

After running the added Section 7 in Notebook 02, the following additional files are generated:

- `robustness_full_test_sample.csv`: benchmark and model metrics on the complete holdout.
- `robustness_subperiods.csv`: results across three chronological portions of the holdout.
- `transaction_cost_sensitivity.csv`: illustrative 1, 5 and 10 bps costs applied to absolute futures hedge-notional turnover.
- `paired_block_bootstrap_vs_1to1.csv`: paired moving-block bootstrap intervals for differences in squared hedged returns versus the 1:1 hedge.

The transaction-cost sensitivity is not a full trading-cost simulation: it excludes spot entry/exit, funding, bid-ask spread, market impact and slippage. Funding-rate data are not yet incorporated. The bootstrap comparison is descriptive and should not be interpreted as proof of generalisable superiority.
