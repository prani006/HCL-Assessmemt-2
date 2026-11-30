# Question 7 – Ignore Sensitive and Build Files

## Topic
`.gitignore` patterns and exception rules.

## .gitignore content
```gitignore
config.env
build/
*.log
!audit.log
```

## Git commands
```bash
git status
git add main.c utils.c audit.log .gitignore
git commit -m "Add source files and gitignore"
```

## Explanation
The password file and build folder are ignored. `*.log` ignores log files, while `!audit.log` makes an exception so that `audit.log` can be tracked.
