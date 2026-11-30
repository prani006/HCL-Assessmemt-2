# Question 8 – Stop Tracking an Already Committed File

## Topic
Removing a file from Git tracking while keeping the local copy.

## Answer
```bash
git rm --cached config.env
git commit -m "Stop tracking config.env"
git push origin main
```

## Explanation
`git rm --cached` removes the file from Git's index but keeps it on the computer. `.gitignore` alone does not untrack a file that Git already tracks.

## Security action
Immediately change or revoke the exposed database password and update the application's secret configuration. Removing the file in a later commit does not erase the password from earlier Git history.
