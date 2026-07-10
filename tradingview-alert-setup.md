# TradingView Webhook to MT5 — Step by Step

This guide takes a TradingView alert to a live MetaTrader 5 order in about five minutes, using the SignalForge bridge and the payloads in [`examples/`](./examples).

## Prerequisites

- A MetaTrader 5 terminal (demo is fine to test).
- A SignalForge account and your personal webhook token.

## 1. Get your webhook URL

Your webhook URL has the form:

```
https://api.signalforge-ai.com/wh/YOUR_TOKEN
```

The token is personal. Keep it private — anyone with the URL can send orders to your MT5.

## 2. Install the EA on MetaTrader 5

1. Copy the `.ex5` file into your MT5 `MQL5/Experts` folder.
2. Restart MetaTrader 5, then drag the EA onto any chart.
3. Open **Tools -> Options -> Expert Advisors** and add `https://api.signalforge-ai.com` to the allowed WebRequest URLs.
4. In the EA inputs, paste your token and enable **Algo Trading**.

A smiling face in the top-right of the chart means the EA is live and connected.

## 3. Create the alert in TradingView

1. Open a chart and add an indicator (or use one from [`pine/`](./pine)).
2. Click the **Alert** (clock) icon.
3. **Condition:** your indicator / the signal you want.
4. Switch to the **Setup** (webhook) tab:
   - **Webhook URL:** `https://api.signalforge-ai.com/wh/YOUR_TOKEN`
   - **Message:** paste a payload from [`examples/`](./examples), e.g.:
     ```json
     {"action":"buy","symbol":"EURUSD","lot":0.1,"sl":50,"tp":100}
     ```
5. Save.

The next time the condition is met, TradingView POSTs the JSON to your URL and MT5 opens the trade.

## 4. Test it

Trigger the alert manually (or wait for the next signal). Confirm the order appears in MT5 with the correct symbol, lot, SL and TP. Check the EA journal if nothing happens — the most common issues are:

- WebRequest URL not whitelisted (step 2.3).
- Algo Trading disabled.
- Token typo in the URL.
- Symbol mismatch between TradingView and your broker (the EA maps common variants automatically, e.g. `XAUUSD` -> `XAUUSD.m`).

## Going further

- **Run MT5 in the cloud** so alerts fire 24/5 without your PC on: [SFCloud](https://www.signalforge-ai.com/#pricing).
- **Protect a prop-firm account**: the Trader plan adds a Prop Firm Shield that watches your drawdown. See the [prop-firm bridge guide](https://www.signalforge-ai.com/tradingview-mt5-bridge-prop-firm).
- **Full docs**: [signalforge-ai.com/docs](https://www.signalforge-ai.com/docs).
