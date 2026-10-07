# Reproducibility

This page records implementation details that matter when interpreting or reproducing the experiments.

## Historical ablation runs

The seven configurations were executed as manually configured source variants rather than runtime feature flags. The relevant Generator/Corrector memory calls were enabled or disabled before each run.

Saved raw/evaluated outputs are therefore the archival record of those completed runs.

## Current cleaned source

The current repository is a maintained cleaned implementation rather than a byte-for-byte snapshot of every historical run.

Final cleanup included:

- separating previous-attempt variables from the current Cypher in the History construction logic;
- preventing evaluation-only runs from creating new Question nodes through `init_question()`;
- adding reproducible `ErrorType → FixRule` initialization;
- normalizing output paths/naming and experiment notebooks;
- deriving filtered/full-schema figure categories from the recorded workflow path.

Stored experimental outputs are preserved rather than silently rewritten. The cleaned main runner also uses the corrected Movies dataset path (`Movies_DB_Datasets/`) and a default `MEMORY_ALL_IN` output label that matches the currently integrated source. The label itself remains naming metadata rather than a runtime feature switch.

## Evaluation-memory separation

Memory-population queries are processed separately.

Current evaluation runs use:

```python
save_to_memory=False
```

so evaluation questions are not added to long-term memory.

## Movies split limitation

The Movies memory and evaluation subsets are distinct dataset rows, but two natural-language question strings occur in both subsets as different source records with different reference Cypher queries.

## MultiDB split

The MultiDB memory and evaluation files have no exact overlap on:

```text
(database_name, question)
```

## Generated checkpoints

Temporary `.pkl` resume/checkpoint artifacts under experiment `temp/` folders are generated locally when needed but are ignored by Git. Final result `.xlsx` files and the cleaned source/notebooks remain the reproducibility artifacts committed to the repository.

## Large outputs

Very large query-result sets require care when evaluating Pass@1 and Jaccard. Arbitrary truncation is not equivalent to comparing the complete execution results.
