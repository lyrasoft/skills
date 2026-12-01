---
agent: ''
---

Commit all pending changes in the current git worktree, then merge the worktree commit into the working branch.

1. In the worktree, commit any uncommitted changes first so nothing is left behind.
2. Determine the working branch the worktree should merge into (the branch checked out in the main checkout). Ask the user only if it cannot be determined.
3. Make sure the working branch has no uncommitted changes that could conflict with the merge.
4. Before merging, ask whether the user wants to provide a custom commit message. If they do, append it after the commit message generated from the diff.
5. Merge the worktree branch into the working branch (`git merge <worktree-branch>`), then create a commit.
6. Write the commit message yourself from the actual diff: use a concise imperative subject line, and add a short body only when the changes need explanation. Do not ask the user for the message.
7. If the merge conflicts, resolve it directly when the resolution is clear; otherwise stop and report the conflicting files.
8. Keep the worktree and its branch so work can continue. Do not delete them unless the user asks.

Success criteria: the working branch gains exactly one new commit containing all worktree changes, the worktree has no uncommitted changes, and the final commit message accurately describes the change.
