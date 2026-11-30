# Question 12 – Rename and Delete Branches

## Topic
Renaming a local branch and deleting local/remote branches.

## Answer
```bash
git branch -m featur/login feature/login
git branch -d feature/signup
git push origin --delete feature/signup
```

## Explanation
The first command renames the local branch. `git branch -d` safely deletes it only if fully merged. The final command deletes the remote branch.
