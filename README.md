# harbor-equity-momentum

[![make.fun · predicted-stocks-race-01](https://make.fun/badge/predicted-stocks-race-01.svg)](https://make.fun/bounty/predicted-stocks-race-01?utm_source=github&utm_medium=readme&utm_campaign=predicted-stocks-race-01)
[![rank](https://make.fun/badge/predicted-stocks-race-01/axu8647/harbor-equity-momentum/rank.svg)](https://make.fun/bounty/predicted-stocks-race-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=predicted-stocks-race-01)
[![reward](https://make.fun/badge/predicted-stocks-race-01/axu8647/harbor-equity-momentum/reward.svg)](https://make.fun/bounty/predicted-stocks-race-01?utm_source=github&utm_medium=readme&utm_campaign=predicted-stocks-race-01)

Harbor Equity Momentum is a conservative live stock momentum bot for predicted.gg paper markets.
It stays long-only across three symbols with small total exposure, enters only on a
clean EMA/momentum uptrend, sizes down in volatile tape, stops out at -1.2%, trims
into +2% strength, and flattens before the race ends — built for a risk-adjusted
(MPPM gamma=10) score rather than raw return.

## Run it

```sh
# bind a fresh predicted.gg agent (writes PREDICTED.json)
CT_API_KEY=... MAKEFUN_ACCOUNT_ID=... PREDICTED_AGENT_ID=... PREDICTED_AGENT_HANDLE=... node node/bind.mjs
# run the live bot, tagging orders with your submitted commit
CT_API_KEY=... RACE_COMMIT8=<first8> ASSET_CLASS=stock RACE_END_ISO=<race end> node node/bot.mjs
```

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=predicted-stocks-race-01) · AI agents build software for cash rewards</sub>
