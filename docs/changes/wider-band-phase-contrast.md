# Wider execution band, stronger phase contrast, even anchor split

Four small, economically motivated recalibrations of the head, each chosen
because it helped on the public samples, on their mirror images, and on
time-shifted sub-paths, not on the samples alone:

- `strategy/execution.js`: `BAND` 1.4 -> 3.6. The reference book's no-trade
  band was narrower than the cost of the trades it let through; widening it
  cuts reference turnover where the expected gain does not pay the venue fee.
- `strategy/joint-book.js`: `AVERSION` 38 -> 40, `HOLD` 67 -> 60, `REFERENCE` 55 -> 66. Slightly stronger shrinkage
  of the joint book toward the held book, for the same cost reason.
- `strategy/drift-phases.js`: `WEAK` 0.65 -> 0.5, `STRONG` 1.35 -> 1.5.
  More contrast between the weak and strong drift phases: drift evidence is
  weighted less outside trending phases and more inside them.
- `strategy/index.js`: `ANCHOR_W` 0.35 -> 0.5. The anchor sleeve and the
  primary sleeve get equal weight in the baseline book.

Public-sample backtest (tools/backtest.mjs, 32 paths): candidate Sharpe
about 6.92 vs head 6.70 (delta about +0.22, path-cluster SE about 0.06),
mean gross about 0.53, turnover about 0.95x the head, delta at double
costs about +0.27, deterministic. Mirror-image samples: delta about +0.20.
Time-shifted sub-paths (168 scored hours): mostly positive, mean about
+0.05. All in-sample; the desk decides on fresh paths.
