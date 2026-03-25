# Ehlers DSP Indicators — Implementation-Ready Formulas

20 indicators from John Ehlers' books and TASC articles. All OHLCV-only, with exact formulas.

**Note:** Ehlers uses DEGREES in EasyLanguage. In Python: `cos(deg * pi / 180)` or `math.radians()`.

**Key repos:** `aticio/legitindicators` (Python), `MathisWellmann/go_ehlers_indicators` (Go), `flare9x/MarketCycles.jl` (Julia)

---

## Filters & Smoothers

### 1. Super Smoother
2-pole Butterworth IIR with maximally flat passband. ~Half the lag of equivalent SMA.
```
a1 = exp(-1.414 * pi / Period)
b1 = 2 * a1 * cos(1.414 * 180 / Period)
c2 = b1; c3 = -a1²; c1 = 1 - c2 - c3
SS = c1 * (Price + Price[1]) / 2 + c2 * SS[1] + c3 * SS[2]
```
**Signal:** Replace EMA/SMA everywhere. Price crossing SS = direction change.

### 2. Ultimate Smoother (2024)
Near-zero lag by subtracting bandpass from SuperSmoother. Ehlers' most recent (TASC April 2024).
```
SS = SuperSmoother(Price, Period)
f1 = cos(360/Period); g1 = cos(0.25*360/Period)
s1 = 1/g1 - sqrt(1/(g1²) - 1)
BP = 0.5*(1-s1)*(SS - SS[2]) + f1*(1+s1)*BP[1] - s1*BP[2]
UltimateSmoother = SS - BP
```
**Signal:** Zero-lag trend line. Price above = bullish.

### 3. Roofing Filter (Bandpass Preprocessor)
Isolates tradable cycles (10-48 bars). Remove noise AND spectral dilation.
```
// Stage 1: High-Pass (remove cycles > 48 bars)
alpha1 = (cos(0.707*360/48) + sin(0.707*360/48) - 1) / cos(0.707*360/48)
HP = (1-alpha1/2)² * (Price - 2*Price[1] + Price[2]) + 2*(1-alpha1)*HP[1] - (1-alpha1)²*HP[2]
// Stage 2: Super Smoother (remove cycles < 10 bars)
Filt = SuperSmoother(HP, 10)
```
**Signal:** Preprocessing step before ANY oscillator. Filt crossing zero = direction change.

### 4. Laguerre Filter
4-pole IIR with only 4 data points of memory via Laguerre polynomial time warping.
```
gamma = 0.8
L0 = (1-gamma)*Price + gamma*L0[1]
L1 = -gamma*L0 + L0[1] + gamma*L1[1]
L2 = -gamma*L1 + L1[1] + gamma*L2[1]
L3 = -gamma*L2 + L2[1] + gamma*L3[1]
Filt = (L0 + 2*L1 + 2*L2 + L3) / 6
```
**Signal:** Price crossing Filt. Small gamma = responsive, large = smooth.

### 5. FRAMA (Fractal Adaptive MA)
Adapts smoothing based on fractal dimension. Fast in trends, flat in ranges.
```
N1 = (HH(N/2) - LL(N/2)) / (N/2)        // first half range
N2 = (HH(N/2, offset) - LL(N/2)) / (N/2) // second half
N3 = (HH(N) - LL(N)) / N                  // full range
Dimen = (log(N1+N2) - log(N3)) / log(2)
alpha = exp(-4.6 * (Dimen - 1))           // clamp [0.01, 1.0]
FRAMA = alpha * Price + (1-alpha) * FRAMA[1]
```

### 6. Decycler & Decycler Oscillator
Subtract cycles from price = pure trend with near-zero lag. Only 1 parameter.
```
HP = HighPassFilter(Price, HPPeriod)
Decycler = Price - HP    // trend component
```

### 7. Instantaneous Trendline
2nd-order filter with companion Lag line for crossover system.
```
a = 0.07
IT = (a - a²/4)*Price + 0.5*a²*Price[1] - (a - 0.75*a²)*Price[2]
     + 2*(1-a)*IT[1] - (1-a)²*IT[2]
Lag = 2*IT - IT[2]    // leads by 1 bar
```
**Signal:** IT crossing Lag = direction change.

---

## Adaptive / Cycle-Based

### 8. MAMA & FAMA (MESA Adaptive MA)
Self-adapts to dominant cycle via Hilbert Transform. "Mother of All Moving Averages."
```
// Hilbert Transform → Period detection → adaptive alpha
// (Full formula: ~30 lines, see Rocket Science for Traders ch.8)
Phase = atan(Q1/I1); DeltaPhase = Phase[1] - Phase
alpha = FastLimit / DeltaPhase   // clamp [SlowLimit, FastLimit]
MAMA = alpha*Price + (1-alpha)*MAMA[1]
FAMA = 0.5*alpha*MAMA + (1-0.5*alpha)*FAMA[1]
```
**Signal:** MAMA crossing FAMA = virtually whipsaw-free. Fast attack, slow decay.

### 9. Autocorrelation Periodogram (Dominant Cycle)
Dynamically finds dominant cycle period. Eliminates fixed-lookback overfitting.
```
// Roofing Filter → Autocorrelation → DFT → Power spectrum → Weighted average
DominantCycle = SUM(j * Pwr[j]) / SUM(Pwr[j])  where Pwr[j] >= 0.5
```
**Usage:** Feed DominantCycle into ANY indicator to make it adaptive. The meta-tool.

### 10. Hurst Coefficient (Regime Detector)
The META-indicator: tells you WHICH strategy type to use.
```
N3 = (HH(N) - LL(N)) / N
N1 = (HH(N/2) - LL(N/2)) / (N/2)
N2 = (HH(N/2, offset) - LL(N/2)) / (N/2)
Dimen = 0.5 * ((log(N1+N2) - log(N3)) / log(2) + Dimen[1])
Hurst = 2 - Dimen
```
**Signal:** H > 0.5 → trending (use trend indicators). H < 0.5 → mean-reverting (use oscillators). H = 0.5 → random walk (stay out).

---

## Oscillators & Entry Signals

### 11. Cyber Cycle
Isolates cycle component via 2nd-order difference equation.
```
Smooth = (Price + 2*Price[1] + 2*Price[2] + Price[3]) / 6
alpha = 2/(WindowLen+1)
CC = (1-0.5*alpha)² * (Smooth - 2*Smooth[1] + Smooth[2])
     + 2*(1-alpha)*CC[1] - (1-alpha)²*CC[2]
Trigger = CC[1]
```
**Signal:** CC crossing Trigger.

### 12. Center of Gravity (CG) Oscillator
Zero lag at cycle turning points. Measures price balance point.
```
Num = 0; Denom = 0
for j = 0 to Length-1:
    Num += (1+j) * Price[j]; Denom += Price[j]
CG = -Num/Denom + (Length+1)/2
Trigger = CG[1]
```
**Signal:** CG crossing Trigger. Precise turning point identification.

### 13. Fisher Transform
Converts bounded indicator to near-Gaussian. Sharp, unambiguous turning points.
```
Value = 0.33 * 2*((Price-MinL)/(MaxH-MinL) - 0.5) + 0.67*Value[1]
Value = clamp(Value, -0.999, 0.999)
Fisher = 0.5 * ln((1+Value)/(1-Value)) + 0.5*Fisher[1]
Trigger = Fisher[1]
```
**Signal:** Fisher crossing Trigger. Very sharp peaks/troughs.

### 14. Inverse Fisher Transform
Compresses middle, expands extremes. Creates binary-like buy/sell zones.
```
IFT = (exp(2*x) - 1) / (exp(2*x) + 1)    // result [-1, +1]
```
**Signal:** IFT > +0.5 = buy zone. IFT < -0.5 = sell zone.

### 15. Laguerre RSI
Superior noise rejection vs standard RSI. Only 1 parameter (gamma).
```
gamma = 0.5
L0..L3 = Laguerre cascade
CU/CD = sum of positive/negative differences between L0→L1→L2→L3
RSI = CU / (CU + CD)    // [0, 1]
```
**Signal:** Buy when RSI crosses above 0.15. Sell when crosses below 0.85.

### 16. Bandpass Filter
Isolates specific frequency band. Predictive — leads cycle turning points.
```
BP = 0.5*(1-alpha1)*(HP - HP[2]) + beta1*(1+alpha1)*BP[1] - alpha1*BP[2]
Peak = 0.991*Peak[1]; if |BP| > Peak: Peak = |BP|
Signal = BP / Peak    // AGC normalized to [-1, +1]
```
**Signal:** Signal crossing Trigger (3-bar avg of Signal).

### 17. Voss Predictive Filter
NEGATIVE group delay — signals BEFORE conventional indicators.
```
Filt = Bandpass(Close, Period, Bandwidth)
SumC = 0
for k = 0 to Order-1:
    SumC += ((k+1)/Order) * Voss[Order-k]
Voss = ((3+Order)/2) * Filt - SumC
```
**Signal:** Voss crossing Filt = early entry signal. Period=20, Predict=3 default.

### 18. Even Better Sinewave (EBSW)
Works in BOTH cycle and trend modes. Only 1 parameter.
```
HP = SinglePoleHighPass(Close, Duration)
Filt = SuperSmoother(HP)
Wave = mean(Filt, 3); Power = mean(Filt², 3)
EBSW = Wave / sqrt(Power)    // bounded ~[-1, +1]
```
**Signal:** Cross above -0.5 = BUY. Cross below +0.5 = SELL. Pinned at ±1 = trending.

### 19. Reflex (Zero-Lag Cycle Oscillator)
Captures cycle component with virtually zero lag.
```
Filt = SuperSmoother(Price, Length)
Slope = (Filt - Filt[Length]) / Length
Sum = mean([(Filt + k*Slope) - Filt[k] for k in 1..Length])
MS = 0.04*Sum² + 0.96*MS[1]
Reflex = Sum / sqrt(MS)    // range ~[-2, +2]
```
**Signal:** Zero crossing. +1/-1 as strong thresholds.

### 20. TrendFlex (Zero-Lag Trend Oscillator)
Companion to Reflex. Retains trend component (Reflex captures cycle).
```
Filt = SuperSmoother(Price, Length)
Sum = mean([Filt - Filt[k] for k in 1..Length])
MS = 0.04*Sum² + 0.96*MS[1]
TrendFlex = Sum / sqrt(MS)
```
**Signal:** > 0 rising = uptrend. < 0 falling = downtrend. Zero cross for entry.

### Bonus: Relative Vigor Index (RVI)
Measures close-vs-open energy normalized by range. Leads price turns.
```
Num = FIR4((C-O)) ; Denom = FIR4((H-L))   // 4-bar FIR: (x + 2x[1] + 2x[2] + x[3])/6
RVI = SUM(Num, Period) / SUM(Denom, Period)
Signal = FIR4(RVI)
```
**Signal:** RVI crossing Signal (like MACD crossover).

---

## Recommended AX Pipeline

1. **Preprocessing:** Roofing Filter on all price inputs
2. **Regime:** Hurst Coefficient → select trend vs MR strategy
3. **Adaptive period:** Autocorrelation Periodogram → feed to all lookbacks
4. **Smoothing:** Super Smoother (replace all EMA/SMA)
5. **Entry timing:** EBSW or Voss Predictor
6. **Trend confirmation:** MAMA/FAMA crossover
7. **Normalization:** Inverse Fisher Transform on any oscillator output
