# rq1/ — effectiveness on INFO1 and SYNTH-DRAGFILL replication

Manuscript numbers: INFO1 Top-1 0.508 +/- 0.027 with the
composition-gated top-rank adjustment (0.485 without), Top-5 0.858,
EXAM 0.139, budget F1 0.473; adapted baselines Top-1 0.275-0.318;
SYNTH-DRAGFILL Top-1 0.820.

- `info1_headline_per_repeat.csv`, `info1_headline_summary.csv` —
  10 repetitions, with and without the adjustment.
- `info1_adapted_baselines_per_seed.csv`, `..._summary.csv` — O64 and
  ENM72 feature sets with random forest and DNN, adapted to ranking.
- `info1_percell_f1_by_protocol.csv` — per-cell F1 under random and
  workbook-grouped splits.
- `synth_dragfill_per_seed.csv`, `synth_construction_quantities.csv`.
- `info1_failure_analysis_by_stratum.csv` — single-cell, short-group,
  and long-group strata.
- `info1_fixed_partition_group_scores.csv` — per-group ranker scores
  and classifier probabilities on the fixed partition.
- `timing_per_file.csv` — per-workbook scoring and parsing times.
