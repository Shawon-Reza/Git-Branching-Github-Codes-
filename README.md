## Git Branch Commands Cheatsheet

Quick reference for working with **branches** in Git.

### Listing Branches

| Command                        | Description                              |
|--------------------------------|------------------------------------------|
| `git branch`                   | List all local branches (current branch marked with *) |
| `git branch -a`                | List all branches (local + remote)       |
| `git branch -r`                | List remote branches only                |

### Creating Branches

| Command                              | Description                                      |
|--------------------------------------|--------------------------------------------------|
| `git branch <branch-name>`           | Create a new branch (but stay on current branch) |
| `git checkout -b <branch-name>`      | Create a new branch **and** switch to it         |
| `git switch -c <branch-name>`        | Modern alternative: create & switch (Git ≥ 2.23) |

### Switching Branches

| Command                        | Description                              |
|--------------------------------|------------------------------------------|
| `git checkout <branch-name>`   | Switch to an existing branch             |
| `git switch <branch-name>`     | Modern alternative to checkout (Git ≥ 2.23) |

### Deleting Branches

| Command                              | Description                                                                 |
|--------------------------------------|-----------------------------------------------------------------------------|
| `git branch -d <branch-name>`        | Delete a branch safely (only if fully merged)                               |
| `git branch -D <branch-name>`        | Force delete a branch (even if not merged — dangerous!)                     |
| `git push origin --delete <branch-name>` | Delete a remote branch (older syntax: `git push origin :<branch-name>`) |

### Renaming Branches

| Command                                    | Description                              |
|--------------------------------------------|------------------------------------------|
| `git branch -m <new-name>`                 | Rename the **current** branch            |
| `git branch -m <old-name> <new-name>`      | Rename a specific branch                 |

### Pushing & Setting Upstream

| Command                                      | Description                                                                 |
|----------------------------------------------|-----------------------------------------------------------------------------|
| `git push -u origin <branch-name>`           | Push branch to remote **and** set upstream tracking (recommended first push) |
| `git push origin <branch-name>`              | Push branch to remote (after upstream is set)                               |

### Bonus: Common Related Commands

- `git merge <branch-name>` → Merge specified branch into current branch
- `git merge --abort`       → Abort a merge in progress if things go wrong

**Tips**:
- Use descriptive branch names: `feature/login-page`, `bugfix/header-alignment`, `hotfix/payment-error`
- Always work on feature/bugfix branches — never directly on `main`/`master`
- After finishing work: merge → delete branch → push changes

Happy branching! 🚀
