# Question 13 – Perform a Fast-Forward Merge

## Topic
Fast-forward merging without a merge commit.

## Answer
```bash
git switch main
git merge --ff-only feature/search
git log --oneline --graph
```

## Explanation
`--ff-only` permits the merge only when `main` can move forward directly. It prevents Git from creating a merge commit.
