# Derivatives Pricing + Market Making System

A production-style quantitative trading systems project that simulates a simplified options exchange. The system combines:

- Geometric Brownian Motion stock simulation
- Black-Scholes option pricing
- Greeks computation
- Inventory-aware market making
- Stochastic customer order flow
- Dynamic delta hedging
- Risk analytics
- Python vs C++ performance benchmarking

The project is designed to resemble a realistic sell-side or proprietary trading system where a dealer continuously quotes options, manages inventory exposure, hedges directional risk, and analyzes trading performance.

## Measured results from FES

The Flagship Financial Engineering System (FES) tested a later version with price-sensitive customer flow and mandatory close-out. The results below use the FES simulator. The single simulation bundled here has a different execution model.

Each group contains 48 paths of 780 events. The candidate and fixed-quote controls face the same underlying prices and customer draws. All positions close at modeled prices with fees and slippage.

| Scenario | Fixed hedged mean | Cost-aware mean and 95% interval | Residual delta RMSE |
| --- | ---: | ---: | ---: |
| Group A | −$8,559 | **+$1,734** [+$1,475, +$1,982] | 72.0 shares |
| Group B | −$8,590 | **+$1,641** [+$1,430, +$1,856] | 72.6 shares |
| Adverse flow and jumps | −$17,457 | −$1,346 [−$1,633, −$1,073] | 75.1 shares |

The stress test reuses the 96 seeds. The worst 5% of paths lost $4,159 on average, exceeding the $3,000 limit. Low delta exposure offered little protection against customers trading on stale quotes. Halving customer willingness to cross the spread reduced mean profit to $102.

### Pricing and execution in the FES experiment

| Component | How it works |
| --- | --- |
| Underlying | Simulate stock prices using geometric Brownian motion, with separate jump and volatility stresses. |
| Valuation | Compute Black–Scholes prices and Greeks. Delta measures the change in option value for a small change in spot. |
| Quotes | Set a spread using estimated premium moves and hedge costs. Tilt quotes with inventory and display up to three contracts per side. |
| Customer flow | A customer trades only when the quote clears a simulated reservation price. Wider spreads can reduce fills. |
| Hedge | The selected policy triggers at 90 shares of delta and targets 40 residual shares. Hedge orders become eligible at the next event. |
| Accounting | Track fees, stock slippage and margin. Liquidate options and stock before measuring terminal cash less initial cash. |

The policy was selected on 24 development seeds.

[Full methodology, limitations and reproduction](https://github.com/shprite21/flagship-financial-engineering-system/blob/766d4ef80d1a9aa8f20362ac280e0f148eece431/docs/modules/derivatives.md)

---

# Core Objectives

This project demonstrates:

- Derivatives pricing knowledge
- Quantitative finance mathematics
- Trading systems engineering
- Market microstructure understanding
- Real-time risk management
- Low-latency optimization using C++
- Production-style software architecture

It is designed for:

- Quant research internships
- Quant developer roles
- Derivatives trading interviews
- MFE/MSFE applications
- Quantitative systems portfolios

---

# Quantitative Concepts

## Geometric Brownian Motion

Underlying stock prices are simulated using:

\[
dS_t = \mu S_t dt + \sigma S_t dW_t
\]

where:

- \( \mu \) = drift
- \( \sigma \) = volatility
- \( W_t \) = Brownian motion

---

## Black-Scholes Pricing

European call option pricing:

\[
C = S N(d_1) - K e^{-rT} N(d_2)
\]

with:

\[
d_1 = \frac{\ln(S/K) + (r + \sigma^2/2)T}{\sigma \sqrt{T}}
\]

\[
d_2 = d_1 - \sigma \sqrt{T}
\]

The system supports:

- European calls
- European puts
- Dynamic repricing through time

---

## Delta Hedging

Portfolio delta exposure is managed dynamically using stock hedging:

\[
\Delta = \frac{\partial V}{\partial S}
\]

The system continuously:

1. Computes portfolio delta
2. Monitors hedge thresholds
3. Executes hedge trades
4. Reduces first-order directional exposure

The simulation also illustrates:

- discrete hedging error
- transaction-cost tradeoffs
- residual gamma exposure
- hedge turnover dynamics

---

# Project Structure

```text
market_making/
├── data/
├── python/
│   ├── gbm_simulator.py
│   ├── black_scholes.py
│   ├── greeks.py
│   ├── market_maker.py
│   ├── order_flow.py
│   ├── delta_hedger.py
│   ├── pnl_analysis.py
│   └── benchmark.py
├── cpp/
│   ├── black_scholes.cpp
│   ├── greeks.cpp
│   ├── benchmark.cpp
│   └── Makefile
├── notebooks/
│   └── analysis.ipynb
├── plots/
├── results/
├── requirements.txt
└── README.md
```

---

# System Components

## 1. GBM Stock Simulation

Simulates realistic stock price dynamics using stochastic processes.

Features:

- configurable volatility
- configurable drift
- multiple timesteps
- Monte Carlo-style path generation

Outputs:

- stock price paths
- returns series
- realized volatility estimates

---

## 2. Black-Scholes Pricing Engine

Implements analytical option pricing in:

- Python
- C++

Supports:

- call pricing
- put pricing
- vectorized evaluations
- benchmark throughput testing

Outputs:

- option value
- intrinsic value
- time value

---

## 3. Greeks Engine

Computes:

- Delta
- Gamma
- Vega
- Theta
- Rho

Used for:

- hedging
- inventory risk management
- exposure monitoring
- PnL attribution

---

## 4. Market Maker Engine

The market maker continuously publishes bid/ask quotes:

\[
\text{Bid} = \text{Mid Price} - \text{Spread}
\]

\[
\text{Ask} = \text{Mid Price} + \text{Spread}
\]

Features:

- inventory-aware quote skewing
- spread capture
- adverse selection simulation
- dynamic quote adjustment

Inventory pressure shifts quotes to discourage excessive one-sided positioning.

---

## 5. Order Flow Simulation

Simulates stochastic customer activity:

- buy orders
- sell orders
- no-trade events

This approximates simplified exchange-style interaction between market participants and the dealer.

---

## 6. Inventory Management

Tracks:

- option inventory
- stock hedge inventory
- net delta exposure
- cumulative risk state

The system continuously updates dealer exposure after each simulated trade.

---

## 7. Dynamic Delta Hedging

The hedge engine dynamically trades underlying stock whenever portfolio delta breaches a threshold.

The simulation evaluates:

- hedge quality
- hedge turnover
- transaction costs
- residual exposure
- hedge error over time

This demonstrates realistic continuous risk management mechanics used by derivatives desks.

---

## 8. PnL & Risk Analytics

The analytics engine computes:

- cumulative PnL
- realized volatility
- Sharpe ratio
- drawdowns
- inventory exposure
- hedge error
- portfolio delta trajectories

Visualizations are generated using matplotlib.

---

# Python vs C++ Benchmarking

The project compares Python and C++ pricing performance across large-scale option evaluations.

The C++ engine is optimized for:

- lower latency
- higher throughput
- computational efficiency

Python remains useful for:

- research workflows
- orchestration
- visualization
- analytics pipelines

---

# Simulation Workflow

```text
1. Generate next GBM stock price
2. Reprice options using Black-Scholes
3. Compute Greeks
4. Publish inventory-aware bid/ask quotes
5. Simulate customer order flow
6. Execute option trades
7. Update inventory exposure
8. Recompute portfolio delta
9. Execute hedge trades if needed
10. Mark portfolio to market
11. Record PnL and risk metrics
```

---

# Outputs

## Results (`results/`)

- `gbm_stock_path.csv`
- `simulation_state.csv`
- `option_trades.csv`
- `hedge_trades.csv`
- `risk_metrics.json`
- `benchmark_results.json`

---

## Plots (`plots/`)

- `market_making_dashboard.png`
- `cumulative_pnl.png`
- `inventory_exposure.png`
- `hedge_error.png`
- `realized_volatility.png`
- `option_trade_prices.png`
- `pricing_benchmark.png`

---

# Technologies

## Python

- numpy
- pandas
- scipy
- matplotlib

## C++

- STL
- cmath
- chrono

---

# Quick Start

Run the commands below from the `market_making/` directory. The [combined derivatives guide](../README.md) includes an example that prices a contract chosen by the index strategy selector.

Install dependencies:

```bash
pip install -r requirements.txt
```

Run the full market-making simulation:

```bash
python python/market_maker.py
```

Run pricing benchmarks:

```bash
python python/benchmark.py --n 200000
```

---

# C++ Build

Automatic benchmark compilation uses:

```bash
g++ -O3 -std=c++17 cpp/benchmark.cpp cpp/black_scholes.cpp cpp/greeks.cpp -o results/cpp_benchmark
```

Manual build:

```bash
cd cpp
make
make run
```

If no compiler is detected, the Python benchmark still executes while C++ results are marked unavailable.

---

# Future Extensions

Potential upgrades:

- multi-strike option books
- multi-expiry surfaces
- implied volatility calibration
- stochastic volatility models
- jump-diffusion dynamics
- Avellaneda-Stoikov market making
- exchange latency simulation
- partial fills and queue positioning
- NumPy vectorization / Numba acceleration
- reinforcement learning market maker
- CI pipelines and unit testing

---

Arnaav Raj
