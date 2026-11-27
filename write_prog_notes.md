# Skill: Writing Programming Notes for Test Table Shells

## Purpose

Generate realistic, semantic-only programming notes for designed-from-scratch adversarial table shells. Notes must read as if written by a domain expert (statistician, study lead, or analytics owner) who specifies **what** the table must show — never **how** to code it.

## Reference Corpus

The patterns below are distilled from 54 real Data Presentation Specification (DPS) programming notes in `example_semantic_prog_notes.md`. Every rule has empirical grounding in that corpus.

## 1. Voice and Register

Write as the table's **specification author** — the person who decides what the output must contain. This person:
- Knows the domain deeply (populations, endpoints, business metrics).
- Does not know (or deliberately ignores) the programming framework.
- Communicates requirements to a programmer who will choose the implementation.

Use declarative, imperative sentences: "Rows are ordered by …", "Only include subjects who …", "Display all categories even if the count is zero."

## 2. Permitted Content Categories

Every note must fall into one or more of these categories. If a table needs no notes from any category, it is acceptable to have no programming notes at all.

| Category | What it specifies | Example |
|---|---|---|
| **Population / inclusion** | Who or what is included in analysis rows; who defines the denominator | "Only subjects in the Safety Analysis Set are included." |
| **Denominator / percentage basis** | What N means; what the percentage denominator is | "Percentages are based on the number of treated subjects in each arm, not the number with events." |
| **Sort order** | How rows or groups are ordered | "Ordered by decreasing incidence based on the combined active dose group." |
| **Pruning / display threshold** | Which rows to suppress or retain | "Apply the frequency cut-off (≥x%) before rounding. Do not display a parent group if none of its children meet the cut-off." |
| **Counting rule** | How entities are counted when ambiguity exists | "Each subject is counted once at their maximum severity." |
| **Zero-row / empty-level policy** | Whether zero-count rows appear | "All severity levels are displayed even if all counts are zero." |
| **Conditional display** | Sections or columns that appear only under certain data conditions | "Change-from-baseline columns are blank at the baseline visit." |
| **Calculation definition** | Domain-specific formula the programmer may not know | "Compliance (%) = (actual tablets taken / tablets supposed to be taken) × 100." |
| **Domain-specific derivation** | How a derived concept is defined in the domain | "Fatal events are based on an outcome equal to Fatal." |
| **Formatting / precision** | Decimal places, value formats | "Peak titers are presented in the format 1:x (e.g., 1:10)." |

## 3. Prohibited Content

**Never include any of the following in programming notes.** These are implementation details that the programmer must derive from the semantic specification.

| Prohibited element | Why | Bad example |
|---|---|---|
| Variable names used as code identifiers | Tells the programmer which column to use | ~~"Filter ADAE where AEREL == 'RELATED'."~~ |
| Dataset-to-argument mappings | Spells out the framework's API | ~~"Use ADAE with alt_counts_df = ADSL."~~ |
| Function or method names | Names the implementation | ~~"Use `split_rows_by` then `summarize_row_groups`."~~ |
| Argument names or signatures | Exposes the API surface | ~~"Set `non_active_grp = 'Placebo'`."~~ |
| Data-frame schemas or constructor calls | Gives away the data structure | ~~"`combo_map_df` has columns: valname, label, levelcombo."~~ |
| Filter expressions in code syntax | Hands over the query | ~~"PARAMCD %in% c('ALT', 'CRP')"~~ |
| Package or library names | Ties to a specific implementation | ~~"Use formatters::ex_adsl."~~ |
| Data manipulation instructions | Describes code operations | ~~"Merge PK exposure quartiles onto the biomarker dataset."~~ |
| Variable assignment directives | Tells the programmer what to assign | ~~"Set df to the filtered dataset."~~ |

### The Litmus Test

Read each note aloud and ask: *"Could a programmer implement this in any framework (rtables, SAS PROC REPORT, pandas, SQL) without the note having pre-selected the approach?"* If yes, the note is semantic. If the note only makes sense in one framework, it is prescriptive and must be rewritten.

## 4. Denominator and Population Notes — The Critical Pattern

The most adversarially important notes are those describing **who is counted** and **what the denominator is**. These are the notes most likely to accidentally give away the answer.

### Rules for denominator notes:

1. **Name the population semantically.** Use the analysis-set name from the title or protocol: "Safety Analysis Set", "Full Analysis Set", "all inspected items", "all respondents". Never name a dataset or variable.

2. **State the relationship between analysis rows and denominator.** If they differ, say so in domain terms:
   - "Analysis rows include only discontinued subjects. Column header counts and percentage denominators reflect the full Safety Analysis Set."
   - "Only drug-related events are included. Percentages are based on all treated subjects in each arm."

3. **If they are the same population, say so without naming the mechanism:**
   - "Column header counts reflect the Safety Analysis Set. Percentages are based on the same population."
   - Do NOT say: "alt_counts_df is the same as df" or "denominator dataset equals the analysis dataset."

4. **Never describe the population relationship using dataset identity.** The programmer must figure out which datasets to use and whether they are the same or different.

## 5. Sort and Prune Notes

Follow the DPS convention exactly:

- **Sort:** "Ordered by decreasing incidence of [grouping level] based on [reference column or group]."
- **Prune with threshold:** "Apply the frequency cut-off (≥x%) before rounding. [Parent group] is not displayed if none of its children meet the cut-off."
- **Prune without threshold:** "Only present non-zero rows."
- **No prune:** Omit any pruning note. Do not say "do not prune."

## 6. Adapting to Non-Pharma Domains

The categories in Section 2 are domain-neutral. Translate pharma-specific language to the target domain:

| Pharma concept | Generic equivalent | Example in manufacturing |
|---|---|---|
| Safety Analysis Set | The defined analysis population | "All inspected items" |
| Subject | The unit of observation | "Item", "Employee", "Transaction" |
| Treatment arm | The grouping factor | "Factory", "Department", "Region" |
| Adverse event | The event of interest | "Defect", "Complaint", "Incident" |
| SOC / PT hierarchy | The classification hierarchy | "Defect type / Defect subtype" |
| Incidence | The rate or proportion metric | "Defect rate", "Response rate" |

The prohibited-content rules (Section 3) apply identically regardless of domain.

## 7. Quantity Guideline

Match the complexity of the table:

- **Simple tables** (single dataset, obvious denominator, no sort/prune): 0–2 notes, or none at all.
- **Tables with sort/prune requirements:** 1–3 notes covering order, threshold, and parent-suppression rule.
- **Tables with non-obvious denominators:** 1–3 notes covering population, denominator basis, and the relationship between them.
- **Complex tables** (multiple sections, conditional display, domain-specific derivations): up to 6–8 notes.

Never pad with filler. If the shell's title, column headers, and footnotes already make a requirement unambiguous, do not repeat it in a programming note.
