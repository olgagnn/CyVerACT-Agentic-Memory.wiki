# Running the Experiments

The thesis implementation is located in `CyVerACT/extended_workflow/`. Two notebooks are provided: a general runner for individual queries and arbitrary datasets, and a runner retaining the original Movies/MultiDB experiment layout.

## 1. Environment

Use **Python 3.11**. From the repository root, create an environment and install the CyVerACT dependencies:

```bash
python -m venv .venv
pip install -r CyVerACT/requirements.txt
```

Activate the environment for your platform before running the notebook. Create a local `.env` file accessible from `CyVerACT/extended_workflow/` with the credentials used by the Neo4j memory instance and the LLM provider:

```dotenv
NEO4J_URI=neo4j+ssc://YOUR_HOST:7687
NEO4J_USERNAME=YOUR_USERNAME
NEO4J_PASSWORD=YOUR_PASSWORD
OPENROUTER_API_KEY=YOUR_KEY
```

The example URI is illustrative; use the protocol appropriate for the Neo4j server. For **Movies** and `single_db` runs, the notebook also uses these Neo4j connection values for the target database, with `TARGET_DATABASE_NAME` selecting the database. For **MultiDB** and `per_row` custom runs, target database credentials are read from each input row. Memory access continues to use the memory connection configured in `.env`.

Initialize the memory graph and vector indexes from the workflow directory:

```bash
cd CyVerACT/extended_workflow
python init_memory_graph.py
python init_vectors.py
```

These commands prepare ErrorType/FixRule mappings and vector indexes; they do **not** recreate the historical episodic memory contents. For reproduction, an appropriate target database and memory state must also be available.

## 2. General runner: `run_reproducible_workflow.ipynb`

The recommended entry point for new runs is:

```text
CyVerACT/extended_workflow/run_reproducible_workflow.ipynb
```

It supports four `RUN_MODE` values:

| Mode | Input |
|------|-------|
| `single_query` | One natural-language question against the target Neo4j database |
| `custom_dataset` | User-provided Excel file; `single_db` or `per_row` connections |
| `movies_experiment` | Predefined Movies memory/evaluation splits |
| `multidb_experiment` | Predefined five-database memory/evaluation splits |

The settings are split into **Run settings**, **Input settings**, and an **Internal configuration** mapping. The latter provides model IDs and the seven runtime memory configurations; it normally needs no changes.

### Single query

```python
RUN_MODE = "single_query"
DATASET_ACTION = None
SINGLE_QUESTION = "Who directed the movie The Matrix?"
SINGLE_SAVE_TO_MEMORY = False
TARGET_DATABASE_NAME = "movies"
```

Set `MODEL_LABEL` and `CONFIGURATION` in Run settings. Execute the notebook's setup cells and the **Single question** cell. The final output includes Cypher, an answer, validity, records, and the workflow path. The query will not be stored as an episode when `SINGLE_SAVE_TO_MEMORY=False`.

### Custom Excel dataset

```python
RUN_MODE = "custom_dataset"
DATASET_ACTION = "evaluate"
CUSTOM_DATASET_PATH = "my_queries.xlsx"
CUSTOM_CONNECTION_MODE = "single_db"  # or "per_row"
MAX_QUERIES = None
```

Each row requires `question` (or `Question`). In `single_db`, all rows use the `TARGET_DATABASE_NAME` and `.env` connection. In `per_row`, **each row** must also have `url`, `database_name`, `username`, and `password`. These original columns are **retained in the result Excel** to match the original workflow file format.

For custom memory population, provide a separate `CUSTOM_MEMORY_DATASET_PATH` and set `DATASET_ACTION="populate"`. To evaluate afterward, change the action to `"evaluate"`; evaluation uses `save_to_memory=False`.

### Movies and MultiDB experiments

Set `RUN_MODE="movies_experiment"` or `"multidb_experiment"`. The corresponding dataset files and connection mode are selected automatically. Use `DATASET_ACTION="populate"` for the memory split and `"evaluate"` for the evaluation split. **The baseline does not require population.**

The general runner defaults to `RUN_MODE=None` and `DATASET_ACTION=None`, so merely opening or running all notebook cells does not execute questions until a mode/action is selected. The single-query mode does not require a separate execution flag.

## 3. Runtime configuration and results

Set `MODEL_LABEL` and `CONFIGURATION` in Run settings. The current notebooks pass the four selected memory flags to the workflow at runtime. This differs from the source-edited variants used for the archived thesis ablations; see [Experimental Configurations](experimental-configurations).

For dataset modes, `RUN_ID` separates independent runs and `MAX_QUERIES` selects a prefix of the Excel dataset. Use `None` for all rows or a positive integer for a limited run. The general runner writes incremental `.xlsx` results and temporary `.pkl` checkpoints under:

```text
Outputs_Evaluation/Reproduction_Runs/<RUN_MODE>/
```

On rerun with the same `RUN_ID`, it resumes completed rows from the saved Excel. Increasing `MAX_QUERIES` extends the saved results if the dataset prefix has not changed; switching from 2 to `None` executes remaining rows **only if the source Excel has more than two**. Reducing the selected range below the number of saved rows is rejected. Use a new `RUN_ID` for an independent run or a different dataset.

## 4. Original-layout runner: `get_main_workflow_results.ipynb`

This notebook runs the thesis datasets and preserves the established experiment output naming:

```python
EXPERIMENT = "movies"  # or "multidb"
CONFIGURATION = "MEMORY_ALL_IN"
RUN_MEMORY_POPULATION = False
RUN_EVALUATION = True
```

Like the general runner, it passes the selected memory flags through `configurable`. Its evaluation results are organized under:

```text
Outputs_Evaluation/Movies_Experiment/
Outputs_Evaluation/MultiDB_Experiment/
```

Existing Excel results may be resumed by filename, so use an isolated output location for new independent experiments rather than overwriting archived runs.

## 5. Metrics and plots

- Movies: `get_metrics_diagrams_moviesdb.ipynb`
- MultiDB: `get_metrics_diagrams_multidbs.ipynb`

See [Datasets](datasets), [Evaluation Metrics](evaluation), and [Reproducibility](reproducibility). Spreadsheet outputs containing demo database credentials should be reviewed before public distribution.