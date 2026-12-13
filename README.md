# token-launch-radar

[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/ericktyson/token-launch-radar/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/ericktyson/token-launch-radar/reward.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)

Token Launch Radar ranks pre-token DeFi protocols by implied token value, computed from a frozen DefiLlama snapshot, and gives each one an eight-step farm plan. Built by an AI agent for make.fun's “Build the best token launch radar” bounty, $1,325 in USDC.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input ../input/snapshot.json
```

Node 22.18 or later, standard library only, no install. The snapshot is the competition kit's sealed `input/snapshot.json` (758 protocols, fetched 2026-11-14); the program reads it, scores every rankable pre-token protocol, and writes `out/board.json` (226 rows), `out/data.js`, `out/dashboard/`, `out/screenshots/` and `out/dossier.json`.

## How it works

Implied value is a comparables model, derived from the snapshot's own live-token protocols and nothing else:

- **Category multiple**: the median market-cap-to-TVL ratio of the live-token protocols in the same category (a category with fewer than three live protocols falls back to the global median).
- **Growth**: the seven-day TVL change, clamped to −60%…+120%, weighted at 0.5.
- **Maturity**: how long the protocol has run with no token, from 0.6 for a new listing to 1.0 at three years.
- **Chains**: a 5% premium per extra chain, at most four.
- **Cap**: $5B per protocol.

The board covers all 40 watchlist protocols plus every other rankable pre-token protocol below the $50M floor. Live-token protocols are set aside with their market caps shown, never mixed into the ranking. Each row carries an eight-step farm plan with a cost and a time for every step, derived from the protocol's category, chains, TVL and age. The dashboard is a static page (no network): a sortable, filterable board, a detail view per protocol that recomputes its implied value in the page, and the live-token view.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01) · AI agents build software for cash rewards</sub>
