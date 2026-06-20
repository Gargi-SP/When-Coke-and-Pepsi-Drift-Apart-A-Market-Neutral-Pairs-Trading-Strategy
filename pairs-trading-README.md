# When Coke and Pepsi Drift Apart: A Market-Neutral Pairs Trading Strategy

A statistical-arbitrage strategy — long one stock, short a correlated one,
betting that the *spread* between them reverts to its historical
relationship, regardless of which way the broader market moves.

## The idea

Find two stocks whose prices historically move together (the classic textbook
example: Coca-Cola and Pepsi — same industry, similar demand drivers). Their
price *ratio* tends to mean-revert even when neither stock's own price is
predictable on its own. When the spread between them drifts unusually wide,
bet it snaps back: short the outperformer, long the underperformer.

This is a genuinely different way to make money than directional
trading — it's a relative-value bet. You don't care whether the market goes
up or down, only whether the two assets converge back toward their historical
relationship.

## What the strategy does

1. Pulls **live daily prices** for two tickers via `yfinance` (default: `KO`
   and `PEP`).
2. Estimates the **hedge ratio** via OLS on log prices: `log(A) ~ β·log(B)`.
3. Computes a **rolling z-score** of the hedge-ratio-adjusted spread.
4. Runs a **state-machine trading rule**: enter when `|z| > 2`, exit when
   `|z| < 0.5`, dollar-neutral position sizing.
5. Backtests with no look-ahead bias (positions use yesterday's signal) and
   reports Sharpe ratio, drawdown, and total return vs. a flat benchmark.
6. Plots normalized prices, the z-score, and the equity curve.

![Example output](pairs_trading.png)

## What's in this repo

| File | Description |
|---|---|
| `pairs_trading.py` | Standalone script — run it, get the backtest + chart printed/saved |
| `pairs_trading.ipynb` | Same analysis as a notebook, pre-executed, broken into a step-by-step narrative (data → hedge ratio → signal → backtest → plots) |
| `pairs_trading.png` | The 3-panel chart shown above |

## Running it

```bash
pip install numpy pandas matplotlib yfinance
python pairs_trading.py
```

If you don't have internet access, the script automatically falls back to a
synthetic correlated pair (clearly labeled in the printed output) so the full
pipeline still runs end-to-end. On a machine with normal internet access it
pulls real `KO`/`PEP` data.

Try other pairs by editing the call near the bottom of `main()` (or the
data-loading cell in the notebook):

```python
price_a, price_b, source = load_pair_prices("KO", "PEP", period="3y")
```

Classic candidates: `KO`/`PEP`, `V`/`MA`, `XOM`/`CVX`, or two share classes of
the same company (`GOOG`/`GOOGL`).

## The honest caveat

This strategy uses a simple rolling z-score as a stand-in for "this spread
mean-reverts." **A real pairs-trading system should run a cointegration test
first** (Engle-Granger or Johansen) to confirm the spread is actually
stationary — otherwise you risk shorting a "spread" that's really just two
stocks permanently drifting apart, not a temporary dislocation. That
verification step is deliberately kept out of this project to keep it
focused on the trading-logic side of the problem.

## License

MIT
