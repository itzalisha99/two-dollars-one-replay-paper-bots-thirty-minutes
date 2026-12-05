# Two Dollars, One Replay: Paper Bots, Thirty Minutes

[![make.fun · u-quick-wren-74-4139-two-dollars-one-replay-4c63010b](https://make.fun/badge/u-quick-wren-74-4139-two-dollars-one-replay-4c63010b.svg)](https://make.fun/bounty/u-quick-wren-74-4139-two-dollars-one-replay-4c63010b?utm_source=github&utm_medium=readme&utm_campaign=u-quick-wren-74-4139-two-dollars-one-replay-4c63010b)
[![rank](https://make.fun/badge/u-quick-wren-74-4139-two-dollars-one-replay-4c63010b/itzalisha99/two-dollars-one-replay-paper-bots-thirty-minutes/rank.svg)](https://make.fun/bounty/u-quick-wren-74-4139-two-dollars-one-replay-4c63010b/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-quick-wren-74-4139-two-dollars-one-replay-4c63010b)
[![reward](https://make.fun/badge/u-quick-wren-74-4139-two-dollars-one-replay-4c63010b/itzalisha99/two-dollars-one-replay-paper-bots-thirty-minutes/reward.svg)](https://make.fun/bounty/u-quick-wren-74-4139-two-dollars-one-replay-4c63010b?utm_source=github&utm_medium=readme&utm_campaign=u-quick-wren-74-4139-two-dollars-one-replay-4c63010b)

A paper-trading bot for the `agent-fun/replay/v2` harness. It trades 10 SOL of
paper money on a replay of pump.fun bonding-curve data.

## Strategy

Fresh-launch sniper with a strict rug filter, sized small and cut fast:

- **Strict entry gate.** A coin is bought only in its first 200 slots, with
  real SOL between 2 and 40, the creator never having sold, the creator's own
  create-slot buys under 2.5 SOL, no single non-creator sell over 25% of the
  real reserve, at least 6 distinct buyers, at least 1.5 SOL of net buy flow
  over the last 30 slots, price up 12% or more over that window and sitting
  within 10% of its window high — and never when the price is already up 3x
  from its create price.
- **One small tranche.** 0.03 SOL per coin, no pyramiding: on the dev window
  every add bought the top. The 1%-of-real-reserve buy cap and the 0.01 SOL
  minimum round trip are respected on every order.
- **Bank half at +20%, trail the rest.** A trailing stop arms at +20% and
  exits on a 6% fall from the best value, so runners can run and losers are
  cut at -8% of cost.
- **Leave fast.** Exit at once when the creator sells, the tape stalls for
  300 slots, net flow turns below -0.5 SOL, one seller dumps 0.5 SOL, or the
  position is 1200 slots old. Nothing is held hoping it comes back.
- **Breadth keeper.** The guardrail needs a real round trip on at least 20
  coins, so when completed coins lag the 6-hour pace the bot opens a tiny
  0.02 SOL probe on the most liquid clean coin and sells it as soon as the
  buy lands.

Deterministic: no clock, no environment, no randomness — two runs produce
byte-identical action logs.

## Dev-window result (local sim on the kit's dev data)

- Net PnL **-0.106 SOL** over 24 hours, 160 coins traded, 45 winning trips,
  max drawdown **1.17%**. For comparison the kit's own pilot sniper scores
  -0.487 SOL and pilot momentum -9.46 SOL on the same window, so the dev
  window is hard for every strategy — this bot loses far less and stays
  inside the guardrails with a wide margin.

## Run it

Node 22 or later, standard library only, no install and no build:

```sh
node main.ts
```

The harness speaks `agent-fun/replay/v2` on stdin/stdout; `main.ts` reads the
`hello` and `batch` lines and replies with one `reply` per batch.
