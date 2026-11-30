
# Market Simulation

A Python project that simulates trading activity using a limit order book and visualizes the resulting price movements in real time.

The goal was to better understand how trading activity, liquidity, and order execution influence price formation.

## Features

- Limit order book with bid and ask orders
- Market and limit order execution
- Order cancellations and partial fills
- Randomly generated trading activity from simulated market participants
- Real-time candlestick chart using Matplotlib
- OHLC and volume data generated from executed trades

## How It Works

The simulation starts with an order book containing buy and sell orders around an initial price.

Simulated traders then submit orders, which either provide liquidity or execute against existing orders. Executed trades are recorded and used to update the market price.

The trading data is aggregated into one-second candles and displayed in a continuously updating chart.

## Technologies

- Python
- Pandas
- Matplotlib

## How to Run

Install the required libraries:

```bash
pip install pandas matplotlib
```

Run the simulation:

```bash
python MarketSimulation.py
```

A window will open showing the simulated market activity.

## Limitations

This is an experimental project designed to explore market mechanics. Trading activity is generated randomly, and the model does not attempt to reproduce all the complexities of real financial markets.
