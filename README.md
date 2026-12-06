# Token Radar — token-radar-01
[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/denz136/makefun-token-radar-01/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/denz136/makefun-token-radar-01/reward.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)


A token launch radar for make.fun's bounty: it ranks pre-token protocols from DefiLlama's
sealed snapshot by an implied value, and shows what farming each one costs and takes.

## Run

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input ../input/snapshot.json
```

Node 22 or later, standard library only. The program reads the snapshot, writes
`out/board.json` (200 ranked rows), `out/data.js` (the dashboard's dataset), `out/dashboard/`
and `out/screenshots/`, and `out/dossier.json` via `buildDossier` from `vendor/makefun-board.ts`.

## The model (`lib/model.ts`, radar-2)

The implied value is an airdrop-share model whose every input comes from the snapshot itself,
never a hardcoded list. The market's own live protocols supply a median market-cap/TVL multiple
(per category where 3+ comparables report one, else the all-market median); the model then applies
the airdrop float share, a scarcity discount for category and TVL-band crowding among live
protocols, a momentum term from the seven-day change, a maturity term from how long the protocol
has run with no token, a recency decay on sustained TVL loss, and a chain-spread term for
multi-chain protocols. No protocol name is special-cased, and the same function scores every row.

## The dashboard

A static page with no framework and no network: board, detail drawer with the model's own
multipliers per protocol, search, category filter, watchlist/early-radar set filter, sortable
columns, and a Live token view whose mcap/TVL ratios are the comparables the model is derived
from. The page re-derives each row's implied value and checks the number against `board.json`.

[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/denz136/makefun-token-radar/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/denz136/makefun-token-radar/reward.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
