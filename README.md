# TradingView to MT5: webhook alert examples for MetaTrader 5

Copy-paste alert messages and Pine Script v6 indicators that turn **TradingView alerts into MetaTrader 5 orders**. Every message in [`examples/`](./examples) has been run through the live parser of [SignalForge AI](https://www.signalforge-ai.com/), the TradingView to MT5 bridge that maintains this repository.

**Short answer:** TradingView cannot send orders to MT5 by itself. It can send a webhook when an alert fires. A bridge receives that webhook and places the order in your MT5 account.

```
Pine Script or indicator -> TradingView alert -> webhook (JSON) -> bridge -> MT5 order
```

- [What you need](#what-you-need)
- [Set it up in 4 steps](#set-it-up-in-4-steps)
- [Alert message format](#alert-message-format)
- [Stop loss and take profit: check the unit first](#stop-loss-and-take-profit-check-the-unit-first)
- [Pine Script indicators](#pine-script-indicators)
- [The alert fired but MT5 did not trade](#the-alert-fired-but-mt5-did-not-trade)
- [Questions](#questions)

## What you need

- A TradingView plan with webhook alerts.
- A MetaTrader 5 account. Use a demo first.
- A bridge. These examples use the SignalForge format: from $4.99 a month, [14-day trial without a card](https://www.signalforge-ai.com/free-trial).

## Set it up in 4 steps

1. Create your account and copy your webhook URL: `https://api.signalforge-ai.com/wh/YOUR_TOKEN`. Keep it private, because anyone who has it can send orders to your account.
2. Connect MT5: install the EA on your own terminal, or use a hosted one.
3. In TradingView, create the alert, open **Notifications**, turn on **Webhook URL** and paste yours.
4. Paste one of the messages below, with a small lot, and check the order on a demo account.

The long version, with the MT5 settings: [`tradingview-alert-setup.md`](./tradingview-alert-setup.md).

## Alert message format

| Field | Meaning | Example |
|---|---|---|
| `action` | `buy`, `sell`, `buy_limit`, `sell_limit`, `buy_stop`, `sell_stop`, `close`, `closeall` | `"buy"` |
| `symbol` | Symbol to trade | `"EURUSD"` |
| `lot` | Lot size | `0.1` |
| `sl`, `tp` | Stop loss and take profit, in the unit set on your account | `50` |
| `sl_pct`, `tp_pct` | The same as a percentage of the price | `0.5` |
| `price` | Entry price of a pending order | `1.0850` |
| `side` | With `close`: only longs (`buy`) or only shorts (`sell`) | `"buy"` |
| `percent` | With `close`: part of the position to close | `50` |

Buy with a stop and a target:

```json
{"action":"buy","symbol":"EURUSD","lot":0.1,"sl":50,"tp":100}
```

Buy limit:

```json
{"action":"buy_limit","symbol":"EURUSD","price":1.0850,"lot":0.1,"sl":50,"tp":100}
```

Close half of the position:

```json
{"action":"close","symbol":"EURUSD","percent":50}
```

Close everything:

```json
{"action":"closeall"}
```

Coming from PineConnector? The comma format is read too:

```
60123456789,buy,EURUSD,vol_lots=0.1,sl_pips=50,tp_pips=100
```

Check the [differences, command by command](https://www.signalforge-ai.com/docs#pineconnector) before you move a live strategy.

## Stop loss and take profit: check the unit first

`"sl": 50` is only a number. The SL/TP mode of your account decides what it means:

| Mode | `"sl": 50` on EURUSD means |
|---|---|
| Pips (default) | 50 pips from the entry (500 points) |
| Points | 50 points, which is 5 pips |
| Price | A stop at the price 50, so send the level instead, such as `1.0850` |

On symbols quoted with 0, 1, 2 or 4 decimals, such as most gold and index CFDs, one pip is one point. Send one small order on a demo account and look at the distance in MT5 before you go live.

> An earlier version of this page said that `sl` and `tp` are in points. That is only true if your account is in Points mode. The default is pips.

## Pine Script indicators

- [`pine/ema-crossover-webhook.pine`](./pine/ema-crossover-webhook.pine): two EMAs, with stop and target in the message.
- [`pine/supertrend-webhook.pine`](./pine/supertrend-webhook.pine): Supertrend flips, without a stop in the message.

Both use `alert()`, so create the alert with the condition **Any alert() function call** and leave the message box alone. They show how to build the message. They are not trading strategies.

If you write your own, join the JSON with `+`. `str.format()` treats `{` and `}` as placeholders.

## The alert fired but MT5 did not trade

| What you see | Usual cause |
|---|---|
| Error 4109, or no order at all | The Algo Trading button is off, or trading is not allowed for that EA |
| Error 10016, invalid stops | The stop is too close to the price for that symbol |
| Error 10018, market closed | The symbol is outside its trading hours |
| Symbol not found | Your broker uses another name: `XAUUSD`, `GOLD`, or a suffix |
| HTTP 400, Invalid JSON | A missing quote or comma, or curly quotes pasted from a document |

You can check a message before using it with the free [webhook tester](https://www.signalforge-ai.com/tools/tradingview-webhook-tester/) or build one with the [JSON generator](https://www.signalforge-ai.com/tools/webhook-json-generator/).

## Questions

**Can TradingView trade on MT5 directly?** No. It needs something in between that receives the alert and places the order.

**Does my computer have to stay on?** If MT5 runs on your computer, yes. If MT5 runs on a VPS or is hosted for you, no.

**Does it work with MT4?** SignalForge does not support MT4. It works with MT5, cTrader and TradeLocker.

**How fast is it?** The published median is 425 ms from receiving the alert to the broker confirming the order (69,622 signals, 30 days to 4 December 2026). [Method and data](https://www.signalforge-ai.com/benchmarks/).

**Full guide:** [How to connect TradingView to MT5](https://www.signalforge-ai.com/blog/connect-tradingview-to-mt5/).

## Risk

These files can place real orders. Automated trading can lose money. Test every message on a demo account first.

## License

MIT, see [`LICENSE`](./LICENSE). Maintained by SignalForge AI. Something missing or wrong? Open an issue.
