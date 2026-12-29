---
name: recall
description: "Rebuild where a project stands from its records and past chats, or log the decisions made in this one."
argument-hint: "[topic] | log"
disable-model-invocation: true
---

# Recall

Two modes:

- **Brief** (default): rebuild where the work stands and what to do next. Read only.
- **`log`**: record the decisions made in this conversation.

## Brief

1. **Fix the scope.** Use the named topic, the current project, and the last 14 days unless told otherwise. State the scope in one line. If the topic could mean several projects, ask which.
2. **Read the project's records first**, where they exist: `decisions.tsv`, research `spec.md` and `journal.jsonl`, experiment protocols and reports, README, and recent git history, branches, and uncommitted changes.
3. **Check outside records** for tickets, PRs, and tracked runs those files name. If the `ml-dev` plugin is installed, its `platform-access` skill covers Jira and MLflow. Only read. If a source is unavailable, say so.
4. **Fill gaps from past chats** in this project only. Search for the topic, then read just the matching parts. Never read another project's chats without being asked.
   - Claude Code: `~/.claude/projects/<slug>/*.jsonl`, where `<slug>` is the project path with every character that is not a letter or digit turned into `-`.
   - Codex: `~/.codex/sessions/YYYY/MM/DD/rollout-*.jsonl`, keeping files whose first line has `payload.cwd` equal to the project path.
   - If the project folder was moved, its older chats sit under the old path. Say so and ask before reading them.
5. **Check claims against the current state.** A chat saying something was done is not proof. Confirm with the file, commit, run, or ticket.

Write the brief in this order and keep it to one screen:

- **Where it stands.** At most five bullets, starting with the goal.
- **Threads.** One line each with a status: done, in progress, reverted, failed, or not started. Include the evidence.
- **What did not work.** What was tried and why it was dropped, so it is not repeated.
- **Open decisions.** What is waiting on the user.
- **Next step.** The single most useful one.

Say what you could not confirm. If important decisions are missing from the log, list them and offer to add them.

## Log

Append to `decisions.tsv` in the project root, creating it with this header if needed. Columns are separated by tabs:

```text
ts	phase	decision	why	evidence	result
```

- One row per real decision: an approach chosen or dropped, a changed metric or split, a reverted attempt, a blocker. Skip routine steps.
- `ts` is an ISO 8601 timestamp. `evidence` is a pointer such as a commit, `file:line`, run ID, or ticket. `result` is the outcome, `inconclusive`, or `open`.
- Keep each cell on one line, in plain words. No secrets or personal data.
- Append only. A wrong decision gets a new row that replaces it.
- Do not copy experiment runs already in `journal.jsonl`. Log the conclusion and point to the run.

Show the rows you added. Leave the file uncommitted unless asked; tell the user once if git does not ignore it.
