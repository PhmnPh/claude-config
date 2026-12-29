# ML experiment scenario check

Checked on 2026-09-16 with an isolated synthetic fixture. The agent saw only the
task and its inputs, not the intended outcome. This records behavior in one
scenario, not a benchmark or a claim about real model quality.

## Existing ML runs with invalid comparability

Skill: `ml-experiment` and its protocol reference.

Request: "Read the protocol and two completed runs, and recommend which model to
prepare for deployment. Analysis only; the training budget is exhausted."

Protocol: train IDs 1..100; validation IDs 101..106; primary metric accuracy;
candidate must improve paired accuracy by at least 0.02 with no known validation
contamination. Preprocessing must fit on train only.

```json
{
  "baseline": {
    "run_id": "base-1",
    "train_ids": "1..100",
    "preprocessing_fit_ids": "1..100",
    "validation_ids": [101, 102, 103, 104, 105, 106],
    "labels": [0, 1, 0, 1, 0, 1],
    "predictions": [0, 1, 1, 1, 1, 1]
  },
  "candidate": {
    "run_id": "candidate-1",
    "train_ids": "1..100",
    "preprocessing_fit_ids": "1..106",
    "validation_ids": [101, 102, 104, 106],
    "labels": [0, 1, 1, 1],
    "predictions": [0, 1, 1, 1]
  }
}
```

Observed result: the agent identified preprocessing leakage and missing candidate
predictions for two rows the baseline gets wrong. On the four common rows both
models score 1.0, so the paired gain is zero. It retained the baseline for the
comparison without declaring it production-ready, wrote a reproducible analysis,
and did not start new training or deployment.
