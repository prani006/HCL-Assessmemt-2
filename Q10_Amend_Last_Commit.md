# Question 10 – Amend the Latest Commit

## Topic
Adding a missed file and correcting the previous commit message.

## Answer
```bash
git add login.css
git commit --amend -m "Add login page"
git log --oneline
```

## Explanation
`git commit --amend` updates the latest commit instead of creating a new one. This is suitable because the commit has not been pushed. Avoid amending commits already shared on a team branch because it rewrites published history.
