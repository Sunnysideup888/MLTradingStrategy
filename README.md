A PyTorch autoregressive linear regression model that forecasts next-period log returns for BTC/USDT from past log returns and backtests a simple sign-based trading strategy on Binance hourly (and 8-hour) data. Behaves like mean revision (negative coefficient) or momentum (positive coefficient) depending on what is learned.

Sections are roughly data acquisition, feature engineering, model definition, train/test split, training, backtesting, benchmarking, transaction costs, different time frame comparison.

Based on the following YouTube tutorial: https://youtu.be/iWSDY8_5N3U?si=PcrUAn2wlyna63QG