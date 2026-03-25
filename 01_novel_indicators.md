# Novel / Uncommon Technical Indicators

All computable from OHLCV data only. Organized by category.

---

## Volatility Regime Indicators

### 1. Garman-Klass Volatility Estimator
Uses OHLC prices to estimate volatility ~7.4x more efficiently than close-to-close std dev. Incorporates full price range within each bar.
- **Input:** OHLCV
- **Source:** Garman & Klass (1980), Journal of Business

### 2. Parkinson Volatility Estimator
Uses high-low range to estimate volatility, ~5x more efficient than close-to-close. Assumes continuous trading.
- **Input:** H, L
- **Source:** Parkinson (1980), Journal of Business

### 3. Yang-Zhang Volatility Estimator
Combines overnight (close-to-open) and Rogers-Satchell intraday volatility. Handles opening jumps and drift. Minimum variance among OHLC estimators.
- **Input:** OHLCV
- **Source:** Yang & Zhang (2000), Journal of Business

### 4. Rogers-Satchell Volatility
Drift-independent volatility estimator. Unlike Parkinson, unbiased in trending markets.
- **Input:** OHLCV
- **Source:** Rogers & Satchell (1991), Annals of Applied Probability

### 5. Volatility Ratio (Schwager)
Ratio of today's true range to N-day average true range. Spikes identify expansion/contraction transitions.
- **Input:** OHLCV
- **Source:** Jack Schwager, "Technical Analysis"

---

## Information-Theoretic Indicators

### 6. Approximate Entropy (ApEn)
Measures regularity/predictability in return series. Low ApEn = repetitive/mean-reverting; high ApEn = random/trending. Computed on rolling windows.
- **Input:** Close
- **Source:** Pincus (1991), PNAS

### 7. Sample Entropy (SampEn)
Improved ApEn — removes self-matching bias. More consistent for short time series. Falling SampEn → emerging trend; rising → noise.
- **Input:** Close
- **Source:** Richman & Moorman (2000), American Journal of Physiology

### 8. Shannon Entropy of Price Changes
Discretize returns into bins, compute Shannon entropy over rolling window. Low entropy = trending; high entropy = ranging.
- **Input:** Close
- **Source:** Bentes, Menezes & Mendes (2008), Physica A

---

## Fractal / Chaos Indicators

### 9. Hurst Exponent (R/S Analysis)
H > 0.5 = trending/persistent, H < 0.5 = mean-reverting, H = 0.5 = random walk. Via rescaled range analysis.
- **Input:** Close
- **Source:** Peters (1994), "Fractal Market Analysis"

### 10. Detrended Fluctuation Analysis (DFA)
More robust Hurst alternative. Handles non-stationarity better. Alpha > 0.5 = persistent, < 0.5 = anti-persistent.
- **Input:** Close
- **Source:** Peng et al. (1994), Physical Review E

### 11. Fractal Dimension Index (FDI)
Estimates fractal dimension via box-counting or Higuchi method. FDI near 1.0 = trending; near 1.5 = choppy.
- **Input:** Close
- **Source:** Higuchi (1988), Physica D

### 12. FRAMA (Fractal Adaptive Moving Average)
MA whose smoothing adapts based on fractal dimension. Faster in trends, slower in chop.
- **Input:** OHLCV
- **Source:** John Ehlers (2005), TASC magazine

---

## Microstructure / Volume-Based Indicators

### 13. Volume-Weighted Price Momentum (VWPM)
Momentum on VWAP proxy ((H+L+C)/3 * Volume). Divergence from standard momentum = weakening conviction.
- **Input:** OHLCV (typical price × volume)
- **Source:** Derivative of VWAP concepts; Berkowitz, Logue & Noser (1988)

### 14. Tick Volume Intensity
Tick volume acceleration (ROC of tick volume) combined with price direction. Spikes at S/R predict breakouts.
- **Input:** OHLCV with tick volume
- **Source:** Klinger oscillator adapted for tick volume

### 15. Volume-Price Trend Normalized (VPT-Z)
VPT cumulates volume scaled by % price change, then Z-score normalized. Extreme Z-scores = exhaustion.
- **Input:** OHLCV (tick volume)
- **Source:** Markstein VPT + Z-score normalization

### 16. Ease of Movement Z-Score
EMV = ((H+L)/2 change) / (Volume / (H-L)). Z-scored over rolling window. Extreme readings = abnormal ease/difficulty.
- **Input:** OHLCV
- **Source:** Richard Arms (1989)

---

## Statistical / ML-Derived Features

### 17. Rolling Autocorrelation (Lag-1 to Lag-5)
Positive = momentum regime; negative = mean-reversion. Transition is a regime change signal.
- **Input:** Close
- **Source:** Lo & MacKinlay (1988), Review of Financial Studies

### 18. Variance Ratio Test Statistic
VR(q) = Var(q-period returns) / (q × Var(1-period returns)). VR > 1 = momentum, VR < 1 = mean-reversion.
- **Input:** Close
- **Source:** Lo & MacKinlay (1988); Chow & Denning (1993)

### 19. CUSUM Change-Point Detector
Sequential analysis detecting structural breaks in mean of returns. Identifies regime changes in real-time.
- **Input:** Close
- **Source:** Page (1954), Biometrika; Inclán & Tiao (1994)

### 20. Z-Score of Log Volume / Price Range
log(volume) / log(H/L), Z-scored. High = accumulation/distribution; low = unsustainable range expansion.
- **Input:** OHLCV
- **Source:** Wyckoff volume-spread analysis quantified

### 21. Realized Skewness (Rolling)
Third moment proxy: (C-O)/(H-L) distribution over rolling window. Negative skew = crash risk; positive = squeeze potential.
- **Input:** OHLCV
- **Source:** Amaya et al. (2015), Journal of Financial Economics

### 22. Realized Kurtosis (Rolling)
Fourth moment — fat tails. High kurtosis = unstable regime (large moves expected). Useful for position sizing.
- **Input:** Close
- **Source:** Amaya et al. (2015)

### 23. Intrabar Momentum
(Close - Open) / (High - Low). Measures directional capture of bar range. Rolling average identifies conviction.
- **Input:** OHLCV
- **Source:** Candlestick quantification; Brock, Lakonishok & LeBaron (1992)

### 24. Price Efficiency Ratio (Kaufman)
|Close[0] - Close[N]| / Sum(|Close[i] - Close[i-1]|). Near 1.0 = efficient move; near 0 = choppy. Core of KAMA.
- **Input:** Close
- **Source:** Perry Kaufman (1995), "Smarter Trading"

### 25. Relative Vigor Index (RVI)
Tendency for prices to close higher than open (bullish vigor). Uses (C-O)/(H-L) smoothed. Captures conviction per bar.
- **Input:** OHLCV
- **Source:** John Ehlers (2002), "Cybernetic Analysis for Stocks and Futures"
