# Statistical Arbitrage and Signal Research

This project studies two ways to build an equity signal. The basket study asks whether deviations in the relative prices of energy ETFs can be traded after costs. The NIFTY 50 study asks whether price and volatility features can classify the direction of the next close. Both workflows use the same Python environment.

## Measured results from FES

The Flagship Financial Engineering System (FES) evaluated US stocks separately from the energy ETF and NIFTY workflows below. The figures here belong to the FES spread experiments.

| Experiment, 2021–2025 | Formation screen | Outcome |
| --- | --- | --- |
| Six-stock Johansen basket | 3 of 10 fits qualified | **+0.73% cumulative**, +0.15% CAGR, 0.082 Sharpe, −2.80% maximum drawdown |
| Coca-Cola and PepsiCo | 0 of 10 fits qualified | Cash throughout, undefined Sharpe |
| 36 peer pairs across six groups | 0 of 360 tests passed both stability and multiple-testing screens | No funded pair trades |

The positive result came from a standalone basket of KO, XOM, JPM, MSFT, JNJ and WMT. Its weights were estimated every 126 sessions after 504 initial observations. The account made decisions every 21 sessions. Only 152 of 1,255 daily returns were nonzero.

### What execution costs change

| One-way trading cost | 0 bp | 2 bp | 5 bp | 10 bp | 20 bp |
| --- | ---: | ---: | ---: | ---: | ---: |
| Five-year basket return | +1.22% | +1.03% | +0.73% | +0.26% | −0.73% |

Each run includes 3% annual borrow. The small gain at 5 bp disappears at 20 bp. The estimated daily mean return interval includes zero.

[Full methodology, limitations and reproduction](https://github.com/shprite21/flagship-financial-engineering-system/blob/766d4ef80d1a9aa8f20362ac280e0f148eece431/docs/modules/stat-arb.md)

## Run the original workflows

| Research question | Run from this directory | Inspect |
| --- | --- | --- |
| How do basket weights and entry thresholds affect held-out returns? | `python main.py` | [Basket configuration](configs/strategy_config.yaml), [published charts](results/figures/), [analysis notebooks](notebooks/), [methodology](docs/basket-trading.md) |
| How accurately do market regimes and technical indicators classify the next NIFTY close? | `python market_regime_detection.py`, then `python launch_dashboard.py` | [Training and dashboard guide](docs/trend-prediction.md), `comparison_results.csv`, `test_predictions.csv` |

## Setup

From the repository root, create a virtual environment and install the shared dependencies.

```shell
cd 02-Statistical-Arbitrage-and-Signal-Research
python -m venv .venv
```

Activate it with `.venv\Scripts\Activate.ps1` in PowerShell or `source .venv/bin/activate` in a POSIX shell, then run `python -m pip install -r requirements.txt`.

## Reading the results

The default basket is XLE, VDE, and IYE. Engle–Granger and Johansen tests describe their price relationship. Optuna chooses spread weights, thresholds, lookback, and position size using a validation slice inside the training period. The remaining dates provide the out-of-sample portfolio report. Enable rolling re-optimization with `walk_forward.enabled` in the configuration. A previous basket run can reuse its saved price panel with `python main.py --use-cached-data`.

The NIFTY workflow downloads daily OHLCV data and compares logistic regression, random forest, and XGBoost on a chronological split. The dashboard reads the resulting prediction probabilities, feature importances, and regime labels. The historical study defines its volatility threshold using the full sample and ranks the models on the test set. Interpret the rankings as retrospective comparisons. The classification metrics measure direction, while the basket returns include exposure and trading costs.
