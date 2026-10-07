# Retrieval Mechanisms

## Generator Helper

Before initial generation, the current question is embedded and compared with stored resolved questions.

- top candidate: 1
- cosine threshold: **0.93**
- retrieved context: matched question + successful Cypher

Only questions linked through `RESOLVED_WITH` are eligible as successful episodic examples.

## Short-term History

During the current workflow execution, previous failed Cypher attempts and their validation errors are accumulated in state.

Repeated identical error patterns are compressed before prompt injection to reduce redundant context.

History is short-term execution state; it is not the persistent Neo4j memory graph.

## Trajectory Retrieval

For a current failure, the system represents:

- the current error;
- the current question;
- the failed Cypher;
- the structural correction trajectory.

Historical candidates are retrieved through the error vector index. Trajectory similarity is then computed directly and combined with error similarity:

```text
score = 0.7 × error_similarity + 0.3 × trajectory_similarity
```

The combined threshold is **0.80**.

## FixRules

FixRules are linked to canonical `ErrorType` nodes and retrieved through exact error-type matching.

They are predefined correction principles rather than learned rules.
