# ax_entry — Entry Signal Research Library

Curated collection of entry signals, indicators, and alpha factors for the AX automated strategy pipeline. All entries are computable from **OHLCV data only** (no order book, no fundamentals).

## Contents

| File | Count | Description |
|------|-------|-------------|
| `01_novel_indicators.md` | 25 | Uncommon technical indicators (volatility, entropy, fractal, microstructure) |
| `02_github_repos.md` | 15 repos, 37+ | GitHub indicator libraries and entry signal implementations |
| `03_price_action_entries.md` | 28 | Quantified price action patterns (breakout, mean-reversion, momentum, statistical) |
| `04_academic_alphas.md` | 32 | Academic alpha factors (WorldQuant 101, TSMOM, regime detection, intermarket) |
| `05_quant_strategies.md` | 25 | Proven composite strategies (Freqtrade, QuantConnect, TradingView, prop desk) |
| `06_ml_features.md` | 25 | ML-derived features as signals (tsfresh, Catch22, wavelets, PCA, anomaly detection) |
| `07_fx_gold_specific.md` | 25 | FX/gold market microstructure (sessions, fix times, correlation, carry, baskets) |
| `08_ehlers_dsp.md` | 20+ | John Ehlers DSP indicators with implementation-ready formulas |

## Key Constraints

- **OHLCV only** — no order book, no fundamentals, no external API calls
- **Forex/Gold/Indices** — must work on FX pairs, XAUUSD, XAGUSD
- **Sub-daily** — M5/M15/M30/H1/H4 timeframes preferred
- **Codeable** — every entry must be expressible as deterministic rules

## Priority Tiers for AX Pipeline

### Tier 1 — High Priority (decorrelated from existing strategies)
- Information-theoretic indicators (ApEn, SampEn, Shannon Entropy)
- Volatility regime (Garman-Klass, Yang-Zhang, Rogers-Satchell)
- Statistical regime detectors (Hurst, Variance Ratio, Autocorrelation)
- Ehlers DSP indicators (Voss Predictor, TrendFlex, Even Better Sine Wave)
- Calendar/session effects (London Open, Asian Range)

### Tier 2 — Medium Priority (novel but partially correlated)
- Smart Money Concepts (FVG, Order Blocks, BOS/CHoCH)
- WorldQuant formulaic alphas (101 alphas from Kakushadze)
- Squeeze patterns (TTM Squeeze, NR7, BBKC)
- Intermarket signals (DXY proxy, cross-pair spreads)

### Tier 3 — Baseline (well-known but needed as building blocks)
- Quantified candlestick patterns
- Multi-timeframe trend+trigger
- Volume spike confirmation
- Z-score mean reversion

## Source Papers

- Kakushadze (2016) "101 Formulaic Alphas" — arXiv:1601.00991
- Moskowitz, Ooi & Pedersen (2012) "Time Series Momentum"
- Baltas & Kosowski (2013) "Demystifying TSMOM Strategies"
- Garman & Klass (1980) "On the Estimation of Security Price Volatilities"
- Yang & Zhang (2000) "Drift-Independent Volatility Estimation"
- Pincus (1991) "Approximate Entropy as a Measure of System Complexity"
- Lo & MacKinlay (1988) "Stock Market Prices Do Not Follow Random Walks"

## Key GitHub Repos

- `twopirllc/pandas-ta` — 200+ indicators (5K+ stars)
- `aticio/legitindicators` — 34 Ehlers DSP indicators (best source)
- `joshyattridge/smart-money-concepts` — ICT concepts in Python
- `yli188/WorldQuant_alpha101_code` — 101 formulaic alphas
- `blue-yonder/tsfresh` — 794 time-series features (8K+ stars)
- `stefan-jansen/machine-learning-for-trading` — alpha factor pipeline (17K+ stars)
- `gabrielegilardi/SignalFilters` — Kalman, DSP filters

---
*Generated 2026-03-25 by 4 parallel research agents*
