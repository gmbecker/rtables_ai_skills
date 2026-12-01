# Partial Version Surface: rtables + junco + tern + formatters + rbmi

> **Status**: Draft — derived from NEWS.md analysis of all five packages.
> Feature availability claims below are based on NEWS.md entries; actual
> behavioral availability may differ from the version where a feature was
> first mentioned (e.g., a feature may have been present but undocumented
> earlier, or may have had breaking changes after introduction).

---

## 1. rtables Version Surface

### 1.1 Structural / Layout API

| Feature | Introduced | Skill File(s) Affected | Notes |
|---|---|---|---|
| `at_sibling` on `split_rows_by*` and `analyze` | **0.6.17** | row_struct §3.2–3.3, orchestrator Archetype 11 | Also added `get_anchor_list()` (renamed `get_row_anchor_list` in skill files). `label_pos = "default"` resolves to `"visible"` when `at_sibling` is non-NULL. |
| `restrict_facets` function factory | **0.6.16** (first), re-exported **0.6.17** | col_struct §5, combo_levels §4.1/§6.2, row_struct §5.4 | Core building block for `some_v_all` fallback patterns and combo level composition. |
| `c()` method for `RowsVerticalSection` | **0.6.17** | custom_afuns §3.3 (Pattern 2B) | Enables `c(rvs1, rvs2)` vertical stacking. Before 0.6.17, manual `in_rows(.list = c(list1, list2))` merging was required. |
| `RowsVerticalSection` accessors (`row_cells`, `obj_format`, `obj_na_str`, `cell_values`) | **0.6.17** | custom_afuns §3.1, §3.4 | Exported for the first time; enables Pattern 2C post-call modification. |
| `splv_extra`, `splv_extra<-`, `value_expr` exported | **0.6.17** | col_struct §5 (custom split internals) | Previously internal; needed for advanced `make_split_fun` `core_split` patterns. |
| `.alt_df*` family returns `df` subsets when `alt_counts_df` not specified | **0.6.17** | custom_afuns §5.2 | Before 0.6.17, omitting `alt_counts_df` caused errors when afun requested `.alt_df_full` etc. |
| Content functions receive correct `.ref_group` | **0.6.17** (bug fix) | custom_afuns §4 (Tier 4 bridge) | Before 0.6.17, `.ref_group` in `cfun` was always a 0-row data.frame. |
| `tt_normalize_row_path` (wildcard resolution) | **0.6.13** | introspection §1.5 | Resolves `"*"` wildcards to concrete paths. |
| `tt_row_path_exists` | **0.6.13** | introspection §1.5 | Tests path existence with optional type restriction. |
| `parent_name` argument on `split_rows_by*` and `analyze*` | **0.6.13** | introspection §1.2 | Manual control of subtable names in paths. |
| Guaranteed unique sibling names (auto `"[i]"` suffix) | **0.6.13** | introspection §1.4, row_struct §7.7 | Before 0.6.13, duplicate sibling names caused ambiguous paths. |
| `section_div_at_path` and `section_div_at_path<-` (with wildcard support) | **0.6.13** | introspection §1.5 (tangential) | Path-based section divider manipulation. |
| `.alt_df_full` special argument | **0.6.12** | custom_afuns §5.2 | Always the full unsplit `alt_counts_df`. Safe when row-split vars absent from `alt_counts_df`. |
| Score/pruning functions accept extra `...` args from `sort_at_path`/`prune_table` | **0.6.12** | introspection §4.5 | Score functions can accept `decreasing` and custom args. |
| `make_split_fun` `core_split` works in column space | **0.6.8** | col_struct §5, Archetype 6 | Before 0.6.8, `core_split` only worked for row splits. Requires `subset_exprs` in column space. |
| Higher-order (non-leaf) column count display | **0.6.8** | col_struct §7.2 | `facet_colcount`, `facet_colcounts_visible` getters/setters. |
| `split_cols_by*` accept `show_colcounts` and `colcount_format` | **0.6.8** | col_struct §3.2 | Per-split-level column count control. |
| `top_level_section_div` on `basic_table` | **0.6.7** | row_struct §4.3, orchestrator §5 | Section dividers for top-level row sections. |
| `make_split_fun` | **0.6.0** | col_struct §5, row_struct §5.4, combo_levels §4 | The foundational custom split function factory. |
| `basic_table` accepts `colcount_format` | **0.6.0** | col_struct §3.1 | Global column count format (e.g., `"N=xx"` vs `"(N=xx)"`). |
| `cont_n_allcols` / `cont_n_onecol` error on missing content table | **0.6.0** | introspection §4.3, §6.1 | Before 0.6.0, returned `NA` silently. |
| `sort_at_path` informative errors | **0.6.0** (improved **0.6.7**) | introspection §6.2 | Better diagnostics for path resolution failures. |
| `.spl_context` includes root row | **0.6.0** | custom_afuns §6.1 | `full_parent_df[[1]]` is the full unsplit `df`. |
| `trim_levels_to_map` | **0.4.0** (also **0.3.8.9001**) | col_struct §4, row_struct §5.1, combo_levels §4 | Prescriptive hierarchical level restriction. |
| `value_at` and `cell_values` methods for `TableRow` | **0.4.0** | introspection §2.1 | Enables use in score/prune functions. |
| `.spl_context` optional argument for split/analysis/content functions | **0.4.0** | custom_afuns §6, select_afuns §2.4 | The foundational context-awareness mechanism. |
| `add_combo_levels` split function | **0.3.8** era | combo_levels §1.1–1.2 | Virtual combination facets. |
| `section_div` on `split_rows_by*` | **0.5.1.5** | row_struct §4.3 | Per-split section dividers. |
| `page_by` on `split_rows_by` | **0.6.2** era (major fixes) | row_struct §4.3, Archetypes 17–18 | `page_by` machinery had major regressions fixed in 0.6.2. |
| `formats_var` and `na_strs_var` on `analyze` | **0.6.15** | select_afuns §4.2, custom_afuns BB4 | Per-row dynamic format/na_str lookup from data columns. Omitted from NEWS (only `round_type` was documented for 0.6.15). |
| `ref_group` no longer reordered in column splits | **0.6.6** | col_struct §2 | **Behavioral change**: previously `ref_group` was moved to first position; now column order matches factor levels. Code relying on ref_group being first column must be updated. |
| `result_df_specs()` removed; `as_result_df()` params refactored | **0.6.11** | introspection §2 (tangential) | `as_strings`/`as_viewer` → `data_format`; `as_is`/`simplify` merged. |
| `linesep` argument renamed to `hsep` | **0.5.1** | (rendering) | Affects `toString` and related functions. Inherited from formatters rename. |
| `split_cols_by_multivar` `extra_args` | **0.6.1** | col_struct §3.4, custom_afuns BB4 | Per-column-variable argument injection. |

### 1.2 Rendering / Export

| Feature | Introduced | Notes |
|---|---|---|
| `"default"` format label (inheritable) | formatters **0.5.12** | Enables `analyze(format = vars_fmt)` override pattern. |
| `"N=xx"` format string | formatters **0.5.6** | Required by most clinical shells (`colcount_format = "N=xx"`). |
| TrueType font support in pagination | formatters **0.5.8** | Affects `export_as_pdf`, `paginate_table` line calculations. |
| `round_type = "sas"` | formatters **0.5.11** | SAS-compatible rounding (5 goes up). |


---

## 2. junco Version Surface

### 2.1 Column Structure Generators

| Feature | Introduced | Skill File(s) Affected | Notes |
|---|---|---|---|
| `grouped_cols_w_diffs()` | **0.1.6** | col_struct §8.1, Archetype 1, orchestrator Contract 2 | Auto-injects `ref_path`. Multi-comparator support added in 0.1.6. |
| `grouped_cols_w_subgrps()` | **0.1.6** | col_struct §8.2, Archetype 2 | Treatment arms subdivided by subgroups. |
| `shift_tbl_col_struct()` | **0.1.6** | col_struct §8.3, Archetype 3 | Standard shift table column layout. |
| `some_v_all_col_struct()` | **0.1.6** | col_struct §8.4, Archetype 4, combo_levels §6 | Non-mutually-exclusive overlapping subset columns. |
| `make_multicomp_splfun()` | **0.1.6** | col_struct §8.6 | Low-level multi-comparator split function engine. |
| `stats_in_cols_setup()` | **0.1.6** (renamed from `postfun_eq5d`) | col_struct §8.7, select_afuns §3 (`column_stats`) | Post-processing hook for stats-in-columns layouts. Renamed in 0.1.7. |
| `create_colspan_var()` / `create_colspan_map()` | **0.1.6** or earlier | col_struct §8.5, orchestrator Contract 1 | Spanning variable helpers. Present since at least 0.1.2 (not explicitly in NEWS). |
| Multi-comparator functionality | **0.1.6** | col_struct §8.1 | Arbitrary comparison matrices via `comp_map`. |

### 2.2 Analysis Functions (afun/cfun)

| Function | Introduced | Skill File(s) Affected | Key Version Changes |
|---|---|---|---|
| `a_freq_j` | **0.1.1** (initial release) | select_afuns §3, a_freq_j_usage | `"unique_fraction"` stat added in **0.1.7**. Factor assertion on `.var` added in **0.1.7**. `id` argument assertions added in **0.1.7**. Risk diff fix for combined column facets in **0.1.6**. |
| `a_freq_j_with_exclude` | **0.1.2** | a_freq_j_usage §10 | Row-level exclusion wrapper. |
| `a_freq_combos_j` | **0.1.1** or earlier | other_afuns §1.1 | Cumulative/cycle period columns. |
| `a_freq_subcol_j` | **0.1.1** or earlier | other_afuns §1.2 | Sub-column conditional event filtering. |
| `a_freq_resp_var_j` | **0.1.1** or earlier | other_afuns §1.3 | `.formats` and `na_str` params added in **0.1.6**. Ellipsis removed in **0.1.7**. |
| `a_maxlev` | **0.1.2** | other_afuns §2.1 | Per-subject maximum of ordered factor. No diff-col support. |
| `a_two_tier` | **0.1.2** | other_afuns §2.2 | Selective 2-level drill-down. |
| `a_three_tier` | **0.1.7** | other_afuns §2.3 | Extension to 3 nested levels. Not available before 0.1.7. |
| `a_summarize_ex_j` | **0.1.1** or earlier | other_afuns §3.1 | Exposure summary with optional ANCOVA/t-test. |
| `column_stats` | **0.1.1** or earlier | other_afuns §4.1 | Stats-in-columns layout afun. |
| `a_diff_means` | **0.1.6** | other_afuns §4.2 | Difference in means. Silently returns NULL in non-nested diff branches. |
| `a_summary_j_with_exclude` | **0.1.7** | other_afuns §4.3 | `tern::a_summary` wrapper with row exclusion. Not available before 0.1.7. |
| `a_summary_subset` | **0.1.6** (renamed from `a_summary_j`) | other_afuns §4.4 | Filtered subset summary. Renamed in 0.1.6. |
| `c_summary_subset_label` | **0.1.6** (updated) | other_afuns §4.4 | `.spl_context` arg removed, `subset_expr` renamed to `filter_expr` in 0.1.6. |
| `a_sum_ratio_j` | **0.1.7** | other_afuns §4.5 | Sums and ratios. Not available before 0.1.7. |
| `a_summarize_ancova_j` | **0.1.1** or earlier | other_afuns §5.1 | Combined-group support (`method_combo`) added in **0.1.6**. `n_fit` stat renamed from `n` in **0.1.6**. |
| `a_summarize_mmrm` | **0.1.1** or earlier | other_afuns §5.2 | MMRM repeated measures. |
| `a_summarize_mmrm_with_exclude` | **0.1.7** | other_afuns §5.2 | MMRM with row exclusion. Not available before 0.1.7. |
| `a_lsmeans` | **0.1.1** or earlier | other_afuns §5.3 | Pre-fitted LS means tabulation. |
| `a_rbmi_lsmeans` | **0.1.1** or earlier | other_afuns §5.4 | RBMI pooled LS means. |
| `a_proportion_ci_logical` / `_factor` | **0.1.1** or earlier | other_afuns §6.1 | Proportion CI. |
| `a_proportion_diff_j` | **0.1.1** or earlier | other_afuns §6.2 | Risk difference vs reference. `cmh_sato`, `cmh_mn` methods added in **0.1.2**. |
| `a_test_proportion_diff` | **0.1.1** or earlier | other_afuns §6.3 | Hypothesis test for proportion diff. |
| `a_cond_proportion_j` | **0.1.7** | adaptive_prop §2 | Adaptive Wald/Clopper-Pearson. Not available before 0.1.7. |
| `a_proportion_diff_mf` | **0.1.7** | adaptive_prop §3 | Mantel-Fleiss adaptive estimation. Not available before 0.1.7. |
| `a_test_proportion_diff_mf` | **0.1.7** | adaptive_prop §4 | Mantel-Fleiss adaptive test. Not available before 0.1.7. |
| `a_combo_prop_diff_pval_mf` | **0.1.7** | other_afuns §6.4 | Combined prop + diff + pval with MF. Not available before 0.1.7. |
| `a_odds_ratio_j` | **0.1.1** or earlier | other_afuns §6.5 | Odds ratio. |
| `a_relative_risk` | **0.1.1** or earlier | other_afuns §6.6 | Stratified relative risk (CMH). |
| `a_cmhrms_j` / `_with_exclude` | **0.1.2** | other_afuns §6.7 | CMH row mean scores test. |
| `a_eair100_j` | **0.1.1** or earlier | eair_usage §3 | Extra statistics and `num_p_year` scaling added in **0.1.7**. Risk diff fix for combined facets in **0.1.6**. |
| `a_eair_strat_j` | **0.1.1** or earlier | eair_usage §4 | Stratified EAIR. |
| `a_patyrs_j` | **0.1.1** or earlier | eair_usage §2 | Total patient-years. |
| `a_summarize_aval_chg_diff_j` | **0.1.1** or earlier | aval_chg_diff_usage | 3-column lab/vitals + diff. |
| `a_event_free` | **0.1.1** or earlier | other_afuns §7.3 | Milestone KM survival. |
| `resp01_acfun` family | **0.1.1** or earlier | other_afuns §8.1–8.3 | RESP01 response tables. |
| `prop_table_afun` | **0.1.1** or earlier | other_afuns §7.1 | Proportion table. |
| `ac_blank_line` | **0.1.6** (exported) | other_afuns §10.2 | Was internal before 0.1.6. |
| `cmp_cfun` | **0.1.1** or earlier | other_afuns §9.1 | Study visit compliance. |
| `lsmeans_wide_cfun` | **0.1.6** (exported) | other_afuns §9.2 | Wide-format ANCOVA LS means. |

### 2.3 Utility / Infrastructure

| Feature | Introduced | Skill File(s) Affected | Notes |
|---|---|---|---|
| `safe_prune_table` | **0.1.1** or earlier | introspection §3.1 | Wraps `prune_table` with empty-table guard. |
| `jj_complex_scorefun` | **0.1.1** or earlier | introspection §4.2 | Spanning-header-aware score function constructor. |
| `bspt_pruner` | **0.1.1** or earlier | introspection §3.3.1 | Percentage-based row pruning. |
| `count_pruner` | **0.1.1** or earlier | introspection §3.3.1 | Count-based row pruning. |
| `remove_rows` | **0.1.1** or earlier | introspection §3.3.1 | Label-based row removal. |
| `make_combo_splitfun` | **0.1.1** or earlier | row_struct Archetype 13, combo_levels §4.2 | Convenience combo split function. |
| `get_ref_info` | **0.1.1** or earlier | custom_afuns §4 (Tier 4) | Fixed for `ref_path = NULL` in **0.1.7**. Fixed for "overall" column in **0.1.7**. Updated path matching in **0.1.7**. |
| `insert_blank_line` | **0.1.1** or earlier | row_struct §4.3 | Layout-level blank line insertion. |
| `fmt_spec_var_d` / `fmt_spec_df_d` / `fmt_spec_single_d` | **0.1.7** | select_afuns §4.2 | Varying decimal precision utilities. Not available before 0.1.7. |
| `format_sigfig_j` | **0.1.7** | select_afuns §4.2 | Significant figures formatting. Not available before 0.1.7. |
| `factor_by_order` | **0.1.7** | (data prep utility) | Factor creation preserving data order. |
| `h_get_cur_trt_grp` (replaces `h_get_trtvar_refpath`) | **0.1.7** | (internal, affects all comparative afuns) | Internal refactor; user-facing behavior unchanged. |
| `in_column` (renamed from `in_ref_col`) | **0.1.7** | (internal, custom afun helpers) | `ref_path` arg renamed to `col_path`. |
| `cur_col_split_path` | **0.1.7** | (internal, custom afun helpers) | New helper for column split context. |

### 2.4 Deprecations / Removals

| Function | Status | Version | Replacement |
|---|---|---|---|
| `a_coxph_hr` | `deprecate_stop` | **0.1.7** | `tern::coxph_pairwise()` / `tern:::a_coxph_pairwise()` |
| `a_kaplan_meier` | `deprecate_stop` | **0.1.7** | `tern::a_surv_time()` |
| `s_proportion_diff_j` | Removed | **0.1.7** | `tern::s_proportion_diff()` directly; `label`/`conf_level` moved to `a_proportion_diff_j` |
| `filter_df_prior_afun`, `a_summary_diff_mvars`, `a_summary_diff_mvars_label` | Removed | **0.1.7** | No replacement; functionality subsumed by other patterns. |
| `prepend_label_cell` | Refactored | **0.1.7** | Only `RowsVerticalSection` input now supported (previously accepted other types). |
| `jjcsformat_count_denom_fraction` / `jjcsformat_fraction_count_denom` | Behavior changed | **0.1.7** | New behavior; `_legacy` variants added for backward compatibility. |
| Factor assertion on `.var` in `s_freq_j` / `a_freq_j` | Added | **0.1.7** | `.var` must be a factor; character vectors now error. |
| `id` argument assertions in `a_freq_j` / `s_freq_j` | Added | **0.1.7** | Stricter validation; previously accepted invalid `id` values silently. |
| Ellipsis removed from `a_freq_resp_var_j` | Removed | **0.1.7** | Calls passing `...` arguments will error. |
| `rbmi_analyse`, `make_rbmi_cluster`, `par_lapply` | Deprecated | **0.1.7** | `rbmi` equivalents |
| `s_coxph_hr` | Deprecated | **0.1.7** | `tern:::s_coxph_pairwise()` |
| `postfun_eq5d` | Renamed | **0.1.7** | `stats_in_cols_setup` |
| `a_summary_j` | Renamed | **0.1.6** | `a_summary_subset` |
| `c_summary_subset_label` API changed | Breaking | **0.1.6** | `.spl_context` arg removed; `subset_expr` renamed to `filter_expr`. |
| `s_diff_mean_ci` | Renamed | **0.1.6** | `s_diff_means`; new statistics added. |
| `s_ancova_j` return value `n` → `n_fit` | Breaking | **0.1.6** | Code referencing `n` stat from `s_ancova_j` must use `n_fit`. |
| `s_test_proportion_diff` and helpers | Removed | **0.1.2** | Moved to `tern` package. |


---

## 3. tern Version Surface

The skill files use tern primarily as a **leaf dependency** — junco wraps or
delegates to tern functions internally, and the skill files recommend tern
functions directly only when junco has no equivalent (e.g., `tern::a_summary`
for continuous descriptive statistics). The version-sensitive surface is
therefore narrower than for rtables or junco.

### 3.1 Features Referenced by Skill Files

| Feature | Introduced | Skill File(s) Affected | Notes |
|---|---|---|---|
| `a_summary` (refactored, no `make_afun`) | **0.9.8** | select_afuns §3 | Major refactor in 0.9.8 removed `make_afun` dependency. Earlier versions used `make_afun` internally. |
| `a_summary` accepts `format`, `formats_var`, `na_strs_var` | **0.9.10** | select_afuns §4.2 (Pattern B) | Enables `analyze(formats_var = "fmt_d")` for parameter-specific precision. |
| `.formats = "default"` string label support | **0.9.10** | select_afuns §4.2 | When `.formats = "default"`, stats get the `"default"` format label, enabling layout-level format override. Requires formatters ≥ 0.5.12. |
| `diff_est_ci` statistic in `s_proportion_diff` | **0.9.11** | (used internally by junco `a_freq_j` risk diff) | Combined 3-element vector (diff, lcl, ucl). |
| `mantel_fleiss_crit()` | **0.9.11** | (used internally by junco `a_proportion_diff_mf`) | Mantel-Fleiss criterion check. |
| `cmh_sato` method in `estimate_proportion_diff` | **0.9.10** | select_afuns §3 (via junco) | CMH with Sato variance. Also added to `test_proportion_diff` in 0.9.11. |
| `cmh_mn` method in `estimate_proportion_diff` | **0.9.10** | select_afuns §3 (via junco) | CMH with Miettinen-Nurminen. |
| `uncond_exact_diff` method in `estimate_proportion_diff` | **0.9.11** | select_afuns §3 (via junco) | Unconditional exact CI for proportion diff. |
| `cmh_wh` method in `test_proportion_diff` | **0.9.10** | select_afuns §3 (via junco) | CMH with Wilson-Hilferty transformation. |
| `weights_emmeans` in `summarize_ancova` | **0.9.8** | other_afuns §5.1 (via junco `a_summarize_ancova_j`) | Passed to `emmeans::emmeans()`. |
| `lsmean_se`, `lsmean_ci`, `lsmean_diffci` stats in `s_ancova` | **0.9.11** | other_afuns §5.1 (via junco) | LS means statistics. `lsmean_diffci` renamed to `lsmean_diff_with_ci` in junco 0.1.7. |
| `s_ancova` exported | **0.9.11** | (used internally by junco) | Was internal before 0.9.11. |
| `a_surv_time` (replacement for junco `a_kaplan_meier`) | **0.7.1** era | select_afuns §3 | Long-standing; the junco deprecation in 0.1.7 redirects here. |
| `coxph_pairwise` (replacement for junco `a_coxph_hr`) | **0.7.1** era | select_afuns §3 | Long-standing. |
| Risk difference column via `riskdiff` argument | **0.9.0** | (tern-native, not used by skill files) | Skill files use junco's `riskdiff`/`ref_path` pattern instead. |
| `strata` variables must be factors in `s_proportion_diff` | **0.9.11** | (affects junco internally) | Character strata may not error but can silently produce wrong results in some methods. Always use factor strata. |

### 3.2 Breaking Changes and Deprecation Timeline

| Function/Argument | Type | Version | Details |
|---|---|---|---|
| MMRM moved to `tern.mmrm` | **Breaking** | **0.7.7** | `fit_mmrm`, `g_mmrm_diagnostic`, and related functions removed from tern. |
| `s_coxreg` / `summarize_coxreg` refactored | **Breaking** | **0.8.2** | Refactored to work with new `a_coxreg` analysis function. |
| `summarize_vars` / `control_summarize_vars` | Deprecated **0.8.5**, removed **0.9.4** | **0.9.4** | Renamed to `analyze_vars` / `control_analyze_vars`. |
| `a_compare` | Deprecated **0.8.5**, removed **0.9.4** | **0.9.4** | Replaced by `a_summary(compare = TRUE)`. |
| `create_afun_summary` / `create_afun_compare` | Deprecated **0.8.5**, removed **0.9.4** | **0.9.4** | No longer used by `a_summary`. |
| `indent_mod` argument | Deprecated **0.8.3**, removed **0.9.4** | **0.9.4** | Replaced by `.indent_mods`. |
| `na_level` argument (many functions) | Deprecated **0.9.2**, removed **0.9.4** | **0.9.4** | Replaced by `na_str`. |
| `make_afun` usage in tern internals | Refactored | **0.9.7–0.9.8** | All `a_*` functions refactored to not use `make_afun`. |
| `pairwise` function | Deprecated **0.8.2**, removed **0.8.4** | **0.8.4** | Use `coxph_pairwise`. |
| `strata` must be factor in `s_proportion_diff` | **Breaking** | **0.9.11** | Character strata no longer supported; silently produced wrong results before. |
| `strat` argument renamed to `strata` | Deprecated | **0.9.6** | In `s_coxph_pairwise` and multiple `h_*`/`extract_*` functions. |

---

## 4. formatters Version Surface

| Feature | Introduced | Skill File(s) Affected | Notes |
|---|---|---|---|
| `"default"` format label | **0.5.12** | select_afuns §4.2 | Enables layout-level format override via `analyze(format = ...)`. |
| `"N=xx"` format string | **0.5.6** | col_struct §3.1, orchestrator §5 | Required for `colcount_format = "N=xx"`. |
| `round_type = "sas"` | **0.5.11** | (data prep / formatting) | SAS-compatible rounding. |
| `round_type = "iec_mod"` | **0.5.12** | (data prep / formatting) | IEC rounding without negative-zero display. |
| `round_type = "sas"` negative-zero fix | **0.5.13** (or later) | (rendering) | `round_type = "sas"` no longer displays negative sign when negative values round to zero. |
| `linesep` renamed to `hsep` | **0.3.0** era | (rendering) | Affects `toString` generic signature. rtables inherited this rename in 0.5.1. |
| `export_as_pdf` `width`/`height`/`fontsize` deprecated | **0.5.5** | (export) | Soft-deprecated; use page size and font arguments instead. |
| `mf_nlheader<-` setter removed | **0.5.4** era | (rendering infrastructure) | `mf_nlheader` is now computed, not stored. |
| TrueType font support | **0.5.8** | (export/pagination) | Affects `export_as_pdf` line calculations. |
| `export_as_pdf` migrated from rtables | **0.5.5** | (export) | Now lives in formatters. |
| Decimal alignment | **0.5.2** | (rendering) | `"decimal"`, `"dec_right"`, `"dec_left"` alignments. |
| `fmt_config` class | **0.5.1** | (rendering infrastructure) | Bundles format + na_str + align. |
| Multi-element `na_str` (positional matching) | **0.3.4** era | custom_afuns BB1 | `na_str` can be length > 1, matched positionally to NAs. |

---

## 4A. rbmi Version Surface

The skill files interact with rbmi exclusively through junco's wrapper layer:
`rbmi_ancova`, `rbmi_ancova_single`, `rbmi_mmrm`, `rbmi_pool`, and the
tabulation function `a_rbmi_lsmeans` / `s_rbmi_lsmeans`. No skill file
calls rbmi directly. tern has no rbmi dependency.

### 4A.1 rbmi API Features

| Feature | Introduced | Notes |
|---|---|---|
| Initial public release | **1.1.0** | Core pipeline: `draws()` → `impute()` → `analyse()` → `pool()`. |
| `glmmTMB` replaced by `mmrm` | **1.2.1** | 3× speedup, fewer convergence issues. No API change. |
| All `mmrm` covariance structures supported | **1.3.0** | Passed through to `mmrm::mmrm()`. |
| `lsmeans(weights = "counterfactual")` (renamed from `"proportional"`) | **1.3.0** | **Breaking**: old name kept as alias with message. junco uses `match.arg` with both names. |
| `lsmeans(weights = "proportional_em")` | **1.3.0** | Consistent with `emmeans(weights = "proportional")`. |
| `seed` argument deprecated on `method_bayes()` | **1.3.0** | **Breaking**: use `set.seed()` instead. |
| Parallel processing in `analyse()` | **1.3.0** | junco deprecated its own `make_rbmi_cluster`/`par_lapply` in 0.1.7 in favour of this. |
| `rstan` moved to Suggests | **1.3.0** | Bayesian imputation requires separate `rstan` install. |
| `burn_in`/`burn_between` deprecated on `method_bayes()` | **1.4.0** | **Breaking**: replaced by `warmup`/`thin` in `control_bayes()`. |
| `control_bayes()` | **1.4.0** | Expert MCMC control. |
| All covariance structures for `method_bayes()` | **1.5.0** | `covariance` and `prior_cov` arguments added. |
| `mcse()` for Monte Carlo standard error | **1.5.0** | Post-pool diagnostic. |
| `nmar.rm` deprecated → `mnar.rm` | **1.6.1** | Nomenclature standardisation. |
| `rubin_rules()` gains `method` argument | **1.7.0** | `"barnard-rubin"` (default) vs `"rubin"`. junco `rbmi_pool` has explicit version branch at `> "1.6.1"` for this. |
| `pool()` gains `rubin_df_method` argument | **1.7.0** | User-facing equivalent of the `rubin_rules(method=)` change. |
| `ancova()` supports >2 treatment groups | **1.7.0** | `alt2`, `alt3`, … output columns. `set_vars(group_contrasts=)` for custom contrasts. **junco `rbmi_ancova_single` still asserts `n.levels = 2L`** — this feature is not yet usable through junco. |
| `ancova()` rejects treatment×covariate interactions | **1.7.0** (bug fix) | Prevents contrast estimates that depend on reference values of interacting covariates. |
| Bayesian covariance prior ordering fix | **dev** (post-1.7.1) | `same_cov = FALSE` with structured covariance previously assigned priors in alphabetical order instead of factor level order. **Results differ from previous versions.** |
| Bayesian `init = "mmrm"` covariance init fix | **dev** (post-1.7.1) | Previously only regression coefficients were initialised correctly; covariance params were random. **Results differ from previous versions.** |

### 4A.2 junco↔rbmi Coupling Points

| junco Function | rbmi Internal Used | Version Sensitivity |
|---|---|---|
| `rbmi_pool` | `rbmi:::rubin_rules` | Explicit `packageVersion("rbmi") > "1.6.1"` branch: passes `method = "barnard-rubin"` only when rbmi > 1.6.1. |
| `rbmi_pool` | `rbmi:::transpose_results`, `rbmi:::get_pool_components`, `rbmi:::parametric_ci` | Uses `getFromNamespace` — fragile if rbmi renames internals. |
| `rbmi_ancova` / `rbmi_ancova_single` | `rbmi:::extract_covariates`, `rbmi:::as_simple_formula`, `rbmi:::lsmeans` | Three internal rbmi functions accessed via `getFromNamespace`. |
| `rbmi_ancova_single` | — | Hard-coded `assert_factor(data[[group]], n.levels = 2L)` — blocks rbmi 1.7.0 multi-group support. |
| `rbmi_mmrm` | `rbmi:::extract_covariates` | Same `getFromNamespace` pattern. |
| `h_tidy_pool` / `s_rbmi_lsmeans` / `a_rbmi_lsmeans` | — | Operates on pre-pooled data frames; no direct rbmi calls. Version-agnostic. |
| `rbmi_analyse` (deprecated 0.1.7) | — | Redirects to `rbmi::analyse()`. |
| `make_rbmi_cluster` (deprecated 0.1.7) | — | Redirects to `rbmi::make_rbmi_cluster()`. |

### 4A.3 rbmi Version Boundaries

**Boundary: rbmi < 1.3.0 vs ≥ 1.3.0**
- Gains: `mmrm` backend (from 1.2.1), parallel `analyse()`, `lsmeans` weight renames, all `mmrm` covariance structures.
- Impact: junco requires `rbmi >= 1.6.0` per DESCRIPTION, so pre-1.3.0 is already excluded.

**Boundary: rbmi < 1.7.0 vs ≥ 1.7.0**
- Gains: `rubin_df_method`, multi-group `ancova()`, custom contrasts via `group_contrasts`.
- Impact: junco `rbmi_pool` already handles the `rubin_rules(method=)` change via version branch. Multi-group `ancova()` is **blocked** by junco's `n.levels = 2L` assertion — upgrading rbmi alone does not unlock this feature.

**Effective minimum**: junco DESCRIPTION declares `rbmi (>= 1.6.0)`. The `rbmi_pool` version branch means junco works correctly with both 1.6.x and 1.7.x, but multi-group ANCOVA requires a future junco update.

---

## 5. Cross-Package Version Coupling (including rbmi)

Several skill file patterns require **coordinated minimum versions** across
packages. These are the most dangerous version-sensitivity points because a
user may upgrade one package but not another.

| Pattern | rtables Min | junco Min | tern Min | formatters Min | Skill File |
|---|---|---|---|---|---|
| `grouped_cols_w_diffs` + `a_freq_j(riskdiff=TRUE)` | 0.6.8 (col-space `core_split`) | 0.1.6 | 0.9.10 (`diff_est_ci`) | — | col_struct Arch 1, select_afuns Recipe 1 |
| `at_sibling` multi-section layouts | **0.6.17** | — | — | — | row_struct §3.2–3.3 |
| `c(rvs1, rvs2)` + `RowsVerticalSection` accessors | **0.6.17** | — | — | — | custom_afuns §3.3–3.4 |
| `formats_var` + `"default"` format label | **0.6.15** (`analyze` accepts `formats_var`) | 0.1.7 (`fmt_spec_*` utilities) | 0.9.10 (`.formats = "default"`) | **0.5.12** (`"default"` label) | select_afuns §4.2 |
| Mantel-Fleiss adaptive methods | — | **0.1.7** | **0.9.11** (`mantel_fleiss_crit`) | — | adaptive_prop §2–4 |
| `some_v_all_col_struct` | 0.6.16 (`restrict_facets`) | **0.1.6** | — | — | col_struct Arch 4 |
| `a_three_tier` | — | **0.1.7** | — | — | other_afuns §2.3 |
| `safe_prune_table` + `bspt_pruner` | 0.6.0 (`prune_table`) | **0.1.1** | — | — | introspection §3.1, §3.3.1 |
| `a_rbmi_lsmeans` + `rbmi_pool` | — | **0.1.1** | — | — | other_afuns §5.4 (junco requires rbmi ≥ 1.6.0; `rbmi_pool` version-branches at > 1.6.1) |
| `rbmi_ancova` multi-group | — | future (currently blocked) | — | — | junco asserts `n.levels = 2L`; rbmi 1.7.0 supports >2 groups but junco does not yet |

---

## 6. CRAN Version Cohorts

Derived from `pkgsearch::cran_package_history()` for all 4 core packages.
55 CRAN publication events produce **19 distinct capability cohorts** when
classified against 18 capability boundary flags. Each cohort represents a
period where `install.packages()` would give users a meaningfully different
capability surface.

### 6.1 Capability Boundary Flags

| Bit | Flag | Boundary Version | What It Unlocks |
|---|---|---|---|
| 1 | `rt_make_split_fun` | rtables ≥ 0.6.0 | `make_split_fun`, `colcount_format`, `.spl_context` root row |
| 2 | `rt_col_core_split` | rtables ≥ 0.6.8 | `core_split` in column space — gates ALL junco column generators |
| 3 | `rt_robust_pathing` | rtables ≥ 0.6.13 | `tt_normalize_row_path`, `tt_row_path_exists`, `parent_name`, unique sibling names |
| 4 | `rt_formats_var` | rtables ≥ 0.6.15 | `formats_var` and `na_strs_var` on `analyze` |
| 5 | `rt_restrict_facets` | rtables ≥ 0.6.16 | `restrict_facets` factory — `some_v_all` fallback patterns |
| 6 | `rt_at_sibling` | rtables ≥ 0.6.17 | `at_sibling`, `c(rvs)`, RVS accessors, `.alt_df*` fallback, cfun `.ref_group` fix |
| 7 | `fmt_Nxx` | formatters ≥ 0.5.6 | `"N=xx"` format string for `colcount_format` |
| 8 | `fmt_sas_round` | formatters ≥ 0.5.11 | `round_type = "sas"` |
| 9 | `fmt_default_label` | formatters ≥ 0.5.12 | `"default"` format label for layout-level format override |
| 10 | `tern_available` | tern ≥ 0.8.3 | tern on CRAN (first release with rtables 0.6.x compat) |
| 11 | `tern_old_removed` | tern ≥ 0.9.4 | `summarize_vars`, `a_compare`, `na_level`, `indent_mod` removed |
| 12 | `tern_no_make_afun` | tern ≥ 0.9.8 | All `a_*` functions refactored away from `make_afun` |
| 13 | `tern_cmh_default_fmt` | tern ≥ 0.9.10 | `cmh_sato`/`cmh_mn` methods, `.formats = "default"` |
| 14 | `tern_strata_factor` | tern ≥ 0.9.11 | `strata` must be factor in `s_proportion_diff` (breaking) |
| 15 | `junco_available` | junco ≥ 0.1.1 | junco on CRAN; `a_freq_j`, `safe_prune_table`, `jj_complex_scorefun`, etc. |
| 16 | `junco_two_tier` | junco ≥ 0.1.2 | `a_two_tier`, `a_maxlev`, `a_cmhrms_j` |
| 17 | `junco_col_generators` | junco ≥ 0.1.6 | All column structure generators, `a_diff_means`, multi-comparator |
| 18 | `junco_adaptive_3tier` | junco ≥ 0.1.7 | `a_three_tier`, adaptive proportion methods, `fmt_spec_*`, breaking changes |

### 6.2 The 19 CRAN Cohorts

Each row is the CRAN snapshot where a new capability cohort begins. The
"CRAN releases in cohort" column lists all package publications that share
the same capability signature (i.e., releases that did not cross any boundary).

| # | Date | Trigger | rtables | fmt | tern | junco | Signature | CRAN releases in cohort |
|---|---|---|---|---|---|---|---|---|
| 1 | 2021-01-22 | rtables 0.3.6 | 0.3.6 | — | — | — | `000000000000000000` | rt 0.3.6–0.5.1, fmt 0.2.0–0.4.0 (9 releases) |
| 2 | 2023-03-03 | rtables 0.6.0 | 0.6.0 | 0.4.0 | — | — | `100000000000000000` | rt 0.6.0–0.6.1, fmt 0.4.1–0.5.0 (4 releases) |
| 3 | 2023-06-19 | tern 0.8.3 | 0.6.1 | 0.5.0 | 0.8.3 | — | `100000000100000000` | tern 0.8.3–0.9.3, rt 0.6.3–0.6.6, fmt 0.5.2–0.5.5 (8 releases) |
| 4 | 2024-04-15 | formatters 0.5.6 | 0.6.6 | 0.5.6 | 0.9.3 | — | `100000100100000000` | fmt 0.5.6, rt 0.6.7 (2 releases) |
| 5 | 2024-04-17 | tern 0.9.4 | 0.6.7 | 0.5.6 | 0.9.4 | — | `100000100110000000` | tern 0.9.4, fmt 0.5.8 (2 releases) |
| 6 | 2024-06-20 | rtables 0.6.8 | 0.6.8 | 0.5.8 | 0.9.4 | — | `110000100110000000` | rt 0.6.8–0.6.11, tern 0.9.5–0.9.7, fmt 0.5.9–0.5.10 (9 releases) |
| 7 | 2025-04-09 | formatters 0.5.11 | 0.6.11 | 0.5.11 | 0.9.7 | — | `110000110110000000` | fmt 0.5.11, rt 0.6.12 (2 releases) |
| 8 | 2025-04-14 | tern 0.9.8 | 0.6.12 | 0.5.11 | 0.9.8 | — | `110000110111000000` | tern 0.9.8 (1 release) |
| 9 | 2025-06-19 | rtables 0.6.13 | 0.6.13 | 0.5.11 | 0.9.8 | — | `111000110111000000` | rt 0.6.13, tern 0.9.9 (2 releases) |
| 10 | 2025-07-11 | junco 0.1.1 | 0.6.13 | 0.5.11 | 0.9.9 | 0.1.1 | `111000110111001000` | junco 0.1.1, rt 0.6.14 (2 releases) |
| 11 | 2025-12-11 | formatters 0.5.12 | 0.6.14 | 0.5.12 | 0.9.9 | 0.1.1 | `111000111111001000` | fmt 0.5.12 (1 release) |
| 12 | 2025-12-14 | rtables 0.6.15 | 0.6.15 | 0.5.12 | 0.9.9 | 0.1.1 | `111100111111001000` | rt 0.6.15 (1 release) |
| 13 | 2025-12-18 | tern 0.9.10 | 0.6.15 | 0.5.12 | 0.9.10 | 0.1.1 | `111100111111101000` | tern 0.9.10 (1 release) |
| 14 | 2025-12-20 | junco 0.1.2 | 0.6.15 | 0.5.12 | 0.9.10 | 0.1.2 | `111100111111101100` | junco 0.1.2–0.1.4 (3 releases) |
| 15 | 2026-04-22 | rtables 0.6.16 | 0.6.16 | 0.5.12 | 0.9.10 | 0.1.4 | `111110111111101100` | rt 0.6.16 (1 release) |
| 16 | 2026-05-10 | junco 0.1.6 | 0.6.16 | 0.5.12 | 0.9.10 | 0.1.6 | `111110111111101110` | junco 0.1.6 (1 release) |
| 17 | 2026-07-17 | tern 0.9.11 | 0.6.16 | 0.5.12 | 0.9.11 | 0.1.6 | `111110111111111110` | tern 0.9.11–0.9.12, fmt 0.5.13 (3 releases) |
| 18 | 2026-10-01 | rtables 0.6.17 | 0.6.17 | 0.5.13 | 0.9.12 | 0.1.6 | `111111111111111110` | rt 0.6.17, tern 0.9.13 (2 releases) |
| 19 | 2026-10-13 | junco 0.1.7 | 0.6.17 | 0.5.13 | 0.9.13 | 0.1.7 | `111111111111111111` | junco 0.1.7 (1 release, current) |

### 6.3 Effective Version Ranges per Cohort

The sister table below shows, for each cohort, the full range of CRAN
versions of each package that share the same capability signature. A user
with *any* version in the listed range has the same set of capability
boundary flags for that package. Ranges are constrained by both capability
boundaries (upper bound) and dependency floors from all three dependency
chains: junco → (rtables, formatters, tern), tern → (rtables, formatters),
and rtables → (formatters).

Note: not all cross-package combinations within these ranges are
co-installable. A user at the upper end of one package's range may require
a version of another package that falls in a later cohort. The ranges show
capability equivalence per-package; the dependency floor constraints tighten
the lower bounds to exclude versions that cannot be installed alongside the
cohort's other packages.

"—" means the package is not available/not applicable for that cohort.
A single version means only one CRAN release falls in the range.

| # | rtables | formatters | tern | junco |
|---|---|---|---|---|
| 1 | 0.3.6 – 0.5.1 | — | — | — |
| 2 | 0.6.0 – 0.6.7 | 0.4.0 – 0.5.5 | — | — |
| 3 | 0.6.1 – 0.6.7 | 0.5.0 – 0.5.5 | 0.8.3 – 0.9.3 | — |
| 4 | 0.6.6 – 0.6.7 | 0.5.6 – 0.5.10 | 0.8.3 – 0.9.3 | — |
| 5 | 0.6.7 | 0.5.6 – 0.5.10 | 0.9.4 – 0.9.7 | — |
| 6 | 0.6.8 – 0.6.12 | 0.5.8 – 0.5.10 | 0.9.4 – 0.9.7 | — |
| 7 | 0.6.11 – 0.6.12 | 0.5.11 | 0.9.4 – 0.9.7 | — |
| 8 | 0.6.12 | 0.5.11 | 0.9.8 – 0.9.9 | — |
| 9 | 0.6.13 – 0.6.14 | 0.5.11 | 0.9.8 – 0.9.9 | — |
| 10 | 0.6.13 – 0.6.14 | 0.5.11 | 0.9.9 | 0.1.1 |
| 11 | 0.6.13 – 0.6.14 | 0.5.12 – 0.5.13 | 0.9.9 | 0.1.1 |
| 12 | 0.6.15 | 0.5.12 – 0.5.13 | 0.9.9 | 0.1.1 |
| 13 | 0.6.15 | 0.5.12 – 0.5.13 | 0.9.10 | 0.1.1 |
| 14 | 0.6.15 | 0.5.12 – 0.5.13 | 0.9.10 | 0.1.2 – 0.1.4 |
| 15 | 0.6.16 | 0.5.12 – 0.5.13 | 0.9.10 | 0.1.2 – 0.1.4 |
| 16 | 0.6.16 | 0.5.12 – 0.5.13 | 0.9.10 | 0.1.6 |
| 17 | 0.6.16 | 0.5.12 – 0.5.13 | 0.9.11 – 0.9.13 | 0.1.6 |
| 18 | 0.6.17 | 0.5.12 – 0.5.13 | 0.9.11 – 0.9.13 | 0.1.6 |
| 19 | 0.6.17 | 0.5.13 | 0.9.13 | 0.1.7 |

Ranges tightened by dependency floors (vs. capability-only ranges):
- Cohort 2: formatters floor raised from 0.2.0 to **0.4.0** (rtables 0.6.0 requires formatters ≥ 0.4.0)
- Cohort 3: rtables floor raised from 0.6.0 to **0.6.1** (tern 0.8.3 requires rtables ≥ 0.6.1); formatters floor raised from 0.2.0 to **0.5.0** (rtables 0.6.1 requires formatters ≥ 0.5.0)
- Cohort 4: rtables floor raised from 0.6.0 to **0.6.6** (tern 0.9.3 requires rtables ≥ 0.6.6)
- Cohort 5: rtables pinned to **0.6.7** (tern 0.9.4 requires rtables ≥ 0.6.7; capability ceiling is < 0.6.8)
- Cohort 6: formatters floor raised from 0.5.6 to **0.5.8** (rtables 0.6.8 requires formatters ≥ 0.5.8)
- Cohort 7: rtables floor raised from 0.6.8 to **0.6.11** (tern 0.9.7 requires rtables ≥ 0.6.11)
- Cohort 8: rtables pinned to **0.6.12** (tern 0.9.8 requires rtables ≥ 0.6.12; capability ceiling is < 0.6.13)
- Cohorts 10–12: tern pinned to **0.9.9** (junco 0.1.1 requires tern ≥ 0.9.9; capability ceiling is < 0.9.10)
- Cohort 19: formatters pinned to **0.5.13** (junco 0.1.7 requires formatters ≥ 0.5.13)

### 6.4 Cohort Eras

The 19 cohorts group naturally into 4 eras:

**Era A — Pre-modern (Cohorts 1–2)**: rtables < 0.6.8, no tern on CRAN.
No `make_split_fun` (Cohort 1) or only row-space `make_split_fun` (Cohort 2).
No junco column generators possible. 13 CRAN releases, Jan 2021 – Jun 2023.

**Era B — Pre-junco modern (Cohorts 3–9)**: rtables 0.6.x + tern on CRAN,
no junco. Column generators unavailable; pure rtables `split_cols_by` chains
required. tern evolves through major cleanup (0.9.4 removals, 0.9.8 make_afun
refactor). 26 CRAN releases, Jun 2023 – Jul 2025.

**Era C — junco early (Cohorts 10–16)**: junco available but evolving rapidly.
Cohort 10 = junco 0.1.1 (base afuns only, no column generators). Cohort 14 =
junco 0.1.2 (a_two_tier, a_maxlev). Cohort 16 = junco 0.1.6 (all column
generators, multi-comparator). 9 CRAN releases, Jul 2025 – May 2026.

**Era D — Full surface (Cohorts 17–19)**: All packages at or near current.
Cohort 17 adds tern 0.9.11 (strata factor breaking change, MF methods).
Cohort 18 adds rtables 0.6.17 (at_sibling, c(rvs), RVS accessors).
Cohort 19 = current: junco 0.1.7 (adaptive methods, three_tier, breaking
changes/deprecations). 6 CRAN releases, Jul 2026 – Oct 2026.

### 6.5 Dependency Floor Constraints

junco’s DESCRIPTION pins minimum versions of all 3 other core packages,
which means junco’s CRAN version effectively determines the minimum
capability floor. A user cannot install junco 0.1.6 with rtables < 0.6.16.

| junco CRAN | rtables ≥ | formatters ≥ | tern ≥ | rbmi ≥ |
|---|---|---|---|---|
| 0.1.1 | 0.6.13 | 0.5.6 | 0.9.9 | 1.3.0 |
| 0.1.2 | 0.6.15 | 0.5.12 | 0.9.10 | 1.3.0 |
| 0.1.3 | 0.6.15 | 0.5.12 | 0.9.10 | 1.3.0 |
| 0.1.4 | 0.6.15 | 0.5.12 | 0.9.10 | 1.6.0 |
| 0.1.6 | 0.6.16 | 0.5.12 | 0.9.10 | 1.6.0 |
| 0.1.7 | 0.6.17 | 0.5.13 | 0.9.13 | 1.6.0 |

Consequence: for junco-era cohorts (10–19), the junco version alone
determines the minimum capability floor. Users can have *higher* versions
of rtables/formatters/tern than the floor, but not lower.

### 6.6 rbmi Boundary (Orthogonal)

rbmi’s capability boundary (< 1.7.0 vs ≥ 1.7.0) is orthogonal to the
18-bit signature above because:
- junco requires rbmi ≥ 1.6.0 (from 0.1.4+) or ≥ 1.3.0 (0.1.1–0.1.3)
- junco `rbmi_pool` has an explicit version branch at `> "1.6.1"` for
  `rubin_rules(method=)`, so it works with both 1.6.x and 1.7.x
- The multi-group `ancova()` gain in rbmi 1.7.0 is blocked by junco’s
  `n.levels = 2L` assertion

rbmi does not add a 19th bit because it does not change the skill file
capability surface — the junco wrapper layer absorbs the version difference.
If junco lifts the `n.levels = 2L` restriction, rbmi ≥ 1.7.0 would become
a new boundary bit.

---

## 7. Known Gaps in This Surface

0. **rbmi internal API fragility**: junco accesses 6+ rbmi internal functions
   via `getFromNamespace` (`extract_covariates`, `as_simple_formula`,
   `lsmeans`, `transpose_results`, `get_pool_components`, `parametric_ci`,
   `rubin_rules`). These are not part of rbmi's public API and could be
   renamed or removed without deprecation notice. The `rbmi_pool` version
   branch at `> "1.6.1"` is the only explicit version guard; all other
   internal calls are unguarded.

1. **Exact introduction versions for junco 0.1.1 features**: Many functions
   listed as "0.1.1 or earlier" were part of the initial release. The NEWS
   for 0.1.1 says only "First release." Without pre-release changelogs,
   we cannot distinguish features present at 0.1.1 from those added in
   internal development before the first public release.

2. **formatters version requirements for specific format strings**: The skill
   files use format strings like `"xx.x (xx.x%)"`, `"xx / xx (xx.x%)"`,
   `"xx.x (xx.x, xx.x)"`. These are long-standing but the exact formatters
   version that introduced each is not tracked in NEWS entries.

3. **tern internal API stability**: junco calls tern `s_*` functions
   internally (e.g., `tern::s_proportion_diff` from `a_freq_j`). Argument
   renames or behavioral changes in tern internals can break junco without
   any junco version change. The `strata` must-be-factor change in tern
   0.9.11 is one example.

4. **`get_ref_info` behavioral differences**: The 0.1.7 NEWS lists three
   separate fixes to `get_ref_info` (NULL ref_path, "overall" column,
   path matching). The pre-fix behavior in 0.1.6 and earlier is not
   documented — it may have silently returned wrong results rather than
   erroring.

5. ~~**`grouped_cols_w_diffs` `ref_path` auto-injection**~~: **Resolved** —
   `ref_path` auto-injection has been present since `grouped_cols_w_diffs`
   was introduced (0.1.6). All versions that have the function have the
   auto-injection; explicit `ref_path` in `extra_args` is never needed.

6. ~~**rtables `analyze(formats_var = ...)` introduction**~~: **Resolved** —
   `formats_var` and `na_strs_var` were both introduced in rtables **0.6.15**
   (commit `4ca639596`, PR #1064). The NEWS entry for 0.6.15 only documents
   `round_type`/`obj_round_type`; `formats_var` was omitted from NEWS.

7. **rbmi multi-group ANCOVA through junco**: rbmi 1.7.0 added multi-group
   `ancova()` with custom contrasts, but junco `rbmi_ancova_single` hard-codes
   `n.levels = 2L`. It is unknown when junco will lift this restriction.
   Until then, multi-group RBMI tables require bypassing junco's wrapper
   and calling rbmi directly.

8. **rbmi Bayesian covariance fixes (dev)**: Two significant bug fixes
   (prior ordering for `same_cov = FALSE`, covariance init for
   `init = "mmrm"`) are in the development version post-1.7.1. Results
   from `method_bayes()` with structured covariance or single-chain init
   will differ from previous versions. These fixes are not yet released.
