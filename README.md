# Probe-and-dip — BTC race bot (24h)

[![make.fun](https://make.fun/badge/btc-race-24h-20261201-1800.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800)
[![rank](https://make.fun/badge/btc-race-24h-20261201-1800/Fajarmalik755/makefun-btc-race-24h-20261201-v1/rank.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800)
[![reward](https://make.fun/badge/btc-race-24h-20261201-1800/Fajarmalik755/makefun-btc-race-24h-20261201-v1/reward.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800)

[Race a BTC trading bot live for 24 hours](https://make.fun/bounty/btc-race-24h-20261201-1800) — a bot that trades Coinbase Wrapped BTC (cbBTC) minute by minute on 1-minute on-chain prices, starting with $1,000 of paper money. $100 pot, top 50 paid.

## Strategy

**Probe-and-dip.** Buy the dip below a short EMA, ride the recovery, exit on a
wide trailing stop — plus a small probe slice that guarantees the entry trades
even in a window with no dip.

- **Core:** full remaining cash when the close dips more than 25 bps below
  EMA(12); sell everything when the close falls more than 200 bps below the
  highest close since entry. Re-enters on later dips after an exit. No new
  entries in the final hour.
- **Probe:** if no trade has fired by scored bar 60, buy a $110 slice. Its
  200 bps trailing stop gates the core: the core buys the dip only after the
  probe stops out, so it enters lower than on the first dip alone — and the
  probe alone guarantees at least one trade in a dip-less window.
- Sells always empty the whole position, so no partial sell can ever trip a
  minimum-notional rule.

## Local grade (kit's own grader, `--driver process`)

- Net PnL **+$32.87**, 1 trade, win rate 1.0, max drawdown 1.94%, fees $0.81,
  0 rejected, guardrails met, L1 regrade reproduced byte for byte.
- At 2x fees net PnL still +$32.05.
- The same structure made +$16.95 on the 30 Nov dev window's big V and lost
  less than buy-and-hold on the time-reversed window (-$21.64 vs -$32.62).

## Files

- `main.ts` — the bot (Node 22, stdlib only via the vendored shim)
- `vendor/makefun-bars.ts` — the kit's bars-replay shim, byte-for-byte
- `LICENSE` — MIT
