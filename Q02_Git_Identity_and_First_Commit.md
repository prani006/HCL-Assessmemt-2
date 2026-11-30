# Question 2 – Configure Git Identity and Make the First Commit

## Topic
Git user configuration, staging, and committing.

## Answer
```bash
git config --global user.name "Arjun Kumar"
git config --global user.email "arjun@example.com"
git add index.html style.css
git commit -m "Add initial landing page"
```

## Explanation
`--global` applies the name and email to all repositories for this computer user. Both files are staged and committed together.
