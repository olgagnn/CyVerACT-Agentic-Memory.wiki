# Movies Thesis Experiment

## Models

- Llama-3.1-8B-Instruct
- Qwen-2.5-7B-Instruct
- Llama-3.2-3B-Instruct

## Setup

- 100 evaluation questions
- 50 memory-population questions
- seven configurations
- temperature: `0.0`
- max generated tokens: `512`
- filtered-schema attempt limit: `5`
- total attempt limit: `10`
- LangGraph recursion limit: `50`

Evaluation runs use `save_to_memory=False`, while the memory-population set is processed separately with memory writing enabled.

## Headline KG-valid results

| Model | Baseline | Best memory-enabled result |
|---|---:|---:|
| Llama-3.1-8B-Instruct | 88% | 91% |
| Qwen-2.5-7B-Instruct | 73% | 83% |
| Llama-3.2-3B-Instruct | 44% | 65% |

The largest improvement is observed for the smallest model.

The results also show that higher technical validity does not automatically imply semantic correctness; output-level improvements are more limited.
