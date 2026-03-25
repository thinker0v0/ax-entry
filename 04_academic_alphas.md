# Academic Alpha Factors & Signal Generation

All computable from OHLCV only. 32 factors across 8 categories.

---

## 1. WorldQuant-Style Formulaic Alphas (Kakushadze 101)

**Paper:** Kakushadze (2016) "101 Formulaic Alphas" — arXiv:1601.00991
**Library:** `pip install alpha101` | GitHub: `yli188/WorldQuant_alpha101_code`

### Alpha#2 — Volume-Return Correlation
`-1 * correlation(rank(delta(log(volume), 2)), rank((close - open) / open), 6)`
Negative correlation between volume changes and intrabar returns over 6 periods.

### Alpha#3 — Open-Volume Correlation
`-1 * correlation(rank(open), rank(volume), 10)`

### Alpha#4 — Low Rank
`-1 * ts_rank(rank(low), 9)`
Time-series rank of cross-sectional rank of lows.

### Alpha#6 — Open-Volume Anti-Correlation
`-1 * correlation(open, volume, 10)`

### Alpha#8 — Open-Return Momentum
`-1 * rank(sum(open,5) * sum(returns,5) - delay(sum(open,5) * sum(returns,5), 10))`

**Alpha mining frameworks:** AlphaForge (AAAI), AlphaSAGE (GFlowNets) — automated formula generation from OHLCV.

---

## 2. Cross-Sectional Momentum

### 6. Rank Return
`rank(return_N)` across all instruments. Long top quintile, short bottom. N = 20, 60, 120.
- **Source:** Jegadeesh & Titman (1993)

### 7. Cross-Instrument RSI Ranking
For each symbol: RS = avg_gain(N) / avg_loss(N). Rank across all symbols. Not oscillator — relative ranking.

### 8. Dual Momentum (Antonacci)
Combine absolute momentum (return > 0) with relative momentum (return > benchmark). Long only when both positive.

---

## 3. Time-Series Momentum (Trend-Following)

### 9. TSMOM (Moskowitz et al.)
`signal = sign(r_t-12,t)` — sign of past 12-month return. Size by σ_target / σ_realized.
- **Source:** Moskowitz, Ooi & Pedersen (2012)

### 10. Linear Trend Signal
OLS line on price over N bars, signal = slope sign. Reduces turnover ~2/3 vs simple return sign.
- **Source:** Baltas & Kosowski (2013)

### 11. EWMA Crossover
`signal = EWMA_fast(close) - EWMA_slow(close)`. Fast=10, Slow=50.

### 12. Volatility-Adjusted TSMOM
Dynamic lookback: `lookback = base × (target_vol / realized_vol)`. Shorten when vol high, lengthen when low.

---

## 4. Range-Based Volatility (as signal normalizer)

### 13. Parkinson Volatility
`σ_P = sqrt(1/(4Nln2) × Σ(ln(H/L))²)`

### 14. Garman-Klass Volatility
`σ_GK = sqrt(1/N × Σ(0.5×ln(H/L)² - (2ln2-1)×ln(C/O)²))`

### 15. Rogers-Satchell Volatility
`σ_RS = sqrt(1/N × Σ(ln(H/C)×ln(H/O) + ln(L/C)×ln(L/O)))`

### 16. Yang-Zhang Volatility
Combines overnight + open-to-close + Rogers-Satchell. ~14x more efficient than close-to-close.

**Usage:** Normalize any raw signal by dividing by these instead of std(close). Baltas & Kosowski showed this improves TSMOM Sharpe significantly.

---

## 5. Autocorrelation / Regime Detection

### 17. AR(1) Coefficient
Regress r_t on r_{t-1}. Positive = momentum, negative = mean-reversion. Rolling window ~60 bars.

### 18. Variance Ratio
`VR(q) = Var(r_q) / (q × Var(r_1))`. Test at q = 2, 5, 10, 20.

### 19. Rolling Hurst Exponent
R/S method, window 100-200. H > 0.5 trending, H < 0.5 mean-reverting.

### 20. OU Half-Life
Fit Ornstein-Uhlenbeck: `Δp = β × p_{t-1} + ε`. Half-life = -ln(2)/β. Short = strong mean reversion.

**Strategy:** Switch between momentum (H > 0.55, VR > 1) and mean-reversion (H < 0.45, VR < 1).

---

## 6. Calendar / Session Effects

### 21. London Open Breakout
Measure Asian session range (00:00-07:00 UTC). Trade breakout at London open (07:00-08:00). Pure time + OHLC.

### 22. NY Open Momentum
Track first 30-min bar direction after 13:30 UTC. Continuation if aligned with London direction.

### 23. Asian Session Range Ratio
`asian_range / ATR(20)`. Narrow (< 0.5× ATR) = higher breakout probability at London.

**Source:** ICT Kill Zones. 70%+ of daily range forms during London/NY overlap.

---

## 7. Intermarket Signals

### 24. DXY-Inverse Filter
Compute rolling DXY proxy from EUR/USD, USD/JPY, GBP/USD, USD/CHF. Strong DXY = bearish EUR/GBP/AUD.

### 25. Gold-USD Divergence
When XAU/USD and DXY move same direction (breaking -0.8 correlation), signals regime shift. Trade the reverter.

### 26. Cross-Pair Momentum Spread
For correlated pairs (EUR/USD vs GBP/USD): `spread = norm_return(A) - norm_return(B)`. Z-score = mean-reversion signal.

---

## 8. Microstructure Proxies from OHLCV

### 27. Close Location Value (CLV)
`CLV = ((C-L) - (H-C)) / (H-L)`. Ranges -1 to +1. Proxy for buying/selling pressure.

### 28. Accumulation/Distribution Line (ADL)
`MF_volume = CLV × volume; ADL = cumsum(MF_volume)`. Divergence from price = reversal signal.

### 29. Chaikin Money Flow (CMF)
`CMF(N) = sum(CLV × volume, N) / sum(volume, N)`. Sustained positive = accumulation.

### 30. Bar Range Ratio
`range_ratio = (H-L) / ATR(N)`. Expansion (>1.5) = breakout. Compression (<0.5) = squeeze.

### 31. TTM Squeeze
BB width < KC width = squeeze ON. BB expand outside KC = squeeze fires. Direction from momentum histogram.

### 32. Volume-Weighted Close Proxy
`VWC = (H + L + 2×C) / 4`. Approximates VWAP when tick VWAP unavailable.

---

## Key Source Papers

| Paper | Year | Key Finding |
|---|---|---|
| Kakushadze "101 Formulaic Alphas" | 2016 | 101 OHLCV alpha formulas |
| Moskowitz, Ooi, Pedersen "Time Series Momentum" | 2012 | TSMOM works across all asset classes |
| Baltas & Kosowski "Demystifying TSMOM" | 2013 | Range-based vol + linear trend = best Sharpe |
| Jegadeesh & Titman "Returns to Buying Winners" | 1993 | Cross-sectional momentum |
| Lo & MacKinlay "Stock Prices Don't Follow RW" | 1988 | Variance ratio test |
| Garman & Klass "Estimating Volatilities" | 1980 | OHLC vol estimator |
| Yang & Zhang "Drift-Independent Vol" | 2000 | Best OHLC vol estimator |
| Amaya et al. "Realized Skewness & Kurtosis" | 2015 | Higher moments predict returns |
| AlphaForge (AAAI) | 2024 | RL-based alpha formula mining |

---

## Implementation Priority for AX

1. **Highest**: Regime detectors (#17-20) as meta-signals gating other strategies
2. **High**: Range-based vol (#13-16) to replace close-to-close vol everywhere
3. **Medium**: Calendar effects (#21-23) — completely orthogonal to existing signals
4. **Medium**: Intermarket (#24-26) — orthogonal, uses existing multi-symbol data
5. **Lower**: WorldQuant alphas (#1-5) — need cross-sectional ranking across instruments
