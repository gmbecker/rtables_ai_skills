# Post-Build Introspection, Sorting & Pruning

This skill covers `rtables` post-build operations on a built `TableTree` (or `ElemntaryTable`) object **after** `build_table()` returns: navigating the table tree via paths, extracting cell values, pruning empty or low-count subtrees, and sorting rows by computed scores.

> [!IMPORTANT]
> Introspection, sorting and pruning operate on the **built table object**, not the layout. They are always applied as a pipeline after `build_table()`.
>
> **Pruning and sorting are independent operations.** Not every table requires pruning. Many tables require sorting but no pruning, and some require neither. Only prune when the table specification explicitly calls for a row-retention rule (frequency cutoff, count threshold, etc.). When both pruning and sorting are required, **prune before sorting** — pruning changes which rows exist, and sorting must operate on the final row set.
>
> **Pruning is never a prerequisite for sorting.** Score functions like `jj_complex_scorefun()` work correctly on all-zero rows (they return 0, which sorts to the bottom with `decreasing = TRUE`). If the spec requires all-zero rows to appear in the table, do not prune them — sort directly:
> ```r
> # Sorting only (no pruning) — valid when the spec has no row-retention cutoff
> tbl <- build_table(lyt, df, alt_counts_df = adsl) |>
>   sort_at_path(path = ..., scorefun = jj_complex_scorefun(), decreasing = TRUE)
>
> # Pruning then sorting — only when the spec mandates a row-retention rule
> tbl <- build_table(lyt, df, alt_counts_df = adsl) |>
>   safe_prune_table(prune_func = <pruner_matching_spec>) |>
>   sort_at_path(path = ..., scorefun = jj_complex_scorefun(), decreasing = TRUE)
> ```
>
> **Every `safe_prune_table()` / `prune_table()` call MUST explicitly name `prune_func` — never omit it.** See Section 3.0 for the full rule and pruner selection procedure.
>
> **Prefer `junco` functions** (`safe_prune_table`, `count_pruner`, `bspt_pruner`, `jj_complex_scorefun`) when `library(junco)` is available. Fall back to `rtables` built-ins (`prune_table`, `cont_n_allcols`, `cont_n_onecol`) or custom functions only when junco is not available or for cases the `junco` functions do not support.

---
## 1. Pathing And TableTree Structure


### 1.1 Row Paths: Navigating the Table Tree

Both sorting and pruning (and many other `rtables` post-processing operations) depend on understanding **paths** -- the mechanism for addressing locations within a built table's row tree. A path is a character vector of **subtable names**, where each element names a successive step down through the tree's parent-to-child hierarchy. Every `split_rows_by*` and `analyze*` call creates a named subtable node; by default the name is the variable name (`"VAR"`), but this can be overridden (see below).

### 1.2 How Layout Instructions Map to Row Path Elements

Each layout instruction creates a named subtable in the built table, and those subtable names become path elements. By default the subtable name equals the variable name passed to the instruction, but row-space instructions provide override arguments:

| Layout Instruction | Creates | Default Path Element(s) | Name Override |
|---|---|---|---|
| `split_rows_by("VAR")` | A subtable containing one child subtable per factor level | `"VAR"`, then `"level_value"` | `parent_name` |
| `summarize_row_groups()` | A content table on the parent subtable, containing one or more `ContentRow`s | `"@content"`, then the content row name (typically same as the parent facet value) | -- |
| `analyze("VAR")` | An `ElementaryTable` containing `DataRow` children | `"VAR"`, then individual row names | `table_names` |

Thus a layout like:
```r
split_rows_by("AEBODSYS") |>
  summarize_row_groups() |>
  split_rows_by("AEDECOD") |>
    analyze("AETOXGR")
```
produces a tree with paths such as:
- `c("AEBODSYS", "cl A.1")` -- the SOC subtable for "cl A.1"
- `c("AEBODSYS", "cl A.1", "@content", "cl A.1")` -- the SOC content/summary row
- `c("AEBODSYS", "cl A.1", "AEDECOD", "dcd A.1.1.1.1")` -- a PT subtable
- `c("AEBODSYS", "cl A.1", "AEDECOD", "dcd A.1.1.1.1", "AETOXGR", "1")` -- a grade row

### 1.3 Key Tools for Discovering Row Paths

- `table_structure(tbl)` -- prints the tree hierarchy with node names and classes (e.g., `[TableTree]`, `[ElementaryTable]`, `[DataRow]`, `[ContentRow]`). Best for understanding the nesting shape.
- `row_paths_summary(tbl)` -- returns a data.frame with every row's full path in a `path` list-column. Values are directly usable as path arguments.
- `make_row_df(tbl, visible_only = FALSE)` -- programmatic access to all paths including invisible structural nodes.
- `tt_at_path(tbl, path)` -- returns the table subtree or row located at `path`. Useful for programmatic inspection of a specific node (e.g., checking its children or class).
- `tt_normalize_row_path` -- resolves a path pattern with wildcard(s) (`*`) entries into a list of all (zero or more) concrete paths which match the pattern. See Section 1.5.

### 1.4 Path Construction Rules

- Each element is a node **name** (which may differ from the display label). Use `obj_name(x)` to check a node's name vs. `obj_label(x)` for its display label.
- A leading `"root"` element is silently ignored (it is technically correct but never required).
- `"@content"` steps from a facet subtable into its content table (the table generated by `summarize_row_groups()`). It must always be used explicitly -- wildcards never match it.
- Analysis table names (the variable name passed to `analyze()`) appear in the path **even if the label is hidden** when the table is printed.
- As of `rtables` >= 0.6.13, sibling in row-space names are guaranteed unique. If a layout would create duplicate sibling names (e.g., two `split_rows_by("flag")` at different nesting levels), the second is automatically suffixed as `"flag[2]"` in the path.

### 1.5 The `"*"` Wildcard

`"*"` in a path matches **every child** at that position. Each matching child is processed **independently** based on the remaining path. This is the primary mechanism for applying an operation (sort, section divider, etc.) uniformly across all facets of a split.

```r
# Matches every SOC, then navigates into each one's AEDECOD subtable
c("AEBODSYS", "*", "AEDECOD")

# Multiple wildcards compose recursively:
# For every RACE, for every STRATA within that RACE, target the AGE analysis table
c("RACE", "*", "STRATA1", "*", "AGE")
```

`"*"` matches only named children (subtables or rows) -- it **never** matches `"@content"`. To target content rows across all facets, use `c("VAR", "*", "@content", "*")`.

Paths containing wildcards can be resolved to their fully-specified expansions via:
```r
tt_normalize_row_path(tbl, c("AEBODSYS", "*", "AEDECOD"))
```

And tested for existence via:
```r
tt_row_path_exists(tbl, c("AEBODSYS", "*", "AEDECOD"))
```

### 1.6 Example: Reading `table_structure()` Output to Construct Sort Paths

Given:
```
[TableTree] AEBODSYS
  [TableTree] cl A.1 [cont: 1 x 5]
    [TableTree] AEDECOD
      [ElementaryTable] dcd A.1.1.1.1 (1 x 5)
      [ElementaryTable] dcd A.1.1.1.2 (1 x 5)
  [TableTree] cl B.1 [cont: 1 x 5]
    [TableTree] AEDECOD
      [ElementaryTable] dcd B.1.1.1.1 (1 x 5)
```

- To sort SOC groups (reorder `cl A.1`, `cl B.1`, ...): `path = c("AEBODSYS")`
- To sort PTs within each SOC: `path = c("AEBODSYS", "*", "AEDECOD")`
- To sort PTs within only `cl A.1`: `path = c("AEBODSYS", "cl A.1", "AEDECOD")`

`[cont: 1 x 5]` indicates the subtable has a content table with 1 row -- meaning `summarize_row_groups()` was used and `cont_n_allcols` / `cont_n_onecol` score functions will work at this level.

### 1.7 Column Paths

Column paths follow the same `"split_var"`, `"level_value"` alternation as row paths, but with two key differences: **columns are produced entirely by faceting** (`split_cols_by`, `split_cols_by_multivar`) -- there is no column-side equivalent of `analyze()`, so every leaf column is a facet level, not an analysis variable -- and **column subtable names always default to the variable name and cannot be overridden** (`split_cols_by` does not accept `parent_name`).

| Layout Instruction | Creates | Path Element(s) |
|---|---|---|
| `split_cols_by("VAR")` | One column (or column group) per factor level | `"VAR"`, then `"level_value"` (name is always `"VAR"`) |
| `split_cols_by_multivar(vars)` | One column per variable in `vars` | `"multivars"`, then the variable name |
| `add_overall_col("All")` | A single extra leaf column | `"All"` appended at the current nesting depth |
| `grouped_cols_w_diffs()` | Spanning header groups + risk-difference columns | `"colspan_trt"`, `"span_label"`, `"trt_var"`, `"level"` for treatment columns; separate top-level path for risk-difference columns |

For example, `split_cols_by("ARM") |> split_cols_by("SEX")` produces leaf column paths like:
- `c("ARM", "A", "SEX", "F")`
- `c("ARM", "A", "SEX", "M")`
- `c("ARM", "B", "SEX", "F")`
- `c("ARM", "B", "SEX", "M")`

A `grouped_cols_w_diffs()` layout produces paths like:
- `c("colspan_trt", "Active Study Agent", "TRT01A", "Xanomeline High Dose")` -- treatment column
- `c("colspan_trt", " ", "TRT01A", "Placebo")` -- reference column (under blank span label)
- `c("Risk Difference (%) (95% CI)", "Risk Difference (%) (95% CI)", "TRT01A", "Xanomeline High Dose vs Placebo")` -- risk-difference column

**Key tools for discovering column paths:**

- `col_paths_summary(tbl)` -- prints all column paths with labels in a tree layout. The column-side equivalent of `row_paths_summary()`.
- `col_paths(tbl)` -- returns a list of character vectors, one per leaf column. Useful for programmatic iteration.
- `make_col_df(tbl)` -- returns a data.frame with `label` and `path` columns for all leaf columns.

**Wildcard support:** `"*"` wildcards work in `colpath` arguments to `cell_values()` but there are no column-path equivalents of `tt_normalize_row_path()` or `tt_row_path_exists()`.

---

## 2. Inspecting And Extracting Values

### 2.1 Core Value Accessors

|Accessor|Operates On|Returns|Accepts|Wildcard `*`|Use When|
|-|-|-|-|-|-|
|`cell_values`|`TableTree`, `ElementaryTable`, `TableRow`|list (single row) or list-of-lists (multiple rows) of cell values|`rowpath`, `colpath`, `omit_labrows`|`colpath` only|Extracting values from specific rows/columns; traverses both content and analysis rows, so more robust than `row_values` when the node type is unknown|
|`row_values`|`TableRow`|named list of cell values (one per column)| | |Scoring or inspecting individual rows (`DataRow` or `ContentRow`)|
|`value_at`|`TableTree`, `ElementaryTable`, `TableRow`|single cell value|`rowpath`, `colpath`|No|Extracting exactly one cell when both paths are known|
|`tt_at_path`|`TableTree`|`TableTree` or `ElementaryTable`|`path` (rowpath)|No|Navigating to a specific subtree for inspection or child iteration|
|`content_table`|`TableTree`|`ElementaryTable` containing content rows (from `summarize_row_groups()`)| |No|Scoring subtables by their marginal summary values|
|`tree_children`|`TableTree`, `ElementaryTable`|list of direct children (subtables or rows)| |No|Iterating over children for navigation or verification|
|`obj_name`|any table node|character: structural name (used in paths)| |No|Character-based sorting (e.g., alphabetical) or category pinning|
|`obj_label`|any table node or row|character: display label| |No|Display-aware sorting (when label differs from name)|

These accessors cover the most common introspection needs (score functions, custom pruners, value extraction). For the full catalog of `rtables` accessors — including post-build modification of values, formats, column counts, titles, footnotes, section dividers, and indentation — see **[rtables_accessor_reference.md](./rtables_accessor_reference.md)**.

---

## 3. Pruning: Structure-Aware Removal of Empty or Low-Count Subtrees

### 3.0 Mandatory Pruning & Sorting Decision Gate

> [!CAUTION]
> **Every call to `safe_prune_table()` or `prune_table()` MUST explicitly specify the `prune_func` argument — never omit it.** This rule is absolute and mechanical: there is no case where omitting `prune_func` is acceptable. If the correct pruner is `prune_empty_level`, write `prune_func = prune_empty_level` explicitly. The purpose of this rule is to force a conscious decision about which row-inclusion policy is being applied. `prune_empty_level` is not a neutral "cleanup" step — it implements a specific row-inclusion policy ("keep a row only if at least one cell across all columns, including risk-difference columns, is nonzero and non-NA"). This policy silently removes all-zero rows that many table specifications require to be present. Using it when the spec calls for a percentage- or count-based cutoff produces a table whose row-inclusion criteria match no acceptable parameterization of the spec. Using it when the spec has no cutoff at all removes rows that should be kept.

**Every generated script MUST include a decision comment block** immediately before the post-build pipeline that records whether pruning and sorting are required and why. This comment block is mandatory even when neither operation is needed — the purpose is to force a conscious, auditable decision for each operation. Format:

```r
# Post-build decisions:
#   Pruning required by spec: NO | YES — <rule from spec, e.g., "≥5% in any active arm">
#   Sorting required by spec: NO | YES — <rule from spec, e.g., "sort PT by decreasing incidence of combined active dose">
```

Before writing any `safe_prune_table()` / `prune_table()` call, answer **two** questions:

**Question 1: "Does the spec require any row-retention rule at all?"**

Many table specifications have no frequency cutoff, no count threshold, and no instruction to remove empty rows. For these tables, **do not call `safe_prune_table()` or `prune_table()` at all** — not even as a "cleanup" step. All-zero rows are part of the table. Sorting does not require pruning; score functions like `jj_complex_scorefun()` handle all-zero rows correctly (they score as 0 and sort to the bottom with `decreasing = TRUE`).

**Question 2 (only if the answer to Question 1 is yes): "What is the spec's row-retention rule?"**

| Spec Says | Correct Pruner | Code |
|---|---|---|
| Frequency cutoff ≥xx% (percentage threshold) | `bspt_pruner(fraction = xx/100, ...)` | `safe_prune_table(prune_func = bspt_pruner(fraction = freq_cutoff, cols = ...))` |
| Count cutoff ≥n (count threshold) | `count_pruner(count = n-1, ...)` | `safe_prune_table(prune_func = count_pruner(count = n-1, cols = ...))` |
| Cutoff value is a placeholder (e.g., "≥xx%") that will be filled in later | Define a named parameter at the top of the script and pass it to the appropriate pruner | `freq_cutoff <- NA_real_  # TODO: set study-specific cutoff` + conditional pruning (see pattern below) |
| Explicit instruction to remove empty/zero rows | `prune_empty_level` | `safe_prune_table(prune_func = prune_empty_level)` — but **only** when the spec explicitly says to remove all-zero rows |
| No cutoff or removal instruction | **Do not prune.** | Omit `safe_prune_table()` entirely. |

**When the cutoff is a placeholder** (common in template specs like "≥xx%"), generate code with an explicit named parameter and a conditional pruning block so the intent is clear and the cutoff can be activated without restructuring:

```r
# Study-specific frequency cutoff (set to 0 to keep all rows, or NA to skip pruning)
freq_cutoff <- NA_real_  # TODO: set study-specific cutoff, e.g., 0.05 for >=5%

tbl <- build_table(lyt, df, alt_counts_df = adsl)

if (!is.na(freq_cutoff)) {
  tbl <- tbl |> safe_prune_table(prune_func = bspt_pruner(fraction = freq_cutoff))
}

tbl <- tbl |>
  sort_at_path(..., jj_complex_scorefun(), decreasing = TRUE)
```

Note that sorting happens unconditionally — it does not depend on whether pruning occurred.

### 3.1 `safe_prune_table()` (junco) -- The Preferred Pruning Entry Point

```r
safe_prune_table(tt, prune_func = prune_empty_level, stop_depth = NA,
                 empty_msg = " - No Data To Display - ", spancols = FALSE)
```

`safe_prune_table()` wraps `prune_table()` (Section 3.2) and handles the edge case where pruning removes **all** rows: instead of returning `NULL`, it returns a table with the same column structure and a single placeholder row containing `empty_msg`. This prevents downstream errors in export pipelines.

- Accepts the same `prune_func` and `stop_depth` arguments as `prune_table()`.
- `empty_msg`: message displayed when the table is completely pruned (default `" - No Data To Display - "`).
- `spancols`: if `TRUE`, spans the empty message across all columns.

**Always use `safe_prune_table()` instead of `prune_table()` in production scripts when junco is available.**

### 3.2 `prune_table()` (rtables) -- The Base Pruning Entry Point

```r
prune_table(tt, prune_func = prune_empty_level, stop_depth = NA, ...)
```

`prune_table()` recursively walks the table tree. At each node (subtable or row), it calls `prune_func`. If `prune_func` returns `TRUE`, the entire subtree is removed. After pruning children, any parent subtable left with zero remaining children is also removed. Returns `NULL` if all rows are pruned.

- `stop_depth`: limits how deep pruning recurses. `stop_depth = 1` prunes only the top-level subtrees (useful when inner facets individually fall below a threshold but the outer group as a whole should be retained).
- `...`: named arguments forwarded to `prune_func` if it accepts them.

### 3.3 Built-In Pruning Functions

#### 3.3.1 junco Pruning Functions (Preferred When Available)

These junco pruning constructors operate at the **row level** (on `DataRow`s) and are aware of risk-difference column structures (automatically skipping `rrisk` columns when evaluating thresholds).

| Function | Removes When... | Typical Use |
|---|---|---|
| `count_pruner(count, cat_include, cat_exclude, cols)` | `DataRow` where the count (first cell element) is <= `count` across the specified `cols`. Respects `cat_include`/`cat_exclude` lists by row label. | Remove individual analysis rows (e.g., PTs) with zero or low counts in specific columns. |
| `bspt_pruner(fraction, keeprowtext, control, diff_from_control, only_more_often, cols)` | `DataRow` where the fraction (second cell element, i.e., the percentage) is below `fraction` across `cols`. Optionally also prunes based on difference from a `control` arm's percentage (`diff_from_control`). | Remove AE rows below a percentage threshold (e.g., >=5% incidence), optionally combined with a difference-from-control criterion. |
| `remove_rows(removerowtext, reg_expr)` | `DataRow` whose label matches `removerowtext` (exact match or regex via `grepl(..., fixed = TRUE)`). | Unconditionally remove specific named rows regardless of cell values (e.g., remove "Unknown" or "Not Applicable" categories). |

**Selection guidance:**
- For count-based row pruning: `count_pruner` (junco) over writing a custom `prune_func`.
- For percentage-based row pruning (with optional control-arm comparison): `bspt_pruner` (junco).
- For unconditional label-based row removal: `remove_rows` (junco).
- For subtable-level pruning by content row counts: `low_obs_pruner` (rtables).
- For standard empty-level cleanup: `prune_empty_level` (rtables, the default).

#### 3.3.2 rtables Built-In Pruning Functions

| Function | Removes When... | Typical Use |
|---|---|---|
| `prune_empty_level` (default) | Row: all cells are 0/NA/Inf. Subtable: single content row is all 0/NA, or no children remain after child pruning. | Standard post-build cleanup; removes factor levels with no observations. |
| `prune_zeros_only` | Same as `prune_empty_level` but only prunes on all-zero (non-missing) values; NA rows are kept. | When NA cells are meaningful (e.g., "not evaluable") and should not be removed. |
| `all_zero_or_na` | Any non-`LabelRow` row where all cells are 0, NA, NaN, Inf, or -Inf. | Low-level criterion; used by `prune_empty_level` internally. |
| `all_zero` | Any non-`LabelRow` row where all cells are exactly 0 (non-missing). | Low-level criterion; used by `prune_zeros_only` internally. |
| `content_all_zeros_nas` | Subtable has exactly one content row and that row is all 0/NA. | Targets `summarize_row_groups()` marginal rows specifically. |
| `low_obs_pruner(min, type)` | Subtable's content row count values (first element per cell) sum or average below `min`. | Remove SOC/PT groups with fewer than `min` subjects across all arms. |

### 3.4 Pruning Patterns

> [!WARNING]
> **Do not copy these patterns mechanically.** Every pruning call must be justified by the table specification's row-retention rule (see Section 3.0). If the spec does not call for pruning, **do not prune** — even the "standard cleanup" pattern below removes all-zero rows, which may be required by the spec. Only use these patterns when the spec explicitly mandates row removal.

**Remove all-zero rows (only when the spec explicitly requires it):**
```r
# ONLY when the spec explicitly says to remove rows with zero events across all arms:
tbl <- build_table(lyt, df, alt_counts_df = adsl) |>
  safe_prune_table(prune_func = prune_empty_level)  # junco. Use prune_table(prune_func = prune_empty_level) if junco unavailable
```

**Remove rows below a count threshold in the Total column (junco):**
```r
tbl <- build_table(lyt, df, alt_counts_df = adsl) |>
  safe_prune_table(prune_func = count_pruner(count = 0, cols = "Total"))
```

**Remove rows below 5% incidence, keeping "Safety" rows (junco):**
```r
tbl <- build_table(lyt, df, alt_counts_df = adsl) |>
  safe_prune_table(prune_func = bspt_pruner(fraction = 0.05, keeprowtext = "Safety", cols = "Total"))
```

**Remove subtrees with fewer than 5 subjects on average across columns (rtables):**
```r
tbl <- build_table(lyt, df, alt_counts_df = adsl) |>
  safe_prune_table(prune_func = low_obs_pruner(5, "mean"))
```

**Prune only top-level subtrees (keep inner facets even if individually sparse):**
```r
tbl <- build_table(lyt, df, alt_counts_df = adsl) |>
  safe_prune_table(prune_func = low_obs_pruner(10, "sum"), stop_depth = 1)
```

### 3.5 Custom Pruning Functions

Write a custom `prune_func` only when no junco or rtables built-in covers the requirement. A custom `prune_func` receives a `TableTree` (subtable) or `TableRow` and returns `TRUE` to prune. Use the accessors in Section 2.1.

```r
my_pruner <- function(tt) {
  if (is(tt, "TableRow")) return(all_zero_or_na(tt))
  ct <- content_table(tt)
  if (NROW(ct) == 0) return(FALSE)
  first_val <- row_values(tree_children(ct)[[1]])[[1]][1]
  !is.null(first_val) && !is.na(first_val) && first_val < 3
}
tbl |> safe_prune_table(prune_func = my_pruner)
```

### 3.6 `trim_rows()` -- Structure-Unaware Row Removal Anti-Pattern (PROHIBITED)

Never use `trim_rows`.

---

## 4. Sorting: Path-Targeted Reordering of Sibling Subtrees or Rows

### 4.1 `sort_at_path()` -- The Primary Sorting Entry Point

```r
sort_at_path(tt, path, scorefun, decreasing = NA, na.pos = "omit", ...)
```

`sort_at_path()` navigates separately to each subtable addressed by `path`, calls `scorefun` on each of its direct children, and reorders those children by the returned scores.

- `path`: character vector of node names describing where to sort (see Section 1).
- `scorefun`: function accepting a single child (subtable or row) and returning one scalar value (numeric or character).
- `decreasing`: `NA` (default) auto-detects: `TRUE` for numeric scores, `FALSE` for character. Set explicitly when needed.
- `na.pos`: `"omit"` (default) removes children with `NA` scores; `"last"` or `"first"` place them at the end or beginning.
- `...`: additional named arguments forwarded to `scorefun` if it accepts them.

### 4.2 `jj_complex_scorefun()` (junco) -- The Preferred Score Function

```r
jj_complex_scorefun(spanningheadercolvar = "colspan_trt", usefirstcol = FALSE,
                    colpath = NULL, firstcat = NULL, lastcat = NULL,
                    cellvalue_index = 1)
```

`jj_complex_scorefun()` is a score function constructor that automatically handles the column structure complexities common in clinical tables. **Use it as the default scorer when junco is available.**

**How it selects the sort column (in precedence order):**
1. If `colpath` is explicitly provided, scores by that column path (overrides all other column selection).
2. If `usefirstcol = TRUE`, scores by the first non-blank column regardless of spanning structure (overrides `spanningheadercolvar`).
3. If `spanningheadercolvar` is set (default `"colspan_trt"`), finds all columns under that spanning header whose second path element is not `" "` (i.e., active treatment columns), and scores by the **last** active treatment column.
4. If `spanningheadercolvar = NA` (no spanning header), scores by the **first** treatment column.

**Category pinning:**
- `firstcat`: name of a category to always sort first (receives score `Inf`).
- `lastcat`: name of a category to always sort last (receives score `-99999`).
- Categories named `" "` (blank spacer rows) are always sorted last (`-Inf`).

**Cell value selection:** `cellvalue_index` (default `1`) selects which element of the cell value vector to score by (e.g., `1` = count for `a_freq_j` cells with `count_unique_fraction`). If the cell value vector is shorter than `cellvalue_index`, the score silently defaults to `1` — this can cause unexpected sort orders if the wrong index is used.

**Usage:**
```r
# Standard: sort by last active treatment arm count under colspan_trt
sort_at_path(tbl, "AEBODSYS", jj_complex_scorefun(), decreasing = TRUE)
sort_at_path(tbl, c("AEBODSYS", "*", "AEDECOD"), jj_complex_scorefun(), decreasing = TRUE)

# Sort by a specific column path
sort_at_path(tbl, "AEBODSYS", jj_complex_scorefun(colpath = c("TRT01A", "Placebo")))

# Pin "Other" last while sorting by incidence
sort_at_path(tbl, "AEBODSYS", jj_complex_scorefun(lastcat = "Other"), decreasing = TRUE)

# No spanning header (flat column split)
sort_at_path(tbl, "AEBODSYS", jj_complex_scorefun(spanningheadercolvar = NA))
```

`jj_complex_scorefun()` works on both `TableTree` subtables (with or without content tables) and `DataRow`s because it uses `cell_values()` directly rather than requiring content rows. This means it works at both SOC and PT levels without needing separate score functions.

### 4.3 rtables Built-In Score Functions

Use these when junco is not available.

| Function | Scores By | Works On | Requires |
|---|---|---|---|
| `cont_n_allcols(tt)` | Sum of first cell values across all columns from the first content row | `TableTree` children with content tables | `summarize_row_groups()` at the corresponding layout position |
| `cont_n_onecol(j)` | First cell value of column `j` from the first content row | `TableTree` children with content tables | `summarize_row_groups()` at the corresponding layout position |

Both `cont_n_allcols` and `cont_n_onecol` operate on **content rows** (from `summarize_row_groups()`). They will error if applied at a path whose children are `DataRow`s (from `analyze()`) or subtables without content tables.

### 4.4 Writing Custom Score Functions

Write a custom score function only when `jj_complex_scorefun()` (junco) does not cover the requirement and no rtables built-in applies.

A score function receives a single child element (a `TableTree` subtable or a `TableRow`) and must return **one scalar value** (numeric or character).

Use the accessors in Section 2.1. When the score function may receive subtables with or without content rows, prefer `cell_values()` over `content_table()` + `row_values()` chains — `cell_values()` works uniformly on `TableTree`, `ElementaryTable`, and `TableRow` without requiring type checks. The patterns below show both approaches in context.

**Pattern A -- Score subtables by content row values (like `cont_n_allcols` but for a specific column path):**
```r
score_by_col <- function(colpath) {
  function(tt) {
    ctab <- content_table(tt)
    crow <- tree_children(ctab)[[1]]
    unlist(cell_values(crow, colpath = colpath), use.names = FALSE)[1]
  }
}
# Sort SOCs by count in the placebo column
sort_at_path(tbl, "AEBODSYS", score_by_col(c("ARM", "B: Placebo")))
```

**Pattern B -- Score `DataRow`s (analysis rows from `analyze()`):**
```r
scorefun <- function(tt) {
  sum(unlist(row_values(tt)))
}
# Sort analysis rows (e.g., mean/median) within each leaf
sort_at_path(tbl, c("RACE", "*", "STRATA1", "*", "AGE"), scorefun)
```

**Pattern C -- Score subtables by a specific analysis row within them:**
```r
score_by_any_grade <- function(tt) {
  # Navigate to a specific row inside the subtable
  row <- cell_values(tt, rowpath = c("AETOXGR", "Any Grade"))
  sum(unlist(row))
}
sort_at_path(tbl, c("AEBODSYS", "*", "AEDECOD"), score_by_any_grade)
```

**Pattern D -- Score with column path for nested/spanned column structures:**
```r
score_onecol <- function(colpath) {
  function(tt) {
    unlist(cell_values(tt, colpath = colpath), use.names = FALSE)[1]
  }
}
# Sort by female count in arm C (column position determined by full column path)
sort_at_path(tbl, c("RACE", "*", "STRATA1"),
  score_onecol(c("ARM", "C: Combination", "SEX", "F")))
```

**Pattern E -- Pin a specific category last (or first) regardless of score:**

Prefer `jj_complex_scorefun(lastcat = "Other")` (Section 4.2) when junco is available. Without junco:
```r
last_cat_scorefun <- function(x, decreasing, lastcat) {
  mycat <- obj_name(x)
  if (mycat == lastcat) {
    ifelse(isTRUE(decreasing), -Inf, Inf)
  } else {
    cont_n_allcols(x)
  }
}
# Sort by count but always keep "Other" last -- must pass decreasing explicitly
sort_at_path(tbl, "AEBODSYS", last_cat_scorefun, decreasing = TRUE, lastcat = "Other")
```

> Note: `sort_at_path` auto-forwards `decreasing` to score functions that accept it as a formal. The `decreasing = TRUE` in the call is required here so the pin logic (`isTRUE(decreasing)`) works correctly.

**Pattern F -- Alphabetical or character-based sorting:**
```r
alpha_scorer <- function(tt) obj_name(tt)
sort_at_path(tbl, "RACE", alpha_scorer)
# decreasing auto-set to FALSE for character scores
```

### 4.5 Passing Extra Arguments to Score Functions

`sort_at_path()` forwards `...` arguments to `scorefun` if `scorefun` accepts them (or accepts `...`). The `decreasing` argument is also automatically forwarded if `scorefun` has a `decreasing` formal.

```r
my_score <- function(tt, decreasing, threshold) {
  val <- cont_n_allcols(tt)
  if (val < threshold) NA_real_ else val
}
sort_at_path(tbl, "AEBODSYS", my_score, decreasing = TRUE, threshold = 5)
```

---

## 5. Common Post-Processing Recipes

### 5.1 Standard AE Table: Sort SOC and PT by Decreasing Incidence (with Optional Pruning)

This is the most common post-processing pattern for adverse event tables with a `split_rows_by("AEBODSYS") |> summarize_row_groups() |> analyze("AEDECOD")` row structure.

> [!IMPORTANT]
> **Pruning is only included when the spec mandates it.** Consult Section 3.0 first. If the spec has no row-retention rule, omit the `safe_prune_table()` call entirely and sort directly. If the spec states a frequency cutoff (e.g., ≥5%), use `bspt_pruner(fraction = 0.05)`. If the cutoff is a placeholder ("≥xx%"), use the conditional-cutoff pattern from Section 3.0.

**Sort only (no pruning — when the spec has no row-retention rule):**
```r
tbl <- build_table(lyt, adae, alt_counts_df = adsl) |>
  sort_at_path("AEBODSYS", jj_complex_scorefun(), decreasing = TRUE) |>
  sort_at_path(c("AEBODSYS", "*", "AEDECOD"), jj_complex_scorefun(), decreasing = TRUE)
```

**Prune then sort (only when the spec mandates a row-retention rule):**
```r
# Replace <spec_appropriate_pruner> with the pruner from Section 3.0
tbl <- build_table(lyt, adae, alt_counts_df = adsl) |>
  safe_prune_table(prune_func = <spec_appropriate_pruner>) |>
  sort_at_path("AEBODSYS", jj_complex_scorefun(), decreasing = TRUE) |>
  sort_at_path(c("AEBODSYS", "*", "AEDECOD"), jj_complex_scorefun(), decreasing = TRUE)
```

`jj_complex_scorefun()` works at both SOC and PT levels because it uses `cell_values()` directly, avoiding the content-table dependency of `cont_n_allcols`.

**Without junco** — `cont_n_allcols` works at the SOC level (which has `summarize_row_groups()`), but will error at the PT level when PT children are `DataRow`s (the common `analyze("AEDECOD")` case). Use a custom scorer for the inner sort:

```r
pt_scorefun <- function(tt) {
  sum(sapply(row_values(tt), function(cv) cv[1]))
}

# Sort only (no pruning):
tbl <- build_table(lyt, adae, alt_counts_df = adsl) |>
  sort_at_path("AEBODSYS", cont_n_allcols, decreasing = TRUE) |>
  sort_at_path(c("AEBODSYS", "*", "AEDECOD"), pt_scorefun, decreasing = TRUE)

# Or prune then sort (only when spec mandates it):
tbl <- build_table(lyt, adae, alt_counts_df = adsl) |>
  prune_table(prune_func = <spec_appropriate_pruner>) |>
  sort_at_path("AEBODSYS", cont_n_allcols, decreasing = TRUE) |>
  sort_at_path(c("AEBODSYS", "*", "AEDECOD"), pt_scorefun, decreasing = TRUE)
```

### 5.2 Sort by a Single Reference Column (e.g., Placebo Arm)

When the table specification says "sort by incidence in the reference arm":

**With junco:**
```r
# Sort by a specific column via colpath
sort_at_path(tbl, "AEBODSYS",
  jj_complex_scorefun(colpath = c("TRT01A", "Placebo")), decreasing = TRUE)
```

**Without junco:**
```r
# For content-row-based subtables (SOC with summarize_row_groups)
sort_at_path(tbl, "AEBODSYS", cont_n_onecol(j), decreasing = TRUE)
# where j is the integer column index of the reference arm

# For spanned/nested column structures, use column path instead:
ref_col_scorer <- function(tt) {
  ctab <- content_table(tt)
  crow <- tree_children(ctab)[[1]]
  unlist(cell_values(crow, colpath = c("ARM", "B: Placebo")), use.names = FALSE)[1]
}
sort_at_path(tbl, "AEBODSYS", ref_col_scorer, decreasing = TRUE)
```

### 5.3 Sort by Total Column When Using `add_overall_col()`

```r
# If "All" is the last column, use cont_n_onecol with its index
sort_at_path(tbl, "AEBODSYS", cont_n_onecol(ncol(tbl)), decreasing = TRUE)
```

### 5.4 Multi-Level Hierarchical Sort (SOC -> PT -> Grade)

For a 3-level hierarchy `AEBODSYS -> AEDECOD -> AETOXGR`. Pruning is shown conditionally — include it only when the spec mandates a row-retention rule (see Section 3.0).

**With junco:**
```r
tbl <- build_table(lyt, adae, alt_counts_df = adsl)

# Only if spec mandates pruning:
# tbl <- tbl |> safe_prune_table(prune_func = <spec_appropriate_pruner>)

tbl <- tbl |>
  sort_at_path("AEBODSYS", jj_complex_scorefun(), decreasing = TRUE) |>
  sort_at_path(c("AEBODSYS", "*", "AEDECOD"), jj_complex_scorefun(), decreasing = TRUE) |>
  sort_at_path(c("AEBODSYS", "*", "AEDECOD", "*", "AETOXGR"),
    jj_complex_scorefun(), decreasing = TRUE)
```

**Without junco:**
```r
tbl <- build_table(lyt, adae, alt_counts_df = adsl)

# Only if spec mandates pruning:
# tbl <- tbl |> prune_table(prune_func = <spec_appropriate_pruner>)

tbl <- tbl |>
  sort_at_path("AEBODSYS", cont_n_allcols, decreasing = TRUE) |>
  sort_at_path(c("AEBODSYS", "*", "AEDECOD"), cont_n_allcols, decreasing = TRUE) |>
  # Grade rows are DataRows, need custom scorer
  sort_at_path(c("AEBODSYS", "*", "AEDECOD", "*", "AETOXGR"),
    function(tt) sum(unlist(row_values(tt))), decreasing = TRUE)
```

### 5.5 Sorting with Spanning Column Headers (e.g., `grouped_cols_w_diffs()`)

When the column structure uses spanning headers with risk difference columns, `cont_n_allcols` sums across **all** columns including risk difference columns, which may produce unexpected scores.

**With junco (preferred):** `jj_complex_scorefun()` handles this automatically -- it identifies the active treatment columns under `colspan_trt` and scores by the last one, ignoring risk difference columns:

```r
sort_at_path(tbl, "AEBODSYS", jj_complex_scorefun(), decreasing = TRUE)
sort_at_path(tbl, c("AEBODSYS", "*", "AEDECOD"), jj_complex_scorefun(), decreasing = TRUE)
```

**Without junco**, use a column-path-based scorer to target specific treatment arm columns:

```r
score_trt_arms_only <- function(tt) {
  ctab <- content_table(tt)
  crow <- tree_children(ctab)[[1]]
  arms <- c("A: Drug X", "C: Combination", "B: Placebo")
  sum(vapply(arms, function(a) {
    unlist(cell_values(crow, colpath = c("colspan_trt", "*", "ARM", a)),
           use.names = FALSE)[1]
  }, numeric(1), USE.NAMES = FALSE))
}
```

> Note: The column path `c("colspan_trt", "*", "ARM", a)` depends on the specific column layout function used. Verify with `col_paths_summary(tbl)` if using a different column structure.

---

## 6. Debugging Sort and Prune Issues

### 6.1 "No content table" Errors from `cont_n_allcols` / `cont_n_onecol`

These rtables built-in scorers require `summarize_row_groups()` at the corresponding layout position. If the path targets children that are `DataRow`s or subtables without content rows, use `jj_complex_scorefun()` (junco) which works on both, or write a custom scorer using `row_values()` or `cell_values()`.

### 6.2 "Unable to find child" Errors

The path element does not match any child name at that position. Use `table_structure(tbl)` or `row_paths_summary(tbl)` to inspect valid names. Common causes:
- Using a display **label** instead of the structural **name** (check with `obj_name()`).
- Missing the analysis variable name in the path (e.g., `"AGE"` must appear even if its label row is hidden).
- The subtree was already removed by pruning.

### 6.3 Exploring Score Function Inputs with `browser()`

Insert `browser()` at the top of your score function to interactively inspect what `tt` looks like:

```r
debug_scorer <- function(tt) {
  browser()
  # Inspect: class(tt), obj_name(tt), content_table(tt), row_values(tt), cell_values(tt)
  cont_n_allcols(tt)
}
sort_at_path(tbl, "AEBODSYS", debug_scorer)
```

### 6.4 Verifying Sort Results

After sorting, use `row_paths_summary(tbl)` to confirm the new order, or print the table and visually inspect. For programmatic verification:

```r
# Extract the names of SOC children in their current order
soc_kids <- tree_children(tt_at_path(tbl, "AEBODSYS"))
vapply(soc_kids, obj_name, "")
```

---

## 7. Relationship to Layout-Time Ordering

Some ordering requirements are better handled at layout time rather than post-build:

| Requirement | Approach |
|---|---|
| Fixed, known level order (e.g., severity grades) | `reorder_split_levels(neworder = ...)` in `split_fun` |
| Drop unobserved levels | `drop_split_levels` in `split_fun` |
| Keep specific levels only | `keep_split_levels(only = ...)` in `split_fun` |
| Data-driven frequency ordering | **Post-build `sort_at_path()`** (this skill) |
| Remove empty subtrees | **Post-build `safe_prune_table()`** (this skill) |
| Remove subtrees below a count threshold | **Post-build `safe_prune_table(low_obs_pruner(...))`** (this skill) |
| Remove rows below a percentage threshold | **Post-build `safe_prune_table(bspt_pruner(...))`** (this skill) |

**Rule of thumb:** If the order is known before tabulation, use `split_fun`. If the order depends on computed cell values, use `sort_at_path()` after `build_table()`.
