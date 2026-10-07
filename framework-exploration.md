# Framework Exploration

Before selecting the final custom Neo4j memory layer, the project explored external memory frameworks including Cognee, Zep, and Graphiti.

## Cognee

Cognee was evaluated as a graph-based memory layer capable of representing failures, error types, repair guidance, and query examples.

The approach provided useful retrieval capabilities but introduced additional abstraction and LLM-mediated processing, which made controlled ablation and attribution more difficult.

## Zep / Graphiti

Zep and Graphiti were explored for episodic/conversational memory and temporal knowledge graphs. Integration and dependency constraints reduced their suitability for the controlled thesis experiments.

## Final choice

The final custom Neo4j design was selected because it gives direct control over:

- what is stored;
- when memory is written;
- vector representations;
- retrieval thresholds and scoring;
- prompt-injected context;
- error-type/FixRule mappings.

The `Cognee_Graphiti_Memory/` directory is therefore preserved as exploratory research code, not as part of the final evaluated architecture.
