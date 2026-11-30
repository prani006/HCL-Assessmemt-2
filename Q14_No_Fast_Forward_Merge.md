# Question 14 – Create a Merge Commit

## Topic
Merging parallel work with `--no-ff`.

## Answer
```bash
git switch main
git merge --no-ff feature/reports -m "Merge feature/reports into main"
git log --oneline --graph --all
```

## Explanation
`--no-ff` creates a separate merge commit, keeping the merge visible in the project history.
