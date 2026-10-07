# Memory Architecture

Long-term experience is stored in a dedicated Neo4j graph.

## Nodes and relationships

```text
(Question)-[:RESOLVED_WITH]->(Answer)
(Question)-[:HAS_ATTEMPT]->(Attempt)
(Attempt)-[:CAUSED_ERROR]->(CypherError)
(CypherError)-[:HAS_ERROR_TYPE]->(ErrorType)
(ErrorType)-[:FIXED_WITH]->(FixRule)
```

| Node | Main role |
|---|---|
| `Question` | Natural-language question; successful questions may store an embedding |
| `Attempt` | Generated/corrected Cypher attempt |
| `CypherError` | Validation/database error plus error/trajectory embeddings |
| `ErrorType` | Canonical CyVer error/warning type |
| `FixRule` | Predefined correction guidance |
| `Answer` | Successfully executed validator-clean Cypher |

## Initialization

The cleaned repository includes:

```text
init_memory_graph.py
```

which idempotently creates and validates the predefined `ErrorType → FixRule` mappings.

The current implementation contains 15 mappings across syntax, schema, and property validator categories.

It also preserves a warning for the historical legacy identifier:

```text
WrongDirectionPathAndVariableLengthWarning
```

while the final implementation uses:

```text
WrongDirectionPath&VariableLengthPathWarning
```

## Vector representations

Embeddings use `sentence-transformers/all-MiniLM-L6-v2` with 384 dimensions and cosine similarity.

| Representation | Index |
|---|---|
| `Question.embedding` | `question_embeddings` |
| `CypherError.error_embedding` | `error_vector_embeddings` |
| `CypherError.trajectory_embedding` | `trajectory_vector_embeddings` |

`init_vectors.py` creates all three indexes using `IF NOT EXISTS`.
