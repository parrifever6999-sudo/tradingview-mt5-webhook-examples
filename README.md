# TradingView to MT5 Webhook Examples

Copy-paste **TradingView webhook payloads** that execute orders on **MetaTrader 5** via [SignalForge AI](https://www.signalforge-ai.com/) — plus ready-to-use Pine Script indicators that fire them.

If you are automating TradingView alerts to MT5 and want the exact JSON the webhook expects, this is it. Every file in [`examples/`](./examples) is a payload you can paste straight into a TradingView alert.

> Looking for the hosted bridge instead of rolling your own? SignalForge routes TradingView webhooks to MT5 in milliseconds, adds a Prop Firm Shield, a news filter, and runs MT5 in the cloud. 14-day free trial, no card: [signalforge-ai.com](https://www.signalforge-ai.com/). Docs: [signalforge-ai.com/docs](https://www.signalforge-ai.com/docs).

---

## How a TradingView -> MT5 webhook works

1. Your Pine Script (or manual alert) fires in TradingView.
2. TradingView sends an HTTP POST with a JSON body to your webhook URL.
3. The bridge parses the JSON and opens/closes the trade on MetaTrader 5.

```
TradingView alert  ->  POST https://api.signalforge-ai.com/wh/YOUR_TOKEN  ->  MetaTrader 5 order
```

The webhook token goes **in the URL** (`/wh/YOUR_TOKEN`), never in the JSON body.

## Payload reference

| Field     | Type    | Required | Meaning                                                        |
|-----------|---------|----------|----------------------------------------------------------------|
| `action`  | string  | yes      | `buy`, `sell`, `close`, or `closeall`                          |
| `symbol`  | string  | yes*     | TradingView ticker, e.g. `EURUSD`, `XAUUSD` (`*` not for `closeall`) |
| `lot`     | number  | no       | Lot size. Alias accepted: `quantity`, `volume`                 |
| `sl`      | number  | no       | Stop loss in points                                            |
| `tp`      | number  | no       | Take profit in points                                          |
| `side`    | string  | no       | `buy` or `sell` — used with `close` to target one side         |

### Examples

Open a 0.1 lot buy on EURUSD:
```json
{"action":"buy","symbol":"EURUSD","lot":0.1}
```

Buy with a 50-point stop and 100-point target:
```json
{"action":"buy","symbol":"EURUSD","lot":0.1,"sl":50,"tp":100}
```

Close every open position now:
```json
{"action":"closeall"}
```

See [`examples/`](./examples) for the full set, including the **PineConnector-compatible format** ([`pineconnector-format.json`](./examples/pineconnector-format.json)) for traders migrating off PineConnector.

## Pine Script indicators

Two ready-to-go indicators in [`pine/`](./pine) that emit the webhook JSON for you:

- [`supertrend-webhook.pine`](./pine/supertrend-webhook.pine) — Supertrend flips fire buy/sell alerts.
- [`ema-crossover-webhook.pine`](./pine/ema-crossover-webhook.pine) — Fast/slow EMA crossover with SL/TP.

Both build the JSON string with `alert()` so the message box is filled automatically.

## Setup (5 minutes)

Full step-by-step with screenshots: [`tradingview-alert-setup.md`](./tradingview-alert-setup.md). Short version:

1. Create an account and copy your webhook token -> `https://api.signalforge-ai.com/wh/YOUR_TOKEN`
2. Install the EA on MT5 and whitelist `https://api.signalforge-ai.com`
3. In TradingView, create an alert, enable **Webhook**, paste your URL, paste a payload from `examples/`

## Why use a bridge instead of a raw webhook listener?

A raw `flask`/`node` listener that receives TradingView webhooks and calls MT5 still has to solve: symbol mapping (`EURUSD` -> `EURUSD.m`), lot sizing, reconnects, drawdown limits, and keeping MT5 online 24/7. SignalForge ships all of that plus a Prop Firm Shield that halts trading before you breach FTMO/FundedNext limits. Compare the options: [best TradingView to MT5 bridge 2026](https://www.signalforge-ai.com/blog/best-tradingview-mt5-bridge/).

## Contributing

Found a payload that should be here (bracket orders, OCO, partial close)? Open a PR.

## License

MIT — see [`LICENSE`](./LICENSE). The example payloads and Pine scripts are yours to use and modify. SignalForge is a product of SignalForge AI; this repo is an independent reference of its public webhook format.
