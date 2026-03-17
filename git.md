# Git

## Install

```bash
# macOS (comes with Xcode CLI tools)
xcode-select --install
# or
brew install git

# Linux
sudo apt install git
```

## First-time config

```bash
git config --global user.name "Your Name"
git config --global user.email "your@email.com"
git config --global init.defaultBranch main
git config --global pull.rebase true          # rebase on pull instead of merge
git config --global push.autoSetupRemote true # auto set upstream on first push
```

## Day-to-day commands

```bash
# Status and diff
git status
git diff                    # unstaged changes
git diff --staged           # staged changes
git log --oneline -20       # last 20 commits, compact

# Stage and commit
git add file.txt            # stage specific file
git add -p                  # stage interactively (hunk by hunk)
git commit -m "message"
git commit --amend          # fix last commit (message or files)

# Branches
git branch                  # list local branches
git branch -a               # list all (including remote)
git switch feature          # switch branch
git switch -c feature       # create and switch
git branch -d feature       # delete branch (safe)
git branch -D feature       # delete branch (force)

# Pull and push
git pull                    # fetch + rebase (with config above)
git push
git push -u origin feature  # first push of a new branch

# Merge and rebase
git merge feature           # merge feature into current branch
git rebase main             # rebase current branch onto main

# Stash
git stash                   # save changes for later
git stash pop               # restore stashed changes
git stash list              # list stashes

# Undo
git restore file.txt        # discard unstaged changes
git restore --staged file   # unstage
git reset HEAD~1            # undo last commit, keep changes
git reset --hard HEAD~1     # undo last commit, discard changes
```

## Useful aliases

Add to `~/.gitconfig`:

```ini
[alias]
  s = status
  co = checkout
  sw = switch
  br = branch
  lg = log --oneline --graph --all -20
  last = log -1 --stat
  undo = reset HEAD~1
  amend = commit --amend --no-edit
```

## GitHub CLI shortcuts

```bash
gh repo clone owner/repo
gh pr create
gh pr list
gh pr checkout 123
gh pr merge 123
gh issue list
gh issue create
gh repo view --web         # open repo in browser
```

## Tips

- Write commit messages as imperative: "Add feature" not "Added feature"
- Use `git add -p` to review every change before committing
- `git log --all --oneline --graph` is the best way to visualize branches
- If lost, `git reflog` shows everything you've done (you can recover almost anything)
