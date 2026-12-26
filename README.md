# LogiConBench Data Construction

> ## 📢 Updates (December 2026)
>
> **1. Corrected labels.** The original labelling in step 3 could mark some inconsistent label lists as consistent. Step 3 now builds the graph down to the atoms, so the labels match a full truth table (details in the pipeline section below). The released data has been regenerated with the corrected labels; it now contains **235,766 samples**.
>
> **2. Test-set impact.** In the test sets used in the paper, **about 5.2% of the items (210 of 4,007; 3.5–8.5% per k)** had wrong original labels. We re-scored Task 1 and Task 2 without these items. The numbers in the paper's Tables 2, 3 and 11 change only slightly: Task 1 accuracy by 0.24 percentage points on average (at most 1.5), Task 2 Exact accuracy by 0.06 points on average (at most 0.9). The re-scored tables are in [`paper_tables_after_removing_wrong_labels.xlsx`](paper_tables_after_removing_wrong_labels.xlsx); changed cells are in red, with the paper's original value in brackets.
>
> **3. Table 9 (hard samples) was completely incorrect.** Table 9 in the paper was not re-checked against the raw test outputs. We have now recomputed it directly from the test results. The corrected high-precision numbers are included in the Excel file. The overall pattern (frontier models drop to ~80% and smaller models fall below ~40% on hard samples) remains, but the exact values differ from the published table.
>
> **4. Tables 14, 15 and 16 (commonsense / counterfactual / humanized).** These tables were entered manually and contained a small number of data-entry errors (mainly F1 values that did not match 2×Precision×Recall/(Precision+Recall), and a few Precision/Recall pairs). We have corrected them. The Excel file now shows the fixed values; red cells indicate changes relative to the paper, with the original value in brackets.
>
> **5. The main conclusions do not change:**
> - **Task 1 (Discriminative):** the strongest models (gpt-5, grok-4-fast) still reach about 85–96% accuracy.
> - **Prompting helps:** average Task 1 accuracy still rises from zero-shot (~59.2%) to 3-shot (~65.7%) to 3-shot with reasoning paths (~67.6%).
> - **More statements are harder:** average Task 1 accuracy still drops from ~65.9% at k = 2 to ~59.6% at k = 5.
> - **Task 2 (Enumerative) remains very hard:** the best average Exact accuracy is still about 34% (gpt-5, 3-shot with reasoning paths: 34.1%), and reasoning paths still give the best results.
> - **Task 3 (Generative)** does not use these labels and is unaffected.
> - **Hard-sample and natural-language variants:** the relative ranking of models and the qualitative findings stay the same.
>
> **6. Paper text that should be updated to match the corrected numbers** (the qualitative claims can stay; only the cited figures need to be aligned with the new tables):
> - **Abstract and Section 8 (Conclusions):** the phrase “best exact accuracy as only 34%” / “best average exact accuracy only 34%” can be kept (gpt-5’s average Exact under 3-shot with path is still ~34%). The peak Exact (k=3) is 50.5%.
> - **Section 4.1 (Findings of Task 1):** the reported averages “59.21% → 65.70% → 67.58%” and the drop “66.87% (k=2) → 59.59% (k=5)” should be replaced by the values recomputed from the corrected Table 2 (approximately 59.2% → 65.7% → 67.6%, and 65.9% → 59.6%).
> - **Section 4.2 (Findings of Task 2):** the approximate figures for gpt-5 (F1 ≈ 0.83, Exact ≈ 0.51), grok-4-fast, gemini-2.5-pro and deepseek-r1-0528 should be updated to the averages and peaks in the corrected Table 3 (gpt-5 average F1 ≈ 0.81, average Exact ≈ 0.34, peak Exact 0.505).

This repository provides the pipeline for constructing the **LogiConBench** dataset, a large-scale benchmark for evaluating logical consistency in LLMs. The dataset contains **235,766 samples** with $k=2,3,4,5$ statements, automatically generated from symbolic logical graphs and translated into natural language.

## 🔧 Data Construction Pipeline

The dataset is built through five main steps, each implemented in a corresponding Jupyter notebook:

1. **Generate logical graphs and sample nodes**
   - Notebook: `step1_generate logical graph and select.ipynb`
   - Construct logical graphs where nodes are symbolic propositions and edges denote reasoning relations.
   - Sample subsets of nodes for downstream processing.

2. **Reorder edges into walk sequences**
   - Notebook: `step2_reorder.ipynb`
   - Reorder the edges of sampled nodes into sequential walk structures to ensure consistent reasoning paths.

3. **Label consistency sets and count inconsistent nodes**
   - Notebook: `step3_label and count.ipynb`
   - Assign consistency labels to sampled nodes, following the edge-propagation procedure of the paper: a truth-value assignment to the k statements is propagated along the sampled path with the edge rules (→, ←, →←, ×), and it is labelled inconsistent when propagation reaches a contradiction.
   - **Update:** the graph is now built down to the atoms. Each statement is linked to its sub-formulas until the atomic propositions are reached, with nodes shared between statements. The edges added this way follow the logical operators (∧, ∨, ¬, and → / ↔ for rewritten statements); each one relates a formula to all of its direct sub-formulas at once, not only to one of them. After propagation, any atoms that are still undetermined are tried as T and as F. With the graph built down to the atoms, the consistent sets are exactly those given by a full truth table.
   - Samples in which a statement is a constant (always true or always false) are dropped.
   - Count how many nodes admit inconsistent sets.

4. **Rewrite equivalent logical expressions**
   - Notebook: `step4_rewrite.ipynb`
   - Apply symbolic rewriting rules to generate multiple logically equivalent variants for each node, enhancing structural diversity.

5. **Translate into natural language**
   - Notebook: `step5_nl_template.ipynb`
   - Convert symbolic expressions into natural language statements using predefined templates and WordNet-based lexical substitutions.
   - **Update:** negated verbs keep their base form (e.g. "The X crackles" → "The X does not crackle"; previously the last letter could be dropped, giving "does not crackl"), and the WordNet word lists are sorted, so the same seed always gives the same wording.

## 📂 Dataset

The data files are in the repository root, one zipped JSON Lines file per number of statements:

| File | k | Samples |
|---|---|---|
| `2statements.jsonl.zip` | 2 | 26,572 |
| `3statements.jsonl.zip` | 3 | 32,768 |
| `4statements.jsonl.zip` | 4 | 81,061 |
| `5statements.jsonl.zip` | 5 | 95,365 |
| **Total** | | **235,766** |

Each line is one sample with the following fields:

| Field | Description |
|---|---|
| `id` | Sample id, `k{k}-{index}` (e.g. `k3-00123`) |
| `source_nodes` | The k statements as logical formulas |
| `edges` | The reasoning path connecting the statements in the logical graph, as `[node, relation, node]` triples |
| `valid_sets` | All consistent truth-value lists (one T/F per statement) |
| `invalid_sets` | All inconsistent truth-value lists |
| `_node_idx` | Index of the statement rewritten in step 4 (`null` if none) |
| `_rewrite_idx` | Which rewrite was applied (`0` = none) |
| `original_expr` | The rewritten statement before rewriting |
| `rewritten_expr` | The rewritten statement after rewriting |
| `nl_nodes` | The k statements in natural language |

## 📊 Re-scored Paper Tables

- `paper_tables_after_removing_wrong_labels.xlsx`: Tables 2, 3, 9, 11, 14, 15 and 16 of the paper, re-scored / corrected after removing the test items with wrong original labels and fixing manual-entry errors. Red cells changed; the paper's original value is in brackets.
