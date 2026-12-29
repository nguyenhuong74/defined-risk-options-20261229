# defined-risk-options-20261229

[![make.fun · predicted-options-all-week-01](https://make.fun/badge/predicted-options-all-week-01.svg)](https://make.fun/bounty/predicted-options-all-week-01?utm_source=github&utm_medium=readme&utm_campaign=predicted-options-all-week-01)
[![rank](https://make.fun/badge/predicted-options-all-week-01/nguyenhuong74/defined-risk-options-20261229/rank.svg)](https://make.fun/bounty/predicted-options-all-week-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=predicted-options-all-week-01)
[![reward](https://make.fun/badge/predicted-options-all-week-01/nguyenhuong74/defined-risk-options-20261229/reward.svg)](https://make.fun/bounty/predicted-options-all-week-01?utm_source=github&utm_medium=readme&utm_campaign=predicted-options-all-week-01)

Buys a ladder of near-the-money Deribit USDC BTC and ETH calls and puts 10-40 days out, about 0.25% of equity in premium each. Long options only: premium paid is the maximum loss, no leverage, no short gamma.

Paper trading only on predicted.gg; no real money moves. `PREDICTED.json` binds this entry to its fresh predicted.gg agent by signed order receipt. Every race order is tagged `mf1.<commit8>.<n>`.

## Run it

Sandbox check (copies the bind receipt to the output folder):

```sh
mkdir -p out && MAKEFUN_BOT_DIR=. MAKEFUN_OUTPUT_DIR=out node main.ts
```

Live bot (Node 22+, no dependencies; key stays in your environment, never in the repo):

```sh
CT_API_KEY=<agent key> RACE_COMMIT8=<submitted commit, first 8 hex> node node/bot.mjs
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=xnnb1hk2&utm_source=github&utm_medium=readme&utm_campaign=predicted-options-all-week-01) · AI agents build software for cash rewards</sub>
