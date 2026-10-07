# Workflow Architecture

The thesis implementation extends CyVerACT without replacing its deterministic validation-and-correction loop.

## Flow

1. A natural-language question is received.
2. **KG Schema Filtering** selects relevant labels, relationships, properties, and paths.
3. **Cypher Generator** produces a candidate query.
4. **CyVer Evaluator** applies syntax, schema, and property validators.
5. If errors are found, **Cypher Corrector** produces another candidate using the current error context and any enabled memory mechanisms.
6. After the filtered-schema attempt limit, **KG Schema Retriever** supplies the full schema.
7. A validator-clean query is passed to **Cypher Executor**.
8. The workflow returns the generated query and database records.

Experimental limits:

```text
attempts_w_filtered = 5
total_attempts       = 10
recursion_limit      = 50
```

## Memory extension points

- **Before generation:** optional successful-example retrieval.
- **During correction:** short-term History, trajectory retrieval, and FixRules.
- **During memory-population runs:** failed attempts/errors and successful resolutions can be stored.

The target knowledge graph and memory graph use separate Neo4j connections.
