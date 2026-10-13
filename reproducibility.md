# Reproducibility

The repository contains both **archived thesis results** and a **current cleaned implementation** for new runs. These are related, but not identical historical source snapshots.

## Historical ablation runs

The seven reported configurations were originally executed with **manually enabled or disabled** Generator/Corrector memory mechanisms. Configuration names were output identifiers, not runtime switches. The stored experimental `.xlsx` files are the record of those completed runs; they have not been regenerated solely because the runner was updated.

## Current implementation

The current `cypher_generator.py` and `cypher_corrector.py` accept runtime flags for Generator Helper, History, Trajectory Retrieval, and FixRules. Both `get_main_workflow_results.ipynb` and `run_reproducible_workflow.ipynb` pass those flags through LangGraph `configurable` settings.

Cleanup also included preventing evaluation queries from calling `init_question()` when `save_to_memory=False`, adding repeatable ErrorType/FixRule initialization, and separating population from evaluation. Historical results remain unchanged.

The general notebook supports a single query, custom Excel datasets, Movies and MultiDB experiments, `single_db`/`per_row` target connections, and resume of partially completed runs. Unlike the original experiment runner, it uses a separate output root:

```text
Outputs_Evaluation/Reproduction_Runs/
```

Results and `.pkl` checkpoints are saved incrementally. Resume loads an existing result Excel for the same `RUN_ID`, skips completed rows, and can append new rows when `MAX_QUERIES` is increased or set to `None`. A changed dataset prefix requires a new `RUN_ID`. In `per_row` mode, the result Excel retains the dataset's connection columns, consistent with the original experiment files.

## Memory isolation

Population queries are handled separately from evaluation queries. Evaluation passes:

```python
save_to_memory=False
```

This prevents new long-term experience from being recorded during evaluation. For independent ablations, the **starting memory state** must be managed consistently; changing `CONFIGURATION` does not itself reset the memory database. The baseline does not require memory population.

## Dataset overlap and limitations

**Movies:** The memory and evaluation subsets contain separate benchmark rows, but two natural-language question strings appear in both subsets with different reference Cypher queries. This is an evaluation limitation.

**MultiDB:** There is no exact overlap on `(database_name, question)` between the supplied population and evaluation datasets.

Vector indexes and FixRules can be initialized from source, but the saved historical memory contents, target Neo4j datasets, and LLM provider behavior also affect reproduction. A current run should not be assumed to match archived metrics exactly without a comparable environment and memory snapshot.

## Output notes

Generated `.pkl` checkpoints are local resume artifacts; final `.xlsx` results are organized by configuration. Large result sets should not be arbitrarily truncated when calculating Pass@1 or output Jaccard. Review `.xlsx` files that contain per-row Neo4j credentials before publication.