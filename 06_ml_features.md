# ML-Derived Entry Features

25 features computable from OHLCV that serve as tradeable signals WITHOUT a trained model at runtime.

**Key finding:** Regime-detection features are more valuable than directional features. Best approach: (1) regime layer selects MR vs trend, (2) directional layer generates entries.

---

## Category 1: tsfresh Features

### 1. ADF Test Statistic
Rolling `adfuller(close, N)` over 60-120 bars. ADF < -2.86 → mean-reverting, trade fades. ADF > -1.5 → trending, trade breakouts.
- **Complexity:** Low (scipy)

### 2. Approximate Entropy
`approx_entropy(close, m=2, r=0.2×std)` on 50-100 bars. Low entropy (z < -1.5) → patterned, follow trend. High (z > 1.5) → chaotic, stand aside.
- **Complexity:** Medium (O(N²))

### 3. Autocorrelation Lag-1
`returns.autocorr(lag=1)` on 20-60 bars. AC > +0.1 → momentum. AC < -0.1 → mean-reversion.
- **Complexity:** Low

### 4. Linear Trend Slope
`linregress(range(N), close)` — slope z-score > 1.5 with R² > 0.7 → strong trend continuation.
- **Complexity:** Low

### 5. Absolute Sum of Changes Ratio
`sum(|diff(close)|) / |close[-1] - close[-N]|`. High (>5) → choppy, mean-revert. Low (<2) → efficient, trend.
- **Complexity:** Low

---

## Category 2: Catch22 Features

### 6. Time Reversibility (trev)
`mean(diff(z_close)³)`. Negative → downward moves sharper (crash risk). Positive → upward moves dominate.
- **Complexity:** Low | **Source:** Lubba et al. (2019)

### 7. DFA / Hurst Exponent
DFA > 0.6 → trending, breakouts. DFA < 0.4 → mean-reverting, fades. 0.4-0.6 → random walk, reduce size.
- **Complexity:** Medium | **Source:** Peng et al. (1994)

### 8. Longest Stretch Above Mean
Abnormally long stretch (z > 2) → extended trend likely to revert. Short stretch → choppy.
- **Complexity:** Low

### 9. Forecast Error (3-point mean)
Low forecast error (<20th pctile) → smooth trending, follow. High → noisy, reduce exposure.
- **Complexity:** Low

### 10. AMI Timescale
First minimum of automutual information. Short (<5) → fast decorrelation, mean-revert. Long (>15) → persistent, trend.
- **Complexity:** Medium

---

## Category 3: Top ML Feature Importance

### 11. ATR Ratio (Normalized)
`ATR(14) / close`. Z-score > 1.5 → vol expansion, trend continuation. Z < -1.0 → compression, expect breakout. Consistently top-3 in XGBoost for FX.
- **Complexity:** Low

### 12. RSI Divergence Score
`sign(close - close[-5]) - sign(RSI - RSI[-5])`. Score = -2 → bearish divergence (SELL). Score = +2 → bullish (BUY).
- **Complexity:** Low | RSI consistently #1 momentum feature in ML studies

### 13. Bollinger %B
`(close - BB_lower) / (BB_upper - BB_lower)`. %B < 0 → BUY (MR). %B > 1 → SELL. Best when Hurst < 0.5.
- **Complexity:** Low

---

## Category 4: Rolling Statistical Features

### 14. Rolling Skewness
`returns.rolling(N).skew()`. Negative (<-0.5) → crash risk → contrarian BUY. Positive (>+0.5) → upside momentum.
- **Performance:** Sharpe ~0.33 (365-day rule) | **Source:** Rob Carver (2020)
- **Complexity:** Low

### 15. Rolling Kurtosis
`returns.rolling(N).kurt()`. Best as condition on skewness: high kurtosis + negative skew = strong MR signal.
- **Complexity:** Low

### 16. Jarque-Bera Statistic
`JB = (N/6)(S² + (K-3)²/4)`. Crossing 90th percentile → regime change, expect vol expansion. Filter for trend signals.
- **Complexity:** Low

---

## Category 5: Wavelet Decomposition

### 17. DWT Trend Component
`pywt.wavedec(close, 'db4', level=3)` → reconstruct approximation. Zero-lag denoised trend line. Crossover beats SMA/EMA.
- **Complexity:** Medium (pywt, boundary handling)

### 18. Wavelet Energy Ratio
`sum(cA²) / sum(cD1² + cD2² + cD3²)`. High (>2) → strong trend. Low (<0.5) → noise-dominated.
- **Complexity:** Medium

---

## Category 6: PCA on Indicator Space

### 19. PCA Regime Score (PC1)
PCA on rolling 50-bar standardized OHLCV. Fast/slow PCA score crossover → BUY/SELL. Composite momentum.
- **Complexity:** Medium (sklearn PCA)

### 20. PCA Variance Concentration
`explained_variance_ratio_[0]`. > 0.70 → single-factor regime, trust momentum. < 0.40 → dispersed, reduce size.
- **Complexity:** Medium

---

## Category 7: Anomaly Detection

### 21. Mahalanobis Distance
Features = [return, ATR_norm, vol_ratio, range_ratio, body_ratio]. D > χ²(0.95, k) → anomalous. Negative anomaly → BUY. Positive → SELL or momentum BUY.
- **Complexity:** Medium (covariance inversion)

### 22. Isolation Forest Score
Features = [return_5bar, atr_ratio, vol_zscore, range_pct, close_vs_sma20]. Score < -0.5 AND below SMA → BUY (crash fade).
- **Complexity:** Medium (periodic refit, no runtime prediction)

---

## Category 8: Symbolic Regression

### 23. Volume-Price Divergence
`alpha = (volume / vol_mean(10)) - (|close-open| / ATR(14))`. Alpha > +1.5σ → expect breakout. Alpha < -1.5σ → likely revert.
- **Complexity:** Low | **Source:** gpquant, AlphaGen KDD 2023

### 24. Body-Range Ratio × Momentum
`body_ratio = |C-O| / (H-L)`. `alpha = body_ratio × sign(C - C[-5])`. > 0.7 → strong conviction BUY. < -0.7 → SELL.
- **Complexity:** Low

### 25. Rank Decay Correlation
`alpha = -1 × close.rolling(10).corr(volume)`. > +0.5 → bearish divergence. < -0.5 → capitulation BUY.
- **Complexity:** Low | **Source:** Kakushadze "101 Alphas"

---

## Implementation Priority

**Start here (14 Low complexity, numpy/scipy only):**
- Rolling stats: #14-16 (skew, kurtosis, JB)
- tsfresh basics: #1, #3-5 (ADF, autocorr, slope, efficiency)
- Catch22: #6, #8 (trev, stretch)
- Symbolic regression: #23-25 (vol-price, body-range, rank-corr)
- ML importance: #11-13 (ATR ratio, RSI div, BB%B)

**Then (11 Medium complexity):**
- Wavelet: #17-18 (requires pywt)
- PCA: #19-20 (requires sklearn)
- Anomaly: #21-22 (covariance, isolation forest)
- Advanced: #2, #7, #10 (entropy, DFA, AMI)
