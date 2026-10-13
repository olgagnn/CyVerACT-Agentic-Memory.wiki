# Experimental Configurations

The thesis compares seven configurations of the CyVerACT workflow. They differ in which memory mechanisms provide context during Cypher generation and correction.

| Configuration | Generator Helper | History | Trajectory Retrieval | FixRules |
|---------------|:----------------:|:-------:|:--------------------:|:--------:|
| `BASELINE` | — | — | — | — |
| `HISTORY_ONLY` | — | ✓ | — | ✓ |
| `TRAJECTORY_ONLY` | — | — | ✓ | ✓ |
| `TRAJECTORY_HISTORY` | — | ✓ | ✓ | ✓ |
| `GEN_HELPER_HISTORY` | ✓ | ✓ | — | ✓ |
| `GEN_HELPER_TRAJ` | ✓ | — | ✓ | ✓ |
| `MEMORY_ALL_IN` | ✓ | ✓ | ✓ | ✓ |

FixRules are enabled in the memory-based configurations and disabled in the baseline. They are not evaluated as a separate eighth configuration.

## Historical experiments and current implementation

The **original thesis ablation runs** were produced with manually configured Generator/Corrector source variants. Their configuration labels served to identify the saved experiment outputs; the labels did not dynamically switch memory mechanisms.

In the **current cleaned implementation**, the two experiment notebooks map `CONFIGURATION` to four runtime flags:

```python
use_generator_helper
use_history
use_trajectory
use_fix_rules
```

The flags are passed through the LangGraph `configurable` dictionary to the Generator and Corrector. Selecting a different configuration now changes the enabled mechanisms **without editing their source code**. This has been checked in functional smoke tests, but it does not retroactively change or regenerate the archived experimental results.

The workflow retains the experimental limits of **5 filtered-schema attempts**, **10 total attempts**, and **LangGraph recursion limit 50**.

See [Running the Experiments](running-the-experiments) for the configuration controls in each notebook and [Reproducibility](reproducibility) for the distinction between historical outputs and new runs.