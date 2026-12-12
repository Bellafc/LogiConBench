# LogiConBench Data Construction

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
   - **Update:** the graph is now built down to the atoms. Each statement is linked to its sub-formulas until the atomic propositions are reached, with nodes shared between statements. The edges added this way follow the logical operators (∧, ∨, ¬, and → / ↔ for rewritten statements); each one relates a formula to all of its direct sub-formulas at once, not only to one of them. After propagation, any atoms that are still undetermined are tried as T and as F. With the graph built down to the atoms, the consistent sets are exactly those given by a full truth table. Path edges alone could miss contradictions that only appear at the atom level (e.g. p ∨ u, ¬p, ¬u), so the earlier labels could list a set as consistent when it was not.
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
