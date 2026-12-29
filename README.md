# Agent skills

Personal skills for Claude Code and Codex. All of them run only when invoked by
name; neither agent starts them on its own.

| Skill | Claude Code | Codex |
|---|---|---|
| Name the real problem behind a vague one | `/reframe` | `$reframe` |
| Turn a task into a deeper, testable request | `/sharpen` | `$sharpen` |
| Understand a codebase | `/teach` | `$teach` |
| Understand math and ML | `/teach-math` | `$teach-math` |
| See where a project stands, log decisions | `/recall` | `$recall` |
| Bounded research with cited notes | `/research` | `$research` |
| Reproducible ML model comparison | `/ml-experiment` | `$ml-experiment` |
| Editing Russian text | `/humanizer-ru` | `$humanizer-ru` |

Prompt templates in Russian: [workflow](codex/WORKFLOW.md). Origins and local
changes: [sources](codex/SOURCES.md).

## Layout

`claude/skills/` and `codex/skills/` hold separate copies of the same skills.
Change both when a skill changes. The manual-only setting differs by host:

- Claude Code: `disable-model-invocation: true` in `SKILL.md` frontmatter.
- Codex: `policy.allow_implicit_invocation: false` in `agents/openai.yaml`.

## Install

Run from this repository. Each agent reads its own skills directory, which holds
links to the folders here.

```bash
mkdir -p ~/.claude/skills ~/.codex/skills
for host in claude codex; do
  for directory in "$PWD/$host"/skills/*/; do
    [ -L "${directory%/}" ] && continue
    ln -sfn "${directory%/}" ~/."$host"/skills/"$(basename "$directory")"
  done
done
```

If a skill of the same name already exists as a real directory, move it away
first. Open a new session after changing installed skills.
