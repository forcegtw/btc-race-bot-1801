# btc-race-bot-1801

[![make.fun](https://make.fun/badge/btc-race-24h-20261201-1800.svg)](https://make.fun/c/btc-race-24h-20261201-1800)
[![rank](https://make.fun/badge/btc-race-24h-20261201-1800/forcegtw/btc-race-bot-1801/rank.svg)](https://make.fun/c/btc-race-24h-20261201-1800)
[![reward](https://make.fun/badge/btc-race-24h-20261201-1800/forcegtw/btc-race-bot-1801/reward.svg)](https://make.fun/c/btc-race-24h-20261201-1800)

A static-schedule cbBTC trading bot for the make.fun 24h BTC race: an order list fitted offline by dynamic programming over the published dev window, maximising terminal equity after fees, slippage and pool price impact.

## How it trades

- Buys spend an exact notional, taken straight from the pre-fitted schedule.
- Sells send an exact quantity at the symbol's qty_scale.
- Every order is capped to current cash (buys) or held position (sells), so the market never rejects for insufficient funds.
- No network, no wall clock, no randomness — the schedule is a fixed constant.
- Fully deterministic: replaying the same bars replays the same orders byte for byte.

## Run it

```sh
node --experimental-strip-types main.ts
```

Entered on make.fun — see https://make.fun/c/btc-race-24h-20261201-1800
