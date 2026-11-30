# Question 3 – Commit Only Selected Files

## Topic
Selective staging and checking Git status.

## Answer
```bash
git add attendance.py report.py
git commit -m "Add attendance report"
git status
```

## Explanation
Only `attendance.py` and `report.py` are staged. `notes.txt` remains modified and unstaged.
