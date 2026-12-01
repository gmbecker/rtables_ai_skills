---
name: rtables-junco-table-programming
description: End-to-end orchestration skill for programming clinical and statistical tables in R using `rtables`, `junco`, and `tern`. Activate this skill whenever translating a complete table shell or specification into working R code. Decomposes any table programming task into orthogonal sub-tasks—(1) Column Structure (`col_struct_layout.md`), (2) Row Faceting Structure (`row_struct_layout.md`), (3) Group Summary & Analysis Function Selection (`select_afuns.md` / `selecting_afuns.md`), with escalation to (4) Custom Analysis Function Construction (`custom_afuns.md`) when no existing function fits—and integrates their outputs into a complete, verified `build_table()` implementation, with (5) Post-Build Introspection, Sorting & Pruning (`introspection_sort_prune.md`) for all operations on the built table object.
---

# End-to-End Table Programming in `rtables` & `junco`

This master skill orchestrates the complete translation of a desired table (typically specified as a *table shell* or mock TLF) into a working `rtables` + `junco` implementation.

> [!IMPORTANT]
> **Modular Architecture — Defer to Specialist Sub-Skills**
> Programming a table in `rtables` is governed by **four distinct layout responsibilities plus post-build introspection**, organized across **five specialist sub-skills**. Rather than improvising all aspects at once, always decompose the table and consult the corresponding specialist skill for each part:
> 1. **Column Faceting Structure** → Defer to **[col_struct_layout.md](./col_struct_layout.md)**
> 2. **Row Faceting Structure** → Defer to **[row_struct_layout.md](./row_struct_layout.md)**
> 3. **Marginal Group Summary (`cfun`) & Leaf Analysis (`afun`) Selection** → Defer to **[select_afuns.md](./select_afuns.md)** *(also referred to as `selecting_afuns.md`)*
> 4. **Custom `afun` / `cfun` Extension & Construction (Escalation Only)** → Defer to **[custom_afuns.md](./custom_afuns.md)** **only** when the selection process in [select_afuns.md](./select_afuns.md) confirms that no existing `junco` or `tern` function can satisfy the requirement via `extra_args` alone.
> 5. **Post-Build Introspection, Sorting & Pruning** → Defer to **[introspection_sort_prune.md](./introspection_sort_prune.md)** for all post-`build_table()` operations: navigating the table tree (row/column pathing, wildcards), extracting cell values, removing empty/low-count rows, or reordering rows by computed cell values (e.g., "sort by decreasing incidence").
>
> Use **this orchestrator skill** to decompose the shell, coordinate the sub-tasks in order, enforce cross-dimension integration contracts (data preprocessing, `alt_counts_df`, `ref_path`, `denom_by`, `multivars`, and top-left labels), and assemble the final `build_table()` pipeline.

---

## 1. The `rtables` Conceptual Model & Orthogonality Principle

`rtables` models data-summarizing tables as **faceted data visualizations** (analogous to `ggplot2::facet_grid`), separating **structural data partitioning** from **statistical cell calculation**.

### 1.1 The Four Building Blocks of Every Table Layout
Every `rtables` layout (`PreDataTableLayouts`, initialized with `basic_table()`) declares up to four structural elements before being evaluated against data via `build_table(lyt, df, alt_counts_df = ...)`:

| Building Block | Primary API Family | What It Does | Specialist Skill |
| :--- | :--- | :--- | :--- |
| **1. Column Structure** | `split_cols_by*()`, `grouped_cols_w_diffs()`, `grouped_cols_w_subgrps()`, `shift_tbl_col_struct()`, `some_v_all_col_struct()`, `add_overall_col()`, `add_colcounts()` | Defines leaf columns, spanning headers, column subsetting expressions, and header `(N=xx)` counts. **Nothing else affects column structure.** | [col_struct_layout.md](./col_struct_layout.md) |
| **2. Row Faceting Structure** | `split_rows_by*()` (`split_rows_by`, `_cuts`, `_cutfun`, `_quartiles`, `_multivar`) | Partitions data into hierarchical row groups, controls nesting (`nested`, `at_sibling`), and configures facet labels (`label_pos`, `child_labels`), dividers (`section_div`), and pagination (`page_by`, `split_rows_by()` only). **Does not create leaf rows on its own.** | [row_struct_layout.md](./row_struct_layout.md) |
| **3. Marginal Group Summary Rows** | `summarize_row_groups(..., cfun = ...)` | Attaches a content function (`cfun`) to the immediately preceding `split_rows_by*()` (or root), replacing or augmenting each facet's label row with marginal summary cells. | Placement: [row_struct_layout.md](./row_struct_layout.md)<br>Function choice: [select_afuns.md](./select_afuns.md)<br>Custom/extended `cfun`: [custom_afuns.md](./custom_afuns.md) |
| **4. Individual Analysis Leaf Rows** | `analyze(..., afun = ...)` | Terminates a row-faceting branch by applying an analysis function (`afun`) to the intersection of each `(row_facet, col_facet)` data subset to generate one or more leaf rows. | Placement: [row_struct_layout.md](./row_struct_layout.md)<br>Function choice: [select_afuns.md](./select_afuns.md)<br>Custom/extended `afun`: [custom_afuns.md](./custom_afuns.md) |

### 1.2 Why Incremental Translation Works: Structural Orthogonality
In `rtables`:
1. **Column splits and row splits are syntactically orthogonal**: You can build and test the entire column header structure (`build_table(lyt_cols, alt_counts_df)`) with zero row instructions, and you can build and test the entire row hierarchy (`build_table(lyt_rows, df)`) under a single default `all obs` column using dummy analysis functions (`dummy_one_row`, `dummy_n_rows_factory(k)`).
2. **Faceting handles data subsetting automatically**: Neither `afun` nor `cfun` needs to filter data for standard row or column categories; `rtables` automatically passes the intersection of the active row facet and column facet to `afun`/`cfun` (while also providing `.df_row`, `.alt_df`, `.alt_df_full`, `.N_col`, and `.spl_context` when wider context is needed).
3. **Where dimensions interact**: When column or row structures are *heterogeneous* or *population-conditioned* (e.g., Risk Difference columns alongside Treatment Arm columns, 3-column `[n/N, Mean, CFB]` layouts, or subgroup row splits requiring subgroup-specific denominators), the column/row layout and the selected `afun`/`cfun` must share specific configuration contracts (covered in Section 4).

### 1.3 The Data-Duplication Prohibition (Absolute Invariant)

> [!CAUTION]
> **Data-Duplication Facet Fabrication Anti-Pattern (PROHIBITED)**
>
> **Never duplicate, copy, or stack rows of a dataset to manufacture synthetic column or row splitting variables.** Every column topology and every row topology with overlapping or total facets has a layout-level solution — see [col_struct_layout.md](./col_struct_layout.md) Section 2.1 (Decision Matrix) and [row_struct_layout.md](./row_struct_layout.md) Section 5. Data duplication inflates `alt_counts_df` (corrupting `N=xx` counts and percentage denominators), breaks subject-level counting invariants, and defeats `.spl_context`-based logic.
>
> **The diagnostic test**: If `nrow(df_for_build) > nrow(source_df_after_filtering)` or `nrow(alt_counts_df_for_build) > n_distinct(alt_counts_df_for_build$USUBJID)`, the data has been duplicated. Return to the decision matrices above and find the layout-level solution.
>
> **Permitted data stacking**: Stacking genuinely distinct source datasets (e.g., combining `ADAE` records from two studies into a pooled analysis dataset) is fine — the prohibition applies only to duplicating the *same* records with different synthetic factor values to simulate column or row facets.

---

## 2. The 5-Stage End-to-End Table Programming Workflow

Always follow this 6-stage workflow when programming a table from a shell or specification:

1. **Stage 1** — Decompose Shell & Audit Datasets → identify `df`, `alt_counts_df`, header topology, row tree, cell specs
2. **Stage 2** — Program Column Structure → defer to `col_struct_layout.md` → verify with `build_table(lyt_cols, alt_counts_df)`
3. **Stage 3** — Program Row Faceting Skeleton → defer to `row_struct_layout.md` → verify with `dummy_one_row` / `dummy_n_rows_factory`
4. **Stage 4** — Select existing `cfun`/`afun` + `extra_args` → defer to `select_afuns.md` → if no fit, escalate to `custom_afuns.md`
5. **Stage 5** — Integrate, synchronize contracts, `build_table(lyt, df, alt_counts_df)`
6. **Stage 6** — Post-build introspection, sorting & pruning → defer to `introspection_sort_prune.md`

**Decision Transcript Logging** (`LOG_LEVEL`, `LOG_DIR`): Controls what is written to `<LOG_DIR>/<SHELL_ID>_build_log.md` after each stage.

| Parameter | Default | Description |
|---|---|---|
| `LOG_LEVEL` | `artifacts` | `none`: no log file, skip all **Log** steps. `artifacts`: structured decision artifacts plus execution telemetry. `full`: everything in `artifacts`, plus structured reasoning fields and catch-all notes (see below). |
| `LOG_DIR` | directory of the implementation script | Absolute or relative path to the directory where the log file is written. |

**Execution telemetry** (included at both `artifacts` and `full` levels; append to every stage log entry):
- **Files accessed**: every skill/context file opened during this stage
- **R executions**: total=X, errored=Y
- **Error messages**: verbatim first error per failed execution, or "none"
- **Isolated verification run**: yes (result: pass|fail) | no | not-applicable (Stages 2–3 only)

**`full` additionally includes Tier 1 structured reasoning fields** per stage (listed in each stage's **Log** line below) and a **catch-all notes** field for anything that does not fit the structured fields. Fill in every Tier 1 field using the field name as a markdown bold label. The catch-all is for observations outside the schema — skill file gaps, undocumented framework behaviors, cross-file contradictions, or novel failure modes encountered during the stage.

**The very first action of Stage 1** — before any shell analysis — is to write the following comment as the first line of `<SHELL_ID>.R`, substituting the resolved absolute path:

```r
# Build log: <LOG_DIR>/<SHELL_ID>_build_log.md
```

This resolves both `LOG_DIR` and `SHELL_ID` to concrete values at the start of the workflow. All subsequent **Log** steps append to the path stated in that comment. If `LOG_LEVEL` is `none`, write the comment anyway but skip all **Log** steps.

When `LOG_LEVEL` is not `none`: create the file at `<LOG_DIR>/<SHELL_ID>_build_log.md` with a `# Build Log: <SHELL_ID>` header before Stage 1 if it does not exist. Append each stage's output under a `## Stage N: <title>` heading.

---

### Stage 1: Decompose the Table Shell & Audit Datasets

#### Version Probe & Era D Gate (Mandatory First Action After Build Log Comment)

Run the version probe:

```r
.venv <- list(
  rtables    = packageVersion("rtables"),
  formatters = packageVersion("formatters"),
  tern       = tryCatch(packageVersion("tern"),       error = function(e) NULL),
  junco      = tryCatch(packageVersion("junco"),      error = function(e) NULL)
)
cat(sprintf("rtables %s | formatters %s | tern %s | junco %s\n",
  .venv$rtables, .venv$formatters,
  if (is.null(.venv$tern)) "not installed" else .venv$tern,
  if (is.null(.venv$junco)) "not installed" else .venv$junco))
```

**Era D gate** — keep in sync with `version_cohorts.md` §1:
- If ALL of: rtables ≥ 0.6.17, junco ≥ 0.1.7 → **Era D confirmed. Skip `version_cohorts.md` entirely.** All skill files work as-written. Proceed directly to shell decomposition below.
- Otherwise → **Load [`version_cohorts.md`](./version_cohorts.md)**. Classify the environment per its Section 1. If Era A (no junco), also load [`legacy_fallbacks.md`](./legacy_fallbacks.md).

**Blocklist emission** (non-Era-D only): After classification, emit a blocklist into the build log listing every unavailable pattern and its fallback. Format:

```
## Version Cohort: Era <X> (<package versions>)
## UNAVAILABLE — do not use:
##   - <pattern/function> → <fallback>
##   - <pattern/function> → <fallback>
##   ...
```

For the remainder of the workflow, whenever a sub-skill file recommends a pattern listed in the blocklist, use the stated fallback instead.

Before writing layout code, inspect the shell and answer four questions:

1. **What are the input datasets (`df` vs. `alt_counts_df`)?**
   > **RULE: IF `df` is not a one-row-per-subject dataset (i.e., it is event-level or repeated-measures), THEN `alt_counts_df` is mandatory in `build_table()`.** Without it, column header `(N=xx)` counts and all `denom = "n_altdf"` percentage denominators will reflect event/record counts instead of the subject population.
   - **Subject-level table** (Demographics, Disposition, Baseline Characteristics): `df` is `adsl`. Usually `alt_counts_df` is not needed (or `alt_counts_df = adsl` if `df` is pre-filtered).
   - **Event-level or repeated-measures table** (Adverse Events `adae`, Concomitant Meds `adcm`, Labs `adlb`, Vital Signs `advs`, Exposure `adex`): `df` is the event/visit dataset, and `alt_counts_df` is the subject-count dataset so column header counts and subject-level percentage denominators reflect the full treated/safety population rather than only subjects with events.
2. **What is the Column Header Topology?**
   - Classify the topology: asymmetric hierarchy (parent-dependent children), symmetric hierarchy (uniform children), sibling non-nested branches, multi-variable sub-columns, or cross-tabulation.
   - Identify spanning headers, leaf-level grouping variables, virtual combination levels (e.g., `"All Active"`), and non-nested comparison branches (e.g., `"Risk Difference (%) (95% CI)"`).
   - **Semantic coherence check**: For every spanning header identified, verify that all leaf columns you are placing under it genuinely belong to the concept it names. If a column does not belong (e.g., `"Placebo"` under `"Active Treatment"`), it is under a **blank spanning label** at the same depth, not under the visible span. See [col_struct_layout.md](./col_struct_layout.md) Sections 2.3–2.4 and [`facet_structure_coherence.md`](./facet_structure_coherence.md) for the full validation procedure. If the combination level detection gate fires, load [`combo_levels.md`](./combo_levels.md) before continuing.
   - The grouping variable need not be a treatment arm — it can be any categorical subject classification (ADA status, biomarker category, exposure quartile, geographic region). The topology classification is the same regardless of what the variable represents.
3. **What is the Row Faceting Hierarchy?**
   - Identify top-level sections, nested row groups (e.g., `AEBODSYS -> AEDECOD`, `RACE -> SEX`, `PARAM -> AVISIT`), which group headers carry marginal summary values (`summarize_row_groups`) vs. pure labels, and where labels sit (`label_pos = "topleft"`, `"visible"`, or `"hidden"`).
4. **What are the Cell Contents (Marginal `cfun` vs. Leaf `afun`)?**
   - For each row section and group header, note the statistic format (`xx (xx.x%)`, `xx / xx (xx.x%)`, `Mean (SD)`, `LS Mean (95% CI)`), unit of counting (unique subjects vs. events), denominator population, and any column- or row-conditional behavior.
5. **What is the record granularity of each dataset?**
   > **RULE: IF a counting mechanism relies on row counts (default `summarize_row_groups`, `nrow(df)`, `.stats = "n_df"`), THEN verify empirically that the dataset has exactly one row per subject within each relevant facet.** If it does not, use a subject-deduplicating mechanism instead (e.g., `a_freq_j` with `.stats = "count_unique"`).
   - For each dataset that will serve as `df` or `alt_counts_df`, determine the observational unit: Is there one row per subject (`adsl`), one row per subject per visit (`advs`, `adlb` — verify!), one row per event (`adae`), or some other structure?
   - **Verify empirically** (e.g., `nrow(df) == nrow(distinct(df, USUBJID, AVISIT, PARAMCD))`) rather than assuming.

**Log** — `artifacts`: Datasets chosen (`df`, `alt_counts_df`), observational unit of each, granularity verification code, and the answers to all 5 questions above; execution telemetry. `full` Tier 1 fields: Alternatives considered for dataset selection, `alt_counts_df` assignment reasoning, ambiguities encountered in shell interpretation. Catch-all notes.

---

### Stage 2: Design & Verify Column Structure → Defer to [`col_struct_layout.md`](./col_struct_layout.md)

Consult **[col_struct_layout.md](./col_struct_layout.md)** to implement the column header layout:

1. **Classify the Column Topology & Select Implementation** → Defer to [col_struct_layout.md](./col_struct_layout.md) Section 2.1 (Decision Matrix):
   - Classify the topology from the shell header (asymmetric hierarchy, symmetric hierarchy, sibling non-nested branches, multi-variable sub-columns, cross-tabulation, non-mutually-exclusive cohorts, stats-in-columns).
   - Select the corresponding `junco` column generator or `rtables` split pattern from the decision matrix.
   > **Note on junco column generators**: `grouped_cols_w_diffs`, `grouped_cols_w_subgrps`, `shift_tbl_col_struct`, and `some_v_all_col_struct` implement **fixed hierarchical column topologies**, not treatment-arm-specific logic. Their argument names (`trtvar`, `colspan_trt_map`) reflect the most common use case, but the functions operate on arbitrary factor variables.
2. **Configure Column Counts (`N=xx` vs. `(N=xx)`) & Match Exact Shell Columns**:
   - **No unrequested columns**: Match the exact leaf columns and column hierarchy shown in the shell header—never add an unrequested column or omit a requested one.
   - **Verify `colcount_format`**: `basic_table()` defaults to `colcount_format = "(N=xx)"`, whereas most clinical shells display `N=XXX` without parentheses (`colcount_format = "N=xx"`). Check the shell header and set `show_colcounts = TRUE` and `colcount_format` either globally in `basic_table()` or selectively on the primary arm `split_cols_by()` call (so comparison/risk-difference columns do not display unwanted `(N=xx)` headers unless the shell shows them).
   - **Ordered factor for blank spanning labels**: Always create spanning variables via `create_colspan_var()` (or explicit `factor(..., levels = c(active_lbl, " "))`)—never raw `ifelse()`. In character vectors, `" "` sorts before `"A"` in ASCII and silently places Placebo to the left of Active Treatment.
3. **Isolated Verification**:
   - Test `build_table(lyt_cols, alt_counts_df)` by itself to confirm the exact header banner and column counts before adding row instructions.
4. **Outputs to Record for Stages 4 & 5**:
   - Any derived columns added to `alt_counts_df` (`colspan_trt`, `rrisk_header`, `rrisk_label`) — **these must also be joined onto `df`**.
   - The reference group column path **`ref_path`** (e.g., `c("colspan_trt", " ", "TRT01A", "Placebo")` or `c("ARM", "B: Placebo")`).
   - Any multi-variable column vector **`multivars`** (e.g., `c("AVAL", "AVAL", "CHG")`).

**Log** — `artifacts`: Topology classification, Decision Matrix entry selected, shell fidelity comment, semantic coherence comment, column layout code, and the outputs recorded for Stages 4 & 5 (`ref_path`, `multivars`, derived variables); execution telemetry. `full` Tier 1 fields: Decision Matrix entry selected and why, alternatives considered and rejected, shell fidelity assessment reasoning, semantic coherence evaluation. Catch-all notes.

---

### Stage 3: Design & Prototype Row Faceting Structure → Defer to [`row_struct_layout.md`](./row_struct_layout.md)

Consult **[row_struct_layout.md](./row_struct_layout.md)** to construct the row hierarchy skeleton:

1. **Map Each Section's Row Splits and Terminating `analyze()` Calls** → Defer to [row_struct_layout.md](./row_struct_layout.md) for pattern selection:
   - **Root / Unfaceted Section**: `analyze("VAR", var_labels = "...", show_labels = "visible")` directly.
   - **Stacked Pre-Specified Sections (Archetype 1)**: Use `var_labels`/`show_labels` on each `analyze()` for section headers. **Never emit `rcell(NULL)` from the `afun`** — see [custom_afuns.md](./custom_afuns.md) Building Block 6.
   - **Nested Row Hierarchy**: Chain `split_rows_by*()` outermost→innermost, terminate every branch with `analyze()`.
   - **Multi-Section / Stacked Layouts**: Post-`analyze()` splits default to `nested = FALSE`. For reusability inside an outer subgroup split, anchor subsequent sections via **`at_sibling = "<first_var>"`**.
   - **Intermediate Nesting**: Use `at_sibling = "<anchor_var>"` (deepest anchor first) for analyses/splits at intermediate depths.
2. **Place `summarize_row_groups()` for Marginal Summary Rows**: Immediately after each `split_rows_by*()` whose group header displays summary statistics. Use `child_labels = "visible"` **only** when multiple summary rows appear beneath a plain facet label.
3. **Select Row Split Functions (`split_fun`)** → Defer to [row_struct_layout.md](./row_struct_layout.md) Section 5 (split function catalog, combo/overall levels, custom `make_split_fun` compositions). All split functions work identically for `split_rows_by` and `split_cols_by`.
4. **Combination Level Detection Gate** → After mapping the row hierarchy (steps 1–3), run the Combination Level Detection Gate in [row_struct_layout.md](./row_struct_layout.md) Section 2, Step 4 (see also [`facet_structure_coherence.md`](./facet_structure_coherence.md)). If any virtual combination or overall row facets are detected, load [`combo_levels.md`](./combo_levels.md) before continuing.
5. **Configure Label Placement** (`label_pos`, `child_labels`, `show_labels`) → Defer to [row_struct_layout.md](./row_struct_layout.md) Section 4.
6. **Isolated Prototyping with Dummy Functions**:
   - Test `lyt_rows` using `dummy_one_row` and `dummy_n_rows_factory(k)` from [row_struct_layout.md](./row_struct_layout.md) to verify indentation, section dividers, and label visibility before introducing statistical functions.
7. **Page-By Splits for Per-Facet Pagination**:
   - When the table specification calls for a separate page per level of an outer variable (e.g., one page per lab parameter or per subgroup), use `split_rows_by(var, page_by = TRUE, page_prefix = "...")` as the outermost row split.
   - `page_by` splits must be the outermost row structure — they cannot have top-level siblings or be nested inside non-`page_by` splits. When wrapping a multi-section layout with a `page_by` split, all inner sections must use `at_sibling` anchoring (not `nested = FALSE`) to stay inside the `page_by` facet.
   - `page_by` only takes effect during pagination (`paginate_table()`, `export_as_txt()`, `export_as_pdf()`). When printed at the console or via `toString()` — neither of which paginates — the split renders as an ordinary row split.

**Log** — `artifacts`: Row hierarchy description, `summarize_row_groups()` vs. label-only assignments, split functions chosen, row layout code with placeholder `afun = NULL`; execution telemetry. `full` Tier 1 fields: Row archetype selected and why, split function alternatives considered and rejected, `nested=FALSE` vs `at_sibling` deliberation. Catch-all notes.

---

### Stage 4: Evaluate & Select `cfun` and `afun` Functions → Defer to [`select_afuns.md`](./select_afuns.md) (with Escalation to [`custom_afuns.md`](./custom_afuns.md))

Consult **[select_afuns.md](./select_afuns.md)** (also referred to as `selecting_afuns.md`) to replace every dummy `cfun` and `afun` with an existing production function and `extra_args`:

1. **Answer the Three Fundamental Questions** (detailed in [select_afuns.md](./select_afuns.md) Section 2) for every `summarize_row_groups()` and `analyze()` call: **(a)** Unit of counting/analysis, **(b)** Denominator & target (sub)population, **(c)** Column/row/dual conditionality. Use the Decision Matrix ([select_afuns.md](./select_afuns.md) Section 3) to select the function, then consult the Expert Skill Index ([select_afuns.md](./select_afuns.md) Section 3.1) for wiring details.
   - **Key constraint**: When the required output is a single-row unique-subject count (e.g., "Subjects with ≥1 AE"), use `a_freq_j` with a **binary flag variable** as `.var` and `val = "Y"` in `extra_args`. Never pass `USUBJID` as the analyzed variable — `a_freq_j` will enumerate every subject ID as a separate row.
   - For each `summarize_row_groups()` and `analyze()` call, record the conditionality assessment, granularity verification, and function selection as a structured comment in the generated script (see **Per-Call Decision Comment** format below).
2. **Configure Specific Requirements**: Statistical test/CI method, dynamic decimal precision (`formats_var`, `.formats = "default"`, `format_sigfig_j`).
3. **Verify Record Granularity Before Relying on Row Counts as Subject Counts**:
   When a `summarize_row_groups()` or `analyze()` call uses a row-counting mechanism as a proxy for unique-subject counts, **verify that the dataset has exactly one row per subject within each `(row_facet, col_facet)` cell**. If not, use a subject-deduplicating function instead (e.g., `a_freq_j` with `.stats = "count_unique"`). Never assume record granularity — confirm empirically.
4. **Escalation When No Suitable Existing `afun` / `cfun` Is Found → Defer to [`custom_afuns.md`](./custom_afuns.md)**:
   - Escalate **only** when [select_afuns.md](./select_afuns.md) confirms no existing function can produce the required rows/cells via `extra_args`. Treat Tier 1 as a **parameter space search** (`.var`, `.stats`, `extra_args`, data-prep dimensions) — the most common premature-escalation pattern is: one parameterization fails → function declared inadequate → bespoke Tier 5 written.
   - **Tier 2**: `make_afun()` wrapper to lock in `.stats`/`.formats`/`.labels`/defaults.
   - **Tier 3**: Thin wrapper combining existing `afun` outputs via `c(rvs1, rvs2)`, `.spl_context` dispatch, or `indent_mod()` adjustment.
   - **Tier 4**: 3-line `get_ref_info(ref_path, .spl_context, .var)` adapter for `.ref_group`/`.in_ref_col`-based functions in spanned layouts.
   - **Tier 5**: Fully custom `in_rows()` function — only when Tiers 2–4 cannot express the calculation. Must return identical row counts across all columns (including 0-row facets), use `.N_col`/`.alt_df_full` for denominators, and externalize static labels to `var_labels`/`show_labels` on the `analyze()` call (see custom_afuns.md Building Block 6).

**Log** — `artifacts`: Per-call decision comments (function, `.var`, `.stats`, granularity, conditionality) for every `summarize_row_groups()` and `analyze()` call; escalation tier and rationale if any; execution telemetry. `full` Tier 1 fields: Per-call alternatives evaluated and rejected, Tier 1 parameter space search log, escalation deliberation if applicable. Catch-all notes.

---

### Stage 5: Integrate, Synchronize Contracts & Materialize the Table

Combine the column instructions (Stage 2), row instructions (Stage 3), and `cfun`/`afun` specifications (Stage 4) into a single pipeline:

```r
lyt <- basic_table(
  title = "...",
  subtitles = c("..."),
  main_footer = c("..."),
  prov_footer = c("..."),
  show_colcounts = ...,
  colcount_format = "N=xx",
  top_level_section_div = " "
) |>
  # [Stage 2: Column Structure Pipeline]
  ... |>
  # [Stage 3 & 4: Row Splits + summarize_row_groups(cfun, extra_args) + analyze(afun, extra_args)]
  ... |>
  # [Optional Top-Left Leaf Label]
  append_topleft("...")

# Contract verification (all 6 lines mandatory; write "no action" when not applicable):
#   C1 (alt_counts_df): <condition> → ACTION REQUIRED: alt_counts_df = <dataset> | no action
#   C2 (ref_path):      <condition> → ...
#   C3 (format sync):   <condition> → ...
#   C4 (split_label):   <condition> → ...
#   C5 (topleft):       <condition> → ...
#   C7 (mixed nesting): <condition> → ...
alt_counts_df <- <dataset>  # df itself when no separate subject-count dataset is needed
stopifnot(
  "data must not be duplicated — use layout-level structure instead" =
    nrow(alt_counts_df) == dplyr::n_distinct(alt_counts_df[["<id_var>"]])
)
tbl <- build_table(lyt, df, alt_counts_df = alt_counts_df)
```

Before executing `build_table()`, verify all **Seven Cross-Dimension Integration Contracts** in Section 3 below. The pre-`build_table()` block shown above is mandatory in every generated script — all 8 lines. The `alt_counts_df` assignment is the authoritative resolution of C1 and the single source of truth consumed by both the `stopifnot()` guard and `build_table()`: assign the separate subject-count dataset (e.g., `adsl`) for event-level or repeated-measures tables, or assign `df` itself for subject-level tables where no separate subject-count dataset is needed. Never pass the dataset literal directly to `build_table()` — always use the named variable `alt_counts_df`. Substitute `<dataset>`, `df`, and `<id_var>` with the actual names determined in Stage 1.

**Per-Call Decision Comment**: For each `summarize_row_groups()` and `analyze()` call, include a structured comment immediately above the call:

```r
# afun: <function> | .var: <variable> | .stats: <stat_names>
#   <one-row-per-subject | event-level | repeated-measures> → <counting mechanism chosen>
#   <column-conditional | row-conditional | dual | none>
```

**Log** — `artifacts`: The contract verification comment block and the complete integrated layout code; execution telemetry. `full` Tier 1 fields: Contract resolution reasoning, integration conflicts identified and resolved, `alt_counts_df` assignment verification reasoning. Catch-all notes.

---

### Stage 6: Post-Build Introspection, Sorting & Pruning → Defer to [`introspection_sort_prune.md`](./introspection_sort_prune.md)

After `build_table()` returns, **all operations on the built `TableTree` object** — navigating its structure, extracting values, removing rows, and reordering rows — are covered by **[introspection_sort_prune.md](./introspection_sort_prune.md)**. Defer to that skill for:

- **Pathing**: Row and column path construction, layout-instruction-to-path mapping, `"*"` wildcards, `"@content"` navigation, discovery tools (`table_structure`, `row_paths_summary`, `col_paths_summary`).
- **Value extraction**: `cell_values`, `row_values`, `value_at`, `tt_at_path` — including wildcard support differences between row and column paths.
- **Pruning**: Removing empty or low-count rows/subtrees (e.g., "omit SOCs with zero subjects"). Built-in and custom pruning functions (`prune_empty_level`, `low_obs_pruner`, `count_pruner`, `bspt_pruner`, custom `prune_func`).
- **Sorting**: Reordering rows by computed cell values (e.g., "sort SOC and PT by decreasing incidence"). Built-in and custom score functions (`jj_complex_scorefun`, `cont_n_allcols`, `cont_n_onecol`, column-path-based scorers, category pinning).
- **Recipes**: Common post-processing patterns (AE incidence sort, reference-column sort, multi-level hierarchical sort, spanning-header-aware sort).
- **Debugging**: Path resolution errors, score function input inspection, sort result verification.

**When both pruning and sorting are required, prune before sorting** — pruning changes which rows exist, and sorting must operate on the final row set. When only sorting is required (no spec-mandated cutoff), sort directly without pruning.

> [!CAUTION]
> **Mandatory Pruner Selection Gate**: Not every table requires pruning. Only prune when the table specification explicitly calls for a row-retention rule (frequency cutoff, count threshold, or explicit instruction to remove empty rows). When pruning is required, every `safe_prune_table()` / `prune_table()` call MUST explicitly specify the `prune_func` argument — never omit it. If the correct pruner is `prune_empty_level`, write `prune_func = prune_empty_level` explicitly. There is no case where omitting `prune_func` is acceptable. Before writing any pruning code, consult [introspection_sort_prune.md](./introspection_sort_prune.md) Section 3.0 to determine whether pruning is needed and, if so, which pruner to use.
>
> **Mandatory Decision Comment Block**: Every generated script MUST include a decision comment block immediately before the post-build pipeline that records whether pruning and sorting are required and why (see [introspection_sort_prune.md](./introspection_sort_prune.md) Section 3.0 for format). This is mandatory even when neither operation is needed.

```r
# Post-build decisions:
#   Pruning required by spec: YES — frequency cutoff ≥xx% (placeholder)
#   Sorting required by spec: YES — sort SOC and PT by decreasing incidence

# Study-specific frequency cutoff (Section 3.0 of introspection_sort_prune.md)
freq_cutoff <- NA_real_  # TODO: set study-specific cutoff

tbl <- build_table(lyt, df, alt_counts_df = adsl)

if (!is.na(freq_cutoff)) {
  tbl <- tbl |> safe_prune_table(prune_func = bspt_pruner(fraction = freq_cutoff))
}

tbl <- tbl |>
  sort_at_path("AEBODSYS", jj_complex_scorefun(), decreasing = TRUE) |>
  sort_at_path(c("AEBODSYS", "*", "AEDECOD"), jj_complex_scorefun(), decreasing = TRUE)
```

**Log** — `artifacts`: The post-build decision comment block and any `safe_prune_table()` / `sort_at_path()` code; execution telemetry. `full` Tier 1 fields: Pruning/sorting determination reasoning, pruner selection deliberation, score function construction reasoning. Catch-all notes.

---

## 3. Cross-Dimension Integration Contracts

When combining column layouts, row layouts, and analysis functions, the following seven contracts must hold:

### Contract 1: Dataset Synchronization Between `df` and `alt_counts_df`
- Every variable referenced in **any** `split_cols_by*()` call (including helper spanning variables like `colspan_trt`, `rrisk_header`, `rrisk_label`) **must exist on both `df` and `alt_counts_df`** with identical factor levels in the same order.
- Every outer row-split variable referenced in **`denom_by`** (e.g., `denom_by = "SEX"`) **must also exist on both `df` and `alt_counts_df`** with identical factor levels.
- **Standard Idiom**: Create spanning/header variables and factor levels on `adsl` first (e.g., via `create_colspan_var()`), then merge `adsl` columns into the analysis dataset `df` (`adae <- dplyr::left_join(adae, adsl)` or `dplyr::right_join(adae, adsl, by = "USUBJID")`).
- **Factor Level Hygiene After Filtering and Joining**: Filtering `adsl` (e.g., removing `"Screen Failure"`) can leave stale factor levels or convert factors to character. After any filter, re-apply `factor()` to drop unused levels. After joining, synchronize factor levels between `df` and `alt_counts_df`:
  ```r
  adsl <- adsl |> filter(...) |> mutate(TRT01A = factor(TRT01A))
  adae <- adae |> mutate(TRT01A = factor(TRT01A, levels = levels(adsl$TRT01A)))
  ```
  `create_colspan_var()` / `create_colspan_map()` and `grouped_cols_w_diffs()` require factor input with matching levels. **Never create a spanning variable with raw `ifelse(..., " ", "Active ...")` without wrapping it in `factor(..., levels = c(active_lbl, " "))`**: `create_colspan_map()` does not error on character input—instead, ASCII ordering sorts `" "` (32) before `"A"` (65), silently placing Placebo to the *left* of Active Treatment. Always use `create_colspan_var()` on `adsl` first, and synchronize onto `df` via `factor(..., levels = levels(adsl$...))` rather than independent `droplevels()` (which can drop unobserved arm levels in pre-filtered event datasets). Character or mismatched-level variables cause silent column reordering, `"All facets matched removal criteria"`, or `create_colspan_map` errors.

### Contract 2: Reference Path (`ref_path`) Alignment Between Column Layout and `afun`/`cfun`
> **RULE: IF `grouped_cols_w_diffs()` is used, THEN `ref_path` must NOT appear in `extra_args`.** See [col_struct_layout.md](./col_struct_layout.md) Section 8.1 for the full rule.

- Any comparative `junco` function (`a_freq_j(..., riskdiff = TRUE)`, `a_eair100_j(..., riskdiff = TRUE)`, `a_diff_means()`, `a_summarize_ex_j(..., comp_btw_group = TRUE)`, `a_summarize_aval_chg_diff_j()`, `a_summarize_ancova_j()`, `a_lsmeans()`, `a_proportion_diff_j()`, `a_odds_ratio_j()`, `a_relative_risk()`, `a_cmhrms_j()`, `a_patyrs_j()`) requires `ref_path` to point to the exact column tree path of the control/reference group:
  - With spanning header variable `"colspan_trt"` (where control arm `"Placebo"` is under span label `" "`):
    ```r
    ref_path <- c("colspan_trt", " ", "TRT01A", "Placebo")
    ```
  - With flat single-level column split on `"TRT01A"`:
    ```r
    ref_path <- c("TRT01A", "Placebo")
    ```

### Contract 3: Subgroup Row Splits + `denom_by` Conditioning
> **RULE: IF a row split partitions subjects into subgroups (e.g., `split_rows_by("SEX")`) AND percentages inside each subgroup should be relative to the subgroup size in that arm (not the full arm N), THEN set `denom = "n_altdf"` and `denom_by = "<row_split_var>"` in `extra_args` of all nested `summarize_row_groups()` and `analyze()` calls.**

- Whenever row faceting splits the table by a demographic/baseline subgroup variable and percentages inside each subgroup are out of the **subgroup sample size in that treatment arm** (rather than the full arm `N`), you must:
  1. Pass the subject-count dataset as `alt_counts_df` to `build_table()`.
  2. Set `denom = "n_altdf"` and `denom_by = "SEX"` (matching the outer `split_rows_by` variable name) inside `extra_args` of all nested `summarize_row_groups()` and `analyze()` calls.
  3. Typically use `.stats = "count_unique_denom_fraction"` (`xx / xx (xx.x%)`) in the subgroup body rows because the subgroup denominator `N` differs from the column header `(N=xx)`.

### Contract 4: Multi-Variable Column Splits (`split_cols_by_multivar`) & Row/Analysis Coupling
When columns represent multiple variables or statistics rather than pure subpopulations, column splits, row splits, and `afun` must be coupled as follows:

| Layout Pattern | Column Structure (`col_struct_layout.md`) | Row Structure (`row_struct_layout.md`) | `afun` & Data Prep (`select_afuns.md`) |
| :--- | :--- | :--- | :--- |
| **3-Column Lab / Vital Signs + Diff**<br>(`n/N (%)`, `Mean (95% CI)`, `Mean CFB (95% CI)`, `Diff (95% CI)`) | Main branch: `split_cols_by_multivar(c("AVAL", "AVAL", "CHG"), varlabels = ...)`<br>Diff branch (`nested = FALSE`): `split_cols_by_multivar("CHG", varlabels = " ")` | `split_rows_by("PARAM", split_fun = drop_split_levels, label_pos = "topleft") \|> split_rows_by("AVISIT", split_fun = drop_split_levels, label_pos = "topleft", child_labels = "hidden")` | Pass dummy var `"STUDYID"` to `analyze("STUDYID", afun = a_summarize_aval_chg_diff_j, extra_args = list(multivars = c("AVAL", "AVAL", "CHG"), ref_path = ..., comp_btw_group = TRUE))`. Set `df[df$ABLFL == "Y", "CHG"] <- NA` so baseline CFB and Diff cells are blank. |
| **Stats-in-Columns Layout**<br>(`Visit Values [N, Mean, SD, SE, Med, Min, Max]`, `Base Mean (SD)`, `CFB [...]`) | `split_cols_by_multivar(c("AVAL", "BASE", "CHG"), varlabels = ...) \|> split_cols_by("STUDYID", split_fun = make_split_fun(post = list(stats_in_cols_setup())))` | `split_rows_by("PARAM", split_fun = drop_split_levels) \|> split_rows_by("ARMCD", labels_var = "ARM")` | `analyze("AVISIT", afun = column_stats, extra_args = list(exclude_visits = c("BASELINE", "SCREENING"), .formats = "default", formats_var = "fmt_d"))` |

### Contract 5: Top-Left Corner Hierarchy Alignment (`label_pos = "topleft"` + `append_topleft()`)
- Each `split_rows_by(..., split_label = "...", label_pos = "topleft")` adds one line to the top-left corner area, automatically indented by 2 × (nesting depth - 1) spaces.
- Because `analyze()` does not support `label_pos = "topleft"`, if the shell shows a label for the leaf analysis level in the top-left corner (e.g., `"  Preferred Term, n (%)"` under `"System Organ Class"`), add it explicitly via `append_topleft("  Preferred Term, n (%)")` with 2 × (number of parent topleft splits) leading spaces.

### Contract 6: No Data Duplication (Row-Count Preservation Invariant)
- The datasets passed to `build_table(lyt, df, alt_counts_df = ...)` must have the **same number of rows** as the source datasets after filtering and joining.
- **Mandatory verification assertion**: Before calling `build_table()`, the pre-`build_table()` block (Stage 5) includes the following check. `alt_counts_df` is always a real dataset — either the separate subject-count dataset (event-level tables) or `df` itself (subject-level tables).
  ```r
  stopifnot(
    "data must not be duplicated — use layout-level structure instead" =
      nrow(alt_counts_df) == dplyr::n_distinct(alt_counts_df[[id_var]])
  )
  ```
  This assertion is unconditionally mandatory — every generated script must include it regardless of table type.
- **If this assertion fails**, return to Section 1.3 and [col_struct_layout.md](./col_struct_layout.md) Section 2.1 or [row_struct_layout.md](./row_struct_layout.md) Section 5.1 to find the layout-level solution.

### Contract 7: Mixed Nesting Levels (Selective Drill-Down Trade-Off)
- When a shell displays all levels of a factor at the same indentation level (e.g., `COMPLETED`, `DISCONTINUED`, `ONGOING` from `EOSSTT`), and **only one level** (`DISCONTINUED`) expands into indented child rows (`DCSREAS`):
  - **Preferred Production Pattern**: Do **not** add a second `split_rows_by("DCSREAS")`. Instead, terminate after the outer split (if any) with a single `analyze("EOSSTT", afun = junco::a_two_tier, extra_args = list(inner_var = "DCSREAS", drill_down_levs = "DISCONTINUED", ...))`.
  - **Custom `afun` Escalation Pattern ([`custom_afuns.md`](./custom_afuns.md))**: If `junco::a_two_tier` cannot accommodate a specialized inner analysis function, escalate to [custom_afuns.md](./custom_afuns.md) (Section 3.5, Pattern 2D) to conditionally stack the existing primary and detail `afun`s using `indent_mod(det_rvs) <- 1L` and `c()`.
  - **Alternative Structural Pattern**: Use `split_rows_by("EOSSTT") |> summarize_row_groups(...) |> split_rows_by("DCSREAS", split_fun = cond_reason_split) |> analyze(...)` followed by `sanitize_table_struct()` or `prune_table()` post-build.

---

## 4. Complete End-to-End Worked Examples

### Walkthrough 1: Adverse Event Incidence Table with Spanning Headers & Risk Differences

#### Target Shell
```text
                                  Active Study Agent                                                                            
                              A: Drug X    C: Combination   B: Placebo                 Risk Difference (%) (95% CI)             
System Organ Class              N=134          N=132           N=134      A: Drug X vs B: Placebo   C: Combination vs B: Placebo
  Preferred Term, n (%)
————————————————————————————————————————————————————————————————————————————————————————————————————————————————————————————————
Number of subjects with AE   122 (91.0%)    120 (90.9%)     123 (91.8%)      -0.7 (-7.5, 6.0)             -0.9 (-7.6, 5.9)      
                                                                                                                                
cl A.1                       78 (58.2%)      89 (67.4%)     75 (56.0%)       2.2 (-9.6, 14.1)            11.5 (-0.1, 23.1)      
  dcd A.1.1.1.1              50 (37.3%)      63 (47.7%)     45 (33.6%)       3.7 (-7.7, 15.2)             14.1 (2.5, 25.8)      
  dcd A.1.1.1.2              48 (35.8%)      50 (37.9%)     48 (35.8%)       0.0 (-11.5, 11.5)            2.1 (-9.5, 13.7)      
```

#### Step-by-Step Assembly Across Sub-Skills
1. **Stage 1 (Audit)**: Event dataset `adae` with subject population `alt_counts_df = adsl`.
2. **Stage 2 ([`col_struct_layout.md`](./col_struct_layout.md))**: Spanning header `"Active Study Agent"` over active arms, `" "` over `"B: Placebo"`, plus non-nested `"Risk Difference (%) (95% CI)"` branch. Constructed via `create_colspan_var()`, `create_colspan_map()`, and `grouped_cols_w_diffs()` (or manual `split_cols_by`). Reference path is `ref_path <- c("colspan_trt", " ", "ARM", "B: Placebo")`.
3. **Stage 3 ([`row_struct_layout.md`](./row_struct_layout.md))**:
   - Section 1: Unfaceted root `analyze("TRTEMFL")`.
   - Section 2: `split_rows_by("AEBODSYS", split_fun = trim_levels_in_group("AEDECOD"), label_pos = "topleft", section_div = " ", nested = FALSE)` → `summarize_row_groups("AEBODSYS")` → `analyze("AEDECOD")` → `append_topleft("  Preferred Term, n (%)")`.
4. **Stage 4 ([`select_afuns.md`](./select_afuns.md))**:
   - Both `cfun` and `afun` use `junco::a_freq_j` with `denom = "n_altdf"`, `riskdiff = TRUE`, `ref_path = ref_path`, `method = "wald"`, `.stats = "count_unique_fraction"`.
   - Root `TRTEMFL` analysis adds `val = "Y", label = "Number of subjects with AE"`.

#### Integrated Implementation
```r
library(rtables)
library(junco)
library(dplyr)

trtvar <- "ARM"
ctrl_grp <- "B: Placebo"

# 1. Synchronize spanning variables on adsl and adae (Contract 1)
adsl <- create_colspan_var(
  ex_adsl,
  non_active_grp = ctrl_grp,
  non_active_grp_span_lbl = " ",
  active_grp_span_lbl = "Active Study Agent",
  colspan_var = "colspan_trt",
  trt_var = trtvar
)
colspan_trt_map <- create_colspan_map(
  adsl,
  non_active_grp = ctrl_grp,
  non_active_grp_span_lbl = " ",
  active_grp_span_lbl = "Active Study Agent",
  colspan_var = "colspan_trt",
  trt_var = trtvar
)

adae <- ex_adae |>
  mutate(TRTEMFL = "Y") |>
  left_join(adsl, by = intersect(names(ex_adae), names(adsl)))

# 2. Define Reference Path and Shared extra_args (Contract 2)
ref_path <- c("colspan_trt", " ", trtvar, ctrl_grp)

extra_args_rr <- list(
  denom = "n_altdf",
  riskdiff = TRUE,
  ref_path = ref_path,
  method = "wald",
  .stats = "count_unique_fraction"
)

# Shell leaf columns: [A: Drug X, C: Combination, B: Placebo, A: Drug X vs B: Placebo, C: Combination vs B: Placebo]
# Shell colcount format: N=xx

# Combination levels detected: NO
# Column semantic coherence:
#   "Active Study Agent": children = [A: Drug X, C: Combination] → all belong (Type A)
#   " ": children = [B: Placebo] → ungrouped / no semantic claim
#   "Risk Difference (%) (95% CI)": children = [A: Drug X vs B: Placebo, C: Combination vs B: Placebo] → all belong (Type A)

# Row combination levels detected: NO

# 3. Combine Column Layout + Row Layout + afun/cfun
lyt <- basic_table(top_level_section_div = " ", colcount_format = "N=xx") |>
  # Stage 2: Column Structure
  grouped_cols_w_diffs(
    colspan_trt_map,
    diffs_label = "Risk Difference (%) (95% CI)"
  ) |>
  # afun: a_freq_j | .var: TRTEMFL | .stats: count_unique_fraction
  #   event-level → count_unique (subject dedup)
  #   column-conditional (riskdiff = TRUE)
  analyze(
    "TRTEMFL",
    afun = a_freq_j,
    extra_args = append(extra_args_rr, list(val = "Y", label = "Number of subjects with AE"))
  ) |>
  split_rows_by(
    "AEBODSYS",
    split_label = "System Organ Class",
    split_fun = trim_levels_in_group("AEDECOD"),
    label_pos = "topleft",
    section_div = " ",
    nested = FALSE
  ) |>
  # cfun: a_freq_j | .var: AEBODSYS | .stats: count_unique_fraction
  #   event-level → count_unique (subject dedup)
  #   column-conditional (riskdiff = TRUE)
  summarize_row_groups("AEBODSYS", cfun = a_freq_j, extra_args = extra_args_rr) |>
  # afun: a_freq_j | .var: AEDECOD | .stats: count_unique_fraction
  #   event-level → count_unique (subject dedup)
  #   column-conditional (riskdiff = TRUE)
  analyze("AEDECOD", afun = a_freq_j, extra_args = extra_args_rr) |>
  append_topleft("  Preferred Term, n (%)")

# Contract verification (all 6 lines mandatory; write "no action" when not applicable):
#   C1 (alt_counts_df): event-level adae → alt_counts_df = adsl
#   C2 (ref_path):      grouped_cols_w_diffs auto-injects → no action (ref_path in extra_args for cfun/afun only)
#   C3 (format sync):   no action
#   C4 (split_label):   no action
#   C5 (topleft):       1 topleft split + append_topleft → ACTION REQUIRED
#   C7 (mixed nesting): no action
alt_counts_df <- adsl
stopifnot(
  "data must not be duplicated — use layout-level structure instead" =
    nrow(alt_counts_df) == dplyr::n_distinct(alt_counts_df[["USUBJID"]])
)
tbl <- build_table(lyt, adae, alt_counts_df = alt_counts_df)

# Post-build decisions:
#   Pruning required by spec: NO
#   Sorting required by spec: YES — sort SOC and PT by decreasing incidence
tbl <- tbl |>
  sort_at_path("AEBODSYS", jj_complex_scorefun(), decreasing = TRUE) |>
  sort_at_path(c("AEBODSYS", "*", "AEDECOD"), jj_complex_scorefun(), decreasing = TRUE)
```

---

### Walkthrough 2: Stratified Multi-Section Subject Response Table

#### Target Shell
```text
                          A                         B           
RACE           A: Drug X    B: Placebo   A: Drug X    B: Placebo
  SEX            (N=xx)       (N=xx)       (N=xx)       (N=xx)  
————————————————————————————————————————————————————————————————
All Patients                                                    
  Yes          xx (xx.x%)   xx (xx.x%)   xx (xx.x%)   xx (xx.x%)
  No           xx (xx.x%)   xx (xx.x%)   xx (xx.x%)   xx (xx.x%)
Asian                                                           
  Male             xx           xx           xx           xx    
    Yes        xx (xx.x%)   xx (xx.x%)   xx (xx.x%)   xx (xx.x%)
    No         xx (xx.x%)   xx (xx.x%)   xx (xx.x%)   xx (xx.x%)
  Female           xx           xx           xx           xx    
    Yes        xx (xx.x%)   xx (xx.x%)   xx (xx.x%)   xx (xx.x%)
    No         xx (xx.x%)   xx (xx.x%)   xx (xx.x%)   xx (xx.x%)
```

#### Step-by-Step Assembly Across Sub-Skills
1. **Stage 2 ([`col_struct_layout.md`](./col_struct_layout.md))**: Nested 2-level column split `split_cols_by("STRATA1", split_fun = keep_split_levels(c("A", "B"))) |> split_cols_by("ARM", split_fun = keep_split_levels(c("A: Drug X", "B: Placebo")), show_colcounts = TRUE)`.
2. **Stage 3 ([`row_struct_layout.md`](./row_struct_layout.md))**:
   - Section 1: Unfaceted root `analyze("BMEASIFL", var_labels = "All Patients", show_labels = "visible")`.
   - Section 2: `split_rows_by("RACE", label_pos = "topleft")` (no `summarize_row_groups`, so `"Asian"` is a pure label row) → `split_rows_by("SEX", split_fun = keep_split_levels(c("Male", "Female")), label_pos = "topleft")` → `summarize_row_groups()` (gives `"Male   xx"` marginal count row) → `analyze("BMEASIFL")`.
3. **Stage 4 ([`select_afuns.md`](./select_afuns.md))**:
   - `summarize_row_groups(format = "xx")` (or `cfun = a_freq_j` with `.stats = "n_df"`).
   - `analyze("BMEASIFL", afun = a_freq_j, extra_args = list(.stats = "count_unique_fraction", denom = "N_col"))` (or `afun = counts_wpcts`).

#### Integrated Implementation
```r
library(rtables)
library(junco)

# Shell leaf columns: [A: Drug X, B: Placebo] (nested under STRATA1 levels A, B)
# Shell colcount format: (N=xx)

# Combination levels detected: NO
# Column semantic coherence:
#   "A": children = [A: Drug X, B: Placebo] → all belong (Type A)
#   "B": children = [A: Drug X, B: Placebo] → all belong (Type A)

# Row combination levels detected: NO

lyt <- basic_table() |>
  # Stage 2: Column Structure
  split_cols_by("STRATA1", split_fun = keep_split_levels(only = c("A", "B"))) |>
  split_cols_by(
    "ARM",
    split_fun = keep_split_levels(only = c("A: Drug X", "B: Placebo")),
    show_colcounts = TRUE
  ) |>
  # afun: a_freq_j | .var: BMEASIFL | .stats: count_unique_fraction
  #   one-row-per-subject → row count OK
  #   none
  analyze(
    "BMEASIFL",
    afun = a_freq_j,
    extra_args = list(.stats = "count_unique_fraction", denom = "N_col"),
    var_labels = "All Patients",
    show_labels = "visible"
  ) |>
  split_rows_by("RACE", label_pos = "topleft") |>
  split_rows_by(
    "SEX",
    split_fun = keep_split_levels(only = c("Male", "Female")),
    label_pos = "topleft"
  ) |>
  # cfun: default (format = "xx") | .var: SEX
  #   one-row-per-subject → row count OK
  #   none
  summarize_row_groups(format = "xx") |>
  # afun: a_freq_j | .var: BMEASIFL | .stats: count_unique_fraction
  #   one-row-per-subject → row count OK
  #   none
  analyze(
    "BMEASIFL",
    afun = a_freq_j,
    extra_args = list(.stats = "count_unique_fraction", denom = "N_col")
  )

# Contract verification (all 6 lines mandatory; write "no action" when not applicable):
#   C1 (alt_counts_df): subject-level adsl → alt_counts_df = adsl
#   C2 (ref_path):      no action
#   C3 (format sync):   no action
#   C4 (split_label):   no action
#   C5 (topleft):       2 topleft splits → ACTION REQUIRED
#   C7 (mixed nesting): no action
alt_counts_df <- adsl
stopifnot(
  "data must not be duplicated — use layout-level structure instead" =
    nrow(alt_counts_df) == dplyr::n_distinct(alt_counts_df[["USUBJID"]])
)
tbl <- build_table(lyt, adsl, alt_counts_df = alt_counts_df)

# Post-build decisions:
#   Pruning required by spec: NO
#   Sorting required by spec: NO
```

---

### Walkthrough 3: 3-Column Longitudinal Vital Signs Table with Difference in Mean Change

#### Target Shell
```text
                                               Active Study Agent                                             Difference in Mean Change (95% CI)
                                                   A: Drug X                           B: Placebo                  A: Drug X vs B: Placebo      
Parameter                                            N=134                               N=134                              N=134               
  Study Visit         n/N (%)        Mean (95% CI)   Mean CFB (95% CI)    n/N (%)        Mean (95% CI)   Mean CFB (95% CI)                      
————————————————————————————————————————————————————————————————————————————————————————————————————————————————————————————————————————————————
Diastolic Blood Pressure
  SCREENING       134/134 (100.0%) 50.0 (48.7, 51.2)                  134/134 (100.0%) 50.8 (49.3, 52.2)                                        
  BASELINE        134/134 (100.0%) 48.6 (47.2, 50.0)                  134/134 (100.0%) 50.4 (49.1, 51.8)                                        
  WEEK 1 DAY 8    134/134 (100.0%) 50.3 (49.0, 51.5)  1.7 (-0.2, 3.5) 134/134 (100.0%) 49.7 (48.4, 51.0) -0.8 (-2.6, 1.1)     2.4 (-0.2, 5.0)  
```

#### Integrated Implementation (Satisfying Contracts 1, 2, 4, and 5)
```r
library(rtables)
library(junco)
library(dplyr)

trtvar <- "ARM"
ctrl_grp <- "B: Placebo"
multivars <- c("AVAL", "AVAL", "CHG")

# 1. Data Prep & Synchronization (Contracts 1 & 4)
adsl <- ex_adsl |>
  mutate(
    colspan_trt = factor(ifelse(.data[[trtvar]] == ctrl_grp, " ", "Active Study Agent"),
                         levels = c("Active Study Agent", " ")),
    rrisk_header_vs = "Difference in Mean Change (95% CI)",
    rrisk_label = paste(.data[[trtvar]], "vs", ctrl_grp)
  )

colspan_trt_map <- create_colspan_map(
  adsl,
  non_active_grp = ctrl_grp,
  non_active_grp_span_lbl = " ",
  active_grp_span_lbl = "Active Study Agent",
  colspan_var = "colspan_trt",
  trt_var = trtvar
)

advs <- ex_advs |>
  left_join(adsl, by = intersect(names(ex_advs), names(adsl)))
advs[advs[["ABLFL"]] == "Y", "CHG"] <- NA

# 2. Reference Path & extra_args for a_summarize_aval_chg_diff_j (Contracts 2 & 4)
ref_path <- c("colspan_trt", " ", trtvar, ctrl_grp)

extra_args_3col <- list(
  format_na_str = rep(NA, 3),
  ref_path = ref_path,
  ancova = FALSE,
  comp_btw_group = TRUE,
  multivars = multivars
)

# 3. Full Layout Combining Column Splits, Row Splits, and afun
lyt_vs <- basic_table(show_colcounts = FALSE, colcount_format = "N=xx") |>
  # Stage 2: Main 3-Column Branch per Arm
  split_cols_by("colspan_trt", split_fun = trim_levels_to_map(map = colspan_trt_map)) |>
  split_cols_by(trtvar, show_colcounts = TRUE, colcount_format = "N=xx") |>
  split_cols_by_multivar(
    multivars,
    varlabels = c("n/N (%)", "Mean (95% CI)", "Mean Change From Baseline (95% CI)")
  ) |>
  # Stage 2: Non-Nested Difference Branch (1 multivar column on CHG)
  split_cols_by("rrisk_header_vs", nested = FALSE) |>
  split_cols_by(
    trtvar,
    split_fun = remove_split_levels(ctrl_grp),
    labels_var = "rrisk_label",
    show_colcounts = TRUE,
    colcount_format = "N=xx"
  ) |>
  split_cols_by_multivar(multivars[3], varlabels = c(" ")) |>
  # Stage 3: Row Splits (with child_labels = "hidden" on AVISIT per Contract 4)
  split_rows_by(
    "PARAM",
    label_pos = "topleft",
    split_label = "Parameter",
    section_div = " ",
    split_fun = drop_split_levels
  ) |>
  split_rows_by(
    "AVISIT",
    label_pos = "topleft",
    split_label = "Study Visit",
    split_fun = drop_split_levels,
    child_labels = "hidden"
  ) |>
  # Stage 4: Dummy var "STUDYID" analyzed by a_summarize_aval_chg_diff_j
  analyze("STUDYID", afun = a_summarize_aval_chg_diff_j, extra_args = extra_args_3col)

tbl_vs <- build_table(lyt_vs, advs, alt_counts_df = adsl)
```

---

## 5. Modifying, Extending, or Pruning Existing Template Layouts

When adapting an existing template layout script rather than starting from scratch:

1. **Removing a Row Section**:
   - Identify the `split_rows_by*()` chain and its terminating `analyze()` call(s) that correspond to the unwanted section and delete them together.
   - **Never delete all `analyze()` calls under a `split_rows_by*()`**: Leaving an unterminated `split_rows_by*()` creates a degenerate layout tree.
   - **Check `at_sibling` anchors**: If you remove the first section of a layout and later sections were anchored to it via `at_sibling = "<first_var>"`, update `at_sibling` on the remaining sections to point to the new first section.
2. **Wrapping an Existing Multi-Section Layout into a Subgroup Table**:
   - If you prepend an outer subgroup split (e.g., `split_rows_by("STRATA1", page_by = TRUE)`) to a multi-section layout, ensure every subsequent top-level section in the template uses **`at_sibling = "<first_section_var>"`** rather than `nested = FALSE` (or implicit post-`analyze` un-nesting). Otherwise, sections 2+ will escape outside `STRATA1` to the root of the table.
   - **Important**: The `at_sibling` anchor must point to a *child* of the `page_by` split (e.g., the first inner split or analyze), never to the `page_by` split itself — `at_sibling` targeting a `page_by` split raises an error.
3. **Turning Off Comparison / Risk Difference Columns**:
   - In `grouped_cols_w_diffs(trt_map, diff_cols = FALSE)`, setting `diff_cols = FALSE` removes the difference columns cleanly; in `a_freq_j` or `a_summarize_aval_chg_diff_j`, also set `riskdiff = FALSE` or `comp_btw_group = FALSE` in `extra_args`.

---

## 6. Master End-to-End Verification Checklist

Before delivering any `rtables` + `junco` table implementation, verify all 11 items:

1. **Column Structure Verified ([`col_struct_layout.md`](./col_struct_layout.md))**:
   - Does the column header hierarchy, leaf column set (no unrequested `Total` or extra treatment splits), spanning label order/alignment, and `N=xx` vs. `(N=xx)` format & visibility match the shell?
   - Are unobserved factor levels kept or dropped as intended?
2. **Row Faceting Structure Verified ([`row_struct_layout.md`](./row_struct_layout.md))**:
   - Does every `split_rows_by*()` branch terminate in at least one `analyze()` call?
   - Are `summarize_row_groups()` calls placed immediately after the `split_rows_by*()` they summarize?
   - Are `label_pos`, `child_labels`, and `show_labels` set so there are no duplicate or missing group/variable headers?
   - Are section headers in stacked `analyze()` layouts (Archetype 1) implemented via `var_labels = "...", show_labels = "visible"` on the `analyze()` call, **not** via `rcell(NULL)` inside the `afun`?
3. **Split Function Semantics Verified ([`row_struct_layout.md`](./row_struct_layout.md) & [`col_struct_layout.md`](./col_struct_layout.md))**:
   - Are hierarchically nested variables (`AEBODSYS -> AEDECOD`) trimmed via `trim_levels_in_group()` or `trim_levels_to_map()`?
   - Is `drop_split_levels` avoided on inner splits when a uniform inner factor scale (`SEX`, `AETOXGR`) is required across all outer groups?
4. **Statistical Function Selection & Custom Escalation Verified ([`select_afuns.md`](./select_afuns.md) & [`custom_afuns.md`](./custom_afuns.md))**:
   - Does the selected `afun`/`cfun` count the right unit (unique subjects vs. events vs. worst grade vs. person-years)?
   - Does `denom` (and `denom_by` for subgroup tables) match the target denominator population?
   - Does the `afun`/`cfun` handle all column-conditional and row-conditional facets (risk differences, baseline visit exclusions, selective drill-downs)?
   - If no existing `afun`/`cfun` fit and you escalated to [`custom_afuns.md`](./custom_afuns.md), did you prioritize reusing/extending existing functions (`make_afun()`, `c(rvs1, rvs2)`, `junco::get_ref_info()`) over bespoke code, and does the custom function return identical row counts and row names across all columns (including 0-row facets)?
5. **Dataset Synchronization (`df` vs. `alt_counts_df`)**:
   - Is the subject-count dataset passed as `alt_counts_df` to `build_table()` for all event/repeated-measures tables?
   - Do all column-split variables and `denom_by` variables exist with identical factor levels on both `df` and `alt_counts_df`?
   - **No Data Duplication (Contract 6)**: Does the script contain `stopifnot("data must not be duplicated ..." = nrow(alt_counts_df) == dplyr::n_distinct(alt_counts_df[[id_var]]))` immediately before `build_table()`? Is `alt_counts_df` assigned to the separate subject-count dataset for event-level tables, or to `df` itself for subject-level tables? If the assertion fails, the data preparation contains prohibited row duplication — return to Section 1.3 and [col_struct_layout.md](./col_struct_layout.md) Section 2.1 or [row_struct_layout.md](./row_struct_layout.md) Section 5.1.
6. **Reference Path (`ref_path`) Consistency**:
   - IF `grouped_cols_w_diffs()` is used, `ref_path` must NOT appear in `extra_args`. IF manual `split_cols_by()` comparison branches, does `ref_path` match the exact `c(split_var, split_val, ...)` path to the control column?
7. **Precision & Formatting (`formats_d`)**:
   - Are parameter-specific decimal precisions (`formats_var = "fmt_d"`) or significant figures (`format_sigfig_j()`) wired with `.formats = "default"` where required?
8. **Top-Left & Section Dividers**:
   - Are `label_pos = "topleft"`, `append_topleft()`, `section_div`, and `top_level_section_div` aligned with the shell's visual layout?
9. **Structured Decision Provenance**:
   - **Contract Verification Block**: Does the script contain a `# Contract verification:` comment block immediately before `build_table()` with all 6 lines (C1–C5, C7), each showing ACTION REQUIRED or "no action"?
   - **Per-Call Decision Comments**: Does each `summarize_row_groups()` and `analyze()` call have a structured `# afun:` / `# cfun:` comment recording function selection, granularity verification, and conditionality assessment?
   - **Post-Build Decision Block**: Does the script contain a `# Post-build decisions:` comment block immediately before the post-build pipeline that explicitly records whether pruning and sorting are required? This block is mandatory even when neither operation is needed.
10. **Post-Build Introspection, Sorting & Pruning ([`introspection_sort_prune.md`](./introspection_sort_prune.md))**:
   - **Pruning Decision Gate**: If pruning is present, does the call explicitly name `prune_func`? If pruning is absent, does the spec confirm no row-retention rule? (See Stage 6 CAUTION block above for the full rule.)
   - **Sorting Decision Gate**: Does the table specification require sorting? If so, is `sort_at_path()` called with the correct path(s) and score function? If not, is `sort_at_path()` absent?
   - If both pruning and sorting are required, is pruning called before `sort_at_path()`?
   - Do the sort paths match the actual table structure (verify with `table_structure()` or `row_paths_summary()`)?
   - Does the score function match the type of children at the sort path (content-row-based for subtables with `summarize_row_groups()`, `row_values`-based for `DataRow`s from `analyze()`)?
   - For spanning column layouts, does the score function target the correct column(s) rather than inadvertently including risk difference columns?
11. **Shell-Fidelity Parity Check (Rows, Titles, Footers)**:
   - Compare rendered output line-by-line against the target shell: are all `title` / `subtitles` and `main_footer` (`Note:` blocks at the bottom of the shell) included?
   - Are all required rows present in the exact order and indentation requested (including `.indent_mods` for nested summary statistics such as `95% CI` / `p-value` under contrast headers)?

