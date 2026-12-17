# Model outputs

Notebook 02 writes the following files to the local `crypto_hedging_outputs/` folder after execution:

- `hedge_strategy_comparison.csv`: out-of-sample observations, hedge effectiveness, hedged/unhedged volatility, 95% VaR and CVaR, and mean hedged return by asset and strategy.
- `BTCUSDT_dynamic_hedge_ratios.csv`: rolling OLS, Random Forest and (if estimation succeeds) GARCH-DCC hedge-ratio series.
- `ETHUSDT_dynamic_hedge_ratios.csv`: corresponding ETH hedge-ratio series.

These are generated outputs, not pre-filled results. Run both notebooks before reporting empirical performance.