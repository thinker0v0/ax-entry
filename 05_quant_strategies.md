# Proven Composite Entry Strategies

25 strategies with documented edge from Freqtrade, QuantConnect, TradingView, prop desks, and academic anomalies. All OHLCV-only.

---

## Category 1: Freqtrade Winning Strategies

### 1. CombinedBinHAndCluc
**BUY** when: close < BB_lower(20,2) AND close_delta > 0 AND bbdelta > close×0.025 AND tail > bbdelta×0.25 AND close < EMA(slow). Second condition: close < EMA(8)×0.985 AND EMA(fast) < EMA(slow) AND volume > volume_mean(30)×0.75.
- **TF:** 5m | **Source:** freqtrade/freqtrade-strategies (berlinguyinca)

### 2. NostalgiaForInfinity (NFI)
26+ parameterized buy conditions with protection layers. Key: RSI(4) < threshold AND close < BB_lower AND EMA(25) > EMA(200) on 1h AND volume spike.
- **TF:** 5m + MTF | **Stars:** 3.6K+ | **Source:** iterativv/NostalgiaForInfinity

### 3. ClucMay72018
**BUY** when: close < BB_lower(20,2) AND close < previous_close AND volume > volume_mean(30) AND EMA(fast) < EMA(slow).
- **TF:** 5m | **Source:** freqtrade-strategies (berlinguyinca)

---

## Category 2: Academic / QuantConnect

### 4. Combined Mean Reversion + Momentum (FX)
Regress FX returns on lagged return [momentum] + deviation from mean [reversion]. Long currencies where both align. Rebalance monthly.
- **Performance:** 11% annual, Sharpe 0.80, 11% max DD | **TF:** Monthly | **Pairs:** FX majors

### 5. FX Carry Trade
Long 3 highest-rate currencies, short 3 lowest. Monthly rebalance. Add PPP valuation filter → Sharpe 0.67→1.29.
- **Performance:** Sharpe 0.67-1.29 (20yr) | **TF:** Monthly | **Source:** Quantpedia

### 6. Gold Forecast-to-Fill
Smoothed return forecasts with confidence mapping. Vol-target positions. Friction-aware sizing. Edge survives 2-day delay.
- **Performance:** Sharpe >2.5, near-zero corr with buy-and-hold | **TF:** Daily | **Source:** arXiv:2511.08571

---

## Category 3: TradingView Composite

### 7. Squeeze Momentum (LazyBear) ⭐100K+ favorites
Squeeze ON when BB(20,2) inside KC(20,1.5). **BUY** when squeeze releases AND momentum > 0 rising AND close > EMA(100).
- **Performance:** PF 1.2-2.3 | **TF:** M15-H4

### 8. SSL Hybrid + WaveTrend + Waddah Attar
SIX conditions: SSL baseline blue + SSL channel cross + WaveTrend cross + candle < ATR threshold + WAE > dead zone + QQE MOD confirm.
- **TF:** H1-H4 | **Source:** kevinmck100

### 9. Waddah Attar Explosion
explosion_line = abs(MACD_fast - MACD_slow) × sensitivity. **BUY** when explosion > dead_zone AND trend_up > explosion AND rising.
- **TF:** M30 | **Source:** TradingView WAE V3

### 10. Range Filter (Twin Range)
Smooth range = EMA(TR, period) × multiplier. **BUY** when close crosses above filter line AND filter rising. Add RVOL > 1.7x.
- **Performance:** PF >1.5 | **TF:** M5-H1 | **Source:** DonovanWall

### 11. HalfTrend + ATR Filter
Dynamic S/R using ATR × amplitude. **BUY** on trend flip when ADX > 20.
- **TF:** H1-H4 | **Source:** everget (TradingView)

---

## Category 4: Prop Firm / Short-Term

### 12. ConnorsRSI Composite
CRSI = [RSI(Close,3) + RSI(UpDownStreak,2) + PercentRank(ROC(1),100)] / 3. **BUY** when CRSI < 15 AND close > SMA(200).
- **Performance:** 75% WR, PF ~2.0 | **TF:** Daily | **Source:** Connors Research

### 13. Internal Bar Strength (IBS)
IBS = (C-L)/(H-L). **BUY** when IBS < 0.2 AND close > SMA(200). Exit when IBS > 0.8 or after 5 bars.
- **Performance:** 74% WR, PF 2.73, Sharpe 1.7, invested 36% of time | **TF:** Daily | **Note:** Indices only, NOT gold

### 14. Turtle Soup (Raschke False Breakout)
**SELL** when price makes new 20-bar high AND previous high ≥3 bars earlier. Fade the breakout. Classic prop desk strategy.
- **TF:** Daily, H4 | **Source:** Linda Raschke, "Street Smarts"

### 15. Schaff Trend Cycle Composite
STC = double-stochastic of MACD (fast23, slow50, stoch10). **BUY** when STC crosses above 25 AND price > fast EMA AND fast > slow EMA.
- **Performance:** 75% WR, avg +1.25%/trade | **TF:** H1-Daily

---

## Category 5: Session / Calendar Anomalies

### 16. London Breakout (Asian Range)
Asian range (00:00-07:00 GMT). **BUY** on break above Asian high + 5 pips. Filter: range < 0.5×ATR(20). TP = 1.5× risk.
- **Performance:** PF >1.5 | **TF:** M5-M15 | **Pairs:** GBPUSD, EURUSD

### 17. Opening Range Breakout (ORB) Enhanced
60-min opening range. **BUY** when close > ORB_high AND RVOL > 1.5 AND close > VWAP proxy.
- **Performance:** 89.4% WR, PF 1.44 on indices | **TF:** M5-M15

### 18. Turn-of-Month Effect
Long at T-5, exit at T+3. Hold ~8 days. Filter: close > SMA(200). **CAUTION:** Diminishing post-2015.
- **TF:** Daily | **Source:** Quantpedia

### 19. Gap Fade (Index Futures)
Gap up >0.5%: SELL at open, target = prior close. Gaps 0-0.19% fill 89-93%.
- **TF:** Intraday | **Note:** Gold gaps differ

---

## Category 6: DSP / Adaptive

### 20. Even Better Sinewave (EBSW)
Roofing filter → normalize → sinewave. **BUY** when wave crosses above trigger from below -0.5.
- **TF:** H1-Daily | **Source:** Ehlers "Cycle Analytics" Ch.12

### 21. KAMA Efficiency-Gated
ER = |C-C[10]| / Sum(|ΔC|, 10). **BUY** when close > KAMA AND ER > 0.6. Ignore when ER < 0.3.
- **TF:** H1-Daily | **Source:** Perry Kaufman

---

## Category 7: Multi-Timeframe Composite

### 22. Elder Triple Screen (Modernized)
Screen 1 (HTF): MACD histogram direction. Screen 2 (MTF): Force Index pullback. Screen 3 (LTF): Trailing stop entry.
- **TF:** Any 3 aligned (5:1 ratio) | **Source:** Alexander Elder

### 23. SuperTrend + ADX + Volume
SuperTrend(10,3). **BUY** when close > ST AND ADX(14) > 25 AND volume > 1.5× SMA(vol,20).
- **Performance:** Sharpe 1.84, Sortino 2.82, PF 7.38 | **TF:** H1-Daily

### 24. Multi-Factor Mean Reversion (StochRSI + BB)
**BUY** when close < BB_lower(20,2) AND StochRSI K < 0.1 AND D < 0.1 AND K crossing above D.
- **TF:** M5

### 25. Volatility Breakout (Donchian + ADX + Volume)
**BUY** when close > HH(20) AND ADX > 25 AND volume > 1.5× mean AND BB width expanding. Exit: close < LL(10).
- **Performance:** 60-77% WR, PF 1.5 on EURUSD | **TF:** H4-Daily

---

## Priority for AX Pipeline

**Tier 1 (strongest documented edge):**
- ConnorsRSI (#12) — composite, 75% WR, PF 2.0
- IBS (#13) — indices only, Sharpe 1.7, PF 2.73
- Squeeze Momentum (#7) — PF 1.2-2.3, broad applicability
- SuperTrend+ADX+Vol (#23) — Sharpe 1.84

**Tier 2 (high value, needs validation):**
- Turtle Soup (#14) — orthogonal to everything
- London Breakout (#16) — session-based, decorrelated
- STC Composite (#15) — 75% WR
- EBSW (#20) — Ehlers DSP, novel

**Key insight:** ADX > 25 filter lifts WR ~15% across all trend strategies. Volume > 1.5× mean is the second most impactful filter.
