---
name: implement
description: "Implement a piece of work based on a spec or set of tickets."
---

Implement the work described by the user in the spec or tickets.

Before editing, record the starting commit SHA with `git rev-parse HEAD` and inspect the working tree. Keep unrelated existing changes outside this task.

Use $tdd where possible, at pre-agreed seams. Load a referenced skill by reading its SKILL.md if this host has no Skill tool.

Run typechecking regularly, single test files regularly, and the full test suite once at the end.

Once done, use $code-review in working-tree mode against the recorded starting SHA. Include the task's committed, staged, unstaged, and relevant untracked files. Pass the spec or the agreed acceptance criteria from the conversation.

Address accepted findings and rerun the affected checks. Commit only when the user's request authorizes a commit, including prior authorization in this session. A commit must contain only this task's files. Report the checks, review scope, and any unresolved findings.
