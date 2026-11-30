# Question 9 – Set Up SSH Authentication for GitHub

## Topic
Generating an SSH key, starting the agent, and changing a remote URL.

## Answer
```bash
ssh-keygen -t ed25519 -C "rahul@example.com"
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
cat ~/.ssh/id_ed25519.pub
ssh -T git@github.com
git remote set-url origin git@github.com:rahul/payroll.git
git remote -v
```

## Explanation
Press Enter to use the default key location. Copy the public key output into GitHub under **Settings → SSH and GPG keys → New SSH key**. Then test the connection.

**Security:** Keep `id_ed25519` private. Only share/add `id_ed25519.pub` to GitHub.
