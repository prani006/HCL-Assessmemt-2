# Question 6 – Sync Changes After a Rejected Push

## Topic
Fetch, inspect remote commits, merge, and push.

## Answer
```bash
git fetch origin
git log main..origin/main --oneline
git merge origin/main
git push origin main
```

## Explanation
- Fetch downloads remote updates without merging.
- The log command shows commits on `origin/main` that are not on local `main`.
- Merge combines the remote changes with local work.
- Push uploads the combined result.
