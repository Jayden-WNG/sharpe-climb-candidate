# sharpe-climb candidate: wider band + phase contrast

Local submission package for the make.fun desk round
`desk-sharpe-climb-20261224` (campaign `sharpe-climb`), based on the public
head of https://github.com/makedotfun/sharpe-climb (commit aafda5b).

The strategy is plain JavaScript (Node, ES modules, no dependencies, no I/O):
`strategy/index.js` exports `createStrategy()` returning `{ onBar(hour) }`,
answering target weights for the eight symbols (each in [-1, 1], on the
1e-6 grid, gross at most 1), filled at the next hour's open. See the
campaign's DESIGN.md for the full contract.

## Change vs head (4 files)

- `strategy/execution.js`: `BAND` 1.4 -> 3.6 (wider no-trade band)
- `strategy/joint-book.js`: `AVERSION` 38 -> 40, `HOLD` 67 -> 60, `REFERENCE` 55 -> 66 (stronger shrinkage)
- `strategy/drift-phases.js`: `WEAK` 0.65 -> 0.5, `STRONG` 1.35 -> 1.5
  (more drift-phase contrast)
- `strategy/index.js`: `ANCHOR_W` 0.35 -> 0.5 (equal anchor/primary split)

Rationale and numbers: `docs/changes/wider-band-phase-contrast.md`.

## Backtest (in-sample, public samples)

Head Sharpe 6.70 -> candidate about 6.92 on the 32 public sample paths
(delta about +0.22, SE about 0.06, gross about 0.53, turnover about
0.95x head, double-cost delta about +0.27, deterministic). Mirror-image
and time-shifted variants of the samples were used as robustness checks
against overfitting; deltas stayed mostly positive.

`DESK.json` is the desk-round entry naming the campaign.
