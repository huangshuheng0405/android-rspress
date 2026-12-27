# Basic Commands

## Initial configuration

After installing Git, set your identity first; commits will carry this information:

```bash
git config --global user.name "Your Name"
git config --global user.email "your@email.com"
```

Global configuration lives in `~/.gitconfig`; use `git config --list` to view everything.

## Creating repositories

```bash
git init          # initialize a repository in the current directory, creating the .git folder
git clone <url>   # download a complete remote repository locally
```

## Status and diffs

```bash
git status              # which files changed, which are staged
git diff                # working directory vs staging area (changes not yet added)
git diff --staged       # staging area vs last commit (changes already added)
```

## Committing

```bash
git add <file>          # stage a specific file
git add .               # stage all changes in the current directory
git commit -m "message"    # commit the staging area as a snapshot
git commit -am "message"   # skip add and commit tracked file changes directly (no new files)
```

Write commit messages that explain **why** you changed something, not just **what**:

```bash
git commit -m "fix: keyboard covers the input on the login page on iOS"
```

## Viewing history

```bash
git log                 # full history
git log --oneline       # one commit per line
git log --oneline --graph --all   # history with branch graph
git show <commit>       # show the exact changes of a commit
```

## Ignoring files

Create `.gitignore` in the project root; listed files will not be tracked by Git:

```text
node_modules/
dist/
.env
*.log
```

For files that were already committed, adding them to `.gitignore` alone is not enough; remove them from the index first:

```bash
git rm --cached <file>
```

## Summary

The four most common daily steps: `status` to check → `add` to stage → `commit` to commit → `push` to push.
