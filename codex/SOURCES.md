# Sources and local adaptations

## Personal skills

The existing `comment-sicko`, `no-comments`, `technical-writing`,
`thermo-nuclear-code-quality-review`, and `unslop` skills are retained unchanged.
The Claude skill tree is unchanged by this addition.

## Matt Pocock

Source: [mattpocock/skills](https://github.com/mattpocock/skills/tree/959a8e9f1edc3adbe2f7e3054bb6fbefa6696260).

Snapshot: `959a8e9f1edc3adbe2f7e3054bb6fbefa6696260`, checked on 2026-09-16.
Each copied skill includes the upstream MIT license. Supporting references,
templates, and scripts are included with their skill.

The selected directories are:

- `code-review`
- `codebase-design`
- `diagnosing-bugs`
- `domain-modeling`
- `grill-me`
- `grill-with-docs`
- `grilling`
- `handoff`
- `implement`
- `improve-codebase-architecture`
- `prototype`
- `research`
- `setup-matt-pocock-skills`
- `tdd`
- `to-spec`
- `to-tickets`
- `wayfinder`

Codex UI metadata comes from the previously installed local copies. Manual entry
points retain `policy.allow_implicit_invocation: false` in `agents/openai.yaml`.
The Claude-specific `disable-model-invocation` frontmatter field and the
`handoff` argument hint are omitted in this Codex copy; the invocation policy
remains explicit-only for those skills.

Local workflow adaptations:

- `implement` records the starting commit and working-tree state, reviews the
  complete task before committing, and respects the user's commit authorization.
- `code-review` supports working-tree review, including relevant untracked files,
  and accepts a local spec or agreed conversational criteria without requiring
  an issue-tracker configuration. Committed-branch review remains available.
- The short wrappers `grill-me` and `grill-with-docs` load their dependent skill
  instructions directly when the host has no Skill tool.
- `to-spec` and `to-tickets` accept explicit local destinations and optional
  triage vocabulary. The selected set does not include `triage`, so setup omits
  that vocabulary. Missing labels must not cause a setup loop or new tracker
  labels to be created implicitly.

Some upstream instructions still use `/skill-name` or refer to a Skill tool.
In Codex, load the named installed `SKILL.md` and its relevant resources; use
`$skill-name` in user prompts. Tool names in upstream prose do not create tools
that are absent from the host.

`wayfinder` is retained for separate evaluation. It is not a required stage in
the workflow guide. No blanket changes were made to TDD, research delegation,
or the project setup procedure. The guide supplies task-specific constraints
where needed, including research budgets and local-only planning.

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

The separate Claude `code-simplifier` plugin is not part of this skill set.
The existing `no-comments` and `comment-sicko` behavior is preserved.
