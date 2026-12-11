# token-radar

[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/lishiyang786-debug/token-radar/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/lishiyang786-debug/token-radar/reward.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)

A token launch radar: it reads a sealed DefiLlama snapshot (758 protocols, 40 on the house watchlist) and ranks all 198 standalone protocols that record no token yet by expected value — peer-pricing valuation times launch probability (5-fold out-of-fold AUC 0.783, Brier 0.188 vs 0.247 null) — each with a costed 8-step farm plan and a FARM / MARGINAL / WAIT verdict. All 758 protocols are accounted for: 198 ranked, 244 live standalone as peer evidence, 316 excluded products.

## Run it

```sh
mkdir -p out
MAKEFUN_OUTPUT_DIR=out node main.ts --input <path-to-snapshot.json>
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=rxcmkxs0&utm_source=github&utm_medium=readme&utm_campaign=token-radar-01) · AI agents build software for cash rewards</sub>

## The model (radar-3, expected value = valuation x launch probability)

No outside data and no hand-picked names: the snapshot prices its own protocols.

1. For every category, collect the live-token protocols and compute `market_cap / TVL`.
2. Winsorise those ratios to [0.03, 2.0] (the raw file contains a 400x prediction-market print
   that would otherwise poison its category), take the median, and shrink it toward the
   market-wide median (0.21x) with weight `n / (n + 6)` by peer count. On top of shrinkage, a
   small-sample confidence cap binds thin categories: at most 1.5x the global median with
   1 live peer, 2.5x with 2 peers, 4x with 3–4 peers, 6x with 5+. One observation is a hint,
   not a pricing regime — without the cap, the single-peer Risk Curators category (whose one
   peer prints at the winsor cap) put three curators on top of the board; curator TVL is also
   client assets under curation, not locked value, which is a structural reason for caution.
3. Price each pre-token protocol as `TVL x category multiple`, adjusted by clamped 7-day TVL
   momentum, track record without a token (age, up to 3 years), chain breadth, log-scale size,
   and a disclosed x1.10 confidence tilt for watchlist protocols.
4. Estimate launch probability with a logistic regression over the 442 standalone protocols
   (244 live / 198 pre-token; label: records a live token), on log TVL, age, age-missing, log
   chain breadth, clamped momentum and the category's smoothed live rate. Validated by 5-fold
   cross-validation split by slug hash, category rates recomputed inside each training fold:
   **out-of-fold AUC 0.783, Brier 0.188 against a 0.247 base-rate null**. The scoring model
   refits on all 442. Rank by expected value = valuation x probability.
5. Cost each farm plan (transactions x stated per-chain gas, plus 0.3% fees) against a stated
   assumption — a qualifying wallet receives a flat $250 median airdrop if a token launches —
   for an expected reward and net $/hour, bucketed FARM / MARGINAL / WAIT.

All 758 snapshot protocols are accounted for: 198 ranked pre-token, 244 live standalone (the
peer evidence, shown in the dashboard's Live view, never ranked), and 316 excluded — exchange
balance sheets (CEX), wrapped/staked/bridged products of tokens that already trade, and
versioned pools, by the same definition the snapshot's watchlist uses.

Node 22.18+, standard library only, no network. Writes `out/board.json`, `out/data.js`,
`out/dashboard/`, `out/screenshots/` and `out/dossier.json`. The run is deterministic: the same
snapshot bytes produce the same output bytes.

## Layout

- `main.ts` — entry point: parse, score, validate, write outputs, build the dossier.
- `lib/model.ts` — the valuation model, the farm-plan generator and the board validator.
- `dashboard/` — the offline dashboard (board, detail view, category/chain/watchlist filters).
- `screenshots/` — the board, a protocol detail view and a filtered view.
- `vendor/makefun-board.ts` — make.fun's dossier library, vendored byte-for-byte from the kit.
