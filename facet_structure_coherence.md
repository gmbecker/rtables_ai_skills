---
name: rtables-facet-structure-coherence
description: Standalone and inline-invocable gate for validating the structural coherence of inferred column and row facet trees. Covers combination level detection (virtual combo/overall facets), Type A/B/C sibling classification, and mandatory semantic coherence validation. Activate this skill when validating a table shell's column or row structure before implementation, or when the combination level detection gate fires during column or row structure programming.
---

# Facet Structure Coherence: Combination Level Detection & Semantic Validation

This skill defines a two-stage validation gate applied to any inferred column or row facet tree. Stage 1 detects virtual combination levels. Stage 2 validates semantic coherence of sibling groups. Together they produce a structured assessment that downstream implementation steps consume.

> [!IMPORTANT]
> **This gate applies to both column and row facet trees.** The signal tables differ (Section 2.1 vs 2.2), but the classification framework (Section 1), coherence validation (Section 3), and output format (Section 4) are shared.

---

## 1. Sibling Relationship Classification (Type A / B / C)

Every group of direct siblings in a facet tree falls into exactly one of three relationship types. Correct classification is prerequisite to both combo detection and coherence validation.

**Type A — Levels of a single categorical variable** (mutually exclusive subpopulations):
- Sibling labels name *subpopulations or categories of the same kind*. A single subject belongs to exactly one sibling.
- Examples: treatment arms (`Drug X`, `Placebo`); geographic regions (`East`, `West`); severity grades (`Grade 1`…`Grade 5`).
- Implementation: `split_cols_by` / `split_rows_by` with `add_combo_levels` / `add_overall_level` for any virtual pooled siblings.

**Type B — Multiple variables or measures for the same entity** (complementary aspects):
- Sibling labels name *different measurements, statistics, or analysis variables*. A single subject contributes to *every* sibling.
- Examples: `Level` and `Change From Baseline` under a treatment arm; `n/N (%)`, `Mean (95% CI)`, `Mean CFB (95% CI)` under a treatment arm.
- Implementation: `split_cols_by_multivar` / `split_rows_by_multivar`.

**Type C — Overlapping / non-mutually-exclusive subsets** (total alongside filtered subset):
- Sibling labels name *overlapping population scopes* — typically a total/"all" column alongside a filtered subset. A single subject may appear in more than one but not necessarily all siblings. The siblings analyze the same variable on overlapping subsets.
- Examples: `All Grades` and `High Toxicity` under a treatment arm; `All AEs` and `Drug-Related AEs`.
- Implementation: `some_v_all_col_struct` / `add_combo_facet` + `add_overall_facet` + `restrict_facets`.

**How to distinguish**:
- **Type A**: Labels name subpopulations — a subject is in one *or* the other (mutually exclusive). → `split_by` + combo mechanisms.
- **Type B**: Labels name different measurements — a subject has *all* of them. → `multivar` splits.
- **Type C**: Labels name overlapping scopes — a subject may appear in *more than one* sibling because one is a subset of the other. → `some_v_all` / combo+restrict.

---

## 2. Stage 1: Combination Level Detection

After inferring the facet tree (whether column or row), **scan for any facet that represents a virtual combination or overall level** — a facet whose population is defined by pooling two or more real factor levels rather than by a single mutually-exclusive factor level in the data.

### 2.1 Column Detection Signals

| # | Signal in the Inferred Column Tree | Example |
|---|---|---|
| 1 | A child labeled `"Combined"`, `"Pooled"`, `"All ..."`, `"Any ..."`, or similar aggregation language that names a union of other sibling columns | `"All Regions"` alongside `"East"` and `"West"` |
| 2 | A `"Total"` child that is a sibling of individual factor levels **within** a split (not a root-level `add_overall_col`) | `"Total"` alongside `"Category A"`, `"Category B"` under a grouping span |
| 3 | A child whose label does not correspond to any single level of the split variable, but instead describes a **condition** that selects subjects across multiple levels | `"≥ Level 3"` (threshold), `"High Risk"` (named subset), `"Non-Domestic"` (complement), `"Weekend"` (Sat \| Sun), `"STEM"` (Science + Technology + Engineering + Math) |
| 4 | `combo_map_df` mentioned in the shell specification or programming notes | |

**A root-level `"Total"` column** (implemented via `add_overall_col("Total")`) does **not** trigger this gate.

**Forward-pass priors for coherence validation (Stage 2):**
- **Signal 3** → strong prior for **Type C** (overlapping subsets)
- **Signals 1 or 2** → strong prior for **Type A with a virtual combo level**
- **Signal 4** → could indicate either Type A or Type C; defer to coherence validation

### 2.2 Row Detection Signals

| Signal in the Inferred Row Tree | Example |
|---|---|
| A group header labeled `"Any ..."`, `"All ..."`, or similar aggregation language that names a union of sibling row facets | `"Any Category"` above individual category levels |
| A `"Total"` or `"All"` row group that is a sibling of individual factor levels **within** a `split_rows_by` (not a root-level unfaceted `analyze()`) | `"All Levels"` alongside `"Level 1"`…`"Level 5"` under each parent group |
| A row group whose label does not correspond to any single level of the split variable, but instead describes a **condition** that selects subjects across multiple levels | `"≥ Level 3"` (threshold), `"High Risk"` (named subset), `"Non-Domestic"` (complement) |
| A top-k + pooled `"Other"` pattern where remaining levels are collapsed into a single row group | `"Other Categories"` pooling all groups outside the top 3 |

**A root-level unfaceted summary row** (e.g., a single `analyze()` call) does **not** trigger this gate.

### 2.3 Detection Result Format

Record the detection result as a structured comment. Scope each signal to the sibling group where it was detected:

```
# Combination levels detected: YES
#   Signal 3 at [ARM children]: "High Risk" is condition-based → Type C prior
#   Signal 1 at [span children]: "All Active" is aggregation keyword → Type A prior
```
or:
```
# Combination levels detected: NO
```

### 2.4 Load Directive

**IF any combination level is detected, THEN immediately read [`combo_levels.md`](./combo_levels.md) into context.** That skill contains the entry-point dispatch table (Section 0) keyed to these signal numbers, the `combodf` schema, the decision tree for choosing between `add_overall_level` / `add_combo_levels` / `add_combo_facet` / `add_overall_facet` / `make_combo_splitfun`, the critical `trim_levels_to_map` composition caveat, spanning-scope validation, `some_v_all_col_struct` for overlapping-subset columns, parent-conditional combo levels, and top-k + pooled "Other" facets. Do not attempt to implement combination levels from brief references alone.

---

## 3. Stage 2: Semantic Coherence Validation

After combination level detection, **validate the inferred facet tree before proceeding to implementation**. For every parent node (spanning label or row group header) in the inferred tree, ask:

> *"Does every child of this node semantically belong to the concept named by the parent label?"*

If any child fails this test, the tree is wrong.

### 3.1 Diagnostic Examples

*Failures (child does NOT belong under parent):*

| Inferred Parent | Child That Fails | Why It Fails | Correct Structure |
| :--- | :--- | :--- | :--- |
| `"Active Treatment"` | `"Placebo"` | Placebo is not an active treatment | `"Placebo"` under blank span `" "`, sibling of `"Active Treatment"` |
| `"Baseline"` | `"N"` | A count column is not a baseline grade | `"N"` under blank span `" "`, sibling of `"Baseline"` |
| `"Risk Difference (%) (95% CI)"` | `"A: Drug X"` (as a treatment-count column) | A treatment arm's count column is not a risk difference | Treatment columns under treatment spanning structure |
| `"Male"` | `"Mean (SD)"` alongside `"Drug A"`, `"Drug B"` | A statistic label is not a treatment arm level | Likely a nesting error — different tree depth |

*Passes (children DO belong under parent):*

| Inferred Parent | Children | Why They Pass | Sibling Type |
| :--- | :--- | :--- | :--- |
| `"A: Drug X"` | `"Level"`, `"Change From Baseline"` | Both are measurements *of* Drug X subjects | Type B |
| `"Active Treatment"` | `"Drug X"`, `"Drug Y"`, `"All Active"` | All are active treatment cohorts | Type A |
| `"Baseline"` | `"Grade 1"`, `"Grade 2"`, `"Grade 3"`, `"Total"` | All are baseline grade categories | Type A |
| `"Xanomeline High Dose"` | `"All Grades"`, `"High Toxicity"` | Both are AE severity scopes *for* that arm | Type C |

### 3.2 Using Combo Detection Priors

Use the Stage 1 detection priors when classifying sibling types:
- If Signal 3 fired for a sibling group → strong evidence for Type C.
- If Signals 1 or 2 fired → strong evidence for Type A with a virtual combo level.
- If Signal 4 fired → inspect `levelcombo` entries: if every combo pools mutually-exclusive levels of the same variable, classify as Type A; if any combo creates an overlapping subset, classify as Type C.

### 3.3 Correcting Failures

When the semantic test fails:
1. Remove the misassigned child from the visible span's children.
2. Determine whether the child belongs under a **blank spanning label** at the same depth (most common) or in a **separate non-nested sibling branch**.
3. Re-check: all sibling groups should now be semantically coherent.

This validation is especially critical for shells extracted from PDFs or raw text, where visual alignment is ambiguous and the semantic test is more reliable than positional reasoning.

---

## 4. Output Format: Structured Coherence Comment

The gate produces a structured comment combining the Stage 1 detection result and Stage 2 coherence validation. Include one line per spanning header / row group header at every depth, using indentation to mirror the nesting hierarchy. Leaf nodes (no children of their own) need no line.

```
# Combination levels detected: ...
# Facet semantic coherence:
#   <span_L1_a>: children = [<child1>, <child2>, ...] → all belong (Type <A|B|C>) | prior: Signal N → Type X ✓ CONSISTENT
#     <span_L2_a>: children = [<leaf1>, <leaf2>] → all belong (Type <A|B|C>)
#     <span_L2_b>: children = [<leaf3>, <leaf4>] → overlapping scopes (Type C) | prior: Signal 3 → Type C ✓ CONSISTENT
#   <span_L1_b>: children = [<leaf5>, <leaf6>] → all belong (Type <A|B|C>)
#   " ": children = [<leaf7>] → ungrouped / no semantic claim
```

**Rules:**
1. Every non-leaf parent header gets a line — including blank spans (`" "`).
2. If a child is itself a parent, indent its line one level deeper.
3. Append `| CORRECTED: moved <child> to <new_parent>` on any line where the initial assignment was wrong.
4. Blank spans assert no semantic claim; record them as `→ ungrouped / no semantic claim`.
5. Every Stage 1 prior MUST appear on exactly one coherence line with `✓ CONSISTENT` or `⚠ OVERRIDE: <reason>`.

---

## 5. Carry-Forward

When this gate completes, the structured comment (Section 4) is the primary artifact consumed by downstream steps. If any combination level was detected:
- Reference the structured comment when selecting implementation patterns — the Type A/B/C classification directly determines which `rtables` mechanism to use (Section 1).
- [`combo_levels.md`](./combo_levels.md) must be in context (per Section 2.4) before writing any combination level implementation code.
