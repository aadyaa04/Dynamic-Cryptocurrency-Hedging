# Data provenance

Notebook 01 downloads daily klines for BTCUSDT and ETHUSDT from Binance spot and USDⓈ-M perpetual futures public endpoints.

- Spot endpoint: `https://api.binance.com/api/v3/klines`
- USDⓈ-M futures endpoint: `https://fapi.binance.com/fapi/v1/klines`
- Interval: `1d`
- Start: 2020-01-01 UTC
- End: latest completed UTC day at execution time

The notebook stores the four raw series and aligned close-price/log-return panels in a local `crypto_hedging_data/` directory. The downloaded data is not committed to this repository by default.

Source documentation: [Binance public data](https://github.com/binance/binance-public-data).