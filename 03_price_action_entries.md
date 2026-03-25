# Price Action Entry Rules

All quantified, codeable, OHLCV-only. 28 entries across 7 categories.

---

## Category 1: Candlestick Patterns (Quantified)

### 1. Quantified Hammer
**BUY** when: body_size < range × 0.20, lower_wick > body × 2, upper_wick < body, preceded by 3 lower closes.
- **TF:** M15, H1, H4, Daily

### 2. Quantified Bullish Engulfing
**BUY** when: prior candle bearish, current bullish, body fully engulfs prior, current body > 1.5× prior body, close > EMA(20).
- **TF:** H1, H4, Daily

### 3. Quantified Pin Bar (Bearish)
**SELL** when: upper_wick ≥ 2/3 range, body ≤ 1/3 range, close near low (bottom 25%), high = new 10-period high.
- **TF:** H1, H4, Daily

### 4. Inside Bar + NR7 Combo
**BUY/SELL** when: current bar inside prior bar AND current range is smallest of last 7 bars. Enter on break of inside bar high/low.
- **TF:** Daily (classic), M15-H1 (intraday)

---

## Category 2: Breakout Entries

### 5. Donchian Channel Breakout
**BUY** when close > highest_high(20). **SELL** when close < lowest_low(20). Turtle variant: N=20 entry, N=10 exit.
- **TF:** H4, Daily

### 6. TTM Squeeze (BB inside KC)
Squeeze ON when BB(20, 2.0) inside KC(20, 1.5). **BUY** when squeeze releases AND momentum > 0 rising. **SELL** on release AND momentum < 0 falling.
- **TF:** M15, H1, H4

### 7. BBKC Squeeze + Trend Filter
Squeeze = BB inside KC for ≥6 bars. **BUY** when squeeze ends AND close > SMA(72) AND ADX(6) > 20.
- **TF:** H1, H4

### 8. NR7 Breakout
NR7 = narrowest range of last 7 bars. **BUY** on break above NR7 high. **SELL** on break below NR7 low.
- **TF:** Daily (primary), M5-M15 (intraday)

### 9. Volatility Expansion (ADX + ATR)
**BUY** when: ADX(14) crosses above 25, ATR(14) > 1.5× its 20-bar average, close > SMA(50).
- **TF:** H1, H4, Daily

---

## Category 3: Mean Reversion Entries

### 10. Bollinger Band Extreme Touch
**BUY** when close < BB_lower(20, 2.5) AND RSI(2) < 10. **SELL** when close > BB_upper(20, 2.5) AND RSI(2) > 90.
- **TF:** H1, H4, Daily

### 11. Keltner Channel Mean Reversion
**BUY** when close touches KC_lower (EMA(20) - 2×ATR(20)), confirmed by reversal candle. Target = EMA(20).
- **TF:** H1, H4, Daily

### 12. Z-Score Mean Reversion
z = (close - SMA(N)) / StdDev(N), N=20-60. **BUY** when z < -2.0. **SELL** when z > +2.0. Exit at z = 0.
- **TF:** H1, H4, Daily

### 13. RSI(2) Extreme (Connors)
**BUY** when RSI(2) < 5 AND close > SMA(200). Exit when close > SMA(5).
- **TF:** Daily (original), H4

---

## Category 4: Momentum Entries

### 14. ROC Oscillating
ROC(4) then RSI(ROC(4), 14). **BUY** when RSI_of_ROC crosses below 35. Exit when close > high[1].
- **TF:** Daily

### 15. MACD-RSI Dual Confirmation
**BUY** when: MACD crosses above signal AND RSI(14) 50-70. **SELL** when: MACD crosses below signal AND RSI(14) 30-50.
- **TF:** M15, H1, H4

### 16. Momentum Divergence (Algorithmic)
**BUY** when: price makes lower low vs N-bar ago AND RSI(14) makes higher low. Use pivot detection.
- **TF:** H1, H4, Daily

### 17. EMA-RSI-ADX Confluence
**BUY** when: EMA(8) > EMA(21) > EMA(50) AND RSI(14) > 50 AND ADX(14) > 25.
- **TF:** M15, H1, H4

---

## Category 5: Multi-Timeframe Entries

### 18. Dual TF EMA Trend + Trigger
HTF (Daily): bullish if EMA(20) > EMA(50). LTF (H1): **BUY** on pullback to EMA(20) and close above it.
- **TF:** Daily + H1, or H4 + M15

### 19. Multi-TF Supertrend Consensus
Supertrend(ATR=10, mult=3) on 3 timeframes. **BUY** when all 3 show bullish. Unanimous agreement required.
- **TF:** M2+M5+M15 (scalping), M15+H1+H4 (swing)

### 20. HTF RSI Divergence + LTF Entry
H4: detect bullish RSI divergence. M15: **BUY** when EMA(8) crosses above EMA(21) after HTF divergence.
- **TF:** H4 + M15

---

## Category 6: Volume-Based Entries

### 21. Relative Volume Spike
RVOL = bar_volume / SMA(volume, 20). **BUY** when RVOL > 2.0 AND close > open. Uses tick volume as proxy.
- **TF:** M15, H1, H4

### 22. Volume Breakout Confirmation
Donchian breakout (close > HH(20)) AND volume > 1.5× SMA(volume, 20). Both on same bar.
- **TF:** H1, H4, Daily

### 23. Volume + SMA200 Trend Filter
**BUY** when: volume > 2× SMA(volume, 20) AND close > open AND close > SMA(200).
- **TF:** H1, H4, Daily

---

## Category 7: Statistical Entries

### 24. Z-Score of Returns
z = (return_t - mean(returns, N)) / std(returns, N), N=20. **BUY** when z < -2.0. Distinct from price Z-score.
- **TF:** H1, H4, Daily

### 25. Hurst Exponent Regime Switch
H(100-200 bars). H < 0.4 → mean reversion entries. H > 0.6 → momentum entries. 0.4-0.6 → no trade. Meta-entry.
- **TF:** H4, Daily

### 26. Variance Ratio (Lo-MacKinlay)
VR(k) = Var(k-returns) / (k × Var(1-returns)). VR < 1 (z < -1.96) → mean reversion. VR > 1 (z > 1.96) → momentum. Regime filter.
- **TF:** Daily (test), applied to H1-H4

### 27. Autocorrelation Flip
Rolling autocorrelation lag-1 over N=20. Positive (+0.2) → momentum entries. Negative (-0.2) → reversion. Signal on threshold cross.
- **TF:** H1, H4, Daily

### 28. Linear Regression Channel Breakout
OLS on last 100 closes. Channel = regression ± 2×SE. **BUY** on close above upper channel. Statistically validated breakout.
- **TF:** H4, Daily
