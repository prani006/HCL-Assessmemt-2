# Question 15 – Resolve a Merge Conflict

## Topic
Identifying conflicted files, editing conflict markers, and completing a merge.

## Start and inspect
```bash
git merge feature/footer
git status
git diff --name-only --diff-filter=U
```

## Final HTML line
```html
<title>TechSoft Student Portal</title>
```

## Complete the merge
```bash
git add index.html
git commit -m "Merge feature/footer into main"
git status
```

## Explanation
Remove `<<<<<<<`, `=======`, and `>>>>>>>` markers. Keep only the agreed title, stage the resolved file, and commit the merge.
