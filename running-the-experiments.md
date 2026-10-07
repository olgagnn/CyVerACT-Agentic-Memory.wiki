# Running the Experiments

## Environment

The cleaned notebooks use Python 3.11.

```bash
python -m venv .venv
```

Activate the environment and install:

```bash
pip install -r CyVerACT/requirements.txt
```

## Environment variables

Use a local `.env` file:

```env
NEO4J_URI=...
NEO4J_USERNAME=...
NEO4J_PASSWORD=...
OPENROUTER_API_KEY=...
```

Do not commit `.env` files or access tokens.

## Initialize memory

From:

```bash
cd CyVerACT/extended_workflow
```

run:

```bash
python init_memory_graph.py
python init_vectors.py
```

## Datasets

Use:

```text
dataset_creation.ipynb
```

The final dataset files are reused when already present.

## Main runner

Use:

```text
get_main_workflow_results.ipynb
```

Select:

```python
EXPERIMENT = "movies"
```

or:

```python
EXPERIMENT = "multidb"
```

The notebook contains:

1. experiment/model configuration;
2. model initialization;
3. a shared `evaluate_model()` function;
4. a separate memory-population cell;
5. the evaluation cell.

The `CONFIGURATION` value is used for output naming only; it does **not** enable or disable memory mechanisms at runtime. The historical ablations were produced by manually enabling or disabling the corresponding Generator/Corrector memory calls before each run. The cleaned integrated source is aligned with the All-In setup, so the default output label is `MEMORY_ALL_IN` unless the source is manually reconfigured for another ablation.

The memory-population cell is run only when initializing/rebuilding memory.

Evaluation uses:

```python
save_to_memory=False
```

## Output organization

Raw results:

```text
Outputs_Evaluation/
├── Movies_Experiment/
└── MultiDB_Experiment/
```

Within each experiment, final `.xlsx` files are grouped by configuration. Temporary `.pkl` checkpoints are created locally under `temp/` for resume/recovery, but these generated checkpoint files are ignored by Git and are not part of the final repository state.

The runner resumes already completed rows from the existing `.xlsx`.

## Metrics

Movies:

```text
get_metrics_diagrams_moviesdb.ipynb
```

MultiDB:

```text
get_metrics_diagrams_multidbs.ipynb
```
