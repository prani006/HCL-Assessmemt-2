# Question 19 – Merge or Rebase on a Shared Branch?

## Topic
Choosing a safe integration strategy for a shared branch.

## Decision
**Use merge, not rebase.**

The feature branch is already pushed and used by multiple teammates. Rebasing would rewrite its commit history and could make teammates' local histories diverge. Merging preserves the existing shared commits.

## Answer
```bash
git fetch origin
git merge origin/main
git push origin feature/api
```

## Explanation
This brings the latest remote `main` into `feature/api` without rewriting the shared branch history. Resolve any conflicts before pushing.
