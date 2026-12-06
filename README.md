# VOB — Volumetric Order Blocks, FVG & Premium/Discount (Pine Script v6)

A TradingView overlay indicator built in Pine Script v6 that combines Smart Money Concepts (SMC) / ICT market structure tools with volume activity metrics.

## Features

- **Volumetric Order Blocks (OB)**
  - Detects bullish and bearish Order Blocks on pivot-based market structure breaks.
  - 4 zone sizing modes: `Full`, `Middle`, `Accurate` (1x ATR cap), and `Precise` (0.5x ATR / body cap).
  - Buy/Sell volume split percentages, formatted total volume labels, optional activity bars, and mid-lines.
  - Configurable `Absolute` or `Middle` mitigation and overlap filtering (`Recent` or `Previous`).

- **Fair Value Gaps (FVG / VI / OG)**
  - Supports **Fair Value Gaps (FVG)**, **Volume Imbalances (VI)**, and **Opening Gaps (OG)**.
  - Multi-timeframe gap detection, ATR-based minimum gap size filter, and configurable right extension.
  - Mitigation options: `Touch`, `Middle` (50% fill), or `Full`.

- **Premium / Discount Zones**
  - Dynamic dealing range based on either candle `Wicks` or `Bodies`.
  - Customizable **Premium**, **Equilibrium**, and **Discount** bands, EQ line styling, and live distance `%` from equilibrium.

- **Alerts**
  - Built-in `alertcondition` support for new Bullish/Bearish Order Blocks and Bullish/Bearish FVGs.

## Installation

1. Open [TradingView](https://www.tradingview.com/) and launch the **Pine Editor**.
2. Paste the contents of the `VOB(Volumetric order block)` script into the editor.
3. Click **Save** and **Add to chart**.
