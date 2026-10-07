# Repository Structure

The thesis work builds on the original CyVerACT repository. The main thesis implementation is under:

```text
CyVerACT/extended_workflow/
```

Key structure:

```text
extended_workflow/
├── Agent_Memory/
│   ├── memory_driver.py
│   └── memory_manager.py
├── Configuration/
├── Edges/
├── Nodes/
├── Cognee_Graphiti_Memory/
├── Movies_DB_Datasets/
├── Multi_DBs_Datasets/
├── Outputs_Evaluation/
│   ├── Movies_Experiment/
│   └── MultiDB_Experiment/
├── Movies_Experiment_Metrics/
├── MultiDB_Experiment_Metrics/
├── Figures/
│   ├── Movies_Dataset/
│   └── MultiDB_Dataset/
├── init_memory_graph.py
├── init_vectors.py
├── graph.py
├── dataset_creation.ipynb
├── get_main_workflow_results.ipynb
├── get_metrics_diagrams_moviesdb.ipynb
├── get_metrics_diagrams_multidbs.ipynb
└── get_workflow_results_TEST.ipynb
```

## Recommended entry points

| File | Role |
|---|---|
| `init_memory_graph.py` | Initialize predefined ErrorType/FixRule mappings |
| `init_vectors.py` | Create vector indexes |
| `dataset_creation.ipynb` | Dataset preparation |
| `get_main_workflow_results.ipynb` | Main experiment runner |
| `get_metrics_diagrams_moviesdb.ipynb` | Movies evaluation/figures |
| `get_metrics_diagrams_multidbs.ipynb` | MultiDB evaluation/figures |

## Historical material

The repository intentionally preserves original CyVerACT files and earlier testing notebooks.

`get_workflow_results_TEST.ipynb` contains exploratory/testing work and earlier workflow code. It is not the recommended final experiment runner.

`Cognee_Graphiti_Memory/` contains exploratory external-memory prototypes rather than the final custom Neo4j memory implementation.
