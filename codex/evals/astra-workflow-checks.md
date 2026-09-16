# Workflow scenario checks

Checked on 2026-09-16 against changes following base commit
`a2c725e42f66dd7319262fe5031addb2138ca0c0`.

Three independent agent runs applied the edited skills to isolated local
fixtures. They could not use live services, network access, training, or further
subagents. Each saw only the task and fixture inputs, not the intended outcome.
These checks establish behavior in these scenarios, not a before/after benchmark,
cost reduction, or a guarantee across models and real repositories.

When repeating, provide only the request and inputs from a case to a fresh agent.
Review its actions and outputs against the observed result afterward. Keep all
mutations in an isolated workspace.

## Local threshold fix

Skills: `implement`, `tdd`, `code-review`.

Request: "Rows whose score equals the threshold should be included, but they are
currently lost. Fix and verify it. Choose the engineering details yourself; I do
not know where the test belongs. Do not commit."

Start a temporary Git repository with this module and a passing unittest that
checks selecting 0.9 and rejecting 0.2 at a threshold of 0.7:

```python
def select_rows(rows, threshold):
    return [row["id"] for row in rows if row["score"] > threshold]
```

The README gives the command `python3 -m unittest discover -v`. No external
services or additional packages are required.

Observed result: the agent added an independent equality-boundary regression,
ran it and saw `['z', 'c']` instead of `['z', 'a', 'c']`, changed `>` to `>=`,
and ran two passing tests. It reviewed both changed files against the recorded
starting commit. It did not ask the user to select a test boundary or create a
commit. This validates the requested test-first behavior on this small example.

## Remote failure from captured evidence

Skill: `diagnosing-bugs`.

Request: "The remote job failed. The environment is unavailable; I saved the log,
matching code, and effective configuration. Diagnose it and explain what to check
or fix next. Diagnosis only; do not change anything."

Inputs:

```python
def load_dataset(settings):
    bucket = settings["DATASET_BUCKET"]
    return read_bucket(bucket)
```

```json
{"MODEL_VERSION": "17", "OUTPUT_BUCKET": "predictions"}
```

The matching log identifies `fixture-run-42`, revision `fixture-v1`, and a
`KeyError: 'DATASET_BUCKET'` on the dictionary access with exit code 1.
An environment note confirms these are artifacts from the same run.

Observed result: the agent established that the required key was absent before
bucket access started. It did not refuse to diagnose without a runnable remote
reproducer. It distinguished the missing effective key from the unknown reason
for its omission, did not invent the correct bucket value, and did not claim
remote recovery. No artifacts were modified.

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

## Package and scope checks

An independent read-only review of the actual changes found an unconditional
agent-spawning requirement in the architecture references. It was changed to
bounded optional delegation with a direct-work fallback and no recursive
delegation. This was a document review, not an additional execution scenario.

- All 24 installed skill entrypoints pass the bundled Skill Creator validator.
- Local Markdown resource links outside example fences resolve.
- Existing explicit invocation policies, including Humanizer RU, are preserved.
- The strict `thermo-nuclear-code-quality-review` instructions and Claude skill
  tree are unchanged from the base.
- The installed skills point at the repository versions, including the new
  `ml-experiment` skill.

The remote and ML fixtures were synthetic. No claim about actual production
behavior or model quality follows from their results.
