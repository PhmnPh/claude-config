# Agent skills

Personal skills for Claude Code and Codex.

For development and ML work, start with the Russian
[workflow and prompt templates](codex/WORKFLOW.md). It includes a starting prompt
that asks the agent to choose the engineering steps, plus routes for features,
bugs, and ML experiments.

The Codex collection includes selected Matt Pocock skills and an explicit-only
Humanizer RU, plus a reproducible ML experiment protocol. See
[sources and local adaptations](codex/SOURCES.md) before updating vendored skills.

## Layout

```text
claude/
├── agents/
└── skills/

codex/
└── skills/
```

Both trees carry the same skill set. Put Claude-specific frontmatter and Agent
tool instructions under `claude/`. Put Codex-compatible frontmatter and workflow
adaptations under `codex/`. Record intentional differences in `codex/SOURCES.md`;
updating one host's instructions does not automatically update the other host's
collection, so change both when a skill changes.

## Install for Claude Code

Link each Claude skill into `~/.claude/skills` and each agent into
`~/.claude/agents`.

```bash
mkdir -p ~/.claude/skills ~/.claude/agents
for directory in "$PWD"/claude/skills/*/; do
  ln -sfn "$directory" ~/.claude/skills/"$(basename "$directory")"
done
for file in "$PWD"/claude/agents/*.md; do
  ln -sfn "$file" ~/.claude/agents/"$(basename "$file")"
done
```

## Install for Codex

Link each Codex skill into `~/.codex/skills`, the user skill directory used by
this setup. Run these commands from this repository. Existing installations
are moved to a timestamped backup before linking.

```bash
mkdir -p ~/.codex/skills
skill_backup="$HOME/.codex/skill-backups/$(date +%Y%m%d-%H%M%S)-$$"
mkdir -p "$skill_backup"
for directory in "$PWD"/codex/skills/*/; do
  skill_target="$HOME/.codex/skills/$(basename "$directory")"
  if [ -e "$skill_target" ] || [ -L "$skill_target" ]; then
    mv "$skill_target" "$skill_backup/"
  fi
  ln -s "${directory%/}" "$skill_target"
done
```

If the original `humanizer-ru@ilyautov-plugins` plugin is installed, disable it
in Codex when using the standalone copy. Invoke the standalone editor with
`$humanizer-ru`; ordinary Russian answers do not activate it.

Restart or open a new task after changing installed skills.
