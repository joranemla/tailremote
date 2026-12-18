<p align="center">
  <a href="https://joranemla.github.io/tradingview/">
    <img src="docs/assets/banner.svg" alt="TradingView" width="840">
  </a>
</p>

<a href="https://joranemla.github.io/tradingview/">⬆️ Open the TradingView website</a>

<h1 align="center">TradingView</h1>

<p align="center"><em>A TradingView-style indicator engine in pure Python: RSI, MACD, Bollinger Bands, ATR and pivot points on your OHLCV CSV.</em></p>

---

## What it does

- RSI(14), MACD(12,26,9), Bollinger(20,2), ATR(14)
- Pivot points and trend signals
- Any OHLCV CSV — no API key

## Quick start

```bash
git clone https://github.com/joranemla/tradingview
cd tradingview
pip install -r requirements.txt
python -m tradingview indicators --csv data/spy.csv
```

## Sample output

```text
RSI 54.2 | MACD 1.84 (signal 1.12) | BB upper 604.1 lower 592.3 | ATR 12.4 | pivot 598.7
```

## Markets & indices

Works on any daily OHLCV series: S&P 500 and Nasdaq ETFs (SPY, QQQ), Dow Jones Industrial Average components, or Hang Seng Index and Nikkei 225 data.

## FAQ

**Is this a TradingView client?** — No — it is an independent open-source indicator engine that implements TradingView-style formulas.
**Which indicators are included?** — RSI, MACD, Bollinger Bands, ATR, SMA/EMA and pivot points.
**Is this investment advice?** — No. Educational use only.

## Citation

```bibtex
@software{tradingview,
  title = {TradingView},
  author = {joranemla},
  year = {2026},
  url = {https://github.com/joranemla/tradingview}
}
```

Code: https://github.com/joranemla/tradingview

## Disclaimer

Educational and informational use only. Not investment advice.
