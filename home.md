# Agentic Memory for CyVerACT

**Diploma thesis — Olga Giannouchou**\
School of Electrical and Computer Engineering, National Technical University of Athens (NTUA), 2026.

**Thesis title:** _Διαχείριση μνήμης σε συνομιλιακούς AI πράκτορες για την υποστήριξη ερωτημάτων πάνω σε γράφους γνώσης._

This project studies how earlier Text-to-Cypher executions can be reused to guide query generation and error correction. It extends the original CyVerACT workflow rather than replacing its validation-and-correction pipeline.

## Approach

CyVerACT generates Cypher, validates it with CyVer, and attempts corrections when errors occur. The thesis implementation adds:

- **Generator Helper:** retrieves a similar previously resolved question and its successful Cypher before generation.
- **History:** passes earlier failed attempts from the current execution to the Corrector, with repeated error patterns compressed.
- **Trajectory Retrieval:** retrieves related historical failures and correction trajectories from a dedicated Neo4j memory graph.
- **FixRules:** predefined repair principles associated with CyVer error types.

The mechanisms can be enabled through seven runtime configurations in the current experiment notebooks. The thesis evaluates them on the **Movies dataset (100 evaluation questions)** and a **five-database extension (500 evaluation questions)**. Previously completed experimental results are retained separately from the current reproducibility runners.

## Documentation

- [Workflow architecture](architecture) and [memory architecture](memory-architecture)
- [Retrieval mechanisms](retrieval-mechanisms) and [experimental configurations](experimental-configurations)
- [Datasets](datasets), [Movies experiment](movies-experiment), and [multi-database extension](multi-database-extension)
- [**Running the experiments**](running-the-experiments) — notebooks, environment, single-query, custom datasets, and dataset experiments
- [Evaluation metrics](evaluation), [repository structure](repository-structure), and [reproducibility notes](reproducibility)

The implementation is under `CyVerACT/extended_workflow/`. Original CyVerACT research code and exploratory material remain in the repository.