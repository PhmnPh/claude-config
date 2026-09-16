# Pin the Git review scope

Use the base supplied by the user or recorded before implementation. Resolve it to a commit SHA. If neither is available, inspect the branch and propose a base; ask only when the intended scope remains ambiguous. Do not silently use HEAD as the base after implementation has already made commits.

Select and record one scope:

- **Working tree**, for work in progress or pre-commit review: `git diff <base-sha> --` includes tracked committed, staged, and unstaged changes relative to that base. Also enumerate `git ls-files --others --exclude-standard` and read the relevant untracked files. Show the exact in-scope file list; exclude unrelated pre-existing work only when its ownership is established. Do not stage files just to review them.
- **Committed changes**, when explicitly requested or reviewing a completed branch: resolve `git merge-base <fixed-point> HEAD`, then review `git diff <merge-base-sha> HEAD --`. Report any working-tree changes excluded from this scope.

Also record the applicable commit list with `git log <base-sha>..HEAD --oneline`. For committed mode, use the resolved merge-base SHA. Record `git status --short` and HEAD so the review has an identifiable snapshot.

An invalid base fails before delegation. If the tracked diff is empty, check relevant untracked files before concluding there is nothing to review. If tracked and untracked scope are both empty, report that fact instead of claiming a review passed. If files or HEAD change during review, identify and review the new changes before treating the result as current.
