# Evaluation Metrics

The evaluation separates Cypher validity from semantic/output agreement.

| Metric | Meaning |
|---|---|
| KG Valid | Cypher passes the CyVer validation pipeline |
| Pass@1 Output | Generated-query output matches the reference output |
| Positive Jaccard Output | Output-set Jaccard is greater than zero |
| Mean Jaccard Output | Mean overlap between generated and reference result sets |
| BLEU | Token-level Cypher similarity |
| ROUGE-L F1 | Longest-common-subsequence similarity |
| Jaro Similarity | Character-level Cypher similarity |
| Jaccard Similarity | Token-set Cypher similarity |

Textual similarity can be low even for semantically equivalent Cypher, so output metrics are reported separately.

KG validity is necessary but not sufficient for semantic correctness.

## Filtered vs Full Schema

For the final figures, schema phase is derived from the actual workflow `path`.

- KG-valid + no `schema_retriever` in path → **Filtered Schema**
- KG-valid + `schema_retriever` in path → **Full Schema**
- not KG-valid → **Unavailable**

Correction-iteration counts are also derived from the path and counted locally within the active schema phase.
