# Data and feasibility prototype

Choose a script when the answer can be reproduced by a command; use a notebook
when interactive inspection materially helps. Start from a small representative
sample and state where it differs from production data.

Capture the input or data version, environment, seed when relevant, command, and
observed output. Use independent known examples to check transformations and
metrics. Do not rely on a model outperforming a baseline as a test of code.

A feasibility spike may establish that a model loads or fits in memory. It does
not establish better predictive quality. For comparisons, call the Skill tool with "ml-experiment" to
fix the split, leakage checks, baseline, and budget before interpreting metrics.

Avoid polishing an interface, building general infrastructure, or launching a
large parameter search to answer a small feasibility question. Preserve the
artifact and its conclusion in the location the caller requested.
