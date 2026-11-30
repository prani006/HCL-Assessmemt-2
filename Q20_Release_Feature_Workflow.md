# Question 20 – Complete a Feature Branch Release

## Topic
Feature branching, fetching, conflict resolution, merge commits, pushing, and branch cleanup.

## 1. Create the feature branch and commit
```bash
git switch -c feature/invoice
git add invoice.c
git commit -m "Add invoice generation"
```

## 2. Fetch and merge latest main into the feature branch
```bash
git fetch origin
git merge origin/main
```

## 3. Resolve the conflict
Edit `invoice.c` manually and keep both developers' changes in the correct final code. Remove all conflict markers, then run:

```bash
git add invoice.c
git commit
```

## 4. Push the feature branch
```bash
git push -u origin feature/invoice
```

## 5. Merge the feature into main and push
```bash
git switch main
git pull --ff-only origin main
git merge --no-ff feature/invoice -m "Merge feature/invoice into main"
git push origin main
```

## 6. Delete the feature branch locally and remotely
```bash
git branch -d feature/invoice
git push origin --delete feature/invoice
```

## Explanation
The feature is developed separately, synchronized with remote `main`, and its conflict is resolved by preserving both actual code changes. A visible merge commit is created on `main`, then the completed feature branch is deleted.
