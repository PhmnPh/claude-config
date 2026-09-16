# Sources and local adaptations

## Personal skills

`thermo-nuclear-code-quality-review` is retained unchanged for explicitly requested
strict audits. `no-comments` and `comment-sicko` now provide evidence-based,
optional comment cleanup; they preserve useful explanations and live directives.
`unslop` applies to every assistant-authored chat response by the user's explicit
preference, including progress updates and final answers. It also supports
requested prose editing; chat cleanup does not authorize changing other artifacts.
`technical-writing` keeps a short entrypoint and loads its detailed guide only
for substantial writing tasks. The five original Claude skills (`comment-sicko`,
`no-comments`, `technical-writing`, `thermo-nuclear-code-quality-review`,
`unslop`) keep their Claude-specific wording; the Codex rewrites of those five
are not ported back.

## Claude copies of the Codex-only skills

Synced on 2026-09-16. Every other skill under `codex/skills/` has a copy under
`claude/skills/` built from the Codex text with these changes:

- `agents/openai.yaml` is dropped. Where it set
  `policy.allow_implicit_invocation: false`, the Claude copy sets
  `disable-model-invocation: true` in `SKILL.md` frontmatter. `handoff` also
  carries the upstream `argument-hint`.
- `$skill-name` references become `call the Skill tool with "skill-name"`.
  References to the user-invoked `setup-matt-pocock-skills` become "tell the
  user to run `/setup-matt-pocock-skills`". Clauses about hosts without a Skill
  tool are removed.
- `setup-matt-pocock-skills` edits `CLAUDE.md` instead of `AGENTS.md`.
- `humanizer-ru` is invoked as `/humanizer-ru`.

The skill bodies are otherwise identical, so a change to one copy should be
mirrored in the other.

The new personal `ml-experiment` skill captures the baseline, split, leakage,
budget, reproducibility, and decision rules for ML comparisons. It distinguishes
protocol preparation, authorized execution, and analysis of existing runs.

## Matt Pocock

Source: [mattpocock/skills](https://github.com/mattpocock/skills/tree/959a8e9f1edc3adbe2f7e3054bb6fbefa6696260).

Snapshot: `959a8e9f1edc3adbe2f7e3054bb6fbefa6696260`, checked on 2026-09-16.
Each copied skill includes the upstream MIT license. Supporting references,
templates, and scripts are included with their skill.

Release audit on 2026-09-16: this snapshot matches upstream `main` and is 44 commits
after [v1.2.3](https://github.com/mattpocock/skills/releases/tag/v1.2.3), whose commit
is `6acc160e4e0cd062dbbbd7a1b26ae92855edf07e` (released 2026-08-06).
All upstream files for the 17 selected skills are present; differences are the
local adaptations described below. The release's portable subagent instructions
and HITL credential warning were retained. Its diagnostic redaction rule had
been lost during the local rewrite and was restored during this audit. The
release's `wizard` changes do not apply because that skill is not selected.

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

- `implement` records the starting commit, preserves unrelated changes, and
  continues through relevant checks and fixes within the authorized scope.
- `code-review` includes relevant untracked files in working-tree review. It
  accepts local specs or conversational criteria, sizes review effort to the
  change, and loads Git-scope and design references when needed.
- `tdd` preserves failing-test-before-fix behavior. The agent chooses routine
  test boundaries and asks only when intended behavior or a material design
  choice is unresolved. `grilling` uses the same division of responsibility.
- `diagnosing-bugs` supports local reproduction, remote artifacts, and measured
  performance investigations. Missing remote access limits confirmation without
  preventing an evidence-based diagnosis.
- `research` handles small lookups directly and delegates bounded independent
  work only when useful and permitted. Workers do not redelegate recursively.
- Architecture exploration and design-it-twice comparisons follow the same
  delegation limits; small decisions do not require a team of agents.
- `to-spec` and `to-tickets` use proportionate documentation and existing tracker
  conventions. Missing triage labels do not create a setup loop. Publication
  still follows the user's authorization.
- `setup-matt-pocock-skills` fills missing conventions rather than requiring a new
  setup for existing documented repositories. Domain documents are read according
  to the task, not before every edit.
- `prototype` chooses UI, interactive logic, or a data/feasibility artifact to
  answer the question. Numerical checks are allowed. Branches, commits, and
  production promotion are not automatic.
- `wayfinder` retains a decision map but can resolve multiple unblocked decisions
  in one session. It remains planning-only unless execution was requested.
- `grill-me` and `grill-with-docs` read their dependent skills directly when the
  host has no Skill tool. Design vocabulary follows project terminology rather
  than requiring the user to adopt new names for familiar concepts.

Some upstream supporting instructions still use `/skill-name` or refer to a Skill
tool. In Codex, read the named installed `SKILL.md` and its relevant resources;
use `$skill-name` in prompts. Do not invoke tools absent from the host.

These adaptations follow the [OpenAI article on skill and prompt design](https://developers.openai.com/blog/rethinking-skills-and-prompts-for-gpt-6-astra):
narrow descriptions, conditional references, proportional procedures, and clear
completion boundaries. They preserve task scope and real authorization limits.
They are portable workflow choices, not a claim of measured performance across
models. The [scenario check report](evals/astra-workflow-checks.md) records the
bounded validation performed for this revision.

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
Comment cleanup is available on demand; commit and PR operations do not mandate it.
