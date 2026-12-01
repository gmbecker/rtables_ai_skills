# Legacy Fallbacks (Era A — No Junco)

> **Purpose**: Best-effort fallback rules for environments where junco is
> not installed. Loaded only when `version_cohorts.md` classifies the
> environment as Era A. The skill files are not designed for this era;
> upgrading to a junco-available environment is strongly recommended.

---

## Era A Classification

```
Era A — No junco installed
  Includes both pre-modern (no tern) and modern-without-junco (tern available)
```

### Capability Flags (Era A)

| Flag | Boundary |
|---|---|
| `rt_make_split_fun` | rtables ≥ 0.6.0 |
| `rt_col_core_split` | rtables ≥ 0.6.8 |
| `rt_robust_pathing` | rtables ≥ 0.6.13 |
| `fmt_Nxx` | formatters ≥ 0.5.6 |
| `fmt_sas_round` | formatters ≥ 0.5.11 |
| `tern_available` | tern installed and ≥ 0.8.3 |
| `tern_old_removed` | tern ≥ 0.9.4 |
| `tern_cmh_default_fmt` | tern ≥ 0.9.10 |

---

## Fallback Catalog

All fallbacks from `version_cohorts.md` Section 3 also apply in Era A.
The entries below cover the additional fallbacks specific to having
no junco at all.

### Column Structure

**F-COL-1: No junco column generators** (`junco_available` = FALSE)

Fallback: Use the pure-rtables fallback pattern documented in each
archetype's "Fallback (pure rtables)" column in col_struct_layout.md §2.1.

Prerequisite: `rt_col_core_split` must be TRUE for the column-space
`make_split_fun` fallbacks. If FALSE (rtables < 0.6.8), only simple
`split_cols_by` chains are available — no custom column topologies.

**F-COL-3: No `"N=xx"` format** (`fmt_Nxx` = FALSE)

Fallback: Use `colcount_format = "(N=xx)"` or omit column counts.

### Row Structure

**F-ROW-2: No robust pathing** (`rt_robust_pathing` = FALSE)

Fallback: Construct paths manually using known split variable names and
factor levels. Avoid wildcard (`"*"`) path resolution. Test paths with
`tryCatch(tt_at_path(tt, path), error = ...)` instead of
`tt_row_path_exists`.

### Analysis Functions

**F-AFUN-1: No junco** (`junco_available` = FALSE)

Affects: All junco function recommendations in select_afuns §3.

Fallback: Use tern equivalents directly:
- `a_freq_j` → `tern::a_count_occurrences` or custom afun with
  `tern::s_count_values`
- `a_summarize_ancova_j` → `tern::summarize_ancova` layout function
- `a_rbmi_lsmeans` → requires custom afun
- `safe_prune_table` → `rtables::prune_table` directly (guard against
  empty result)
- `jj_complex_scorefun` → write score functions manually per
  introspection_sort_prune.md §4.4

**F-AFUN-4: No `tern::a_summary` with `.formats = "default"`** (`tern_cmh_default_fmt` = FALSE)

Fallback: Pass explicit `.formats` list to `a_summary` via `extra_args`.

**F-AFUN-6: tern pre-0.9.4 API** (`tern_old_removed` = FALSE)

Affects: `summarize_vars` (renamed `analyze_vars`), `a_compare`
(replaced by `a_summary(compare=TRUE)`), `na_level` (replaced by
`na_str`), `indent_mod` (replaced by `.indent_mods`).

Fallback: Use the old names/arguments.

### Dynamic Decimal Precision

**F-FMT-3: No `round_type = "sas"`** (`fmt_sas_round` = FALSE)

Fallback: Use R's default rounding or implement SAS rounding manually.

### Post-Build Operations

**F-POST-1: No `safe_prune_table`** (`junco_available` = FALSE)

Fallback: Use `rtables::prune_table` directly. Guard against empty
result:
```r
pruned <- prune_table(tt, prune_func = my_pruner)
if (is.null(pruned) || nrow(pruned) == 0) {
  message("Pruning removed all rows; returning unpruned table")
  pruned <- tt
}
```

**F-POST-2: No `jj_complex_scorefun`** (`junco_available` = FALSE)

Fallback: Write score functions manually:
```r
score_manual <- function(tt) {
  cv <- cell_values(tt)
  if (length(cv) == 0) return(0)
  sum(unlist(cv[[1]]))
}
```
For non-spanning layouts, `cont_n_allcols` (rtables built-in) is the
direct equivalent.

**F-POST-3: No `bspt_pruner` / `count_pruner`** (`junco_available` = FALSE)

Fallback: Write a custom pruning function:
```r
my_pruner <- function(tt) {
  vals <- unlist(cell_values(tt))
  all(vals == 0)
}
```

---

## Era A Workflow

### With tern (rtables ≥ 0.6.0, tern installed)
1. Apply F-AFUN-1 globally — all junco references become tern or manual.
2. Apply F-COL-1 — all column structures use pure rtables patterns.
3. Apply F-POST-1, F-POST-2, F-POST-3 — all post-build utilities manual.
4. Check `rt_col_core_split`: if FALSE (rtables < 0.6.8), only simple
   `split_cols_by` chains work.
5. Check `fmt_Nxx`: if FALSE, use `"(N=xx)"` or omit column counts.
6. Check `tern_old_removed`: if FALSE, use old tern API names.
7. Check `fmt_sas_round`: if FALSE, apply F-FMT-3.
8. Also apply all version_cohorts.md §3 fallbacks.

### Without tern (pre-modern)
All analysis functions must be custom. Extremely limited.
- rtables < 0.6.0: no `make_split_fun`, no `.spl_context` root row,
  no `colcount_format`.
- rtables 0.6.0+: basic table programming possible but no column
  generators, no tern analysis functions.
