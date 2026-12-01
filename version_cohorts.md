# Version Cohort Adaptation Layer — non-Era-D environments. Loaded by orchestrator Stage 1.

## 1. Cohort Classification

Match detected versions against these boundaries. Check in order; stop
at the first match.

```
Era D — Full surface (zero fallbacks needed)
  rtables ≥ 0.6.17 AND junco ≥ 0.1.7

Era C — Column generators available, some late features missing
  junco ≥ 0.1.6 AND junco < 0.1.7

Era B — junco early (no column generators)
  junco installed AND junco < 0.1.6

Era A — Legacy (no junco)
  junco not installed → load legacy_fallbacks.md

If no era matches, the installation is out of sync — report the
detected versions and proceed with the lowest era whose boundary
constraints are partially met.
```

---

## 2. Era-Specific Workflow Modifications

### Era C (junco ≥ 0.1.6 AND junco < 0.1.7)
Column generators and most afuns work. Always apply:
1. F-ROW-1, F-CUSTOM-1 through F-CUSTOM-4 (`at_sibling` not available).
2. F-AFUN-3 (adaptive 3-tier methods not available).
3. All other skill file guidance applies as-written.

### Era B (junco installed AND junco < 0.1.6)
Column generators, `at_sibling`, and adaptive 3-tier methods are all
unavailable. Always apply:
1. F-COL-1 (no column generators) for all column structure work.
2. F-ROW-1, F-CUSTOM-1 through F-CUSTOM-4 (`at_sibling` not available).
3. F-AFUN-3 (adaptive 3-tier methods not available).

Additionally, check these version-dependent flags:

| Flag | Boundary | If FALSE apply |
|---|---|---|
| `rt_formats_var` | rtables ≥ 0.6.15 | F-FMT-1 |
| `fmt_default_label` | formatters ≥ 0.5.12 | F-FMT-2 |
| `junco_two_tier` | junco ≥ 0.1.2 | F-AFUN-2 |
| `rt_restrict_facets` | rtables ≥ 0.6.16 | F-COL-2 |

### Era A (no junco)
Load [`legacy_fallbacks.md`](./legacy_fallbacks.md) for best-effort
guidance. The skill files are not designed for this era.

---

## 3. Fallback Catalog (Eras B and C)

The skill files assume Era D. Apply the corresponding fallback instead
of the skill file's primary recommendation when a feature is unavailable.

### 3.1 Column Structure (`col_struct_layout.md`)

**F-COL-1: No junco column generators** (all eras < C)

Affects: Archetypes 1–4 and §8.1–8.7 (all `grouped_cols_w_diffs`,
`grouped_cols_w_subgrps`, `shift_tbl_col_struct`, `some_v_all_col_struct`,
`make_multicomp_splfun`, `stats_in_cols_setup`).

Fallback: Use the pure-rtables fallback pattern documented in each
archetype's "Fallback (pure rtables)" column in col_struct_layout.md §2.1.
All 6 archetypes have explicit fallback chains using `split_cols_by`,
`add_combo_levels`, and `make_split_fun` with `core_split`.

**F-COL-2: No `restrict_facets`** (Era B with rtables < 0.6.16)

Affects: `some_v_all` patterns (col_struct §5, combo_levels §4.1/§6.2).

Fallback: Use `add_combo_levels` with explicit `combodf` instead of
`restrict_facets`-based composition. The `combodf` must enumerate all
desired virtual levels manually.

### 3.2 Row Structure (`row_struct_layout.md`)

**F-ROW-1: No `at_sibling`** (all eras < D)

Affects: Archetypes 11–12 (asymmetric-depth multi-section layouts),
row_struct §3.2–3.3.

Fallback (two options):
- **Preferred — two-tier afun**: Collapse the multi-section layout into
  a single `split_rows_by` terminated by `a_two_tier` (junco ≥ 0.1.2) or
  a hand-rolled two-tier afun (custom_afuns.md Tier 2 escalation) that
  conditionally produces different row sets per facet level. This avoids
  the nesting-depth mismatch entirely.
- **Structural — `nested = FALSE`**: Use `nested = FALSE` on
  `split_rows_by` / `analyze` to create top-level siblings. Produces the
  same row tree topology but without anchor-point semantics. Limitations:
  `label_pos` does not auto-resolve to `"visible"`; subgroup-ready
  multi-section patterns require manual `section_div` management.

### 3.3 Analysis Function Selection (`select_afuns.md`)

**F-AFUN-2: No `a_two_tier` / `a_maxlev`** (Era B with junco < 0.1.2)

Affects: select_afuns §3 two-tier and max-level patterns.

Fallback: Use the two-tier afun approach described in custom_afuns.md
(Tier 2 escalation) — write a custom afun that conditionally calls
different analysis logic based on the row split level.

**F-AFUN-3: No `a_three_tier` / adaptive proportion methods** (all eras < D)

Affects: `a_three_tier`, `a_cond_proportion_j`, `a_proportion_diff_mf`,
`a_test_proportion_diff_mf`, `a_combo_prop_diff_pval_mf`,
`a_summary_j_with_exclude`, `a_summarize_mmrm_with_exclude`,
`a_sum_ratio_j`.

Fallback: For `a_three_tier`, nest two `a_two_tier` calls (if available)
or use the custom afun escalation ladder. For adaptive proportion methods,
use the non-adaptive equivalents (`a_proportion_ci_logical` +
`a_proportion_diff_j` + `a_test_proportion_diff`) with a fixed method
rather than adaptive method selection.

### 3.4 Custom Analysis Functions (`custom_afuns.md`)

**F-CUSTOM-1: No `c(rvs1, rvs2)`** (all eras < D)

Affects: Pattern 2B (vertical stacking of RowsVerticalSection objects),
custom_afuns §3.3.

Fallback: Use `in_rows(.list = c(as.list(rvs1), as.list(rvs2)))` to
manually merge two RVS results. Formats and labels must be set explicitly
on each `rcell` rather than relying on RVS-level accessors.

**F-CUSTOM-2: No RVS accessors** (all eras < D)

Affects: Pattern 2C (post-call modification of RowsVerticalSection),
custom_afuns §3.1/§3.4.

Fallback: Modify cell values before constructing the RVS. Call the
underlying `s_*` function, manipulate the named list, then pass to
`in_rows()`.

**F-CUSTOM-3: No `.alt_df*` fallback** (all eras < D)

Affects: custom_afuns §5.2 — requesting `.alt_df_full` etc. when
`alt_counts_df` is not specified in `build_table`.

Fallback: Always pass `alt_counts_df` explicitly in `build_table()`, even
for subject-level tables where `alt_counts_df = df`.

**F-CUSTOM-4: cfun `.ref_group` broken** (all eras < D)

Affects: Tier 4 bridge pattern (custom_afuns §4) — content functions
receiving `.ref_group`.

Fallback: Do not rely on `.ref_group` in `cfun`/`summarize_row_groups`.
Use `get_ref_info` (junco) or `.spl_context`-based reference group
extraction instead.

### 3.5 Dynamic Decimal Precision (`select_afuns.md` §4.2)

**F-FMT-1: No `formats_var`** (Era B with rtables < 0.6.15)

Affects: `analyze(formats_var = "fmt_d", na_strs_var = "na_d")` pattern
for per-row dynamic format lookup.

Fallback: Use `extra_args = list(.formats = ...)` with a fixed format
list, or write a custom afun that reads the format from the data and
applies it internally via `in_rows(.list = ..., .formats = ...)`.

**F-FMT-2: No `"default"` format label** (Era B with formatters < 0.5.12)

Affects: `tern::a_summary(.formats = "default")` pattern for inheritable
format labels.

Fallback: Pass explicit `.formats` named list to `a_summary` via
`extra_args`. The `"default"` label is not recognized by formatters
< 0.5.12 and will cause an error.
