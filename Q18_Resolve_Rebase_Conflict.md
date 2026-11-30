# Question 18 – Resolve a Conflict During Rebase

## Topic
Resolving a rebase conflict, continuing, or aborting.

## Final C line
```c
#define DISCOUNT_RATE 15
```

## Continue the rebase
```bash
git add pricing.c
git rebase --continue
```

## Cancel the rebase if needed
```bash
git rebase --abort
```

## Explanation
Stage the corrected file and continue replaying commits. Use `git rebase --abort` to return to the state before the rebase began.
