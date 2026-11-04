# Branching

- `main` is the last reviewed build. It passes the full test suite and changes only through a pull request.
- One branch per batch: `claude/<batch>`, cut from an up-to-date `main`.
- One commit per prompt section; push after each so the remote always matches.
- The agent opens a PR into `main` at the end and stops. It never merges or pushes to `main`.
- The human reviews, then merges. Delete the branch on merge.
- Stack on an unmerged branch only when the human says so; name the base in the PR.
- Before opening the PR, if `main` has moved, merge it into the branch and rerun the tests.
- Tag milestones (`v0.N`) only when the human calls a build one.
