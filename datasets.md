# Datasets

## Movies

Final files:

```text
Movies_DB_Datasets/100_test_queries_thesis.xlsx
Movies_DB_Datasets/50_memory_queries_thesis.xlsx
```

Distribution:

| Split | Easy | Medium | Hard | Total |
|---|---:|---:|---:|---:|
| Evaluation | 21 | 48 | 31 | 100 |
| Memory | 11 | 24 | 15 | 50 |

The Movies split contains two repeated natural-language question strings across the memory and evaluation subsets as distinct benchmark records with different reference Cypher queries. This is treated as an evaluation limitation.

## Multi-database extension

Databases:

```text
northwind
companies
twitch
grandstack
recommendations
```

Final files:

```text
Multi_DBs_Datasets/500_test_queries_thesis.xlsx
Multi_DBs_Datasets/250_memory_queries_thesis.xlsx
```

Each database contributes 100 evaluation and 50 memory-population questions.

There is no exact overlap between memory and evaluation on `(database_name, question)`.
