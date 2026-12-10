---
name: git-commit
description: Create Git commits when the user asks to commit changes, splitting selected changes into logical commits.
---

# Git commits

Follow repository instructions and commit conventions when they differ from these defaults. Inspect the branch, staged and unstaged changes, and untracked files before deciding what to include.

Summarize the changes briefly and ask the user to choose between committing all current changes and committing only changes related to the current task. If that choice was already made explicitly, honor it without asking again. Ask when the relationship to the task is unclear.

Group the selected changes into coherent commits by purpose. Use partial staging where practical to separate distinct changes within a file. A single commit is appropriate when the selected changes form one logical unit. Inspect existing staging rather than assuming it belongs to the task, and preserve unrelated staged changes when committing only task-related work. If the scope or grouping cannot be determined safely, ask the user; otherwise, create the commits after the scope choice without another approval.

Write concise, specific, natural commit messages in the form `label: description`, using an appropriate lowercase label such as `fix`, `feature`, `chore`, `refactor`, `docs`, `test`, `perf`, or `build`. Include only the commit text: no AI attribution or AI co-author lines.

Follow repository branch rules. Commit locally; push only when the user requests it. Report the resulting commits and any selected changes that could not be committed.
