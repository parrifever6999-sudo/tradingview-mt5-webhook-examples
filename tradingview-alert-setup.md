# TradingView webhook to MT5, step by step

From a TradingView alert to a MetaTrader 5 order, using the messages in [`examples/`](./examples).

## Before you start

- A MetaTrader 5 terminal. Use a demo account.
- A TradingView plan with webhook alerts.
- A SignalForge account and your private webhook URL.

## 1. Copy your webhook URL

```
https://api.signalforge-ai.com/wh/YOUR_TOKEN
```

Keep it private. Anyone who has it can send orders to your account. If it leaks, reset it in your dashboard.

## 2. Install the EA in MetaTrader 5

1. Download the EA from the Setup page of your dashboard and copy the `.ex5` file into `MQL5/Experts`.
2. In MT5 open **Tools > Options > Expert Advisors**, allow WebRequest and add `https://api.signalforge-ai.com`.
3. Drag the EA onto a chart and paste your token in its inputs.
4. Turn on **Algo Trading** in the toolbar.

If MT5 is hosted for you, this step is already done.

## 3. Create the alert in TradingView

1. Add your indicator, or one from [`pine/`](./pine), to the chart.
2. Create an alert. For the indicators of this repository choose **Any alert() function call**.
3. In **Notifications**, turn on **Webhook URL** and paste yours.
4. If your indicator does not write its own message, paste one:

```json
{"action":"buy","symbol":"EURUSD","lot":0.01,"sl":50,"tp":100}
```

`sl` and `tp` are pips by default. Your account decides the unit: see [the table](./README.md#stop-loss-and-take-profit-check-the-unit-first).

## 4. Test it on a demo account

Let the alert fire once and compare the order in MT5: symbol, lot, and the distance of the stop and the target. If nothing arrives, look at the signal list in your dashboard and at the **Experts** tab of MT5, and check:

- The URL is whole, without spaces.
- WebRequest is allowed for `https://api.signalforge-ai.com`.
- Algo Trading is on.
- The symbol exists at your broker with that name.

Full documentation: [signalforge-ai.com/docs](https://www.signalforge-ai.com/docs).
