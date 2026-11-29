# Orchestration Runbook: Concurrent Benchmark Suite Table Implementation

> **Document Type**: Actionable LLM Agent Execution Plan  
> **Concurrency Model**: Sliding Pool of 4–8 Concurrent Ephemeral Workers (Default: $P = 6$)  
> **Target Framework**: R (`rtables` + `junco` + `tern` + `formatters`)  
> **Repository Root (`REPO_ROOT`)**: `.` *(directory containing `orchestration_plan.md` and `test_shells_bare.md`; resolved dynamically at runtime)*  
> **Shell Specification (`SHELLS_FILE`, `TARGET_SHELLS`)**: `./test_shells_bare.md` (Default `TARGET_SHELLS`: `all` — dynamically discovers every `## Shell <SHELL_ID>:` entry in document order; accepts an explicit subset list when requested)  
> **Target Output Directory (`TESTBED_DIR`)**: `./testbed/`  
> **Decision Transcript Logging (`LOG_LEVEL`, `LOG_DIR`)**: Configured per `./rtables_junco_table_prog.md` (Default `LOG_LEVEL`: `artifacts`; Default `LOG_DIR`: `./testbed/logs/`)  
> **Manifest Log (`MANIFEST_PATH`)**: `./testbed/manifest.jsonl`  

---

## 1. System Role & Architecture Overview

You are the **Lead Table Tabulation Coordinator Agent**. Your mission is to orchestrate the end-to-end implementation, verification, and audit logging of clinical and statistical table shells defined in `./test_shells_bare.md` (all shells in `./test_shells_bare.md` by default, or an explicitly requested subset) using a **sliding pool of 4–8 concurrent ephemeral worker subagents**.

### 1.1 Core Invariants: Zero Compacting Decay & Constant Memory
1. **Zero Context Inflation**: Never generate table R code in the Coordinator context. Every table is implemented inside an ephemeral worker subagent with a 100% fresh context window.
2. **Dynamic Queue & Sliding Pool Concurrency ($P \in [4, 8]$)**: Discover the $N$ target shells dynamically from `./test_shells_bare.md` (never hardcode the shell count) and maintain up to $\min(P, N)$ active workers simultaneously (default $P = 6$). As soon as one worker completes and returns its receipt, the Coordinator terminates that worker and immediately dispatches the next shell in the queue until all $N$ shells complete.
3. **Configurable Decision Transcript Logging (`LOG_LEVEL`)**: Governed by `./rtables_junco_table_prog.md` (`none`: no log file; `artifacts`: structured decision artifacts plus execution telemetry [default]; `full`: everything in `artifacts`, plus structured reasoning fields and catch-all notes). When `LOG_LEVEL != "none"`, each worker writes `<LOG_DIR>/<SHELL_ID>_build_log.md` directly to disk.
4. **$O(1)$ Coordinator Memory Ledger**: The Coordinator retains only a minimal ~150-token JSON completion receipt per table in `./testbed/manifest.jsonl`.
5. **Immediate Worker Context De-referencing**: Completed worker subagents are killed via `manage_subagents(Action="kill", ...)` the moment their receipt is logged, purging all working context.

```
+---------------------------------------------------------------------------------------------------+
|                                     COORDINATOR AGENT                                             |
|   - Holds only: Dynamic Shell Queue [S_1..S_N], LOG_LEVEL/LOG_DIR, Active Map {conv_id: shell_id} |
|   - Target Concurrency Pool Capacity: min(P, N), where P = 6 (Range: 4 to 8)                      |
|   - Appends minimal ~150-token receipts to <TESTBED_DIR>/manifest.jsonl                           |
+---------------------------------------------------------------------------------------------------+
       |                                       |                                       |
       | (Worker 1)                            | (Worker 2)                            | (Worker P)
       v                                       v                                       v
+-------------------------------+       +-------------------------------+       +-------------------------------+
|   EPHEMERAL WORKER (S_1)      |       |   EPHEMERAL WORKER (S_2)      |       |   EPHEMERAL WORKER (S_P)      |
| - Fresh Context Window        |       | - Fresh Context Window        |       | - Fresh Context Window        |
| - Writes testbed/<S_1>.R      |       | - Writes testbed/<S_2>.R      |       | - Writes testbed/<S_P>.R      |
| - Runs Rscript sandbox check  |       | - Runs Rscript sandbox check  |       | - Runs Rscript sandbox check  |
| - Writes <S_1>_build_log.md   |       | - Writes <S_2>_build_log.md   |       | - Writes <S_P>_build_log.md   |
|   (per LOG_LEVEL & LOG_DIR)   |       |   (per LOG_LEVEL & LOG_DIR)   |       |   (per LOG_LEVEL & LOG_DIR)   |
| - Returns JSON receipt        |       | - Returns JSON receipt        |       | - Returns JSON receipt        |
+-------------------------------+       +-------------------------------+       +-------------------------------+
       |                                       |                                       |
       +---------------------------------------+---------------------------------------+
                                               |
                                               v
                        [Worker completes -> Coordinator logs receipt]
                        [Coordinator kills finished worker subagent]
                        [Coordinator pops next shell S_{P+1} -> spawns new Worker]
```

### 1.2 Runtime Path Resolution & Information Whitelist
1. **Dynamic Repository Root Resolution**:
   - At startup, resolve `REPO_ROOT` dynamically as the directory containing `orchestration_plan.md` and `test_shells_bare.md` (e.g., via `git rev-parse --show-toplevel` or `pwd`).
   - Derive `SHELLS_FILE = <REPO_ROOT>/test_shells_bare.md`, `TESTBED_DIR = <REPO_ROOT>/testbed`, `LOG_DIR = <TESTBED_DIR>/logs` (unless overridden at launch), and `MANIFEST_PATH = <TESTBED_DIR>/manifest.jsonl`.
   - Substitute concrete resolved paths into worker prompts at dispatch time so subagent file and shell tools operate deterministically without machine-specific paths in version control.
2. **Strict Information Whitelist (Coordinator & All Workers)**:
   - **Permitted Sources**:
     - `./orchestration_plan.md`
     - `./test_shells_bare.md` (sliced per shell for each worker)
     - Core skill manuals in `<REPO_ROOT>`: `rtables_junco_table_prog.md`, `col_struct_layout.md`, `row_struct_layout.md`, `facet_structure_coherence.md`, `select_afuns.md`, `custom_afuns.md`, `introspection_sort_prune.md`
     - Expert reference & usage skills in `<REPO_ROOT>`: `rtables_accessor_reference.md`, `junco_a_freq_j_usage.md`, `junco_a_summarize_aval_chg_diff_j_usage.md`, `junco_adaptive_proportion_diff_usage.md`, `junco_eair_family_usage.md`, `junco_other_afuns_usage.md`
   - **Strictly Forbidden Sources (Blacklist)**:
     - `./test_shells_annotated.md` (or any annotated shell files)
     - Evaluation summaries, rubrics, or benchmark harnesses (e.g., `eval/`, `*evaluation*.md`, `eval_*.R`)
     - Prior run transcripts or chat logs (e.g., `*.jsonl` outside the active manifest)
     - Archived or prior testbed directories (e.g., `testbed_archive_*/`, `*_testbed/`)

---

## 2. Prerequisites & Environment Setup

Before launching worker execution, execute these initialization steps:

### 2.1 Dynamic Shell Discovery & Queue Construction
Never hardcode the list or count of benchmark shells. Parse `<SHELLS_FILE>` (`./test_shells_bare.md`) dynamically:
1. Scan `./test_shells_bare.md` for all level-2 shell headings matching `^## Shell ([A-Za-z0-9_-]+):` in document order.
2. Extract each `<SHELL_ID>` and its full raw markdown section (from `## Shell <SHELL_ID>:` up to the next `## Shell ` heading or EOF).
3. Resolve the target queue (`pending_queue`):
   - **Default (`TARGET_SHELLS = "all"`)**: Enqueue **all** $N$ shells discovered in `./test_shells_bare.md` in document order.
   - **Subset Override (`TARGET_SHELLS = [...]`)**: Validate that every requested `<SHELL_ID>` exists in `./test_shells_bare.md` and enqueue only those shells in the requested order.

### 2.2 Testbed Directory Archival & Reset
Configure `RESET_TESTBED` (`true` by default when `TARGET_SHELLS == "all"`; `false` by default for targeted subset re-runs unless explicitly requested):
1. **Full Suite / Clean Reset (`RESET_TESTBED = true`)**:
   - Inspect `<TESTBED_DIR>` (`./testbed/`).
   - If `<TESTBED_DIR>` exists and contains files or directories:
     - Create a timestamped sibling archive directory:  
       `archive_dir="<REPO_ROOT>/testbed_archive_$(date +%Y%m%d_%H%M%S)"`
     - Move all existing contents of `<TESTBED_DIR>` into `$archive_dir`.
   - Create clean output directories:
     ```bash
     mkdir -p "<TESTBED_DIR>/logs"
     ```
2. **Targeted Subset Re-Run (`RESET_TESTBED = false`)**:
   - Ensure `mkdir -p "<TESTBED_DIR>/logs"`.
   - Remove any stale `<LOG_DIR>/<SHELL_ID>_build_log.md` files for the targeted shells before dispatching workers, and update or append their receipts in `<MANIFEST_PATH>`.

### 2.3 Worker Subagent Registration (`define_subagent`)
Register the specialized worker type via `define_subagent`:

```python
define_subagent(
    Name="rtables-builder",
    Description="Ephemeral worker subagent that designs, implements, executes, and validates a single rtables/junco table shell using the 5-stage synthesis protocol, capturing decision transcript logs to disk.",
    EnableWriteTools=True,
    EnableMCPTools=False,
    EnableSubagentTools=False,
    SystemPrompt="""You are an expert systems engineer and lead R/rtables developer.
You implement a single target table shell into production R code using rtables and junco.
You must strictly follow:
1. Information Whitelist: Read ONLY the provided bare shell specification and permitted skill manuals in the repository root. NEVER read, search, or grep test_shells_annotated.md, evaluation files/directories (eval/, *evaluation*.md), *.jsonl logs, or archived testbeds (testbed_archive_*, *_testbed).
2. The 5-stage synthesis protocol (Audit -> Col Struct -> Row Struct -> Afun Selection -> Integration -> Post-Build) in rtables_junco_table_prog.md.
3. The Seven Cross-Dimension Integration Contracts, including the Data-Duplication Prohibition (Contract 6: never duplicate rows to manufacture facets).
4. Spanning Header Rule: In split_cols_by(), split_label does NOT render a column spanning header without an outer spanning split (use add_overall_col("...") or split_cols_by("span")).
5. Table Titles, Colcounts & Footers: Match exact title, colcount_format ("N=xx" vs "(N=xx)"), and all main_footer ("Note: ...") lines present in the bare shell.
6. Decision Transcript Logging: Write '# Build log: <LOG_DIR>/<SHELL_ID>_build_log.md' as line 1 of <SHELL_ID>.R, and respect LOG_LEVEL (none | artifacts | full) and LOG_DIR per rtables_junco_table_prog.md.
7. Automated verification via isolated Rscript execution before delivering your JSON completion receipt.
8. Execution telemetry is mandatory at both artifacts and full levels: append files accessed, R execution counts/errors, error messages, and isolated verification results to every stage log entry. When LOG_LEVEL is full, also populate the Tier 1 structured reasoning fields and catch-all notes defined in each stage's Log line."""
)
```

---

## 3. Coordinator Sliding Pool Execution Runbook

### Step 3.0: Resolve Paths, Discover Shells & Prepare `testbed/`
1. Resolve `REPO_ROOT`, `SHELLS_FILE`, `TESTBED_DIR`, `LOG_DIR`, `MANIFEST_PATH`, and `LOG_LEVEL` (default `"artifacts"`).
2. Parse `SHELLS_FILE` (`./test_shells_bare.md`) to discover all bare shells and populate `pending_queue` ($N$ target shells; all shells in `./test_shells_bare.md` unless `TARGET_SHELLS` specifies a subset).
3. Archive and reset `TESTBED_DIR` if `RESET_TESTBED` is enabled (Section 2.2), ensuring `<LOG_DIR>` exists, and write each target shell's bare specification to `<TESTBED_DIR>/<SHELL_ID>_shell.txt` (optional helper cache).

### Step 3.1: Initialize State & Concurrency Pool
- Concurrency Target: $P = 6$ (Allowable range: $4 \le P \le 8$; effective pool size is $\min(P, N)$).
- Logging Parameters (per `./rtables_junco_table_prog.md`):
  - `LOG_LEVEL`: `"artifacts"` *(accepts `"none"`, `"artifacts"`, or `"full"` from launch prompt)*
  - `LOG_DIR`: `"<TESTBED_DIR>/logs"` *(default `./testbed/logs`)*
- Queue: `pending_queue = [<SHELL_1>, <SHELL_2>, ..., <SHELL_N>]` *(dynamically discovered from `./test_shells_bare.md`)*
- Active Map: `active_workers = {}` *(mapping `conversation_id -> shell_id`)*

### Step 3.2: Initial Pool Fill
In the first dispatch wave, launch up to $P$ shells concurrently, passing resolved `REPO_ROOT`, `TESTBED_DIR`, `LOG_LEVEL`, and `LOG_DIR` to each worker:
```python
while len(active_workers) < P and pending_queue:
    shell_id = pending_queue.pop(0)
    shell_spec = extract_bare_shell_spec(SHELLS_FILE, shell_id)
    worker_prompt = construct_worker_prompt(
        shell_id=shell_id,
        shell_spec=shell_spec,
        repo_root=REPO_ROOT,
        testbed_dir=TESTBED_DIR,
        log_level=LOG_LEVEL,
        log_dir=LOG_DIR,
    )

    conv_id = invoke_subagent(
        TypeName="rtables-builder",
        Role=f"Builder for {shell_id}",
        Workspace="inherit",
        Prompt=worker_prompt,
    )
    active_workers[conv_id] = shell_id
```

### Step 3.3: Sliding Pool Event Loop (Reactive Wakeup)
Whenever one or more worker subagents complete and send their receipts:
1. **Process Received Receipts**:
   For each completed subagent `conv_id`:
   - Extract the JSON completion receipt from the worker's response.
   - Record the single-line JSON receipt in `<MANIFEST_PATH>` (`./testbed/manifest.jsonl`).
   - Call `manage_subagents(Action="kill", ConversationIds=[conv_id])` to terminate that worker and reclaim context tokens.
   - Remove `conv_id` from `active_workers`.

2. **Replenish the Pool Immediately**:
   While `len(active_workers) < P` and `pending_queue` has remaining shells:
   - Pop `shell_id = pending_queue.pop(0)`.
   - Extract `shell_id`'s bare shell section from `<SHELLS_FILE>`.
   - Call `invoke_subagent` for `shell_id` using `construct_worker_prompt(...)`.
   - Add the new `conv_id` to `active_workers`.

3. **Termination Condition**:
   The loop concludes when `pending_queue` is empty **and** `len(active_workers) == 0`.

---

## 4. Ephemeral Worker Prompt Template & JIT Skill Injection

When invoking each `rtables-builder` worker, substitute the resolved runtime values into `{{SHELL_ID}}`, `{{RAW_SHELL_TEXT_FOR_SHELL_ID}}`, `{{REPO_ROOT}}`, `{{TESTBED_DIR}}`, `{{LOG_LEVEL}}`, and `{{LOG_DIR}}`:

```markdown
# TASK: Implement Table Shell {{SHELL_ID}}

## 1. Target Table Shell Specification
{{RAW_SHELL_TEXT_FOR_SHELL_ID}}

## 2. Permitted Source Knowledge (Whitelist Only)
You have access ONLY to the skill manuals in `{{REPO_ROOT}}/`:
- `rtables_junco_table_prog.md` (Master Orchestrator & 5-Stage Protocol)
- `col_struct_layout.md` (Column Faceting Specialist)
- `row_struct_layout.md` (Row Faceting Specialist)
- `facet_structure_coherence.md` (Semantic Coherence & Combination Level Validation)
- `select_afuns.md` (Analysis Function Selection Specialist)
- `custom_afuns.md` (Custom Analysis Function Escalation Specialist — consult ONLY if Tier 1 search fails)
- `introspection_sort_prune.md` (Post-Build Introspection, Pruning & Sorting Specialist — consult ONLY if sorting/pruning needed)
- Expert reference and usage skills:
  - `rtables_accessor_reference.md` (rtables Accessor and Inspection Reference)
  - `junco_a_freq_j_usage.md` (Expert Usage: a_freq_j)
  - `junco_a_summarize_aval_chg_diff_j_usage.md` (Expert Usage: a_summarize_aval_chg_diff_j)
  - `junco_adaptive_proportion_diff_usage.md` (Expert Usage: Adaptive Proportion Differences)
  - `junco_eair_family_usage.md` (Expert Usage: Exposure-Adjusted Incidence Rates)
  - `junco_other_afuns_usage.md` (Expert Usage: Other junco Analysis Functions)

STRICT PROHIBITION: Do NOT read, search, or grep `test_shells_annotated.md`, evaluation files (`eval/`, `*evaluation*.md`), `*.jsonl` logs, or archived testbeds (`testbed_archive_*`, `*_testbed`).

## 3. Mandatory Protocol (5-Stage Implementation)
Execute the protocol in `{{REPO_ROOT}}/rtables_junco_table_prog.md` in order:
- Stage 1: Write `# Build log: {{LOG_DIR}}/{{SHELL_ID}}_build_log.md` as line 1 of `{{TESTBED_DIR}}/{{SHELL_ID}}.R`. Audit datasets (`df` vs `alt_counts_df`), record granularity, column topology, and row hierarchy.
- Stage 2: Program Column Structure (`col_struct_layout.md` & `facet_structure_coherence.md`). Verify with `build_table(lyt_cols, alt_counts_df)`.
- Stage 3: Program Row Faceting Skeleton (`row_struct_layout.md` & `facet_structure_coherence.md`). Verify with `dummy_one_row` / `dummy_n_rows_factory`.
- Stage 4: Afun Selection (`select_afuns.md`). Answer the 3 Fundamental Questions (Unit of observation, Denominator scope, Facet conditionality). Conduct Tier 1 search before considering `custom_afuns.md`.
- Stage 5: Integrate, verify Contracts 1–7, compile to `{{TESTBED_DIR}}/{{SHELL_ID}}.R`.
- Stage 6: Post-Build Operations (`introspection_sort_prune.md`) if sorting or pruning is specified. Always prune before sorting.

## 4. Crucial Layout & Formatting Invariants
1. **Contract 6 (No Data Duplication)**: Never duplicate or stack rows (via `bind_rows`, `rbind`, `uncount`, etc.) to manufacture synthetic facets. Assert `nrow(alt_counts_df) == dplyr::n_distinct(alt_counts_df$USUBJID)` (or the domain's entity ID).
2. **Contract 1 (Level Sync)**: Spanning variables created on `adsl` via `create_colspan_var()` must be synchronized onto `df` with matching factor levels. Never create blank spans `" "` with raw `ifelse()` (ASCII sorting bug).
3. **Contract 2 (ref_path)**: Do NOT pass `ref_path` in downstream `extra_args` when using `grouped_cols_w_diffs()`.
4. **Spanning Header Rule**: In `split_cols_by()`, passing `split_label = "..."` does NOT render as a column spanning header without `label_pos = "visible"` or an outer `add_overall_col("...")` / `split_cols_by("span")`.
5. **Titles, Colcounts & Footers**: Match exact `title`, `colcount_format` (`"N=xx"` vs `"(N=xx)"`), and all `Note: ...` lines via `main_footer = c("...")` in `basic_table()`.
6. **No-Op analyze() Prohibition**: Never emit `rcell(NULL)` or blank passthroughs from `afun` to create section labels; use `var_labels` and `show_labels = "visible"` on `analyze()`.

## 5. Decision Transcript Logging (`LOG_LEVEL` & `LOG_DIR`)
- **`LOG_LEVEL`**: `{{LOG_LEVEL}}` (`none` | `artifacts` | `full`)
- **`LOG_DIR`**: `{{LOG_DIR}}`

Follow the Decision Transcript Logging protocol in `{{REPO_ROOT}}/rtables_junco_table_prog.md`:
- If `LOG_LEVEL` is `none`: write the `# Build log: ...` comment on line 1 of `{{SHELL_ID}}.R`, skip all `**Log**` steps, and do **not** create a log file.
- If `LOG_LEVEL` is `artifacts` or `full`:
  - Create `{{LOG_DIR}}/{{SHELL_ID}}_build_log.md` with header `# Build Log: {{SHELL_ID}}` before Stage 1.
  - Append each stage's `**Log**` output under a `## Stage N: <title>` heading.
  - `artifacts`: structured decision artifacts plus execution telemetry (files accessed, R executions total/errored, error messages, isolated verification results).
  - `full`: everything in `artifacts`, plus Tier 1 structured reasoning fields and catch-all notes as listed in each stage's **Log** line in `rtables_junco_table_prog.md`.

## 6. Execution & Verification Requirement
Write the complete executable script to `{{TESTBED_DIR}}/{{SHELL_ID}}.R` and execute it via `run_command(CommandLine="Rscript {{TESTBED_DIR}}/{{SHELL_ID}}.R", ...)`.
If execution fails or assertions fail, diagnose the error against the skill manuals, edit the script, and re-run until it cleanly builds.

When successful, finalize `{{LOG_DIR}}/{{SHELL_ID}}_build_log.md` (if `LOG_LEVEL != "none"`) and output ONLY the JSON completion receipt:
```json
{
  "table_id": "{{SHELL_ID}}",
  "status": "SUCCESS",
  "log_level": "{{LOG_LEVEL}}",
  "script_path": "{{TESTBED_DIR}}/{{SHELL_ID}}.R",
  "build_log_path": "{{LOG_DIR}}/{{SHELL_ID}}_build_log.md",
  "attempts": 1,
  "contracts_verified": [1, 2, 3, 4, 5, 6, 7],
  "structural_checks": {
    "rows": <row_count>,
    "cols": <col_count>,
    "colcounts_match": true,
    "no_duplication_verified": true
  },
  "runtime_sec": <runtime_sec>,
  "error": null
}
```
```

*(Note: When `LOG_LEVEL` is `"none"`, set `"build_log_path": null` in the JSON receipt.)*

---

## 5. In-Context Implementation Protocol (Worker Reference)

Every worker must adhere to the standardized synthesis stages:

### Stage 1: Decompose Shell & Audit Datasets
- **Dataset Classification**:
  - Subject-level / entity-level table (`adsl`): `df = adsl` (with `alt_counts_df = adsl_pop` whenever `df` is filtered to a sub-cohort such as discontinued subjects while denominators reflect a broader population).
  - Event-level / Repeated-measures (`adae`, `advs`, `adlb`, `adcm`, or non-pharma event tables): `df` is the event dataset; `alt_counts_df` is **mandatory** for header `(N=xx)` counts and population percentage denominators.
- **Empirical Granularity Check**:
  - Verify `nrow(df) == nrow(distinct(df, USUBJID, ...))` (or domain entity key) before relying on row counts.
- **Column Topology**:
  - Classify against `./col_struct_layout.md` Section 2.1 (symmetric, asymmetric, difference columns, multi-variable subcolumns, some-vs-all, parallel non-nested banners).
  - Semantic coherence (`./facet_structure_coherence.md`): Ensure all columns under a span belong to it; control or reference arms outside the span sit under blank `" "`. Verify whether `Total` or combination levels sit inside or outside a spanning header.
- **Row Hierarchy**:
  - Identify Root sections (`analyze()`), Stacked sections (Archetype 1), Nested hierarchies (Archetype 2), and Subgroup tables (Archetype 4).

### Stage 2: Program Column Structure
- Use high-level `junco` generators (`grouped_cols_w_diffs`, `grouped_cols_w_subgrps`, `shift_tbl_col_struct`, `some_v_all_col_struct`) as primary whenever applicable (including multi-control `non_active_grp` vectors, `combo_map_df`, and `comp_map`).
- Match exact header format (`colcount_format = "N=xx"` vs `"(N=xx)"`).
- Spanning variables must be factors created via `create_colspan_var()`.
- Test column structure in isolation: `build_table(lyt_cols, alt_counts_df)`.

### Stage 3: Program Row Faceting Skeleton
- Prototype layout using dummy functions (`dummy_one_row`, `dummy_n_rows_factory`).
- Place `summarize_row_groups()` directly after the `split_rows_by*()` call it summarizes.
- Anchor subsequent sections with `at_sibling = "<first_var>"` to prevent sections from escaping outer subgroup splits.
- Align `label_pos = "topleft"` across nested levels.

### Stage 4: Statistical Function Selection & Escalation
- Answer the **Three Fundamental Questions**:
  1. *Unit of observation*: Unique subjects (`a_freq_j`, `.stats = "count_unique_fraction"`), total events (`count`), worst grade (`a_maxlev`), continuous stats (`a_summary`, `a_summarize_aval_chg_diff_j`).
  2. *Denominator scope*: Full column population (`denom = "n_altdf"`, requires `alt_counts_df`), conditioned subgroup (`denom = "n_altdf"`, `denom_by = "<subgroup_var>"`), or facet slice (`denom = "n_df"`).
  3. *Facet conditionality*: Difference columns (`riskdiff = TRUE`), column-conditional subcolumns (`a_freq_subcol_j`), multi-variable column dispatch, or baseline exclusions.
- Conduct Tier 1 Parameter Space Search (`.var`, `.stats`, `extra_args`).
- Escalate to `./custom_afuns.md` **only** if Tier 1 search is documented and exhausted.

### Stage 5: Integration & Contract Validation
Assemble the full pipeline and verify all 7 contracts:
- **Contract 1 (Level Sync)**: Variables in `split_cols_by*` exist on `df` and `alt_counts_df` with matching levels.
- **Contract 2 (ref_path)**: Auto-injected by `grouped_cols_w_diffs()`; pass manually only in custom split branches.
- **Contract 3 (denom_by)**: Subgroup row splits must include `denom = "n_altdf"` and `denom_by = "<subgroup_var>"`.
- **Contract 4 (multivars)**: 3-column lab/VS layouts pair `split_cols_by_multivar` with dummy variable in `analyze(afun = a_summarize_aval_chg_diff_j)`.
- **Contract 5 (topleft)**: Indented hierarchy via `label_pos = "topleft"` and `append_topleft()`.
- **Contract 6 (No Duplication)**: Verify row-count preservation assertions before `build_table()`.
- **Contract 7 (Mixed Nesting)**: Use `junco::a_two_tier` or Tier 3 stacking for single-branch drilldowns (`DISCONTINUED` -> `DCSREAS`).

### Stage 6: Post-Build Operations (If Applicable)
- Always call `safe_prune_table()` **before** `sort_at_path()`.
- Target exact paths via `row_paths_summary(tbl)`, `col_paths_summary(tbl)`, and `table_structure(tbl)`.

---

## 6. Execution, Verification & Reasoning Log Capture

### 6.1 Script Anatomy & Mandatory Assertions
Every generated script `<TESTBED_DIR>/<SHELL_ID>.R` (`./testbed/<SHELL_ID>.R`) must begin with the resolved `# Build log: <LOG_DIR>/<SHELL_ID>_build_log.md` comment and include structural and contract assertions:

```r
# Build log: <LOG_DIR>/<SHELL_ID>_build_log.md

# ... data preparation & layout construction ...

# --- CONTRACT 6 ASSERTION: NO DATA DUPLICATION ---
stopifnot(
  "Contract 6 Violation: alt_counts_df row count does not match unique entity ID" =
    nrow(adsl_pop) == dplyr::n_distinct(adsl_pop$USUBJID),
  "Contract 6 Violation: df row count altered after filtering/joining" =
    nrow(anl_df) == nrow(source_df_after_filter)
)

# --- CONTRACT 1 ASSERTION: FACTOR LEVEL SYNCHRONIZATION (when colspan/split vars used) ---
stopifnot(
  "Contract 1 Violation: colspan_trt factor levels mismatched" =
    identical(levels(anl_df$colspan_trt), levels(adsl_pop$colspan_trt))
)

# --- TABLE CONSTRUCTION ---
tbl <- build_table(lyt, df = anl_df, alt_counts_df = adsl_pop)

# --- STRUCTURAL ASSERTIONS ---
stopifnot(
  "Build Failed: Object is not a VTableTree" = inherits(tbl, "VTableTree"),
  "Structural Error: Table has 0 rows" = nrow(tbl) > 0,
  "Structural Error: Table has 0 columns" = ncol(tbl) > 0
)

print(tbl)
cat("Table <SHELL_ID> materialized successfully. Rows:", nrow(tbl), "Cols:", ncol(tbl), "\n")
```

### 6.2 Decision Transcript Log Specification (`<LOG_DIR>/<SHELL_ID>_build_log.md`)
Controlled by `LOG_LEVEL` (`none` | `artifacts` | `full`, default `artifacts`) and `LOG_DIR` (default `./testbed/logs`):
- When `LOG_LEVEL == "none"`: Write `# Build log: <LOG_DIR>/<SHELL_ID>_build_log.md` on line 1 of `<SHELL_ID>.R`, skip all `**Log**` steps, and do **not** create `<LOG_DIR>/<SHELL_ID>_build_log.md`.
- When `LOG_LEVEL` is `"artifacts"` or `"full"`: Create `<LOG_DIR>/<SHELL_ID>_build_log.md` with `# Build Log: {{SHELL_ID}}` before Stage 1, and append each stage's output under `## Stage N: <title>` as defined in `./rtables_junco_table_prog.md`:

```markdown
# Build Log: {{SHELL_ID}}

## Stage 1: Decompose the Table Shell & Audit Datasets
- (`artifacts`): `df` vs. `alt_counts_df`, observational units, empirical granularity check, answers to all 5 Stage 1 questions; execution telemetry.
- (`full`): Adds Tier 1 fields: alternatives considered for dataset selection, `alt_counts_df` assignment reasoning, ambiguities encountered. Catch-all notes.

## Stage 2: Design & Verify Column Structure
- (`artifacts`): Topology classification, Decision Matrix entry, shell fidelity & semantic coherence notes, column layout code, `ref_path` / `multivars`; execution telemetry.
- (`full`): Adds Tier 1 fields: Decision Matrix entry selected and why, alternatives considered and rejected, shell fidelity assessment reasoning, semantic coherence evaluation. Catch-all notes.

## Stage 3: Design & Prototype Row Faceting Structure
- (`artifacts`): Row hierarchy, `summarize_row_groups()` vs. label-only assignments, split functions, row layout code with placeholder `afun`; execution telemetry.
- (`full`): Adds Tier 1 fields: row archetype selected and why, split function alternatives considered and rejected, `nested=FALSE` vs `at_sibling` deliberation. Catch-all notes.

## Stage 4: Evaluate & Select `cfun` and `afun` Functions
- (`artifacts`): Per-call decision comments (`.var`, `.stats`, granularity, conditionality), Tier 1 search log, escalation tier/rationale if any; execution telemetry.
- (`full`): Adds Tier 1 fields: per-call alternatives evaluated and rejected, Tier 1 parameter space search log, escalation deliberation if applicable. Catch-all notes.

## Stage 5: Integrate, Synchronize Contracts & Materialize the Table
- (`artifacts`): Contracts 1–7 verification table (explicitly certifying Contract 6), integrated layout code, sandbox execution result; execution telemetry.
- (`full`): Adds Tier 1 fields: contract resolution reasoning, integration conflicts identified and resolved, `alt_counts_df` assignment verification reasoning. Catch-all notes.

## Stage 6: Post-Build Introspection, Sorting & Pruning
- (`artifacts`): Post-build decision notes and `safe_prune_table()` / `sort_at_path()` code (if applicable); execution telemetry.
- (`full`): Adds Tier 1 fields: pruning/sorting determination reasoning, pruner selection deliberation, score function construction reasoning. Catch-all notes.
```

---

## 7. Concurrency Safety & State Management

### 7.1 Thread Safety & Disjoint Resource Partitioning
Because multiple workers run concurrently, the architecture enforces strict resource isolation:
1. **File Path Partitioning**: Every worker writes strictly to its own dedicated files:
   - Code: `<TESTBED_DIR>/<SHELL_ID>.R` (`./testbed/<SHELL_ID>.R`)
   - Build Log (when `LOG_LEVEL != "none"`): `<LOG_DIR>/<SHELL_ID>_build_log.md` (`./testbed/logs/<SHELL_ID>_build_log.md`)
   - Cached Bare Shell (if materialized): `<TESTBED_DIR>/<SHELL_ID>_shell.txt`
   No worker ever modifies another worker's files.
2. **Single-Writer Manifest**: Workers **never** write directly to `manifest.jsonl`. Only the Coordinator records receipts in `<TESTBED_DIR>/manifest.jsonl` upon receiving a completed worker response.
3. **Process Isolation**: Each worker invokes `Rscript` in its own isolated sub-shell process, ensuring CPU and memory isolation.

### 7.2 Receipt Schema (`./testbed/manifest.jsonl`)
```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "TableExecutionReceipt",
  "type": "object",
  "properties": {
    "table_id": { "type": "string" },
    "status": { "type": "string", "enum": ["SUCCESS", "FAILED"] },
    "log_level": { "type": "string", "enum": ["none", "artifacts", "full"] },
    "script_path": { "type": "string" },
    "build_log_path": { "type": ["string", "null"] },
    "attempts": { "type": "integer" },
    "contracts_verified": { "type": "array", "items": { "type": "integer" } },
    "structural_checks": {
      "type": "object",
      "properties": {
        "rows": { "type": "integer" },
        "cols": { "type": "integer" },
        "colcounts_match": { "type": "boolean" },
        "no_duplication_verified": { "type": "boolean" }
      },
      "required": ["rows", "cols", "no_duplication_verified"]
    },
    "runtime_sec": { "type": "number" },
    "error": { "type": ["string", "null"] }
  },
  "required": ["table_id", "status", "log_level", "script_path", "build_log_path", "attempts", "structural_checks"]
}
```

### 7.3 Success Criteria
A run over $N$ target shells ($N = \text{all shells in } \texttt{./test\_shells\_bare.md}$ by default, or $|\texttt{TARGET\_SHELLS}|$ when a subset is specified) is complete when:
1. `./testbed/manifest.jsonl` contains all $N$ target shell receipts with no missing entries.
2. All $N$ target receipts report `"status": "SUCCESS"`.
3. Every target script `./testbed/<SHELL_ID>.R` executes independently via `Rscript` with exit code `0`.
4. Every target script begins with `# Build log: <LOG_DIR>/<SHELL_ID>_build_log.md`, and when `LOG_LEVEL != "none"`, every target shell has a corresponding `<LOG_DIR>/<SHELL_ID>_build_log.md`.
