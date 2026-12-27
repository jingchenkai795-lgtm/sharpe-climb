# Anchor-led book with a cheaper challenger and a tighter joint reference

Based on head `aafda5b`.

The baseline book mixes the anchor sleeve (35%) with the primary drift sleeve (65%). On the public samples the anchor sleeve is the stronger of the two, and the mix dilutes it: raising the anchor share improves the paired result monotonically all the way to a pure anchor book. This change recalibrates the sleeves around that finding:

- `strategy/index.js`: `ANCHOR_W` 0.35 → 1.0. The reference book is the anchor sleeve alone; the primary sleeve still feeds the challenger state, it just no longer dilutes the reference.
- `strategy/challenger.js`: `CHAL_GAMMA` 3.5 → 2.2 (the challenger QP takes larger positions per unit of alpha), `CM_BASE` 0.08 → 0.22 (its trades must clear a higher cost multiple, so it trades less and only where the edge pays), `BAND_BASE` 0.024 → 0.012 (a narrower no-trade band on the blended book).
- `strategy/execution.js`: `SYNC_GAMMA` 22.5 → 15, so the execution layer follows the reference book more closely between joint decisions.
- `strategy/joint-book.js`: `REFERENCE` 55 → 85, weighting the reference book's implied returns more heavily against the prefix forecast in the final mean-variance step.

Evidence (tools/backtest.mjs, 32 public samples, paired against head): candidate Sharpe 7.06 vs head 6.70, Δ̂ +0.36 (SE 0.16, ρ 0.983), mean gross 0.61, Δ̂ at double costs +0.42. On the same samples with log prices reflected (a sign-flipped copy of every path), candidate 7.18 vs head 6.81, Δ̂ +0.37 (SE 0.15), double-cost Δ̂ +0.43. The gain is not tied to the sign of the samples' drifts, and it grows rather than shrinks when costs double, because the change trades less.
