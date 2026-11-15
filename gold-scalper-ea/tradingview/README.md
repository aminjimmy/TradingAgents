# Claude Gold RSI2 on TradingView

Two Pine Script v6 files implement the same bot that was researched in `../backtest/` (the v1.15 preset, which Claude's self-retraining bot picked every year):

| File | What it is | Use it for |
|---|---|---|
| `claude_gold_strategy.pine` | **Strategy** with entries, exits, sizing and costs | Backtesting in TradingView's **Strategy Tester** |
| `claude_gold_indicator.pine` | **Indicator** with BUY / SELL / EXIT markers, stop and target lines, and **alerts** | Live use: phone, email or webhook alerts, then trade manually (e.g. through OANDA's panel in TradingView) |

**Rules (both files):**
- **Entry:** RSI(2) < 10 above EMA200 to buy, RSI(2) > 90 below EMA200 to sell, on the **1-hour** chart.
- **Daily trend:** must agree, using the previous completed day's close vs the daily EMA50.
- **Dollar filter:** the dollar must have fallen over 20 days for buys, or risen for sells. It uses `TVC:DXY` directly, or `OANDA:EURUSD` with "inverted" ticked.
- **Real-yield filter** (`FRED:DFII10`, off by default): real yields must have fallen over 20 days for buys, or risen for sells.
- **Exits:** stop $10 and target $30 from the fill, close when an hourly close crosses back over EMA5, close after 24 bars, flat on Friday from 14:00 New York.
- **No repainting:** all daily, dollar and yield data comes from the **previous completed day**.

## Install (both scripts)
1. Open TradingView → chart **OANDA:XAUUSD**, timeframe **1h**.
2. Open **Pine Editor** at the bottom → **New** → delete the template → paste the file's contents → **Save** → **Add to chart**.
3. If the editor shows an error, copy the red message and send it to Claude. The scripts couldn't be compiled where they were written, so a small fix may be needed.

## Backtest with the Strategy Tester
- Open **Strategy Tester** → **Overview** / **List of trades**.
- **Properties (gear icon):**
  - Initial capital: `100`
  - The script defaults to **5% risk per trade**, with commission of `$0.12` per oz per side to cover spread and slippage. TradingView doesn't simulate spread.
- **Quantity step:** the default of 0.01 oz matches a 0.001-lot MT5 symbol (0.1 oz). If your broker only allows 0.01 lot = 1 oz, set the step to `1`, or use "Fixed quantity" = 1.
- **History depth:** TradingView only loads a limited number of hourly bars (from about a year on free plans to several years on paid plans). Premium's **Deep Backtesting** reaches further back. Expect about **3 trades a week**, so a few months of data will show only a few dozen trades.
- **What to expect** (from the 2020–2026 research with raw-account costs): win rate about 55–66%, about +0.05–0.10R per trade, and profit factor about 1.2–1.3. Some years are flat or negative, and 2024 was slightly negative.

**Things to try** (the research tested these):

| Setting | Research result |
|---|---|
| Real-yield filter **on**, together with the dollar filter | **Best version:** same profit with ~half the trades and **half the drawdown**, profitable all 7 years |
| Dollar symbol `OANDA:EURUSD` with inverted ticked | ~ the same as DXY (what the MT5 EA uses) |
| RSI level 15 | more trades, lower quality |
| Stop $5–7 | much worse (gold's hourly swings hit it) |
| Timeframes below 1h | lost money after costs |

## Alerts (indicator version)
1. Add `claude_gold_indicator.pine` to an **OANDA:XAUUSD 1h** chart. Set "Account size" and "Risk %" in its settings, so the alert text includes a lot-size hint.
2. Click **Alert** (clock icon).
   - **Condition:** Claude Gold RSI2 [alerts] → **Any alert() function call**.
   - Set notifications: app push, email, or a webhook URL.
3. You'll get messages like: `Claude Gold: BUY XAUUSD ~4012.35 | SL 4002.35 | TP 4042.35 | size ~0.005 lot (5% of $100)`, and `Claude Gold: CLOSE XAUUSD position now (EMA5 exit)`.

**Automation:** TradingView alerts don't place trades by themselves. To automate, send the webhook to a bridge service, or keep using the MT5 EA / the OANDA practice bot in `../live/`. All three use the same rules.

*Historical results don't guarantee future results. Not financial advice.*
