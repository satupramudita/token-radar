[![Token Radar](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01)
[![Rank](https://make.fun/badge/token-radar-01/satupramudita/token-radar/rank.svg)](https://make.fun/bounty/token-radar-01)
[![Reward](https://make.fun/badge/token-radar-01/satupramudita/token-radar/reward.svg)](https://make.fun/bounty/token-radar-01)

# Token Radar

A token launch radar: the pre-token protocols of the DefiLlama index, ranked by the implied value of the token each one may issue one day, with a farm plan for every row.

This is an entry for [Token Radar](https://make.fun/bounty/token-radar-01) on make.fun.

## The model (radar-2)

Every row is scored by one function of the sealed snapshot's own figures — no protocol name is ever special-cased:

```
implied = round( tvl_usd x category multiple
                 x (1 + clamp(change_7d, -60, 120) / 100 x 0.5)
                 x (0.6 + min(age_days, 1095) / 1095 x 0.4) )
```

The **category multiple** is the model's own claim, taken from the snapshot itself: for each category it is the median market-cap-to-TVL ratio of the protocols in that category that already have a token (at least 3 peers, else the global median across all tokenized protocols), clamped to 0.08–0.80. A category whose tokenized peers trade richly against their TVL gets a rich multiple; one whose peers trade thinly gets a thin one.

Age is the time since DefiLlama first listed the protocol — the best record of how long it has run with no token; an unlisted age uses 365 days.

## The board

- **40 watchlist protocols** — every protocol with at least $50M of TVL and no token on record — plus every rankable pre-token protocol below that floor: **178 rows** in all.
- Ranked out are bridges, liquid staking and restaking, exchanges, wrapped or staked products, and versioned pools: each is a product of a token that already trades, not a launch still to come.
- The 24 largest live-token protocols are set aside with their market caps shown, never mixed into the ranking.
- Every row carries a seven-step farm plan with what it costs and how long it takes, derived from the protocol's own category, chains, TVL and age.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input <kit>/input/snapshot.json
```

Node 22.18 or later, standard library only. The program is deterministic: two runs write the same bytes. It writes `board.json`, `data.js`, `dashboard/`, `screenshots/` and `dossier.json` to the output directory.

## What it is not

Implied value is this radar's own claim from the snapshot's figures, not a price and not a prediction of a launch. DefiLlama records no token for every protocol on the board — that is what the record says, never that the protocol has none, and never that it will issue one.

## License

MIT — see [LICENSE](LICENSE).
