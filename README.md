[README (4).md](https://github.com/user-attachments/files/31706520/README.4.md)
# Aarit Pro X...

A Pine Script **v6** trading strategy for TradingView that fuses six independent analytical layers into a single weighted confluence score, then gates every trade behind a regime engine, a hard-filter stack, and a capital-protection layer.

This is a heavily rebuilt successor to *Aarit 1 Pro — Multi-Confluence Strategy*. It keeps the original RSI/Bollinger + KST + Stochastic core and adds regime detection, market structure, adaptive oscillators, R-based exit management, live performance analytics, and webhook automation.

```
Pine v6  ·  Strategy  ·  Non-repainting  ·  ~1,180 lines  ·  1 security call  ·  MIT
```

---

## Table of contents

- [What it does](#what-it-does)
- [Architecture](#architecture)
- [Installation](#installation)
- [Reading the chart](#reading-the-chart)
- [The confluence score](#the-confluence-score)
- [Regime engine](#regime-engine)
- [Signal logic](#signal-logic)
- [Risk model](#risk-model)
- [Exit management](#exit-management)
- [Capital protection](#capital-protection)
- [Analytics dashboard](#analytics-dashboard)
- [Presets](#presets)
- [Alerts and webhook automation](#alerts-and-webhook-automation)
- [Non-repainting guarantees](#non-repainting-guarantees)
- [Full input reference](#full-input-reference)
- [Tuning guide](#tuning-guide)
- [What changed from v1](#what-changed-from-v1)
- [Known limitations](#known-limitations)
- [Disclaimer](#disclaimer)
- [License](#license)

---

## What it does

Most confluence scripts stack indicators and fire when all of them agree. That produces two problems: signals become rare and brittle, and every indicator is treated as equally important regardless of market conditions.

This engine takes a different approach:

1. **Every layer contributes a continuous 0–1 quality score**, not a binary vote. A trade with ADX at 22 and one with ADX at 45 are not the same trade.
2. **A regime classifier decides which playbook is active.** Mean-reversion logic in a range, trend-continuation logic in a trend. The same setup can be graded differently depending on the tape.
3. **Hard filters are separate from the score.** Score measures quality; filters are non-negotiable vetoes (session, drawdown, circuit breaker, volatility regime).
4. **Risk is expressed in R, not dollars or percent.** Stops, targets, breakeven triggers, trail activation, and all analytics are R-multiples, so results are comparable across instruments and timeframes.

---

## Architecture

| Layer | Components | Purpose |
|---|---|---|
| **1. Oscillator stack** | Volatility-adaptive RSI, Bollinger Bands on RSI, KST momentum, Stochastic | Detects exhaustion and momentum flips |
| **2. Trend** | EMA ribbon (fast/mid/trend), Supertrend, VWAP, linear-regression slope | Establishes directional bias |
| **3. Regime** | ADX, Kaufman Efficiency Ratio, Choppiness Index, ATR percentile rank | Classifies the tape and picks the playbook |
| **4. Structure** | Swing pivots, break of structure, HH/HL/LH/LL | Confirms the market is actually making progress |
| **5. Volume** | Relative volume, OBV slope, Money Flow Index | Confirms participation behind a move |
| **6. Higher timeframe** | HTF RSI, HTF trend direction, HTF ADX | Prevents fighting the dominant timeframe |

All six feed the score. The score, the hard filters, and the capital-protection state all have to clear before an order is placed.

### Data flow

```
price ──┬─► oscillator stack ──┐
        ├─► trend layer  ──────┤
        ├─► regime layer ──────┼─► weighted confluence score (0–100)
        ├─► structure    ──────┤              │
        ├─► volume       ──────┤              ▼
        └─► HTF (1× security) ─┘     score ≥ threshold?
                                              │
                    hard filters ─────────────┤
             capital protection ─────────────┤
                                              ▼
                                     R-based sizing → entry
                                              │
                            breakeven → TP1 → trail → TP2
```

---

## Installation

1. Open TradingView → **Pine Editor**.
2. Paste the contents of `Aarit1_ProX.pine`.
3. **Save**, then **Add to chart**.
4. Open **Settings** and set at minimum:
   - **⑥ Higher Timeframe** — should be 4–6× your chart timeframe (15m chart → 1H or 4H).
   - **⑩ Position Sizing** — `Risk % of Equity` with 0.5–1% is the sane default.
   - **⑩ Round Quantity to Whole Units** — ON for stocks and futures, OFF for crypto and forex.
   - **⑩ Max Leverage Cap** — 1.0 for spot, higher only if your broker actually gives you that.
5. Check the **Strategy Tester** commission and slippage match your venue. Defaults are 0.05% and 2 ticks.

The script renders in a **separate pane** (oscillator stack) and draws price overlays onto the main chart via `force_overlay`.

---

## Reading the chart

### Oscillator pane

The pane stacks three bands vertically so you can read the whole oscillator complex at once.

| Band | Range | Contents |
|---|---|---|
| **C (top)** | 120 → 220 | KST normalised to a percentile, plus its signal line |
| **A (middle)** | 0 → 100 | Adaptive RSI, Bollinger Bands on RSI, and the confluence score as a shaded area |
| **B (bottom)** | −120 → −20 | Stochastic %K and %D with the oversold/overbought zone shaded |

The dashed orange line in band A is the **active score threshold**. The score area has to poke above it for a trade to be eligible.

The pane background is tinted by regime — blue for TREND, orange for RANGE, grey for TRANSITION — and flashes green or red on a signal bar.

### Price chart overlays

- **Orange line** — trend EMA (default 200)
- **Aqua line** — fast EMA (default 21)
- **Green/red step line** — Supertrend
- **Solid red line** — the live stop, which moves as breakeven and the trail engage
- **Lime / green lines** — TP1 and TP2
- **Triangles** — entry markers; **circles** — break of structure
- **Yellow/green dashed cone** — the projection (context only, see below)

### Divergence markers

| Marker | Meaning |
|---|---|
| `R` above a pivot | Regular bearish divergence — price higher high, RSI lower high |
| `R` below a pivot | Regular bullish divergence — price lower low, RSI higher low |
| `h` above a pivot | Hidden bearish — price lower high, RSI higher high (continuation) |
| `h` below a pivot | Hidden bullish — price higher low, RSI lower low (continuation) |

---

## The confluence score

Ten weighted components, each producing a continuous value between 0 and 1. The score is normalised, so changing weights never breaks the 0–100 scale.

```
score = 100 × Σ(weightᵢ × componentᵢ) / Σ(weightᵢ)
```

| Component | Default weight | What it measures |
|---|---|---|
| Trend alignment | 2.0 | Price vs trend EMA (0.4) + ribbon ordering (0.3) + Supertrend agreement (0.3) |
| HTF agreement | 1.5 | HTF RSI zone (0.4) + HTF trend direction (0.4) + HTF ADX strength (0.2) |
| Trend strength | 1.5 | ADX normalised between the range and trend thresholds, ×0.8 if ADX is falling |
| Momentum | 1.5 | KST minus its signal, z-scored against its own 50-bar standard deviation |
| Volume | 1.0 | RVOL (0.5) + OBV slope direction (0.25) + MFI bias (0.25) |
| Divergence | 1.0 | Regular divergence = 1.0, hidden divergence = 0.6, none = 0 |
| Market structure | 1.5 | Structural bias (0.45) + swing progression (0.25) + BOS (0.15) + DI dominance (0.15) |
| Regime suitability | 1.0 | 1.0 when the active playbook matches the regime, else 0.5 |
| Location / stretch | 1.0 | Mean reversion: distance from VWAP in ATR. Trend: tightness of the pullback to the fast EMA |
| Efficiency ratio | 1.0 | Trend mode rewards high ER, mean-reversion mode rewards low ER |

Set any weight to `0` to remove that component entirely — the normalisation adjusts automatically.

**Why continuous rather than binary?** A binary score jumps in 10-point steps and treats a marginal ADX reading the same as a strong one. Continuous components make the threshold behave like an actual quality filter instead of a step function.

---

## Regime engine

Three inputs classify the tape each bar:

- **ADX** — directional movement strength
- **Kaufman Efficiency Ratio** — net directional travel ÷ total path length, over `erLen` bars. 1.0 is a straight line, 0.0 is pure chop.
- **Choppiness Index** — log-scaled ratio of summed true range to the total range. Above 61.8 is noise.

```
TREND       ADX ≥ 23 AND ER ≥ 0.35
RANGE       Choppiness ≥ 61.8 OR ADX < 18
TRANSITION  everything else
```

A separate **volatility state** ranks current ATR% against its own history (`ta.percentrank`):

| State | Percentile | Behaviour |
|---|---|---|
| DEAD | ≤ 8 | Trades blocked — stops would be inside the noise floor |
| NORMAL | 8–70 | Full operation |
| HIGH | 70–96 | Full operation, wider ATR stops handle it |
| EXTREME | ≥ 96 | Trades blocked — gap and slippage risk |

In **Hybrid** mode the regime picks the playbook: trend-continuation logic in TREND, mean-reversion logic in RANGE and TRANSITION.

---

## Signal logic

### Mean reversion (fades exhaustion)

```
LONG  = RSI < lower Bollinger Band on RSI
      AND KST crosses above its signal
      AND Stochastic %K < 30
```

### Trend continuation (buys pullbacks)

```
LONG  = Supertrend bullish
      AND close > trend EMA
      AND price pulled back to within 0.75 ATR of the fast EMA in the last 10 bars
      AND RSI crosses above 50
      AND KST > its signal
```

Shorts are the exact mirror. Whichever raw setup fires then has to survive:

```
raw setup
  → direction enabled
  → trend filter
  → HTF agreement
  → divergence gate (optional)
  → score ≥ threshold
  → global filter stack
  → capital protection
  → position sizing returns qty > 0
  → order placed
```

If a setup is rejected, the dashboard **STATUS** row names the exact gate that blocked it. That row is the fastest way to tune the strategy — if it says `HTF disagrees (long)` fifty times in a row, your higher timeframe is wrong for the instrument.

---

## Risk model

### Position sizing

| Mode | Formula |
|---|---|
| **Risk % of Equity** (default) | `equity × risk% ÷ stopDistance` |
| **Fixed Contracts** | a constant |
| **% of Equity** | `equity × pct ÷ price` |
| **Volatility Target** | `equity × target% ÷ ATR` — normalises risk across instruments |

Every mode is then capped by `equity × maxLeverage ÷ price`. This exists because backtests that let position size run unbounded produce beautiful, completely fictional equity curves.

### Stop-loss methods

| Method | Placement |
|---|---|
| **ATR** | `ATR × 1.8` from entry |
| **Swing Structure** | Below the 14-bar swing low (above the swing high for shorts) |
| **Chandelier** | Highest high over `trailLen` minus `ATR × trailMult` |
| **Percent** | A fixed percentage of price |
| **Supertrend** | The current Supertrend line |

All methods get ATR padding added and are floored at 4 ticks so a stop can never land inside the spread. The **preset risk scalar** then widens or tightens the whole thing: Sniper ×1.25, Scalper ×0.70.

**R** is defined as that final stop distance. TP1, TP2, breakeven trigger, and trail activation are all expressed as multiples of it.

---

## Exit management

The stop is recalculated on every bar and can only ever move in your favour.

```
entry ──────────────────────────────► initial stop = entry − 1R
   │
   ├── price reaches +1.0R  ─────────► stop moves to entry + 0.05R  (breakeven armed)
   │
   ├── price reaches +1.5R  ─────────► TP1 fires, closes 50% of the position
   │                                   chandelier trail engages on the remainder
   │
   └── price reaches +3.0R  ─────────► TP2 fires, closes the rest
```

Additional exits:

- **Time stop** — close after N bars regardless of P&L (off by default)
- **Opposite signal** — close if a valid signal fires in the other direction (on by default)

Both TP1 and TP2 carry the same stop, so the position is protected at every moment after the entry bar. Orders are placed on the entry bar itself rather than the following bar, closing the one-bar exposure gap that naive implementations leave open.

---

## Capital protection

Four independent kill-switches, all active by default except the trade cap:

| Switch | Default | Behaviour |
|---|---|---|
| **Consecutive-loss breaker** | 3 losses | Pauses new entries for 20 bars, then resets |
| **Daily loss cap** | 3% | No new entries for the rest of the session once daily P&L drops below the limit |
| **Daily trade cap** | off (5) | Hard limit on entries per day |
| **Drawdown kill-switch** | 25% | Halts all new entries once equity is 25% below its peak |
| **Equity-curve filter** | off | Only trade while the equity curve is above its own 50-period MA |

The equity-curve filter is worth knowing about: it stops trading during losing streaks and resumes when the system recovers. It reduces drawdown on strategies with clustered losses and hurts on strategies with random loss distribution. Test it, don't assume.

---

## Analytics dashboard

The dashboard computes everything in-script rather than reading it from the Strategy Tester, so it updates live and includes metrics TradingView doesn't provide.

| Row | Metric | Notes |
|---|---|---|
| Header | Regime · volatility state | Live classification |
| Mode | Active playbook · preset | |
| Score L/S | Long and short scores | Green/red when above threshold |
| Threshold / CD | Active score minimum and cooldown | Resolved from the preset |
| ADX / ER | Trend strength and efficiency ratio | |
| Chop / ATR%ile | Choppiness and volatility percentile | |
| HTF | Higher-timeframe RSI and direction | |
| RVOL / MFI | Relative volume and money flow | |
| **Position** | Side and **unrealised R** | The number that actually matters intraday |
| Entry / Stop | Live levels | |
| TP1 / TP2 | Live levels | |
| **Performance** | Trade count and win rate | |
| Net P/L | Absolute and % of initial capital | |
| PF / Expectancy | Profit factor and average R per trade | |
| Sharpe / Sortino | Annualised from per-bar equity returns | |
| SQN / MaxDD | System Quality Number and peak-to-trough drawdown | |
| Best / Worst R | Largest win and loss in R | |
| Streak W/L | Longest winning and losing runs | |
| Day P/L / Trades | Session P&L and trade count | |
| Avg Hold / Loss Run | Average bars held, current loss streak | |
| **STATUS** | Why the last setup was rejected | Your tuning feedback loop |

A second panel in the bottom-left shows a live ✔/✖ light for each of the sixteen filters.

**Interpreting the risk-adjusted metrics:**

- **Expectancy in R** is the single most useful number. Positive expectancy with enough trades is the entire game.
- **SQN** (`avgR ÷ sdR × √n`, capped at n=100) rewards consistency, not just profit. Below 1.6 is poor, 2.0–3.0 is good, above 3.0 with a large sample is rare.
- **Sharpe and Sortino** are annualised using a 24/7 bar count derived from `timeframe.in_seconds`. On instruments that don't trade continuously (equities, futures) this **overstates** the annualisation factor. Use them to compare parameter sets against each other, not against published fund numbers.

---

## Presets

Presets trade **frequency against selectivity**. They change how often the engine fires, not how often it is right.

| Preset | Min score | Cooldown | Risk scalar | Character |
|---|---|---|---|---|
| **Sniper** | 82 | 25 bars | ×1.25 | Very few trades, wide stops, only near-perfect confluence |
| **Conservative** | 72 | 12 bars | ×1.10 | Selective, suits swing timeframes |
| **Balanced** | 60 | 5 bars | ×1.00 | Default |
| **Aggressive** | 48 | 2 bars | ×0.90 | More signals, more noise |
| **Scalper** | 40 | 1 bar | ×0.70 | Tight stops, high frequency — commission will dominate |
| **Custom** | manual | manual | ×1.00 | Uses your own values from ⑧ and ⑨ |

---

## Alerts and webhook automation

### Alert conditions

Seven ready-made conditions: long entry, short entry, bullish divergence, bearish divergence, trade closed, circuit breaker tripped, drawdown kill-switch hit.

### Rich JSON payload

With **⑯ Rich JSON Webhook Payloads** enabled, every entry fires an `alert()` carrying a complete order package:

```json
{
  "id": "aarit1prox",
  "action": "entry",
  "side": "long",
  "ticker": "BTCUSDT",
  "exchange": "BINANCE",
  "tf": "60",
  "price": 64210.5,
  "qty": 0.1553,
  "sl": 63180.2,
  "tp1": 65756.0,
  "tp2": 67301.4,
  "score": 74,
  "regime": "TREND",
  "setup": "TF-LONG",
  "atr": 572.38,
  "bar": 18422
}
```

The same payload is attached to `strategy.entry` as `alert_message`, so it works with both **"Any alert() function call"** and **order-fill** alert types.

To set it up: right-click the chart → **Add alert** → Condition: *Aarit 1 Pro X* → choose your alert type → paste your webhook URL. Leave the message box empty when using `alert()` calls; the script supplies the body.

Turn the JSON off and the three custom message boxes in ⑯ are used instead, so you can match whatever schema your execution bridge expects.

---

## Non-repainting guarantees

| Mechanism | Implementation |
|---|---|
| Bar-close evaluation | `calc_on_every_tick = false`, `process_orders_on_close = true` |
| Confirmed-bar gate | `barstate.isconfirmed` required when **Act Only on Confirmed Bars** is on |
| HTF data | `lookahead = barmerge.lookahead_off`, and **Use Last CLOSED HTF Bar** takes the previous completed HTF bar |
| Indicator state | Every `ta.*` call is at global scope, never inside a conditional branch |
| Single security call | One `request.security` returning a six-value tuple, so HTF state can't desynchronise |

**The one trade-off:** *Use Last CLOSED HTF Bar* costs you one HTF bar of lag. Turn it off and you get faster HTF reaction, but the developing HTF bar can change until it closes, which means historical and live behaviour will differ. Leave it on unless you understand exactly what you're accepting.

> ⚠️ Pine's `ta.*` functions are only reliable when called on every bar. If you fork this script, keep indicator calculations at global scope and select between precomputed values with ternaries. Moving a `ta.` call inside an `if` block is the single most common source of silently wrong Pine strategies.

---

## Full input reference

<details>
<summary><b>① Core Engine</b></summary>

| Input | Default | Description |
|---|---|---|
| Signal Mode | Hybrid | Mean Reversion / Trend Following / Hybrid (regime picks) |
| Responsiveness Preset | Balanced | See [Presets](#presets) |
| Allow Longs / Shorts | on / on | Direction gates |
| Enable Order Execution | on | Off = signals and alerts only, no simulated orders |
| Act Only on Confirmed Bars | on | Non-repainting gate |
</details>

<details>
<summary><b>② Oscillator Stack</b></summary>

| Input | Default | Description |
|---|---|---|
| RSI Length / Source | 14 / close | Base RSI |
| Volatility-Adaptive RSI Blend | on | Blends fast and slow RSI weighted by the efficiency ratio |
| Fast / Slow RSI | 7 / 21 | Blend endpoints |
| BB-on-RSI Length / StdDev | 20 / 2.0 | Bollinger Bands applied to RSI, not price |
| ROC 1–4, SMA 1–4 | 10/15/20/30, 10/10/10/15 | KST construction |
| KST Signal | 9 | Signal line smoothing |
| KST Normalisation Window | 250 | Percentile window used for display only |
| Stoch %K / Smooth / %D | 14 / 3 / 3 | Stochastic |
| Oversold / Overbought | 30 / 70 | Mean-reversion trigger levels |
</details>

<details>
<summary><b>③ Trend & Market Structure</b></summary>

| Input | Default | Description |
|---|---|---|
| Require Price on Correct Side of Trend EMA | on | Hard directional gate |
| Trend / Fast / Mid EMA | 200 / 21 / 50 | EMA ribbon |
| Use Supertrend in Confluence | on | |
| Supertrend Factor / ATR Len | 3.0 / 10 | |
| Swing Pivot Length | 10 | Structure detection |
| Trend Mode: Require Pullback | on | Prevents chasing extended moves |
| Pullback Lookback / Max Distance | 10 / 0.75 ATR | Pullback definition |
| Trend Mode: RSI Cross Level | 50 | Momentum resumption trigger |
</details>

<details>
<summary><b>④ Volatility & Regime</b></summary>

| Input | Default | Description |
|---|---|---|
| ATR Length | 14 | |
| ADX Length / Trend ADX ≥ | 14 / 23 | TREND classification |
| Range Regime ADX < | 18 | RANGE classification |
| Hard Gate: Minimum ADX | on / 18 | Blocks trades below this |
| Efficiency Ratio Length / Trend ER ≥ | 20 / 0.35 | |
| Choppiness Length / Range Chop ≥ | 14 / 61.8 | |
| Volatility Percentile Window | 250 | |
| Block Dead / Extreme Volatility | on | |
| Dead Below / Extreme Above %ile | 8 / 96 | |
</details>

<details>
<summary><b>⑤ Volume Analytics</b></summary>

| Input | Default | Description |
|---|---|---|
| Hard Gate: Relative Volume | off / 1.0 | Auto-bypassed on symbols without volume |
| Volume MA Length | 20 | RVOL denominator |
| OBV Slope Smoothing | 21 | |
| MFI Length | 14 | |
</details>

<details>
<summary><b>⑥ Higher-Timeframe Confirmation</b></summary>

| Input | Default | Description |
|---|---|---|
| Require HTF Agreement | on | |
| Higher Timeframe | 240 | Should be 4–6× your chart timeframe |
| Use Last CLOSED HTF Bar | on | Non-repainting mode |
| HTF Trend EMA | 50 | |
| HTF RSI Below (longs) / Above (shorts) | 62 / 38 | Prevents buying into HTF exhaustion |
| Also Require HTF Trend Direction Match | on | |
</details>

<details>
<summary><b>⑦ Divergence Engine</b></summary>

| Input | Default | Description |
|---|---|---|
| Calculate RSI Divergence | on | |
| Also Detect Hidden Divergence | on | Continuation signals |
| Pivot Left / Right | 5 / 5 | Confirmation lag equals the right value |
| Min / Max Bars Between Pivots | 5 / 60 | Validity window |
| Hard Gate: Require Divergence | off | Very restrictive when on |
| Divergence Stays Valid For | 8 bars | |
</details>

<details>
<summary><b>⑧ Confluence Score Weights</b></summary>

Ten weights, 0–10 each, default 1.0–2.0. See [The confluence score](#the-confluence-score). Set a weight to 0 to disable that component. The minimum score input only applies under the Custom preset.
</details>

<details>
<summary><b>⑨ Entry Filters</b></summary>

| Input | Default | Description |
|---|---|---|
| Minimum Bars Between Entries | 5 | Custom preset only |
| Trade Only When Equity Curve > MA | off / 50 | Streak dampener |
| Skip Bar if Range > N × ATR | 0 (off) | News-candle protection |
</details>

<details>
<summary><b>⑩ Risk & Position Sizing</b></summary>

| Input | Default | Description |
|---|---|---|
| Position Sizing | Risk % of Equity | Four modes |
| Risk % per Trade | 1.0 | |
| Fixed Contracts / % of Equity / Vol Target | 1.0 / 25 / 1.0 | Mode-specific |
| Max Leverage Cap | 1.0 | Notional ÷ equity ceiling |
| Round Quantity to Whole Units | off | ON for stocks and futures |
| Stop-Loss Method | ATR | Five methods |
| ATR × for Stop | 1.8 | |
| Swing Lookback / Percent Stop | 14 / 1.5% | Method-specific |
| Stop Padding | 0.15 ATR | Buffer beyond the raw level |
</details>

<details>
<summary><b>⑪ Exit Management</b></summary>

| Input | Default | Description |
|---|---|---|
| Scale Out at TP1 | on | |
| TP1 at R / % Closed | 1.5R / 50% | |
| Use Final Take-Profit / TP2 at R | on / 3.0R | |
| Move Stop to Breakeven | on | |
| Trigger at R / Lock In R | 1.0R / 0.05R | |
| Chandelier Trailing Stop | on | |
| Start at R / Lookback / ATR × | 1.5R / 14 / 2.5 | |
| Time Stop | off / 60 bars | |
| Exit on Opposite Signal | on | |
</details>

<details>
<summary><b>⑫ Capital Protection</b></summary>

See [Capital protection](#capital-protection).
</details>

<details>
<summary><b>⑬ Session & Date Filters</b></summary>

| Input | Default | Description |
|---|---|---|
| Restrict to Session | off / 0930-1600 | |
| Timezone | exchange | Six options including Asia/Kolkata |
| Weekday Filter | off | Individual day toggles |
| Backtest Date Range | off | |
</details>

<details>
<summary><b>⑭ Dashboard & Visuals · ⑮ Projection Cone · ⑯ Alerts</b></summary>

Dashboard position and text size, filter panel, score labels, price overlays, regime shading, and a light-chart text mode. Projection cone lookback, forward bars, and width. Webhook ID and three custom message templates.
</details>

---

## Tuning guide

**Start here, in this order.**

1. **Set the higher timeframe correctly.** 4–6× your chart timeframe. On a 15m chart use 1H or 4H. This single input has more impact on trade count than anything else.

2. **Run Balanced with everything default for at least 100 trades.** Fewer than 100 and you're reading noise, not signal.

3. **Read the STATUS row, not the equity curve.** If it constantly says `ADX too low`, you're on a ranging instrument and should be in Mean Reversion mode. If it says `score X < Y`, drop one preset level. If it says `cooldown active` on every good move, the preset is too selective for your timeframe.

4. **Optimise expectancy in R, not net profit.** Net profit is a function of position size, which you control separately. Expectancy is a function of the edge, which is what you're actually testing.

5. **Change one thing at a time.** With this many inputs, multivariate optimisation will find a beautiful curve fit that dies instantly in forward testing.

6. **Forward-test on replay or paper before going live.** Non-repainting means historical and live behaviour match — it does not mean the edge is real.

### Symptom → fix

| Symptom | Likely cause | Fix |
|---|---|---|
| Almost no trades | Threshold too high, or too many hard gates on | Drop a preset level; check STATUS |
| Many small losses | Stop inside the noise floor | Raise ATR × for Stop, or add padding |
| Winners reverse before TP2 | Trail too loose or TP2 too far | Lower TP2 to 2.0–2.5R, tighten the trail ATR |
| Great backtest, poor live | Curve fit, or unrealistic fills | Check commission/slippage, cap leverage, re-test out of sample |
| Sharpe looks impossibly high | 24/7 annualisation on a session-traded instrument | Compare relatively, don't take the absolute number |
| Choppy whipsaws | Trading the wrong regime | Use Hybrid mode; raise the minimum ADX gate |

---

## What changed from v1

| Area | v1 | v2 (Pro X) |
|---|---|---|
| **Signal logic** | One fixed mean-reversion setup | Two playbooks with regime-adaptive routing |
| **Score** | Binary, 5 components, fixed weights | Continuous, 10 components, user-weighted, normalised |
| **RSI** | Fixed length | Efficiency-ratio-weighted adaptive blend |
| **Regime** | None | ADX + Efficiency Ratio + Choppiness + ATR percentile |
| **Structure** | None | Swing pivots, BOS, HH/HL/LH/LL |
| **Volume** | Simple MA comparison | RVOL + OBV slope + MFI |
| **HTF** | RSI only | RSI + trend + ADX in one tuple, with a confirmed-bar mode |
| **Divergence** | Regular only, **and silently broken** | Regular + hidden, range bug fixed |
| **Stops** | ATR only | Five methods, all R-normalised, with padding and a tick floor |
| **Exits** | Single stop + target | Breakeven → partial TP1 → chandelier trail → TP2, plus time stop and opposite-signal exit |
| **Sizing** | Risk % only | Four modes with a leverage cap and unit rounding |
| **Protection** | Consecutive-loss counter | Loss breaker with timed reset, daily loss cap, daily trade cap, drawdown kill-switch, equity-curve filter |
| **Analytics** | None | Full R-multiple engine: expectancy, PF, SQN, Sharpe, Sortino, streaks, best/worst R, average hold |
| **Diagnostics** | None | Live rejection-reason row and a sixteen-light filter panel |
| **Alerts** | Two static conditions | Seven conditions plus a rich JSON webhook payload |
| **Lines** | 359 | ~1,180 |

### Bugs fixed from v1

1. **The divergence range check never passed.** `_inRange(plFound)` measures bars since the *current* pivot, which is always 0, so the `rangeLower <= bars` condition could never be satisfied. Every divergence was silently suppressed. Now measured against `plFound[1]`, the previous pivot.
2. **The cooldown only tracked auto-traded entries.** `lastEntryBar` was set inside the order block, so with execution disabled the cooldown never engaged and signal plots ignored it.
3. **The circuit breaker never reset on time.** It only cleared on the next winning trade, so a bad run could freeze the strategy indefinitely. Now it releases after a configurable bar count.
4. **Position size was unbounded.** With risk management off, `strategy.equity / close` implied full-notional entries with no leverage ceiling, inflating backtest results. Now hard-capped.
5. **Trailing stops used `trail_points` incorrectly.** The trigger and offset were both derived from ATR multiples in a way that made the actual trail behaviour opaque. Replaced with an explicit per-bar chandelier calculation you can see plotted on the chart.
6. **No stop existed on the entry bar.** Exit orders were placed on the following bar, leaving one bar of unprotected exposure. Now placed alongside the entry.

---

## Known limitations

Read this section before you trust anything the dashboard tells you.

- **R-multiple attribution across partial exits.** When TP1 and TP2 both fill, they become two closed trades sharing one entry, and both are scored against the same stored risk-per-unit. The aggregate R is correct; per-trade attribution on scaled exits is approximate.
- **Sharpe and Sortino annualisation.** Derived from `timeframe.in_seconds` assuming continuous trading. Accurate for crypto, inflated for anything with a session.
- **The projection cone is not a forecast.** It extrapolates a linear-regression slope with a √time ATR band. It will be wrong constantly, especially at regime changes. It is chart context, never a signal. The R² readout tells you how much the regression explains — below 0.3, ignore the cone entirely.
- **Backtest fills are optimistic by nature.** `process_orders_on_close` fills at the bar close. Real fills have latency, spread, and partial-fill risk. Set commission and slippage to match your venue, then assume it's still optimistic.
- **Volume filters degrade on symbols without real volume.** Forex spot and some CFDs report tick volume or none. The script auto-bypasses volume gates when no volume MA is available, but the volume score component will contribute a flat value.
- **Higher-timeframe lag is real.** With confirmed-bar mode on you are always one HTF bar behind. That's the price of no repainting.
- **No walk-forward tooling.** TradingView doesn't provide it. Split your history manually and test out-of-sample periods yourself.

---

## Disclaimer

This software is provided for **education and research**. It is not investment advice, and it is not a recommendation to buy or sell anything.

No combination of indicators guarantees a win rate. This engine is designed for signal quality and risk control — not for certainty, which does not exist in markets. Backtested performance is not indicative of future results, and the gap between a backtest and live trading is usually wider than people expect.

Trading involves substantial risk of loss. Only risk capital you can afford to lose entirely. You are solely responsible for your own trading decisions and for verifying that this code behaves as you expect before deploying it with real money.

---

## License

MIT — see `LICENSE`.

If you fork or publish a derivative, a link back is appreciated but not required.

---

## Contributing

Issues and pull requests welcome. When reporting a problem, please include:

- Symbol and timeframe
- The full input configuration (screenshot of the settings panel is fine)
- What the **STATUS** row said at the time
- Expected vs actual behaviour
