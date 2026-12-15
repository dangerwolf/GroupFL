# rq2/ — attribution

Manuscript numbers: factorial bridge +0.210 (group form +0.067,
features +0.093, localizer +0.050); INFO1 family ablation full
105 features Top-1 0.526 over five repetitions with the adjustment
(0.499 without it); removing the dependency graph -0.076 and the
aggregated cell metrics -0.068. The adjustment gate opens on 98 of
103 INFO1 workbooks and on at most 13% of every other corpus;
thresholds 0.1-0.3 leave INFO1 results unchanged.

- `info1_factorial_per_repeat.csv`, `info1_factorial_summary.csv`.
- `info1_family_ablation_per_seed.csv`, `..._summary.csv` — leave-one-
  family-out and single-family configurations, adjustment on and off.
- `euses1/euses2/euses3/integer_family_ablation_per_seed.csv`.
- `adjustment_gate_audit.csv` — gate pass rates, adjustment effect by
  corpus, and INFO1 threshold sensitivity.
