# Sources and local adaptations

All skills are manual-only on both hosts. The Claude and Codex copies differ only
in invocation syntax and in how that policy is declared; see the README.

## ML experiment

Personal skill. It captures the baseline, split, leakage, budget,
reproducibility, and decision rules for ML comparisons, and separates protocol
preparation, authorized execution, and analysis of existing runs. See the
[scenario check](evals/astra-workflow-checks.md).

## Research

Source: [mattpocock/skills](https://github.com/mattpocock/skills/tree/959a8e9f1edc3adbe2f7e3054bb6fbefa6696260),
snapshot `959a8e9f1edc3adbe2f7e3054bb6fbefa6696260`, checked on 2026-09-16. The
upstream MIT license is included.

Local adaptation: small lookups are handled directly, and bounded independent
work is delegated only when useful and permitted. Workers do not redelegate.

## pstack

Source: [backnotprop/pstack](https://github.com/backnotprop/pstack), a mirror of
`cursor/plugins/pstack`, commit `d15665c4fc8429eb8d2a365e9f669aad5217ec65`, checked on 2026-12-29. The
upstream MIT license is included with each skill.

- `reframe`: adds the cheapest check that would confirm or rule out the diagnosis.
- `sharpen`: returns the prompt without starting the task.
- `teach`: covers codebases and folds in upstream `how` and `why`.
- `teach-math`: new, built on the teaching rules in `teach`.
- `recall`: merges upstream `recall` with the decision log from
  `show-me-your-work`; reads ML research records and runs without subagents.
- `ml-experiment` takes its check on alternative explanations for a metric from
  `principle-explain-the-number`.

## Humanizer RU

Source: [ilyautov/humanizer-ru](https://github.com/ilyautov/humanizer-ru/tree/7fed91f99700a937b82e0c32094872ba8a5843da).

Snapshot: version `3.25.0`, commit
`7fed91f99700a937b82e0c32094872ba8a5843da`.
The skill resources, scanner, pinned Python requirements, and MIT license are
included. Optional scanner dependencies are `razdel` and `pymorphy3`; install
them in a virtual environment if the scanner is needed.

Local adaptations:

- `agents/openai.yaml` sets `allow_implicit_invocation: false`.
- The description and body restrict use to an explicit skill request.
- The automatic silent self-draft editing mode is removed. A request to edit one
  text does not activate editing of subsequent answers.

Use `$humanizer-ru` for this standalone copy. Disable the original
`humanizer-ru@ilyautov-plugins` plugin when installing this copy so that its
automatic version is not loaded alongside it. Keep that local plugin setting
in the local Codex configuration; do not commit account configuration.

## External project skills

The guide references `ml-dev:train-model`, `ml-dev:platform-access`,
`ml-dev:batch-predict`, and `ml-dev:airflow-dag` only for projects that use that
platform. They are separately installed project integrations and are not
vendored here. The generic ML workflow works without them.
