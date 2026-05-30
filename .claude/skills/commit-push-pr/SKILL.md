---
name: commit-push-pr
description: Stage changes, write a conventional commit message, push to origin, and open a GitHub pull request. Use when ready to submit work for review or merge. Requires git and the gh CLI.
disable-model-invocation: true
---

Given the current state of the repo, do the following. If $ARGUMENTS is provided, use it as additional context for the commit message or PR description.

1. Run `git status` and `git diff --stat` to understand what changed.
2. Stage all relevant changes: `git add -A` (or selectively if the user specifies a subset).
3. Write a **conventional commit message** based on the diff:
   - Format: `<type>(<scope>): <short summary>`
   - Types: `feat`, `fix`, `refactor`, `chore`, `docs`, `test`, `style`, `perf`
   - Keep the subject line under 72 characters
   - Add a body paragraph if the change is non-trivial — explain *why*, not just *what*
4. Commit: `git commit -m "<message>"`
5. Push to origin: `git push origin <current-branch>` (use `--set-upstream` if the branch is new)
6. Open a PR with the gh CLI:
   - `gh pr create --fill` (uses commit title/body automatically)
   - If gh needs more info, supply `--title` and `--body` explicitly
7. Print the resulting PR URL so the user can open it directly.

If the working directory is not a git repo yet, stop and tell the user to run `git init && git remote add origin <url>` first.
