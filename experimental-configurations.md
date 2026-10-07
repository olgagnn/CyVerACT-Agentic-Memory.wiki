# Experimental Configurations

Seven configurations are compared.

| Configuration | History | Trajectory Retrieval | Generator Helper |
|---|:---:|:---:|:---:|
| Baseline | — | — | — |
| History Only | ✓ | — | — |
| Trajectory Only | — | ✓ | — |
| Trajectory + History | ✓ | ✓ | — |
| Gen Helper + History | ✓ | — | ✓ |
| Gen Helper + Trajectory | — | ✓ | ✓ |
| CyVerACT All-In | ✓ | ✓ | ✓ |

## How the ablations were executed

The historical experiments were run as **manually configured source variants**.

Before each run, the relevant memory calls in the Generator and Corrector were enabled or disabled according to the target configuration. The experiment label itself did not act as a runtime feature switch.

The current repository keeps the cleaned integrated implementation, while saved outputs retain the results of the completed ablation runs.
