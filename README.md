# 📊 SMA–EMA Crossover Backtesting Strategy

A Python-based backtesting framework for crypto trading strategies, featuring the **SMA–EMA crossover model**.  
This project simulates trades, evaluates performance, and visualizes results such as equity curve, drawdowns, and trading signals.

---

## 🚀 Features

- ✅ Fetches OHLCV data from exchanges via **[ccxt](https://github.com/ccxt/ccxt)**
- ✅ Implements **SMA200 vs EMA21 crossover strategy**
- ✅ Trade execution with **fees and position sizing**
- ✅ Performance metrics:
  - Total Return
  - Sharpe Ratio
  - Max Drawdown
  - Best & Worst Trades
  - Win Rate
- ✅ Visualizations:
  - Price chart with buy/sell signals
  - Equity curve
  - Drawdown curve
  - PnL vs Asset performance

---

# Initialize strategy
bt = SMA_EMA_crossover_strategy()

# Prepare data & signals
bt.prepare_data()
bt.populate_indicators()
bt.populate_signals()

# Run backtest with custom starting balance
bt.run_backtest(starting_balance=5000)

# Calculate metrics
bt.calculate_metrics()

# Plot results (signals, equity curve, drawdown, PnL vs price)
bt.plot_results()


