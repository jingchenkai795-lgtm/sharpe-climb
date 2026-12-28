# A quieter book: higher joint aversion, a heavier reference, dearer challenger trades

Based on head `aafda5b`. Three constant changes, all in the direction of trading less on weaker evidence:

- `strategy/joint-book.js`: `AVERSION` 38 -> 42 and `REFERENCE` 55 -> 65. The final mean-variance step shrinks the forecast-driven part of the book a little more and leans slightly harder on the reference book.
- `strategy/challenger.js`: `CM_BASE` 0.08 -> 0.16. Challenger trades must clear twice the cost multiple, so it trades less and only where the edge pays for the trade.

Evidence (tools/backtest.mjs, 32 public samples, paired against head): candidate Sharpe 6.85 vs head 6.70, delta +0.146 (SE 0.055, rho 0.9975), mean gross 0.527, turnover 0.94x the head's, delta at double costs +0.161. Both 16-path halves are positive (+0.100 / +0.194 by parity, +0.102 / +0.197 in order), leave-one-out delta stays in [+0.124, +0.175], and on log-price-reflected samples delta is +0.128. On fresh paths from a home-built generator in the family DESIGN.md describes (regime switching, market factor, fat tails, drifts, fair-value reversion, pair spread), across six prior variants the delta was positive in five (+0.119, +0.053, +0.179, -0.011, +0.040, +0.016 at 96 paths each) and the double-cost delta was positive in all six.
