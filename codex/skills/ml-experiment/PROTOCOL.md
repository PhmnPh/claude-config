# Experiment protocol and evidence

Use the existing project protocol format. Fill missing decisions relevant to the
current stage; do not create duplicate documents for already recorded choices.

## Before comparison

- State the hypothesis, baseline, candidate change, primary metric and direction,
  useful effect size, important slices, and deployment resource constraints.
- Identify data versions, target definition, observation unit, and feature
  availability at prediction time. Check label maturity and selection bias.
- Choose train/validation/test separation based on the real prediction task.
  Consider time order, repeated entities, duplicate examples, and contamination.
  Fit preprocessing and feature selection only on training data for each fold.
- Keep final test data out of tuning and approach selection. If already used for
  selection, disclose it and obtain a fresh holdout or narrow the conclusion.
- Compare on the same eligible observations and scoring procedure. Give the
  baseline a credible configuration and comparable tuning opportunity; document
  meaningful resource differences instead of pretending the comparison is equal.
- Record limits on runs, runtime or compute, the search space, stopping rule,
  and what result changes the decision. Fix these before inspecting candidate
  results; record justified deviations so the report exposes adaptive choices.

## During execution

- Smoke-check schemas, missingness, target/feature alignment, row and entity
  overlap, metric direction, and an independently calculated metric example.
- Record data and split manifests, dependencies, code state, parameters, seeds,
  commands, artifact locations and run IDs. A seed alone is not reproducibility.
- Retain failed trials and evidence of resource use. Expand beyond a smoke run
  only when comparison validity and authorization are established.

## Before claiming improvement

- Verify protocol adherence, preprocessing fit boundaries, comparable validation,
  and whether repeated peeking or tuning invalidates the held-out estimate.
- Estimate variation appropriately: multiple seeds or folds where useful, or
  paired intervals with resampling at the independent entity/time-block level.
  A random row bootstrap is not automatically valid for dependent observations.
- Before trusting a metric, list what else could have produced it: leakage, noise,
  skipped or failed rows, an undertuned baseline, or a segment too small to
  matter. Rule each one out with evidence, or report it as open.
- Inspect relevant error slices, practical effect size, inference cost, latency,
  memory, and operational constraints. Report missing measurements explicitly.
- Separate observed effects from causal explanations. Avoid a universal winner
  from one split, a single seed, or results reported on different datasets.
- Apply the agreed decision rule. Give the smallest useful next check if evidence
  is inconclusive; do not automatically launch another search.
