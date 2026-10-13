# Repository Structure

The thesis builds on the original CyVerACT repository. The memory-enhanced implementation and experiment notebooks are located under:

```text
CyVerACT/extended_workflow/
```

## Key files

```text
extended_workflow/
├── Agent_Memory/
│   ├── memory_driver.py
│   └── memory_manager.py
├── Configuration/
├── Edges/
├── Nodes/
│   ├── cypher_generator.py
│   └── cypher_corrector.py
├── Cognee_Graphiti_Memory/
├── Movies_DB_Datasets/
├── Multi_DBs_Datasets/
├── Outputs_Evaluation/
│   ├── Movies_Experiment/
│   ├── MultiDB_Experiment/
│   └── Reproduction_Runs/         # created by the general runner
├── Movies_Experiment_Metrics/
├── MultiDB_Experiment_Metrics/
├── Figures/
├── graph.py
├── init_memory_graph.py
├── init_vectors.py
├── dataset_creation.ipynb
├── get_main_workflow_results.ipynb
├── run_reproducible_workflow.ipynb
├── get_metrics_diagrams_moviesdb.ipynb
├── get_metrics_diagrams_multidbs.ipynb
└── get_workflow_results_TEST.ipynb
```

The tree highlights relevant paths rather than every file in the original framework. `Reproduction_Runs/` is generated during execution and need not be committed as a source directory.

## Entry points

| File | Role |
|------|------|
| `run_reproducible_workflow.ipynb` | Single query, custom Excel, Movies and MultiDB; configuration switches and incremental resume |
| `get_main_workflow_results.ipynb` | Original experiment layout and output naming; current runtime configuration flags |
| `init_memory_graph.py` | Initialize predefined ErrorType/FixRule mappings |
| `init_vectors.py` | Create the Neo4j vector indexes |
| `dataset_creation.ipynb` | Dataset preparation |
| `get_metrics_diagrams_moviesdb.ipynb` | Movies metrics and diagrams |
| `get_metrics_diagrams_multidbs.ipynb` | MultiDB metrics and diagrams |

The exploratory `get_workflow_results_TEST.ipynb` notebook and `Cognee_Graphiti_Memory/` prototypes are retained for historical context and are not the recommended reproducibility entry points.