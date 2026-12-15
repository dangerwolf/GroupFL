# rq3/ — seeded single-cell corpora, spectrum reference, transfer

Manuscript numbers (Table VI): GroupFL Top-1 EUSES1 0.841, EUSES2
0.885, EUSES3 0.918, INTEGER 0.939. Spectrum-based references consume
perfect output judgments, a separate information budget, and are
reported separately. Cross-corpus transfer: holding out INFO1 gives
Top-1 0.087; seeded-corpus transfer ranges 0.501-0.758.

- `seeded_corpora_per_seed.csv` — GroupFL and adapted methods,
  5 repetitions. EUSES1 adapted methods use the 688-workbook subset
  stated in the manuscript (`euses1_adapted_methods_subset688_per_seed.csv`).
- `spectrum_reference_perfect_judgments.csv` — Ochiai, Tarantula, and
  DStar under perfect judgments (deterministic).
- `cross_corpus_transfer.csv` — leave-one-corpus-out and pooled
  training.
