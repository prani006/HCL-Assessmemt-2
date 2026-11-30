# Question 17 – Rebase a Feature Branch onto Latest main

## Topic
Rebasing and fast-forward merging.

## Answer
```bash
git switch feature/profile
git rebase main
git log --oneline --graph
git switch main
git merge --ff-only feature/profile
git log --oneline --graph
```

## Explanation
Rebase replays feature commits on top of the latest `main`. The fast-forward merge moves `main` forward without creating a merge commit. The final order is C1, C2, C3, C4, followed by the rebased P1 and P2.
