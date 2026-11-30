# Question 5 – Publish a Local Project to GitHub

## Topic
Adding a remote, pushing, and setting upstream.

## Answer
```bash
git remote add origin git@github.com:karthik/library-app.git
git push -u origin main
git remote -v
```

## Explanation
`origin` is the remote name. `-u` sets `origin/main` as the upstream, allowing later push and pull commands without extra arguments.
