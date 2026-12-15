# rq4/ — count model and inspection budget

Manuscript numbers: INFO1 deployment point budget F1 0.475, precision
0.46, recall 0.485 at 1.36 inspected groups per workbook; oracle-count
F1 0.545; count model vs mode constant 0.477 vs 0.454 (p = 0.100).

- `info1_delta_sweep.csv` — rounding-offset sweep for the count model.
- `info1_budget_per_seed.csv` — count model, mode constant, largest-gap
  heuristics, classifier threshold, and oracle count, with and without
  the top-rank adjustment.
- `budget_other_corpora_per_seed.csv` — the same estimators on
  SYNTH-DRAGFILL, EUSES2, EUSES3, and INTEGER.
