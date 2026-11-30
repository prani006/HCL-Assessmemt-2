# Question 16 – Cancel a Merge

## Topic
Listing conflicted files and aborting a merge.

## Answer
```bash
git diff --name-only --diff-filter=U
git merge --abort
git status
```

## Explanation
The first command lists unmerged files. `git merge --abort` cancels the merge and attempts to restore the pre-merge state. Check the final status to verify the working directory is clean.
