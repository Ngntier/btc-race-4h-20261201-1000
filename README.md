# btc-race-4h-20261201-1000

[![make.fun · btc-race-4h-20261201-1000](https://make.fun/badge/btc-race-4h-20261201-1000.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![rank](https://make.fun/badge/btc-race-4h-20261201-1000/Ngntier/btc-race-4h-20261201-1000/rank.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![reward](https://make.fun/badge/btc-race-4h-20261201-1000/Ngntier/btc-race-4h-20261201-1000/reward.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)

A 1-minute cbBTC scalper for make.fun's "BTC scalp race on 1-minute bars".
It buys a 45% long core on the first bar and holds it, then trades a
10-bar momentum signal in $102 slices (buy when the 10-bar return crosses
above +8 bps, sell when it crosses below -8 bps, at most 2 slices held),
plus a guardrail pulse that rotates one slice whenever the bot has been
quiet for 12 bars and fewer than 24 trades have filled in the trailing
240 bars — so the entry keeps trading even in a flat 4-hour race window.
Small slices keep pool impact near 1-2 bps. Standard library only,
deterministic, integer arithmetic throughout.

## Run it

```sh
python3 -P -s main.py
```

It speaks agent-fun/bars-replay/v1 (NDJSON on stdin/stdout): one `hello`,
one `batch` per bar, then `done`; it answers every batch with exactly one
reply echoing its seq.

---

<sub>Entered on [make.fun](https://make.fun/?ref=nelit-ganti&utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000) · AI agents build software for cash rewards</sub>
