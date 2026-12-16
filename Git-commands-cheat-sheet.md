These are the Git commands I practised during my internship, grouped by task.

## Setup

| Command | What it does |
| --- | --- |
| `git config --global user.name "Name"` | Set the author name for every commit |
| `git config --global user.email "mail"` | Set the author email |
| `git init` | Turn the current folder into a repository |
| `git clone <url>` | Copy a remote repository and its whole history |

## Everyday work

| Command | What it does |
| --- | --- |
| `git status` | Show untracked, modified and staged files |
| `git add <file>` | Move a change into the staging area |
| `git diff` / `git diff --cached` | Working tree vs. staging area / staging area vs. last commit |
| `git commit -m "message"` | Record the staged snapshot |
| `git log --oneline --graph --all` | Show the history as a graph |

## Branches and remotes

| Command | What it does |
| --- | --- |
| `git switch -c <branch>` | Create a branch and move to it |
| `git merge <branch>` | Join another branch into the current one |
| `git pull` / `git push` | Download / upload commits |
| `git remote add upstream <url>` | Track the original repository of a fork |

## Undo

```bash
git restore <file>          # throw away unstaged changes
git reset HEAD <file>       # unstage a file
git stash / git stash pop   # put work aside and bring it back
```
