# FX & Gold-Specific Entry Signals

25 entries exploiting forex and gold market microstructure. All from OHLCV + timestamp.

---

## 1. Session-Based Entries

### 1. Asian Range Breakout
Mark Asian range (00:00-06:00 UTC). At London open (07:00), **BUY** on break above Asian high + 0.1×range buffer. Filter: range < 80% of 20-day ADR.
- **Pairs:** EURUSD, GBPUSD, USDCHF, EURGBP

### 2. Asian Range Fade (False Breakout)
If price breaks one side by <15 pips then reverses inside range within 30 min of London open, enter reversal direction.
- **Why:** ICT "Power of 3" — smart money sweeps stops before true direction.
- **Pairs:** EURUSD, GBPUSD, USDJPY, XAUUSD

### 3. London Kill Zone Entry
07:00-10:00 UTC: if price sweeps Asian H/L then forms M15 engulfing opposite, enter on engulfing close. Bias: Asian close position in range.
- **Why:** Daily H/L often set in London's first 3 hours.
- **Pairs:** All majors, XAUUSD

### 4. AMD Session Candle (Power of 3)
If by 10:00 UTC price is below daily open (manipulation), and M15 bullish structure break forms, enter long targeting open + manipulation distance.
- **Why:** Daily candles form via accumulation → manipulation → distribution.
- **Pairs:** EURUSD, GBPUSD, XAUUSD

---

## 2. Fix-Time & Calendar Effects

### 5. Gotobi Tokyo Fix (USDJPY)
On Gotobi days (5th/10th/15th/20th/25th/30th), buy USDJPY at 14:00 JST, close at 09:55 JST (fix time).
- **Why:** Japanese importers settle dollar payments on these dates. >55% WR over 5 years.
- **Pairs:** USDJPY only

### 6. London 4PM Fix Fade
At 15:45 UTC note 30-min direction. Enter opposite at 16:05 UTC. Only on month-end/quarter-end.
- **Why:** Fix window concentrates TWAP algo execution. Post-fix artificial pressure reverses.
- **Pairs:** EURUSD, GBPUSD, USDJPY

### 7. Month-End Rebalancing Flow
Last business day: if SPX > DAX by 2%+ monthly, short USD into 16:00 fix (hedgers sell USD to rebalance).
- **Why:** Compliance-driven, price-insensitive flow. Cannot be arbitraged away.
- **Pairs:** EURUSD, GBPUSD, USDJPY

### 8. Home vs Away Depreciation
Short "home" currency during its business hours: sell USD during NY hours, sell EUR during London hours.
- **Why:** Breedon & Ranaldo (2012) — domestic corps convert to foreign currency for imports. Sharpe ~0.7 but needs sub-1-pip spreads.
- **Pairs:** EURUSD, USDJPY, GBPUSD

---

## 3. Weekend Gap Strategies

### 9. Weekend Gap Fill
Sunday open gap > 20 pips from Friday close: enter gap-fill direction. TP = Friday close. Close if unfilled in 24h.
- **Stats:** EURUSD gap-down fills 86%, gap-up 71-80%.
- **Pairs:** EURUSD (best), GBPUSD, USDJPY

### 10. Large Gap Momentum
Gap > 0.3%: DON'T fade. Wait for 50% retracement in first 4h, then enter gap direction. TP = 1.5× gap.
- **Why:** Large gaps = genuine fundamental repricing, not noise.
- **Pairs:** All majors, XAUUSD

---

## 4. Correlation Breakdown Entries

### 11. Cable-Fiber Divergence
20-period rolling corr(EURUSD, GBPUSD). When corr < 0.50, enter lagging pair in leader's direction.
- **Why:** Shared USD denominator. When they diverge, laggard catches up as USD factor reasserts.
- **Pairs:** EURUSD vs GBPUSD (also AUDUSD vs NZDUSD)

### 12. Gold-DXY Breakdown
20-day corr(XAUUSD, DXY proxy). When corr > -0.30 AND DXY rising AND gold flat/rising: **BUY** XAUUSD.
- **Why:** Gold ignoring dollar strength = hidden accumulation (inflation/geopolitical/central bank buying). Precedes largest rallies.
- **Pairs:** XAUUSD only

### 13. JPY Risk Barometer Divergence
Compute JPY strength index (avg % change of 4 JPY crosses). When AUDJPY drops 2× more than EURJPY: acute risk-off → short AUDJPY.
- **Why:** AUDJPY is purest risk barometer (commodity vs safe haven). Leading move extends.
- **Pairs:** AUDJPY (entry), NZDJPY, CADJPY

---

## 5. Multi-Pair / Basket Entries

### 14. USD Strength Index Divergence
Compute USD strength from 6 pairs (z-scored ROC). When index > +1.5 but one pair barely moved (z < 0.5), enter lagging pair.
- **Why:** USD moves propagate across all pairs but not simultaneously. Laggard catches up in 4-24h.
- **Pairs:** Entry on lagging pair among EURUSD, GBPUSD, USDJPY, USDCHF, AUDUSD, USDCAD

### 15. EUR Cross Alignment
When all 4 EUR crosses (EURUSD, EURGBP, EURJPY, EURCHF) show RSI > 70 (or all < 30): confirmed EUR flow event → enter EURUSD.
- **Why:** 4-cross unanimity filters noise. Single-pair signals are often counterpart moves, not EUR moves.
- **Pairs:** EURUSD confirmed by EURGBP, EURJPY, EURCHF

---

## 6. Volatility & Liquidity Proxies

### 16. Parkinson Volatility Expansion
Parkinson vol z-score < -1.5 (compressed) → enter on first H1 candle with range > 2× average, in candle's direction.
- **Why:** Superior to ATR compression — uses full H-L info. First expansion = genuine order flow breaking equilibrium.
- **Pairs:** All FX majors, XAUUSD, XAGUSD

### 17. Corwin-Schultz Spread Proxy (Liquidity Filter)
Compute bid-ask spread proxy from OHLC. When spread > 95th percentile: NO ENTRY. When spread drops back below 75th after spike: enter (liquidity returning = continuation).
- **Why:** Wide spread = illiquidity. Trading thin markets gets stopped by noise. Liquidity return confirms genuine moves.
- **Pairs:** All — especially EURCHF, GBPCHF, exotics

### 18. Range Ratio Stress Signal
When wick_ratio > 0.75 AND daily range > 1.5× ATR(20): "stress day." NEXT day enter in close direction (not wick).
- **Why:** Long wicks on high-range days = options-market stress. Rejection direction continues as hedging flows reinforce.
- **Pairs:** XAUUSD, USDJPY, GBPUSD

---

## 7. Gold-Specific Entries

### 19. Gold Seasonal Calendar
Long XAUUSD: January (institutional rebalancing + Chinese New Year demand), October-November (Indian wedding/Diwali season). Filter: 50MA > 200MA.
- **Why:** Real physical demand flows — India consumes 800-1000 tonnes/year concentrated in Q4.

### 20. Gold/Silver Ratio Mean Reversion
GSR = XAUUSD / XAGUSD. RSI(5) of GSR > 80 (silver cheap): buy XAGUSD. RSI(5) < 20: buy XAUUSD.
- **Why:** GSR mean ~65-75. Extremes revert. "Poor man's gold" trade activates at extremes.

### 21. Synthetic DXY for Gold
Compute DXY from 6 pairs (actual weights). When DXY new 20-day high AND XAUUSD above 10-day MA: BUY gold (divergence = strength).
- **Why:** Same as #12 but using actual DXY formula. No external data needed.

### 22. Gold London AM Fix Momentum
Move from 06:00 UTC to AM fix (10:30 UTC) > 0.3%: enter at 10:45 in same direction. TP = 1 ATR. Close by 13:00 UTC.
- **Why:** AM fix = physical market participants (miners, jewelers, central banks). Strong move INTO fix = genuine supply/demand imbalance.

---

## 8. Carry / Swap Proxies

### 23. Carry Drift Proxy
60-day avg overnight return (C-to-O on D1) > 0 + price > 50MA + Parkinson vol declining: enter long. Carry+trend+vol compression = sweet spot.
- **Why:** Overnight returns embed swap differential. Adding trend/vol filters avoids carry unwind crashes.
- **Pairs:** AUDUSD, NZDUSD, USDJPY (short)

### 24. Wednesday Triple Swap
On positive-swap pairs: enter at 16:00 UTC Wednesday if H4 trend aligns. Close at 00:00 UTC Thursday.
- **Why:** Triple swap credited Wednesday for weekend settlement. Carry desks buy ahead.
- **Pairs:** Highest positive swap pairs

---

## 9. Multi-Pair Structural

### 25. JPY Unanimous Risk Signal
When ALL 5 JPY crosses below lower BB simultaneously: enter short AUDJPY. When all above upper BB: long AUDJPY.
- **Why:** 5/5 unanimity = genuine safe-haven flow, not single-pair noise. AUDJPY has highest beta to risk sentiment.
- **Pairs:** AUDJPY entry, confirmed by USDJPY, EURJPY, GBPJPY, CADJPY

---

## Strongest Structural Edges

1. **Fix-time/calendar (#5-7)** — institutional mandates, cannot be arbitraged
2. **Correlation breakdown (#11-13)** — structural relationship restoration
3. **Gold physical demand (#19, 22)** — real-world flows, not speculative
4. **Session microstructure (#1-3)** — liquidity regime transitions
