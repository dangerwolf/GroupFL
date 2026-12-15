# Feature catalog: the 105 features of GroupFL

This catalog defines the 105 features by which GroupFL, the formula-group fault localizer presented in *Localizing Faulty Formula Groups in Spreadsheets*, describes a formula group. It extends Table I of the paper, which lists the eight feature families, with a definition and a computation for every feature.

A formula group is a maximal run of adjacent cells in a single column whose formulas agree in relative (R1C1) form. Every feature is a property of one group of one workbook and is computed from the workbook file alone: its formulas, the dependency structure they induce, and the values stored in the file.

All logarithms are natural logarithms. Features that are undefined for a group (for example a sibling comparison for a group in the first or last column) are left missing; the tree-based models used with these features handle missing values directly.

Cached values are the values stored in the workbook file by the application that last saved it; no recalculation is performed.

## Overview

| No. | Feature | Family | Code name |
|---:|---|---|---|
| 1 | Column (group mean) | Aggregated cell metrics | `CELL_COLUMN_mean` |
| 2 | Distance to the nearest formula cell in the column (group mean) | Aggregated cell metrics | `r_dcol_mean` |
| 3 | Distance to the nearest formula cell in the row (group mean) | Aggregated cell metrics | `r_drow_mean` |
| 4 | Incoming range references (group mean) | Aggregated cell metrics | `inc_area_mean` |
| 5 | Incoming direct references (group mean) | Aggregated cell metrics | `inc_cell_mean` |
| 6 | Incoming references, total (group mean) | Aggregated cell metrics | `inc_refs_sum_mean` |
| 7 | Incoming references from other worksheets (group mean) | Aggregated cell metrics | `inc_xws_sum_mean` |
| 8 | Row (group mean) | Aggregated cell metrics | `CELL_ROW_mean` |
| 9 | Standardized value deviation within the column (group mean) | Aggregated cell metrics | `r_stdc_mean` |
| 10 | Standardized value deviation within the row (group mean) | Aggregated cell metrics | `r_stdr_mean` |
| 11 | Successor cells (group mean) | Aggregated cell metrics | `succ_nn_mean` |
| 12 | Successor cells in other worksheets (group mean) | Aggregated cell metrics | `succ_xws_nn_mean` |
| 13 | Column (group maximum) | Aggregated cell metrics | `CELL_COLUMN_max` |
| 14 | Distance to the nearest formula cell in the column (group maximum) | Aggregated cell metrics | `r_dcol_max` |
| 15 | Distance to the nearest formula cell in the row (group maximum) | Aggregated cell metrics | `r_drow_max` |
| 16 | Incoming range references (group maximum) | Aggregated cell metrics | `inc_area_max` |
| 17 | Incoming direct references (group maximum) | Aggregated cell metrics | `inc_cell_max` |
| 18 | Incoming references, total (group maximum) | Aggregated cell metrics | `inc_refs_sum_max` |
| 19 | Incoming references from other worksheets (group maximum) | Aggregated cell metrics | `inc_xws_sum_max` |
| 20 | Row (group maximum) | Aggregated cell metrics | `CELL_ROW_max` |
| 21 | Standardized value deviation within the column (group maximum) | Aggregated cell metrics | `r_stdc_max` |
| 22 | Standardized value deviation within the row (group maximum) | Aggregated cell metrics | `r_stdr_max` |
| 23 | Successor cells (group maximum) | Aggregated cell metrics | `succ_nn_max` |
| 24 | Successor cells in other worksheets (group maximum) | Aggregated cell metrics | `succ_xws_nn_max` |
| 25 | Formula length | Formula structure | `f_len` |
| 26 | Additive operators | Formula structure | `f_pm` |
| 27 | Multiplicative operators | Formula structure | `f_md` |
| 28 | Comparison operator characters | Formula structure | `f_cmp` |
| 29 | Power operators | Formula structure | `f_pow` |
| 30 | Concatenation operators | Formula structure | `f_concat` |
| 31 | Function calls | Formula structure | `f_nfunc` |
| 32 | Distinct functions | Formula structure | `f_nfunc_distinct` |
| 33 | Maximum nesting depth | Formula structure | `f_depth` |
| 34 | Cell references | Formula structure | `f_nrefs` |
| 35 | Cross-worksheet references | Formula structure | `f_xsheet` |
| 36 | Absolute references | Formula structure | `f_nabs` |
| 37 | Numeric literals | Formula structure | `f_nlit` |
| 38 | Largest literal (log) | Formula structure | `f_maxlit_log` |
| 39 | Contains a conditional function | Formula structure | `f_has_if` |
| 40 | Contains a lookup function | Formula structure | `f_has_lookup` |
| 41 | Contains an aggregate function | Formula structure | `f_has_agg` |
| 42 | Referenced row component, minimum | Formula structure | `f_dr_min` |
| 43 | Referenced row component, maximum | Formula structure | `f_dr_max` |
| 44 | Referenced row component, mean | Formula structure | `f_dr_mean` |
| 45 | Referenced column component, minimum | Formula structure | `f_dc_min` |
| 46 | Referenced column component, maximum | Formula structure | `f_dc_max` |
| 47 | Distinct referenced column components | Formula structure | `f_dc_distinct` |
| 48 | References into the own row (share) | Formula structure | `f_same_row_share` |
| 49 | Ranges | Formula structure | `f_nranges` |
| 50 | Group length | Geometry | `g_len` |
| 51 | Group length (log) | Geometry | `g_len_log` |
| 52 | First row | Geometry | `g_r0` |
| 53 | First row, relative | Geometry | `g_r0_rel` |
| 54 | Column | Geometry | `g_col` |
| 55 | Gap to the previous group | Geometry | `g_gap_prev` |
| 56 | Gap to the next group | Geometry | `g_gap_next` |
| 57 | Groups in the column | Geometry | `g_nruns_col` |
| 58 | Length relative to the longest group in the column | Geometry | `g_len_rank_col` |
| 59 | Longest group in the column | Geometry | `g_is_longest_col` |
| 60 | Skeleton family size (log) | Repetition | `rep_family_log` |
| 61 | Worksheets spanned by the skeleton | Repetition | `rep_sheets` |
| 62 | Constants deviate from the family mode | Repetition | `rep_const_dev` |
| 63 | Successors per cell (mean) | Dependency graph | `g_succ_mean` |
| 64 | Successors per cell (maximum) | Dependency graph | `g_succ_max` |
| 65 | Precedents per cell (mean) | Dependency graph | `g_pred_mean` |
| 66 | Precedents per cell (maximum) | Dependency graph | `g_pred_max` |
| 67 | Cross-worksheet share of successors (mean) | Dependency graph | `g_succ_xsheet` |
| 68 | Cross-worksheet share of precedents (mean) | Dependency graph | `g_pred_xsheet` |
| 69 | Calculation chain depth (mean) | Dependency graph | `g_chain_mean` |
| 70 | Calculation chain depth (maximum) | Dependency graph | `g_chain_max` |
| 71 | Value dispersion in the column (log) | Dependency graph | `g_col_std_log` |
| 72 | Value dispersion in the first row (log) | Dependency graph | `g_row_std_log` |
| 73 | Formula cells in the worksheet (log) | Dependency graph | `g_sheet_formula_log` |
| 74 | Formula cells in the column (log) | Dependency graph | `g_col_formula_log` |
| 75 | Literal positions differing from the modal formula | Edit signature | `t1_lit_diff` |
| 76 | Offset positions differing from the modal formula | Edit signature | `t1_off_diff` |
| 77 | Largest literal deviation from the modal formula (log ratio) | Edit signature | `t1_lit_logratio` |
| 78 | Total offset displacement from the modal formula | Edit signature | `t1_off_disp` |
| 79 | Length ratio to the family modal length (log) | Edit signature | `t2_len_logratio` |
| 80 | Spread of group lengths in the family | Edit signature | `t2_len_std` |
| 81 | Empty precedents (share) | Edit signature | `t3_empty_share` |
| 82 | Text precedents (share) | Edit signature | `t3_text_share` |
| 83 | Numeric precedents (share) | Edit signature | `t3_num_share` |
| 84 | Formula precedents (share) | Edit signature | `t3_formula_share` |
| 85 | Empty precedents (count) | Edit signature | `t3_empty_n` |
| 86 | Scale consistency deviation | Edit signature | `t5_scale_dev` |
| 87 | Value mean | Value sequence | `B0_seq_mean` |
| 88 | Value standard deviation | Value sequence | `B1_seq_std` |
| 89 | Value minimum | Value sequence | `B2_seq_min` |
| 90 | Value maximum | Value sequence | `B3_seq_max` |
| 91 | First value, relative magnitude | Value sequence | `B4_first_rel` |
| 92 | Last value, relative magnitude | Value sequence | `B5_last_rel` |
| 93 | Mean absolute second difference (normalized) | Value sequence | `B6_mean_abs_d2` |
| 94 | Sign stability of first differences | Value sequence | `B7_diff_sign_stable` |
| 95 | Negative values (share) | Value sequence | `B8_neg_share` |
| 96 | Sign changes | Value sequence | `B9_sign_changes` |
| 97 | Linear trend fit | Value sequence | `B10_r2_lin` |
| 98 | Quadratic trend fit | Value sequence | `B11_r2_quad` |
| 99 | Standard deviation of first differences (normalized) | Value sequence | `B12_d1_std` |
| 100 | Left sibling column: correlation | Sibling comparison | `B13_left_corr` |
| 101 | Left sibling column: fit residual | Sibling comparison | `B14_left_lin` |
| 102 | Left sibling column: fit residual on cumulative sums | Sibling comparison | `B15_left_cum` |
| 103 | Right sibling column: correlation | Sibling comparison | `B16_right_corr` |
| 104 | Right sibling column: fit residual | Sibling comparison | `B17_right_lin` |
| 105 | Right sibling column: fit residual on cumulative sums | Sibling comparison | `B18_right_cum` |

## Aggregated cell metrics (24 features)

The first family aggregates established per-cell metrics over the group. The twelve base metrics are the first twelve metrics of the catalog of Koch et al. (2021), covering a cell's position, the dispersion of the cells it references, and its incoming and outgoing references. They are computed by our replication of the original measurement framework, which was validated cell by cell against the original implementation on three corpora. Each base metric is summarized over the group's cells by its arithmetic mean and by its maximum, giving 24 features.

| No. | Feature | Definition | Computation |
|---:|---|---|---|
| 1 | **Column (group mean)** (`CELL_COLUMN_mean`) | The column in which the group's cells lie. | The 1-based column number of a cell; constant within a group, so the mean and the maximum coincide. The feature is the group mean $\frac{1}{\lvert g\rvert} \sum_{c \in g} m(c)$, where $m(c)$ is the per-cell value and $g$ the group. |
| 2 | **Distance to the nearest formula cell in the column (group mean)** (`r_dcol_mean`) | Distance from a cell to the closest other formula cell in the same column of the same worksheet. | Minimum $\lvert \Delta row\rvert$ to any other formula cell in the same sheet and column, searched within a window of $\pm 25$ rows; 25 if no other formula cell exists within the window. The feature is the group mean $\frac{1}{\lvert g\rvert} \sum_{c \in g} m(c)$, where $m(c)$ is the per-cell value and $g$ the group. |
| 3 | **Distance to the nearest formula cell in the row (group mean)** (`r_drow_mean`) | Distance from a cell to the closest other formula cell in the same row of the same worksheet. | Minimum $\lvert \Delta col\rvert$ to any other formula cell in the same sheet and row, searched within a window of $\pm 10$ columns; 10 if none exists within the window. The feature is the group mean $\frac{1}{\lvert g\rvert} \sum_{c \in g} m(c)$, where $m(c)$ is the per-cell value and $g$ the group. |
| 4 | **Incoming range references (group mean)** (`inc_area_mean`) | The number of distinct source formula groups whose formulas refer to the cell through a range reference. | Cardinality of the set of source formula groups, a group being identified by (source sheet, canonical R1C1 formula), whose formula contains a range (area) reference covering the cell. Defined names are resolved to their target ranges and counted as range references. The feature is the group mean $\frac{1}{\lvert g\rvert} \sum_{c \in g} m(c)$, where $m(c)$ is the per-cell value and $g$ the group. |
| 5 | **Incoming direct references (group mean)** (`inc_cell_mean`) | The number of distinct source formula groups whose formulas refer to the cell by a direct single-cell reference. | As the previous metric, but only single-cell references (without a colon) contribute. The feature is the group mean $\frac{1}{\lvert g\rvert} \sum_{c \in g} m(c)$, where $m(c)$ is the per-cell value and $g$ the group. |
| 6 | **Incoming references, total (group mean)** (`inc_refs_sum_mean`) | The total number of incoming references to the cell, by range and directly. | inc_area + inc_cell for the cell; a source group that refers to the cell both by a range and directly is counted twice. The feature is the group mean $\frac{1}{\lvert g\rvert} \sum_{c \in g} m(c)$, where $m(c)$ is the per-cell value and $g$ the group. |
| 7 | **Incoming references from other worksheets (group mean)** (`inc_xws_sum_mean`) | The number of incoming references to the cell whose source groups lie on a different worksheet. | The number of inc_area source groups located on a different sheet than the cell, plus the same count for inc_cell source groups. The feature is the group mean $\frac{1}{\lvert g\rvert} \sum_{c \in g} m(c)$, where $m(c)$ is the per-cell value and $g$ the group. |
| 8 | **Row (group mean)** (`CELL_ROW_mean`) | The row in which a cell lies. | The 1-based row number of the cell. The feature is the group mean $\frac{1}{\lvert g\rvert} \sum_{c \in g} m(c)$, where $m(c)$ is the per-cell value and $g$ the group. |
| 9 | **Standardized value deviation within the column (group mean)** (`r_stdc_mean`) | How far the cell's value deviates from the values of its column, in units of the column's standard deviation. | $\frac{\lvert v - \bar{v}\rvert}{s}$, where $v$ is the cell's cached numeric value and $\bar{v}$ and $s$ are the mean and the sample standard deviation (ddof $= 1$) over all numeric cached values in the same sheet and column. A cell without a numeric value scores 0. The feature is the group mean $\frac{1}{\lvert g\rvert} \sum_{c \in g} m(c)$, where $m(c)$ is the per-cell value and $g$ the group. |
| 10 | **Standardized value deviation within the row (group mean)** (`r_stdr_mean`) | How far the cell's value deviates from the values of its row, in units of the row's standard deviation. | As the previous metric, with the population taken over the cell's sheet and row. The feature is the group mean $\frac{1}{\lvert g\rvert} \sum_{c \in g} m(c)$, where $m(c)$ is the per-cell value and $g$ the group. |
| 11 | **Successor cells (group mean)** (`succ_nn_mean`) | The number of distinct cells whose formulas refer to the cell. | Number of distinct source cells, on any sheet, whose formula references the cell, counting both direct references and range references (every cell of a referenced range counts the referring cell as a successor source). Defined names are not resolved for this metric. The feature is the group mean $\frac{1}{\lvert g\rvert} \sum_{c \in g} m(c)$, where $m(c)$ is the per-cell value and $g$ the group. |
| 12 | **Successor cells in other worksheets (group mean)** (`succ_xws_nn_mean`) | The number of successor cells that lie on a different worksheet than the cell. | The subset of the successor cells of the previous metric whose sheet differs from the cell's sheet. The feature is the group mean $\frac{1}{\lvert g\rvert} \sum_{c \in g} m(c)$, where $m(c)$ is the per-cell value and $g$ the group. |
| 13 | **Column (group maximum)** (`CELL_COLUMN_max`) | The column in which the group's cells lie. | The 1-based column number of a cell; constant within a group, so the mean and the maximum coincide. The feature is the group maximum $\max_{c \in g} m(c)$, where $m(c)$ is the per-cell value and $g$ the group. |
| 14 | **Distance to the nearest formula cell in the column (group maximum)** (`r_dcol_max`) | Distance from a cell to the closest other formula cell in the same column of the same worksheet. | Minimum $\lvert \Delta row\rvert$ to any other formula cell in the same sheet and column, searched within a window of $\pm 25$ rows; 25 if no other formula cell exists within the window. The feature is the group maximum $\max_{c \in g} m(c)$, where $m(c)$ is the per-cell value and $g$ the group. |
| 15 | **Distance to the nearest formula cell in the row (group maximum)** (`r_drow_max`) | Distance from a cell to the closest other formula cell in the same row of the same worksheet. | Minimum $\lvert \Delta col\rvert$ to any other formula cell in the same sheet and row, searched within a window of $\pm 10$ columns; 10 if none exists within the window. The feature is the group maximum $\max_{c \in g} m(c)$, where $m(c)$ is the per-cell value and $g$ the group. |
| 16 | **Incoming range references (group maximum)** (`inc_area_max`) | The number of distinct source formula groups whose formulas refer to the cell through a range reference. | Cardinality of the set of source formula groups, a group being identified by (source sheet, canonical R1C1 formula), whose formula contains a range (area) reference covering the cell. Defined names are resolved to their target ranges and counted as range references. The feature is the group maximum $\max_{c \in g} m(c)$, where $m(c)$ is the per-cell value and $g$ the group. |
| 17 | **Incoming direct references (group maximum)** (`inc_cell_max`) | The number of distinct source formula groups whose formulas refer to the cell by a direct single-cell reference. | As the previous metric, but only single-cell references (without a colon) contribute. The feature is the group maximum $\max_{c \in g} m(c)$, where $m(c)$ is the per-cell value and $g$ the group. |
| 18 | **Incoming references, total (group maximum)** (`inc_refs_sum_max`) | The total number of incoming references to the cell, by range and directly. | inc_area + inc_cell for the cell; a source group that refers to the cell both by a range and directly is counted twice. The feature is the group maximum $\max_{c \in g} m(c)$, where $m(c)$ is the per-cell value and $g$ the group. |
| 19 | **Incoming references from other worksheets (group maximum)** (`inc_xws_sum_max`) | The number of incoming references to the cell whose source groups lie on a different worksheet. | The number of inc_area source groups located on a different sheet than the cell, plus the same count for inc_cell source groups. The feature is the group maximum $\max_{c \in g} m(c)$, where $m(c)$ is the per-cell value and $g$ the group. |
| 20 | **Row (group maximum)** (`CELL_ROW_max`) | The row in which a cell lies. | The 1-based row number of the cell. The feature is the group maximum $\max_{c \in g} m(c)$, where $m(c)$ is the per-cell value and $g$ the group. |
| 21 | **Standardized value deviation within the column (group maximum)** (`r_stdc_max`) | How far the cell's value deviates from the values of its column, in units of the column's standard deviation. | $\frac{\lvert v - \bar{v}\rvert}{s}$, where $v$ is the cell's cached numeric value and $\bar{v}$ and $s$ are the mean and the sample standard deviation (ddof $= 1$) over all numeric cached values in the same sheet and column. A cell without a numeric value scores 0. The feature is the group maximum $\max_{c \in g} m(c)$, where $m(c)$ is the per-cell value and $g$ the group. |
| 22 | **Standardized value deviation within the row (group maximum)** (`r_stdr_max`) | How far the cell's value deviates from the values of its row, in units of the row's standard deviation. | As the previous metric, with the population taken over the cell's sheet and row. The feature is the group maximum $\max_{c \in g} m(c)$, where $m(c)$ is the per-cell value and $g$ the group. |
| 23 | **Successor cells (group maximum)** (`succ_nn_max`) | The number of distinct cells whose formulas refer to the cell. | Number of distinct source cells, on any sheet, whose formula references the cell, counting both direct references and range references (every cell of a referenced range counts the referring cell as a successor source). Defined names are not resolved for this metric. The feature is the group maximum $\max_{c \in g} m(c)$, where $m(c)$ is the per-cell value and $g$ the group. |
| 24 | **Successor cells in other worksheets (group maximum)** (`succ_xws_nn_max`) | The number of successor cells that lie on a different worksheet than the cell. | The subset of the successor cells of the previous metric whose sheet differs from the cell's sheet. The feature is the group maximum $\max_{c \in g} m(c)$, where $m(c)$ is the per-cell value and $g$ the group. |

## Formula structure (25 features)

The 25 features of this family describe the formula the group shares. Because every cell of a group carries the same formula in relative (R1C1) form, the features are computed once, on the formula of the group's first cell. Operator and literal counts are taken on the formula text after string literals and quoted sheet prefixes have been blanked.

| No. | Feature | Definition | Computation |
|---:|---|---|---|
| 25 | **Formula length** (`f_len`) | The length of the group's shared formula. | Character count of the formula in relative (R1C1) form, in upper case, including the leading '='. |
| 26 | **Additive operators** (`f_pm`) | The number of addition and subtraction operators in the formula. | Count of '+' characters plus count of '−' characters in the formula text, after blanking string literals and quoted sheet prefixes. |
| 27 | **Multiplicative operators** (`f_md`) | The number of multiplication and division operators in the formula. | Count of '*' plus count of '/' in the same cleaned formula text. |
| 28 | **Comparison operator characters** (`f_cmp`) | The number of comparison characters in the formula. | Count of '<' plus '>' plus '=' characters in the same cleaned formula text. As computed, the count includes the formula's leading '=' sign, so every formula scores at least 1. |
| 29 | **Power operators** (`f_pow`) | The number of exponentiation operators in the formula. | Count of '^' in the cleaned formula text. |
| 30 | **Concatenation operators** (`f_concat`) | The number of text concatenation operators in the formula. | Count of '&' in the cleaned formula text. |
| 31 | **Function calls** (`f_nfunc`) | The number of function calls in the formula. | Number of matches of the pattern NAME( in the R1C1 formula string, where NAME consists of letters, digits, and dots and starts with a letter. |
| 32 | **Distinct functions** (`f_nfunc_distinct`) | The number of different functions the formula uses. | Cardinality of the set of function names counted by the previous feature. |
| 33 | **Maximum nesting depth** (`f_depth`) | The deepest parenthesis nesting in the formula. | Maximum running depth of '(' minus ')' over the R1C1 formula string. |
| 34 | **Cell references** (`f_nrefs`) | The number of cell references in the formula. | Number of references found while converting the formula to R1C1 form; each endpoint of a range counts separately, so a range contributes 2. |
| 35 | **Cross-worksheet references** (`f_xsheet`) | The number of references that point to a different worksheet. | Number of the formula's references that carry an explicit sheet prefix. |
| 36 | **Absolute references** (`f_nabs`) | The number of references anchored with a '\$' sign. | Number of the formula's references with a '\$' anchor on the row, on the column, or on both. |
| 37 | **Numeric literals** (`f_nlit`) | The number of numeric constants written in the formula. | Count of numeric tokens in the formula text after all references have been blanked. |
| 38 | **Largest literal (log)** (`f_maxlit_log`) | The magnitude of the largest numeric literal in the formula, on a log scale. | $\ln(1 + \max_j \lvert \ell_j\rvert)$ over the literals $\ell_j$ counted by the previous feature; 0 if the formula has no numeric literal. |
| 39 | **Contains a conditional function** (`f_has_if`) | Whether the formula calls the IF function. | 1 if the substring 'IF(' occurs in the R1C1 formula string, else 0. |
| 40 | **Contains a lookup function** (`f_has_lookup`) | Whether the formula uses a lookup or reference function. | 1 if any function counted above is VLOOKUP, HLOOKUP, INDEX, or MATCH, else 0. |
| 41 | **Contains an aggregate function** (`f_has_agg`) | Whether the formula uses an aggregate function. | 1 if any function counted above is SUM, AVERAGE, COUNT, SUMIF, or COUNTIF, else 0. |
| 42 | **Referenced row component, minimum** (`f_dr_min`) | The smallest row component among the formula's references. | For each reference, its row component is $\Delta r =$ (referenced row $-$ own row) for a relative row reference and the absolute row number itself for a '\$'-anchored row reference; the feature is $\min \Delta r$ over all references, and 0 if the formula has no reference. |
| 43 | **Referenced row component, maximum** (`f_dr_max`) | The largest row component among the formula's references. | As the previous feature, taking $\max \Delta r$. |
| 44 | **Referenced row component, mean** (`f_dr_mean`) | The average row component of the formula's references. | As the previous features, taking the arithmetic mean of $\Delta r$ over all references. |
| 45 | **Referenced column component, minimum** (`f_dc_min`) | The smallest column component among the formula's references. | For each reference, its column component is $\Delta c =$ (referenced column $-$ own column) for a relative column reference and the absolute column number itself for a '\$'-anchored column reference; the feature is $\min \Delta c$ over all references, and 0 if the formula has no reference. |
| 46 | **Referenced column component, maximum** (`f_dc_max`) | The largest column component among the formula's references. | As the previous feature, taking $\max \Delta c$. |
| 47 | **Distinct referenced column components** (`f_dc_distinct`) | The number of different column components among the formula's references. | Cardinality of the set of column components $\Delta c$ defined above; 0 if the formula has no reference. |
| 48 | **References into the own row (share)** (`f_same_row_share`) | The share of the formula's references that point into the same row as the formula cell. | Fraction of the formula's references whose row component satisfies $\Delta r = 0$; 0 if the formula has no reference. |
| 49 | **Ranges** (`f_nranges`) | The number of range references in the formula. | Count of ':' characters in the R1C1 formula string. |

## Geometry (10 features)

The 10 features of this family describe the group as an object inside its column: its length, its position, and its spacing to the neighboring groups of the same column.

| No. | Feature | Definition | Computation |
|---:|---|---|---|
| 50 | **Group length** (`g_len`) | The number of cells in the group. | $L =$ last row of the group $-$ first row $+\,1$. |
| 51 | **Group length (log)** (`g_len_log`) | The group length on a log scale. | $\ln(1 + L)$, where $L$ is the group length. |
| 52 | **First row** (`g_r0`) | The row at which the group starts. | Row index of the group's first cell. |
| 53 | **First row, relative** (`g_r0_rel`) | The position of the group's start within the formula-bearing part of its worksheet. | $\frac{r_0}{R}$, where $r_0$ is the group's first row and $R$ the largest row index that contains a formula in the same sheet (floored at 1). |
| 54 | **Column** (`g_col`) | The column in which the group lies. | The 1-based column number of the group. |
| 55 | **Gap to the previous group** (`g_gap_prev`) | The number of rows between the group and the preceding formula group in the same column. | $r_0 - r_{prev} - 1$, where $r_{prev}$ is the last row of the previous group in the same sheet and column; $-1$ if the group is the first in its column. |
| 56 | **Gap to the next group** (`g_gap_next`) | The number of rows between the group and the following formula group in the same column. | $r_{next} - r_{last} - 1$, where $r_{next}$ is the first row of the next group in the same sheet and column and $r_{last}$ the last row of this group; $-1$ if the group is the last in its column. |
| 57 | **Groups in the column** (`g_nruns_col`) | The number of formula groups in the group's column. | Total number of formula groups in the same sheet and column. |
| 58 | **Length relative to the longest group in the column** (`g_len_rank_col`) | How long the group is compared with the longest group of its column. | $\frac{L}{L_{max}}$, where $L_{max}$ is the maximum group length in the same sheet and column; a ratio in $(0, 1]$. |
| 59 | **Longest group in the column** (`g_is_longest_col`) | Whether the group is among the longest groups of its column. | 1 if $L = L_{max}$ in the same sheet and column, else 0. |

## Repetition (3 features)

The 3 features of this family place the group inside the family of formula cells of the same workbook that share its formula skeleton, where the skeleton of a formula is its R1C1 form with every number replaced by '#'.

| No. | Feature | Definition | Computation |
|---:|---|---|---|
| 60 | **Skeleton family size (log)** (`rep_family_log`) | The size, on a log scale, of the family of formula cells in the workbook that share the group's formula skeleton. | $\ln(1 + N)$, where $N$ is the number of formula cells in the same file whose skeleton equals the group's skeleton; the skeleton of a formula is its R1C1 form with every number replaced by '#'. |
| 61 | **Worksheets spanned by the skeleton** (`rep_sheets`) | The number of worksheets of the workbook in which the group's skeleton occurs. | Cardinality of the set of sheets containing at least one formula cell with the group's skeleton. |
| 62 | **Constants deviate from the family mode** (`rep_const_dev`) | Whether the group's numeric constants differ from the most common constants of its skeleton family. | 1 if the tuple of numbers in the group's formula differs from the modal such tuple over all cells of the skeleton family, else 0. |

## Dependency graph (12 features)

The 12 features of this family describe the group's position in the workbook's dependency graph: how many cells its cells consume and feed, how deep the calculation chains through them run, and the dispersion of the values along their row and column.

| No. | Feature | Definition | Computation |
|---:|---|---|---|
| 63 | **Successors per cell (mean)** (`g_succ_mean`) | The average number of successor cells of the group's cells. | For each cell $c$ of the group, let $succ(c)$ be the number of distinct cells whose formulas reference $c$; the feature is $\frac{1}{\lvert g\rvert} \sum_{c \in g} succ(c)$. |
| 64 | **Successors per cell (maximum)** (`g_succ_max`) | The largest number of successor cells of any cell of the group. | As the previous feature, taking $\max_{c \in g} succ(c)$. |
| 65 | **Precedents per cell (mean)** (`g_pred_mean`) | The average number of precedent cells of the group's cells. | For each cell $c$ of the group, let $pred(c)$ be the number of distinct cells its formula references, with ranges expanded cell by cell (a range covering more than 2000 cells contributes only its first corner); the feature is $\frac{1}{\lvert g\rvert} \sum_{c \in g} pred(c)$. |
| 66 | **Precedents per cell (maximum)** (`g_pred_max`) | The largest number of precedent cells of any cell of the group. | As the previous feature, taking $\max_{c \in g} pred(c)$. |
| 67 | **Cross-worksheet share of successors (mean)** (`g_succ_xsheet`) | How strongly the group's cells feed other worksheets, as a share of their successors. | For each cell of the group, the fraction of its successors that lie on a different sheet (0 if it has none); arithmetic mean over the group's cells. |
| 68 | **Cross-worksheet share of precedents (mean)** (`g_pred_xsheet`) | How strongly the group's cells draw on other worksheets, as a share of their precedents. | For each cell of the group, the fraction of its precedents that lie on a different sheet (0 if it has none); arithmetic mean over the group's cells. |
| 69 | **Calculation chain depth (mean)** (`g_chain_mean`) | The average depth of the group's cells in the workbook's calculation chains. | The depth of a cell is $d(c) = 1 + \max_{p \in P(c)} d(p)$ over its formula-cell precedents $P(c)$, and $d(c) = 1$ if $P(c)$ is empty; the feature is the arithmetic mean of $d(c)$ over the group's cells. |
| 70 | **Calculation chain depth (maximum)** (`g_chain_max`) | The largest chain depth of any cell of the group. | As the previous feature, taking $\max_{c \in g} d(c)$. |
| 71 | **Value dispersion in the column (log)** (`g_col_std_log`) | The dispersion of the numeric values in the group's column, on a log scale. | $\ln(1 + \sigma)$, where $\sigma$ is the population standard deviation of all cached numeric values in the group's sheet and column; $\sigma = 0$ if the column holds at most one numeric value. |
| 72 | **Value dispersion in the first row (log)** (`g_row_std_log`) | The dispersion of the numeric values in the row at which the group starts, on a log scale. | $\ln(1 + \sigma)$, where $\sigma$ is the population standard deviation of all cached numeric values in the sheet row of the group's first row; $\sigma = 0$ under the same at-most-one-value rule. |
| 73 | **Formula cells in the worksheet (log)** (`g_sheet_formula_log`) | The number of formula cells in the group's worksheet, on a log scale. | $\ln(1 + N)$, where $N$ is the count of formula cells in the sheet. |
| 74 | **Formula cells in the column (log)** (`g_col_formula_log`) | The number of formula cells in the group's column, on a log scale. | $\ln(1 + N)$, where $N$ is the count of formula cells in the group's sheet and column. |

## Edit signature (12 features)

The 12 features of this family compare the group with the other groups of its skeleton family in the same workbook. Here the family is a set of groups; its modal formula is the most common concrete R1C1 formula among them, and its modal length the most common group length.

| No. | Feature | Definition | Computation |
|---:|---|---|---|
| 75 | **Literal positions differing from the modal formula** (`t1_lit_diff`) | In how many literal positions the group's formula differs from the modal formula of its skeleton family. | Count of literal positions, aligned by order of appearance, whose numeric value differs from the modal formula's value at the same position. A number in an R1C1 formula is a literal if it is neither inside '[...]' brackets nor part of an absolute R<n> or C<m> reference. The feature is 0 unless the family has at least two groups, the group's formula differs from the modal formula, and both formulas have the same number of numeric positions. |
| 76 | **Offset positions differing from the modal formula** (`t1_off_diff`) | In how many reference-offset positions the group's formula differs from the modal formula of its family. | As the previous feature, counting offset positions (numbers inside '[...]' brackets or in absolute R<n>/C<m> references). |
| 77 | **Largest literal deviation from the modal formula (log ratio)** (`t1_lit_logratio`) | The largest relative deviation of a literal from the modal formula's literal at the same position. | $\max_j \left\lvert \ln \frac{\lvert a_j\rvert + 10^{-9}}{\lvert b_j\rvert + 10^{-9}} \right\rvert$ over the differing literal positions $j$, where $a_j$ is the group's value and $b_j$ the modal value; 0 if no literal differs. |
| 78 | **Total offset displacement from the modal formula** (`t1_off_disp`) | By how much the group's reference offsets differ from the modal formula's offsets in total. | $\sum_j \lvert a_j - b_j\rvert$ over all offset positions $j$, under the same conditions as the first feature of this family. |
| 79 | **Length ratio to the family modal length (log)** (`t2_len_logratio`) | How the group's length compares with the most common group length in its skeleton family. | $\ln \frac{L + 1}{L_{mode} + 1}$, where $L$ is the group length and $L_{mode}$ the family modal group length. |
| 80 | **Spread of group lengths in the family** (`t2_len_std`) | How much the group lengths inside the skeleton family vary. | Population standard deviation of the lengths of all groups in the family; the same value for every group of the family. |
| 81 | **Empty precedents (share)** (`t3_empty_share`) | The share of the group's precedent cells that are empty. | The group's precedent set is the union, over its cells, of the referenced cells, with ranges expanded cell by cell up to 2000 cells. The feature is the share of these precedents that are empty, i.e., neither hold a cached value nor contain a formula. All five precedent-composition features of this family are 0 if the precedent set is empty. |
| 82 | **Text precedents (share)** (`t3_text_share`) | The share of the group's precedent cells that hold text. | Share of the precedents that are non-empty, have no numeric cached value, and contain no formula. |
| 83 | **Numeric precedents (share)** (`t3_num_share`) | The share of the group's precedent cells that hold a numeric value. | Share of the precedents with a numeric cached value. A formula cell with a numeric cached value is counted here and also in the next feature, so the four shares of this block can sum to more than 1. |
| 84 | **Formula precedents (share)** (`t3_formula_share`) | The share of the group's precedent cells that contain a formula. | Share of the precedents containing a formula. |
| 85 | **Empty precedents (count)** (`t3_empty_n`) | The number of the group's precedent cells that are empty. | Raw count of the empty precedents counted by the first precedent-composition feature, without dividing by the size of the precedent set. |
| 86 | **Scale consistency deviation** (`t5_scale_dev`) | How far the group's input–output scale ratio deviates from the typical ratio of its skeleton family. | For a group, let $\rho = \ln \frac{A + 10^{-9}}{B + 10^{-9}}$, where $A$ is the mean of the absolute cached values over the group's cells and $B$ the same mean over its precedent cells. The feature is $\lvert \rho - \mathrm{median}(\rho)\rvert$, the median being taken over the family's groups; 0 if the group has no valued cell or no valued precedent. |

## Value sequence (13 features)

The 13 features of this family describe the shape of the group's computed values, taken in row order over the cells whose cached value is numeric. If fewer than three numeric values remain, all 13 features are undefined for the group and are left missing.

| No. | Feature | Definition | Computation |
|---:|---|---|---|
| 87 | **Value mean** (`B0_seq_mean`) | The mean of the group's computed values. | $\bar{v} = \frac{1}{L} \sum_{i=1}^{L} v_i$, over the group's cached numeric values $v = (v_1, \ldots, v_L)$ in row order. |
| 88 | **Value standard deviation** (`B1_seq_std`) | The dispersion of the group's computed values. | $\sqrt{\frac{1}{L} \sum_{i=1}^{L} (v_i - \bar{v})^2}$, the population standard deviation of $v$. |
| 89 | **Value minimum** (`B2_seq_min`) | The smallest computed value of the group. | $\min_i v_i$. |
| 90 | **Value maximum** (`B3_seq_max`) | The largest computed value of the group. | $\max_i v_i$. |
| 91 | **First value, relative magnitude** (`B4_first_rel`) | The magnitude of the group's first value relative to its largest value. | $\frac{\lvert v_1\rvert}{s}$, where $s = \max_i \lvert v_i\rvert + 10^{-9}$. |
| 92 | **Last value, relative magnitude** (`B5_last_rel`) | The magnitude of the group's last value relative to its largest value. | $\frac{\lvert v_L\rvert}{s}$, with $s$ as in the previous feature. |
| 93 | **Mean absolute second difference (normalized)** (`B6_mean_abs_d2`) | How strongly the group's value sequence curves, on average. | $\frac{1}{s} \cdot \frac{1}{L-2} \sum_{i=1}^{L-2} \lvert \Delta^2 v_i\rvert$, where $\Delta^2 v_i = v_{i+2} - 2 v_{i+1} + v_i$ is the second difference and $s$ the scale of the previous features; 0 if $L \le 2$. |
| 94 | **Sign stability of first differences** (`B7_diff_sign_stable`) | How often the direction of the group's value sequence persists from one step to the next. | Let $d_i = v_{i+1} - v_i$ be the first differences. The feature is the share of adjacent pairs $(d_i, d_{i+1})$ with $\mathrm{sign}(d_{i+1}) = \mathrm{sign}(d_i)$, where $\mathrm{sign}(0)$ counts as its own sign; 0 if $L \le 1$. |
| 95 | **Negative values (share)** (`B8_neg_share`) | The share of the group's values that are negative. | $\frac{1}{L} \sum_{i=1}^{L} [v_i < 0]$, where $[\cdot]$ is 1 if the condition holds and 0 otherwise. |
| 96 | **Sign changes** (`B9_sign_changes`) | How often the group's value sequence changes sign. | $\sum_{i=1}^{L-1} [\mathrm{sign}(v_{i+1}) \neq \mathrm{sign}(v_i)]$. |
| 97 | **Linear trend fit** (`B10_r2_lin`) | How well a straight line explains the group's value sequence. | $R^2 = 1 - \frac{SS_{res}}{SS_{tot} + 10^{-12}}$ for the least-squares fit of $v$ on $x = (0, \frac{1}{L-1}, \ldots, 1)$; 0 if $L \le 2$. |
| 98 | **Quadratic trend fit** (`B11_r2_quad`) | How well a parabola explains the group's value sequence. | As the previous feature, with a quadratic fit; 0 if $L \le 3$. |
| 99 | **Standard deviation of first differences (normalized)** (`B12_d1_std`) | How variable the step sizes of the group's value sequence are. | $\frac{\sigma_d}{s}$, where $\sigma_d$ is the population standard deviation of the first differences $d_i = v_{i+1} - v_i$ and $s = \max_i \lvert v_i\rvert + 10^{-9}$; 0 if $L \le 1$. |

## Sibling comparison (6 features)

The 6 features of this family compare the group's value sequence with the sequences of the columns immediately to its left and to its right, at the same rows. If fewer than five rows have both values present, or if either sequence is (numerically) constant, the three features of that side are undefined and are left missing.

| No. | Feature | Definition | Computation |
|---:|---|---|---|
| 100 | **Left sibling column: correlation** (`B13_left_corr`) | How closely the group's values track the values of the column immediately to its left. | Pearson correlation $r = \frac{\sum_i (v_i - \bar{v})(s_i - \bar{s})}{\sqrt{\sum_i (v_i - \bar{v})^2 \cdot \sum_i (s_i - \bar{s})^2}}$ between the group's values $v$ and the sibling values $s$ at the same rows of the adjacent column, over the rows where both are present. |
| 101 | **Left sibling column: fit residual** (`B14_left_lin`) | How well the group's values can be predicted from the left sibling column's values. | Least-squares fit $v \approx a s + b$ over the valid pairs; the feature is $\frac{\mathrm{RMSE}}{\max_i \lvert v_i\rvert + 10^{-9}}$, with the maximum taken over the valid pairs and $\mathrm{RMSE} = \sqrt{\frac{1}{n} \sum_i (v_i - a s_i - b)^2}$. |
| 102 | **Left sibling column: fit residual on cumulative sums** (`B15_left_cum`) | How well the group's values can be predicted from the running totals of the left sibling column. | As the previous feature, with $s_i$ replaced by its cumulative sums $\hat{s}_i = \sum_{j \le i} s_j$ over the valid pairs in row order. |
| 103 | **Right sibling column: correlation** (`B16_right_corr`) | How closely the group's values track the values of the column immediately to its right. | As the first feature of this family, for the column to the right. |
| 104 | **Right sibling column: fit residual** (`B17_right_lin`) | How well the group's values can be predicted from the right sibling column's values. | As the second feature of this family, for the column to the right. |
| 105 | **Right sibling column: fit residual on cumulative sums** (`B18_right_cum`) | How well the group's values can be predicted from the running totals of the right sibling column. | As the third feature of this family, for the column to the right. |

## Implementation notes

- **Comparison characters.** The count of comparison operator characters (feature 28) counts every '<', '>' and '=' in the formula text, including the formula's leading '=' sign.
- **Absolute references.** In the referenced row and column components (features 42–48), a relative reference contributes the offset to the referenced cell, while a '\$'-anchored row or column contributes its absolute row or column number. The share of references into the own row therefore counts, in practice, relative references whose row offset is 0.
- **Two notions of family.** The repetition family (features 60–62) counts formula cells sharing a skeleton, whereas the edit signature family (features 75–86) compares groups sharing a skeleton. The two families are computed over different units, as defined in their sections.
- **Precedent composition shares.** A formula cell with a numeric cached value is counted both as a numeric precedent and as a formula precedent (features 83 and 84), so the four precedent-composition shares can sum to more than 1.
- **Range expansion.** Where precedent sets are formed (features 65, 66, and 81–85), a referenced range is expanded cell by cell if it covers at most 2000 cells; for the dependency-graph family, a larger range contributes only its first corner cell.
- **Incoming and successor counts.** The incoming-reference metrics (features 4–7) resolve defined names to their target ranges, while the successor metrics (features 11 and 12) do not resolve defined names; the asymmetry is inherited from the original measurement framework.
