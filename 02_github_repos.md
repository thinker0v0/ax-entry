# GitHub Repos — Entry Signals & Indicator Libraries

All repos contain OHLCV-only indicators unless noted.

---

## Major Libraries

### 1. pandas-ta (twopirllc/pandas-ta) ⭐5K+
- **Indicators:** 200+ (SMA, EMA, HMA, KAMA, FRAMA, ALMA, SuperTrend, Ichimoku, Schaff Trend Cycle, Squeeze Pro, etc.)
- **Standout novel:** Squeeze Pro (3-level), ALMA, Aberration, Entropy, Kurtosis, Skew, Z-Score, QStick

### 2. finta (peerchemist/finta) ⭐2K+
- **Indicators:** 80+
- **Standout novel:** IFT_RSI (Inverse Fisher Transform on RSI), SQZMI, WAVEPM, VW_MACD (Volume-Weighted), EVWMA (Elastic Volume-Weighted MA), VAMA, MOBO (Momentum Breakout Bands)

### 3. stock-indicators-python (facioquo) ⭐500+
- **Indicators:** 100+
- **Standout novel:** MAMA (MESA Adaptive), McGinley Dynamic, Hurst Exponent, ConnorsRSI, Choppiness Index, Rescaled Range Analysis

### 4. tsfresh (blue-yonder/tsfresh) ⭐8K+
- **Features:** 794 time-series features from 63 methods
- **Standout novel:** Massive automated feature generation — ApEn, SampEn, binned entropy, Fourier coefficients, Lempel-Ziv complexity, CID complexity, Benford correlation. Apply to Close/Returns/Volume separately → 2000+ features.

### 5. machine-learning-for-trading (stefan-jansen) ⭐17K+
- **Description:** Complete alpha factor engineering pipeline with Alphalens integration
- **Notebook:** `24_alpha_factor_library/03_101_formulaic_alphas.ipynb`

---

## Ehlers DSP Indicators

### 6. legitindicators (aticio/legitindicators) — BEST Ehlers source
- **34 indicators:** Roofing Filter, Super Smoother, Decycler, Decycler Oscillator, High Pass Filter, Voss Predictor, Even Better Sine Wave, Cube Transform, TrendFlex, Automatic Gain Control, SZLADX (low-lag ADX), Damiani Volatmeter, Hurst Coefficient, Kaufman Efficiency Ratio, Simple Harmonic Oscillator, Volume Heat
- **Why important:** None of these are in TA-Lib or pandas-ta

### 7. SignalFilters (gabrielegilardi/SignalFilters)
- **21 DSP filters:** SuperSmooth, Butterworth, Gauss Low/High Pass, BandPass, BandStop, ZEMA1/ZEMA2, Instantaneous Trendline, Sinc Filter, Decycler, Kalman Filter (1D), Alpha-Beta-Gamma filter, MSMA, MLSQ
- **Why important:** Pure DSP building blocks — compose into custom indicators

---

## Smart Money / Price Action

### 8. smart-money-concepts (joshyattridge) ⭐700+
- **8 ICT concepts:** Fair Value Gap (FVG), Break of Structure (BOS), Change of Character (CHoCH), Order Blocks, Liquidity zones, Swing Highs/Lows, Previous High/Low, Retracements
- **Why important:** Entirely novel — ICT concepts computed programmatically. Not in any standard TA library.

### 9. ta.py (Bitvested) ⭐700+
- **50+ indicators:** HalfTrend, ZigZag, SuperTrend, Fractals, RSI Divergence detection, Fibonacci Retracement, Fibonacci Bollinger Bands, Heikin-Ashi, Renko, HWMA, PWMA
- **Standout novel:** HalfTrend (ported from TradingView), RSI Divergence auto-detection, Fibonacci Bollinger

---

## WorldQuant / Alpha Mining

### 10. WorldQuant_alpha101_code (yli188) ⭐700+
- **101 alphas** from Kakushadze paper. Cross-sectional using rank, correlation, covariance, delta, decay operators on OHLCV.
- **Also:** `alpha101` PyPI package

### 11. legendary_ta (just-nilux) ⭐71
- Freqtrade-compatible. ADL, CLV, CMF, custom momentum indicators.

---

## Specialized

### 12. talipp (nardew) ⭐400+
- **55+ indicators** with **incremental O(1) computation** per new bar
- **Standout novel:** ChandeKrollStop, SFX, TTM Squeeze, RogersSatchell volatility, IBS (Internal Bar Strength)

### 13. trading-technical-indicators / TTI (vsaveris) ⭐400+
- **62 indicators**
- **Standout novel:** Forecast Oscillator, Projection Bands/Oscillator, Intraday Momentum Index, Variable MA, VHF, Range Indicator

### 14. streaming_indicators (mr-easy)
- **Standout novel:** SSL Channel implementation in Python (rare), streaming computation

### 15. waddah-attar-explosion (edyatl)
- Waddah Attar Explosion V2 — combines MACD histogram with BB width for trend explosion detection

---

## Ehlers Indicator Availability Matrix

| Indicator | legitindicators | SignalFilters | stock-indicators | TA-Lib |
|---|:---:|:---:|:---:|:---:|
| Super Smoother | ✓ | ✓ | - | - |
| Roofing Filter | ✓ | - | - | - |
| Even Better Sine Wave | ✓ | - | - | - |
| Voss Predictor | ✓ | - | - | - |
| TrendFlex | ✓ | - | - | - |
| Decycler / Osc | ✓ | ✓ | - | - |
| Kalman Filter | - | ✓ | - | - |
| MAMA (MESA) | - | - | ✓ | ✓ |
| BandPass Filter | - | ✓ | - | - |
| Auto Gain Control | ✓ | - | - | - |

---

## Top 37 Novel Indicators (not in standard TA-Lib)

1. Voss Predictor (Ehlers)
2. Even Better Sine Wave (Ehlers)
3. TrendFlex (Ehlers)
4. Roofing Filter (Ehlers)
5. Automatic Gain Control (Ehlers)
6. Super Smoother (Ehlers)
7. Decycler Oscillator (Ehlers)
8. Kalman Filter (1D steady-state)
9. Alpha-Beta-Gamma Filter
10. Sinc Filter
11. SZLADX (low-lag ADX)
12. Damiani Volatmeter
13. Waddah Attar Explosion
14. HalfTrend
15. SSL Channel
16. IFT_RSI (Inverse Fisher Transform on RSI)
17. SQZMI / TTM Squeeze
18. WAVEPM (Whistler's WAVE PM)
19. VW_MACD / EV_MACD
20. EVWMA / VAMA
21. MOBO (Momentum Breakout Bands)
22. Fair Value Gap (FVG)
23. Order Blocks
24. Break of Structure / CHoCH
25. ConnorsRSI
26. Choppiness Index
27. McGinley Dynamic
28. Hurst Exponent
29. Forecast Oscillator
30. Projection Bands / Oscillator
31. Variable Moving Average (VMA)
32. VHF (Vertical Horizontal Filter)
33. Intraday Momentum Index
34. Range Indicator
35. RogersSatchell Volatility
36. Internal Bar Strength (IBS)
37. WorldQuant 101 Alphas
