# Skill Gaps & Deferred Insights

Tracking file for gaps, missing warnings, and undocumented interactions discovered during shell design and skill development. Items here are not yet addressed in the skill files.

## Gap 1: `combodf$exargs` vs `analyze(extra_args=)` interaction

**Discovery context**: Building adversarial shell T41 (keep_levels combo-only columns).

**The issue**: `combodf$exargs` injects arguments into the afun call **per-column** (column-specific). `analyze(extra_args=)` injects arguments **per-row-split** (row-specific). They flow through the same `...` or named formals of the afun.

**Key rules**:
1. They **cannot share parameter names** — if both inject `pair`, the afun gets `pair` matched by multiple actual arguments → build-time error.
2. They **can coexist** when the parameter names are disjoint — e.g., `exargs = list(pair = ...)` (column-specific) + `extra_args = list(denom_by = ...)` (row-specific) is fine.
3. A shell that needs both column-specific AND row-specific extra arguments in the same afun call is a valid adversarial pattern not yet covered.

**Current skill coverage**: `combo_levels.md` §1.1 documents the `exargs` column in the combodf schema but does not explicitly warn about name collision with `analyze(extra_args=)`. `rtables_junco_table_prog.md` documents `extra_args` in the orchestrator contracts but does not mention the interaction with `combodf$exargs`.

**Action needed**: Add a warning to `combo_levels.md` §1.1 (combodf schema) noting that `exargs` names must not collide with any `extra_args` names used on the same `analyze()` call. Consider a worked example showing both coexisting with disjoint names.


## Gap 2: `combodf$exargs` double-injects parameters into afun `...`

**Discovery context**: Building adversarial shell T41 (keep_levels combo-only columns).

**The issue**: When `add_combo_levels(combodf)` is used and the combodf has `exargs = list(myparam = value)`, the afun receives `myparam` **twice** in `...`. This causes `"formal argument matched by multiple actual arguments"` if the afun has a named formal for that parameter.

**Workaround**: The afun must accept the exargs parameter via `...` only (not as a named formal), then extract it with `list(...)[[name]]` which returns the first match. Alternatively, use `match.arg`-style deduplication.

**Observed in**: rtables 0.6.17. May be intentional (one copy from the split machinery, one from the column-path extra_args propagation) or a bug.

**Action needed**: Document this in `combo_levels.md` §1.1 as a known behavior. Warn that afuns receiving `exargs` parameters should not declare them as named formals — use `...` extraction instead.


## Gap 3: Adversarial coverage for multi-combo and combo-only facet patterns

**Discovery context**: Designing the row facet structure coherence heuristic. The combo detection gate's Signal 2 ("if one level is a pooled/combined...") was written assuming a single combo alongside real levels, but three additional patterns are valid and need adversarial test shells:

**Patterns needing adversarial shells**:
1. **Multiple combo levels alongside real levels** — e.g., `"High Risk (Grade 4-5)"` and `"Low Risk (Grade 1-2)"` alongside `"Grade 1"`…`"Grade 5"`. Both combos pool different subsets of the same variable.
2. **Combo-only facets (no real levels visible)** — e.g., `keep_levels = combodf$valname` producing only `"High Risk"` and `"Low Risk"` with no individual grade rows. All visible siblings are virtual.
3. **Overlapping combo-only facets** — e.g., `"Any Grade"`, `"High Toxicity (4-5)"`, `"Grade >= 3"` where subjects appear in multiple siblings (Type C in row space). No real levels visible, all combos, and they overlap.

**Needed in both dimensions**:
- Row space: `split_rows_by(var, split_fun = add_combo_levels(combodf, keep_levels = ...))` — confirmed working.
- Column space: `split_cols_by(var, split_fun = add_combo_levels(combodf, keep_levels = ...))` — confirmed working.

**Action needed**:
- TODO: Create adversarial shell(s) exercising pattern 1 (multiple combos + real levels) in both row and column space.
- TODO: Create adversarial shell(s) exercising pattern 2 (combo-only, no real levels) in both row and column space.
- TODO: Create adversarial shell(s) exercising pattern 3 (overlapping combo-only) in both row and column space.
- TODO: Verify that the combo detection gate in `facet_structure_coherence.md` §2 fires correctly for all three patterns (current signal table wording covers them, but model behavior under these patterns is untested).


## Gap 4: Coherence check → `nested=FALSE` / `at_sibling` bridge is missing

**Discovery context**: Analyzing whether `nested=FALSE` detection logic in `col_struct_layout.md` and `row_struct_layout.md` should move into `facet_structure_coherence.md`.

**The issue**: The coherence check (§3) already produces the structural information that determines `nested=FALSE` — when a child fails the semantic test and gets moved to a blank span or separate branch (§3.3), that IS the `nested=FALSE` / `add_overall_col` / `at_sibling` pattern. But the coherence check never says so. Weak models correctly run the coherence check, correctly emit the §3.3 correction ("moved Placebo to blank span"), and then fail to connect that correction to the `nested=FALSE` implementation pattern when they reach col_struct or row_struct. They re-derive the question from scratch and sometimes get a different answer.

**Recommended fix (Option 1 from analysis)**: Add a §3.4 "Structural Implications" section to `facet_structure_coherence.md` that maps each coherence correction to its rtables mechanism:

| Coherence Correction | Column Space Mechanism | Row Space Mechanism |
|---|---|---|
| Child moved to blank span sibling | `add_overall_col("Header") \|> split_cols_by(..., nested=FALSE)` | `split_rows_by(..., nested=FALSE)` or separate `analyze()` |
| Sibling group contains semantically disparate labels (no single underlying variable) | Parallel non-nested branches (`nested=FALSE`) | `at_sibling` anchoring (if inside outer facet) or `nested=FALSE` (if at root) |
| Sibling group reclassified from Type A to Type C | `some_v_all_col_struct` / `add_combo_facet + restrict_facets` | `add_combo_levels` / `make_combo_splitfun` |

Then add a one-line directive in col_struct §2.2 and row_struct §2 Step 1.3: "If the coherence check (§3.4) has already determined the structural implication, use that determination directly rather than re-deriving it."

**What NOT to move**: Visual pattern-matching rules (col_struct §2.2 Rules 1-2: spanning label extent, repeated vs distinct sub-headers) stay in col_struct — they are input parsing heuristics, not validation. Implementation mechanics (row_struct §3.1-3.3: `nested=FALSE` API, `at_sibling` API, subgroup-ready pattern) stay in row_struct.

**Open sub-question — multiple `analyze()` of different variables under standard nesting**: When a layout has `split_rows_by("RACE") |> analyze("AGE") |> analyze("BMRKR1")`, the two `analyze()` calls produce sibling row sections labeled `AGE` and `BMRKR1` inside each `RACE` facet. These are semantically disparate labels (age and a biomarker are not levels of the same variable). A naive coherence check would flag this as a failure — "siblings are not semantically related, therefore `nested=FALSE` or `at_sibling` is needed." But this is the *correct* standard nesting pattern (row_struct Archetype 9). The coherence check must distinguish:
- **Disparate siblings from different `analyze()` calls on different variables under the same split** → correct, no action needed. These are Type B siblings (complementary measures of the same parent entity).
- **Disparate siblings from a single `split_rows_by()` whose levels don't come from one variable** → signals `at_sibling` or `nested=FALSE`.

The distinguishing test: "Are the disparate labels *analysis variable names* (each scoping over its own leaf rows) or *facet level labels* (each scoping over analogous sub-hierarchies)?" Analysis variable names as siblings = standard multi-variable analyze = correct. Facet level labels as siblings that aren't from one variable = structural problem.

**Note — column space already handles this correctly**: This is the exact analogue of `split_cols_by_multivar(c("AVAL", "CHG"), varlabels = c("Level", "CFB"))` under a treatment arm nesting. The column skills already classify those siblings as Type B ("multiple variables or measures for the same entity") without flagging a coherence failure — col_struct §2.2 Rule 3 and `facet_structure_coherence.md` §1 both define Type B explicitly for this case. The row-space version (stacked `analyze()` calls on different variables inside a split) is structurally identical but the coherence check currently lacks the row-space Type B recognition. The fix is to ensure §3.4 applies the same Type B classification to row-space analysis-variable siblings that the column skills already apply to multivar column siblings.

**Action needed**:
- TODO: Implement §3.4 in `facet_structure_coherence.md` with the implications table above.
- TODO: Add the multi-`analyze()` Type B exception to §3.4 so the coherence check doesn't false-positive on standard stacked analyses.
- TODO: Add one-line bridge directives in col_struct §2.2 and row_struct §2 Step 1.3.
- TODO: Verify weak model behavior on shells that exercise the bridge (coherence correction → correct `nested=FALSE` / `at_sibling` selection).


## Gap 5: Two-tier afun selection rule needs softening in light of `at_sibling`

**Discovery context**: Discussion of asymmetric-depth structures (e.g., disposition table where Death has cause-of-death sub-rows but other disposition categories are leaf-level).

**The issue**: The current rule ("only use two-tier afun if some facets would contain zero analysis rows under the standard `split_rows_by → summarize_row_groups → analyze` pattern") was written before `at_sibling` was available. Two-tier afun was historically the primary workaround for "do multiple things that should be siblings, where some have more faceting and some don't." With `at_sibling` available, the two approaches are alternatives, and two-tier afun has a known structural cost: rows that appear visually nested (via `indent_mod`) are actually siblings, so path structure does not match the visual layout.

**Recommended rule change**: Prefer `at_sibling` for asymmetric-depth structures. Two-tier afun remains acceptable for legacy compatibility or when `at_sibling` anchoring becomes unwieldy, but its path-structure deviation should be treated as a known cost, not a neutral implementation choice. The zero-row-facet condition remains the primary gate for cases where the standard pattern is attempted first, but should no longer be treated as the sole justification for two-tier afun.

**Risk**: Changing this rule could degrade model ability to correctly produce tables that currently render correctly via two-tier afun. The visual output of both approaches can be identical; the difference is in path structure and subgroup-wrapping behavior. Models that previously defaulted to two-tier afun for asymmetric-depth cases may produce structurally different (though visually equivalent) tables after this change.

**Version compatibility caveat**: `at_sibling` is a very new feature in rtables; `nested=FALSE` has been available since the beginning. Until `at_sibling` has broad version coverage in production environments, `nested=FALSE` (and by extension two-tier afun for asymmetric-depth cases) is significantly more robust to rtables version constraints. The skill file update should note the minimum rtables version required for `at_sibling` and recommend `nested=FALSE` / two-tier afun as the fallback for environments that cannot guarantee that version.

**Broader open question**: The `at_sibling` version sensitivity is one instance of a much larger unresolved question: how to make the entire skill network robust to different versions of rtables, junco, and tern. Features, function signatures, and available split/analysis functions differ across versions, and the skill files currently make no attempt to document version boundaries or provide version-conditional guidance. This is a crucial open question that needs its own dedicated gap entry — see Gap 6.

**Action needed**:
- TODO: Update the two-tier afun selection rule in the relevant skill file(s) to reflect the `at_sibling`-preferred framing above.
- TODO: Before merging, thoroughly test the updated rule against existing shells that produce asymmetric-depth tables via two-tier afun. Verify that the updated guidance does not cause regressions in visual output for these cases.
- TODO: Add adversarial shells specifically targeting the two-tier afun vs `at_sibling` decision boundary for asymmetric-depth structures (e.g., disposition + cause-of-death drill-down).


## Gap 6: Skill network has no strategy for version robustness across rtables / junco / tern

**Discovery context**: Noting that `at_sibling` is a very new rtables feature while `nested=FALSE` has been available since the beginning, making version sensitivity a real concern when preferring `at_sibling` in skill guidance (see Gap 5).

**The issue**: The skill files currently make no attempt to document version boundaries, minimum required versions, or version-conditional guidance. Features, function signatures, split functions, and analysis functions differ across versions of rtables, junco, and tern. A model following the skill files has no way to know whether a recommended pattern is available in the target environment, and no fallback guidance when it is not.

**This is a crucial open question** that affects the entire skill network, not just the `at_sibling` case. Two core motivating examples:
- `at_sibling` (rtables): a new row-space structural feature that the skill network now prefers for asymmetric-depth structures, but which is unavailable in older rtables versions — making the preferred pattern silently inapplicable in many production environments.
- junco column structure functions (e.g., `some_v_all_col_struct`, `add_overall_facet`, `restrict_facets`): these are junco-specific helpers that the col_struct skill relies on heavily; their availability, signatures, and behavior are tied to the junco version in the environment, and the skill files make no attempt to document which junco version introduced or stabilized them.

Other version-sensitive areas likely to exist:
- `split_rows_by_multivar` / `split_cols_by_multivar` availability (rtables)
- junco afun signatures and `extra_args` contracts across junco versions
- tern analysis function availability and argument changes across tern versions
- `add_combo_levels` / `make_combo_splitfun` API stability

**Action needed**:
- TODO: Decide on a strategy for version robustness — options include: (a) pin skill files to a specific package version set and document it prominently, (b) add version annotations to individual features/patterns where version sensitivity is known, (c) add a version-query step to the table programming workflow so the model checks available features before selecting patterns.
- TODO: Audit the skill files for patterns that are known to be version-sensitive and annotate them.
- TODO: Determine the minimum rtables version required for `at_sibling` specifically, and add that annotation to the relevant skill files once the Gap 5 rule update is made.


## Gap 7: Adversarial test coverage for subject-level tables where `alt_counts_df` is not a separate dataset

**Discovery context**: AM-1 + CC-1 implementation — consolidating the contract block into a mandatory pre-`build_table()` block with `alt_counts_df <- <dataset>` as the chain link between the C1 comment, the `stopifnot()` guard, and `build_table()`.

**Resolution status**: Partially closed. The `%||%` framing in the original gap description is stale — the AM-1+CC-1 implementation resolved the NULL regression by requiring `alt_counts_df <- df` (never NULL) for subject-level tables. No `%||%` pattern exists anywhere in the skill files.

**Coverage audit against original three shells**:
1. Flat demographics table (ADSL, no spanning headers) → **covered by T01**.
2. Subject-level table with pre-filtered ADSL where `df` is filtered and `alt_counts_df` must be the filtered dataset (not the full ADSL) → **not covered** — added as **T43**.
3. Subject-level table with subgroup row splits (`split_rows_by("SEX")`) and `denom_by` → **covered by T11** (baseline characteristics by treatment and sex, ADSL).

**Remaining open issue — T43 (filtered ADSL)**: The adversarial case is not `alt_counts_df <- NULL` but rather the opposite error: a model that mechanically assigns `alt_counts_df <- adsl` (full unfiltered ADSL) for any subject-level table, without recognizing that when `df` is already the correctly filtered subject-count population, `alt_counts_df <- df` is correct. T43 (Safety Analysis Set demographics, `df = adsl |> filter(SAFFL == "Y")`) exercises this distinction: the correct C1 resolution is `alt_counts_df <- df` (the filtered dataset), not `alt_counts_df <- ex_adsl`.

**Action needed**:
- TODO: Verify that generated code for T43 sets `alt_counts_df <- df` (the filtered safety population), not `alt_counts_df <- ex_adsl` (unfiltered).
- TODO: Verify that the `stopifnot()` guard in T43 output checks `nrow(alt_counts_df) == dplyr::n_distinct(alt_counts_df[["USUBJID"]])` against the filtered dataset.
