# features/ manifest

One 105-feature table per corpus in parquet format
(`*_features105.parquet`), one row per formula group. Columns, in order:

- `workbook` (string), `sheet` (string), `col` (int64),
  `start_row` (int64), `end_row` (int64, = start_row + length - 1),
  `length` (int64), `r1c1` (string, relative formula), `label` (int64,
  1 = faulty group);
- corpus-specific metadata carried over from `*_meta.csv`
  (`fpos`, `nfault_in_group`; INFO1: `nfault_prop`, `label_src`,
  `old_ridx`, `ridx`);
- the 105 feature columns (float64, NaNs preserved as in the source
  matrices), named by `catalog_code_name` in `feature_columns.csv`, in
  the same order as the original matrix columns.

Read with pandas/pyarrow, e.g.:

```python
import pandas as pd
df = pd.read_parquet("features/INFO1_features105.parquet")
```

Row counts: INFO1 2,970; SYNTH-DRAGFILL 25,074; EUSES1 117,505;
EUSES2 5,269; EUSES3 4,433; INTEGER 3,234 — identical to the
manuscript corpus table. Feature values were verified against the
source npz matrices by full comparison (maximum absolute difference
0.0, NaN positions identical) at conversion time;
`scripts/npz_to_parquet.py` reproduces the conversion.

- `*_meta.csv` — the row-aligned group metadata the parquet tables were
  built from (file, sheet, column, start row, length, R1C1 formula,
  faulty flag, plus the corpus-specific columns above).
- `npz-legacy/` — the original `*_features105.npz` matrices (X float64,
  y group labels, groups workbook id per row; INFO1 also stores names),
  kept for provenance; the parquet tables are the primary format.
- `feature_columns.csv` — column index, internal matrix name, catalog
  code name, feature name, family (8 families: aggregated cell metrics 24,
  formula structure 25, size and position 10, repetition 3, dependency
  graph 12, edit signature 12, value sequence 13, sibling comparison 6).
- `feature_catalog.md` — definition and computation of all 105 features.
- `INFO1_file_fold_map.json` — fixed grouped partition for INFO1.
  Other corpora: folds regenerated per seed in the evaluation scripts
  (grouped by base workbook); no standalone maps were saved.
