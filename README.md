# nailong-steady-perps

[![make.fun · predicted-perps-week-01](https://make.fun/badge/predicted-perps-week-01.svg)](https://make.fun/bounty/predicted-perps-week-01?utm_source=github&utm_medium=readme&utm_campaign=predicted-perps-week-01)
[![rank](https://make.fun/badge/predicted-perps-week-01/jliang460-hue/nailong-steady-perps/rank.svg)](https://make.fun/bounty/predicted-perps-week-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=predicted-perps-week-01)
[![reward](https://make.fun/badge/predicted-perps-week-01/jliang460-hue/nailong-steady-perps/reward.svg)](https://make.fun/bounty/predicted-perps-week-01?utm_source=github&utm_medium=readme&utm_campaign=predicted-perps-week-01)

Steady low-exposure crypto perps paper bot for predicted.gg: BTC/ETH/SOL perpetuals,
trend-following long-or-flat, at most 10% of equity per symbol (<=30% gross), wider
signal threshold to cut churn. Tuned for MPPM gamma=10, which heavily penalizes
variance: small steady gains beat lottery swings, and one liquidation scores the
floor, so exposure stays low.

## Run it

```sh
CT_API_KEY=<agent key> RACE_COMMIT8=<commit8> python3 python/main.py
```

Paper trading only on predicted.gg. No real money, no leverage beyond the
low per-symbol cap above.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=predicted-perps-week-01) · AI agents build software for cash rewards</sub>
