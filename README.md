This is a **TradingView Pine Script v6** Smart Money / ICT-style overlay indicator (**VOB**) combining three modules on your chart: **Volumetric Order Blocks**, **Fair Value Gaps (FVG / VI / OG)**, and a **Premium / Discount Dealing Range**, plus built-in alerts.

---

## 1. How to Add It to TradingView

1. Open a chart on TradingView and click **Pine Editor** at the bottom.
2. Delete any placeholder code, paste the entire script, and click **Save**.
3. Click **Add to chart** (`overlay = true`, so it plots directly over price).
4. Open the indicator's **Settings** (gear icon) to configure the three sections described below.

---

## 2. How Each Module Works & Its Settings

### A. Volumetric Order Blocks (`VOLUMETRIC ORDER BLOCKS`)

**How it detects Order Blocks:**
- Tracks swing highs and lows using `ta.pivothigh(high, ob_len, ob_len)` and `ta.pivotlow(low, ob_len, ob_len)`.
- On confirmed bar closes (`barstate.isconfirmed`):
  - **Bullish OB:** Fires when `close` breaks above the latest unspent pivot high (`lastPH`). It looks back (up to 900 bars) to the candle with the lowest `low` between the pivot bar and the breakout bar.
  - **Bearish OB:** Fires when `close` breaks below the latest unspent pivot low (`lastPL`). It looks back to the candle with the highest `high` between the pivot bar and the breakout bar.
- **Volume & Buy/Sell Split:** Sums `volume` across all candles from the OB origin candle up to the breakout candle. Any candle in that sequence with `close >= open` contributes its volume to **Buy Vol**, and the rest to **Sell Vol**. It displays `BUY ZONE` or `SELL ZONE`, total formatted volume (`K` / `M` / `B`), and `Buy X% / Sell Y%`, along with horizontal Buy/Sell activity bars inside the zone.
- **Mitigation:** Evaluated on confirmed bar closes (`close`). Once mitigated, the OB is automatically removed from the chart.

**Settings:**
| Setting | Default | Description |
| :--- | :--- | :--- |
| **Show Order Blocks** | `true` | Toggles OB boxes, mid-lines, volume bars, and labels. |
| **Count** | `5` (`1–20`) | Max active Bullish OBs and max active Bearish OBs shown at once (oldest is removed when exceeded). |
| **Mitigation** | `Absolute` | `Absolute`: deletes Bullish OB when `close < bottom`, Bearish OB when `close > top`. `Middle`: deletes when `close` crosses the 50% midpoint. |
| **Positioning** | `Full` | Defines vertical thickness of the OB box: `Full` (entire candle `high`–`low`), `Middle` (half candle from the extreme), `Accurate` (capped at `1 × ATR(14)`), `Precise` (capped at `0.5 × ATR(14)` and candle body). |
| **Bullish OB / Bearish OB** | Green / Red | Box background and border colors. |
| **Show Mid-Line** | `true` | Draws a dashed 50% equilibrium line inside each OB. |
| **Show Volume Metric** | `true` | Shows total sequence volume next to `BUY ZONE` / `SELL ZONE`. |
| **Buy/Sell Activity Bars** | `true` | Draws proportional Buy (top half) and Sell (bottom half) volume bars inside the left side of the OB box. |
| **Hide Overlap / Overlap Method** | `true` / `Previous` | Prevents stacked boxes on the same side. `Previous` keeps the older OB and ignores the new overlapping one; `Recent` deletes the older overlapping OB(s) and keeps the new one. |
| **Structure Lookback** | `5` (min `2`) | Left/right bars required to confirm a swing pivot (`ob_len`). Higher values detect larger structure breaks; lower values detect more frequent, smaller OBs. |

---

### B. Fair Value Gaps (`FAIR VALUE GAPS (FVG)`)

**How it detects Gaps:**
Evaluated on confirmed bars (`barstate.isconfirmed`). Three gap modes are supported:
- **`FVG` (Fair Value Gap, 3-candle pattern):**
  - *Bullish:* `low` of candle 3 > `high` of candle 1, middle candle closes bullish (`close[1] > open[1]`) and `close[1] > high[2]`, and gap size `>= minGap`.
  - *Bearish:* `high` of candle 3 < `low` of candle 1, middle candle closes bearish (`close[1] < open[1]`) and `close[1] < low[2]`, and gap size `>= minGap`.
- **`VI` (Volume Imbalance, 2-candle body gap with overlapping wicks):**
  - Body of current candle gaps away from the prior candle's body (`min(o,c) > max(o[1],c[1])` for bullish; `max(o,c) < min(o[1],c[1])` for bearish) while wicks still overlap (`low <= high[1]` / `high >= low[1]`), and body gap `>= minGap`.
- **`OG` (Opening Gap, 2-candle true wick gap):**
  - Current candle's entire range gaps above/below the previous candle's wick (`low > high[1]` or `high < low[1]`), and gap size `>= minGap`.

**Mitigation:** Unlike Order Blocks (which use `close`), gaps are mitigated by **wick touches** (`low` for bullish gaps, `high` for bearish gaps) on confirmed bars.

**Settings:**
| Setting | Default | Description |
| :--- | :--- | :--- |
| **Show Gaps** | `true` | Toggles gap boxes on/off. |
| **Type** | `FVG` | Switches between `FVG`, `VI`, and `OG`. |
| **Show Last** | `5` (`1–30`) | Max active bullish and bearish gaps kept on chart. |
| **Extend Gaps** | `10` | Number of bars to extend unmitigated gap boxes to the right of the current bar. |
| **Mitigation** | `Middle` | `Touch`: removed as soon as price enters the gap (`low <= top` / `high >= bottom`). `Middle`: removed at 50% fill (Consequent Encroachment). `Full`: removed only when 100% filled. |
| **Min Gap Size (x ATR)** | `0.15` | Filters out gaps smaller than `0.15 × ta.atr(14)`. Set to `0` to show all gaps. |
| **Gap Timeframe** | `""` (blank) | Blank uses the chart timeframe. Setting a higher timeframe (e.g. `15`, `60`, `240`, `D`) detects gaps only on closed HTF bars (non-repainting). |
| **Bullish FVG / Bearish FVG** | Green / Red | Fill colors for active gap boxes. |

---

### C. Premium / Discount Zone (`PREMIUM / DISCOUNT ZONE`)

**How it works:**
On the live/last bar (`barstate.islast`), it calculates the rolling highest and lowest price over the last `Dealing Range Length` bars (`pd_len`, default `50`) and draws three zones extending to the right:
- **Premium Zone:** Top band (`Zone Thickness %` of the total range downward from the range high).
- **Equilibrium (50%):** Center band (`Equilibrium Thickness %` centered on `(High + Low) / 2`) plus an optional horizontal EQ line.
- **Discount Zone:** Bottom band (`Zone Thickness %` upward from the range low).
- **Distance %:** Shows `abs((eq - close) / close) * 100` on the Equilibrium label so you know how far current price is from 50%.

**Settings:**
| Setting | Default | Description |
| :--- | :--- | :--- |
| **Show P/D Zone** | `true` | Toggles the entire P/D dealing range. |
| **Dealing Range Length** | `50` | Number of lookback bars used to compute the high and low. |
| **Range Source** | `Wicks` | `Wicks` uses `high`/`low`; `Bodies` uses `open`/`close`. |
| **Extend Right (bars)** | `35` | How many bars past the current bar to project the boxes and EQ line. |
| **Zone Thickness %** | `5.0` | Height of the Premium and Discount bands as a % of the total range. |
| **Equilibrium Thickness %** | `5.0` | Total height of the Equilibrium band around 50% (`0` hides the band). |
| **Premium / Equilibrium / Discount** | All `true` | Toggle each band individually. |
| **Show Border** | `false` | Draws borders around the P/D/EQ boxes. |
| **Show Labels / Label Size / Show Distance %** | `true` / `small` / `true` | Controls `"Premium"`, `"Discount"`, and `"Equilibrium (X.X%)"` text labels. |
| **Show EQ Line / Line Style / Line Width** | `true` / `Dashed` / `1` | Controls the 50% horizontal line. |

---

## 3. Setting Up Alerts

The script defines four `alertcondition` triggers (all firing only on confirmed bars):
- `Bullish Order Block` (`"New Bullish Order Block"`)
- `Bearish Order Block` (`"New Bearish Order Block"`)
- `Bullish FVG` (`"New Bullish FVG"`)
- `Bearish FVG` (`"New Bearish FVG"`)

To create an alert:
1. Click **Alert** (clock icon) in TradingView.
2. Under **Condition**, select **VOB**, then choose one of the four conditions above.
3. Set **Trigger** to **Once Per Bar Close** so it aligns with `barstate.isconfirmed`.

---

## 4. Practical Trading Workflow

1. **Determine Bias & Location (P/D Zone):**
   - When price is below Equilibrium (near or inside the **Discount** band), prioritize **long** setups.
   - When price is above Equilibrium (near or inside the **Premium** band), prioritize **short** setups.
2. **Find High-Confluence Zones (OB + FVG Overlap):**
   - Look for an unmitigated **Bullish OB** overlapping or sitting just below an unmitigated **Bullish FVG** in Discount (or **Bearish OB** + **Bearish FVG** in Premium).
   - For tighter entries on volatile assets, switch OB **Positioning** from `Full` to `Accurate` or `Precise`.
3. **Check OB Volume Participation:**
   - Look at the OB label and activity bars: a Bullish OB with high total volume and a dominant **Buy %** shows stronger bullish participation during the structure break; a Bearish OB with dominant **Sell %** shows stronger bearish participation.
4. **Manage & Invalidate:**
   - If price closes through an OB's mitigation level (or wicks through an FVG's mitigation level), the box disappears automatically, signaling that the zone has been consumed.

---

## 5. Technical Caveats to Keep in Mind

- **Pivot Lag on OBs:** Because `ta.pivothigh` / `ta.pivotlow` require `ob_len` bars to the right to confirm a swing point, an Order Block only becomes eligible after that pivot confirms and price subsequently closes beyond it.
- **Volume Split Approximation:** Buy/Sell volume is estimated from bar direction (`close >= open`) across the origin-to-breakout candles rather than tick-by-tick intrabar delta, so it works on all charts with standard volume.
- **HTF Gap ATR Filter:** Even when **Gap Timeframe** (`fvg_tf`) is set to a higher timeframe, `Min Gap Size (x ATR)` still compares against `ta.atr(14)` on your **chart** timeframe. If you view e.g. 4H gaps on a 5m chart, consider lowering `Min Gap Size (x ATR)` or setting it to `0` so valid HTF gaps are not accidentally compared against a much smaller chart ATR (or vice versa).
