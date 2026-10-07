# Agentic Memory for CyVerACT

This wiki documents the memory-enhanced extension of **CyVerACT**, developed for the NTUA/ECE diploma thesis:

> **Διαχείριση μνήμης σε συνομιλιακούς AI πράκτορες για την υποστήριξη ερωτημάτων πάνω σε γράφους γνώσης.**

The project studies whether a Text-to-Cypher agent can reuse experience from earlier executions. The extension stores successful solutions, failed Cypher attempts, validation errors, and correction trajectories in a dedicated Neo4j memory graph and selectively retrieves them during later runs.

## Main idea

The original CyVerACT flow is retained:

```text
Schema Filtering → Cypher Generator → CyVer Evaluator
                                  ↘
                         Cypher Corrector / Executor
```

The thesis extension adds three memory mechanisms:

1. **Generator Helper** — retrieves a semantically similar resolved question and successful Cypher before initial generation.
2. **History** — supplies failed attempts from the current execution to the Cypher Corrector.
3. **Trajectory Retrieval** — retrieves related historical failures and successful correction trajectories from long-term memory.

Predefined **FixRules** provide correction guidance for known CyVer error types.

## Experiments

The primary experiment uses the Neo4j Movies graph with three LLMs and seven configurations. A second 500-query benchmark evaluates the same mechanisms across five heterogeneous Neo4j schemas.

The current repository contains the cleaned integrated implementation. Archived output files preserve the completed experimental runs.
