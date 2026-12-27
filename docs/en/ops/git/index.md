---
title: Git
description: Git study notes, from the mental model of working directory and staging area to common commands for branching, undoing and remote collaboration.
overview: true
---

# Git

Git records **snapshots** of files, not diffs. Every `commit` is like taking a photo of the entire project, and you can go back to any photo at any time.

## The three areas

To understand Git, first distinguish these three places:

```text
Working Directory        the files you are editing
        │  git add
        ▼
Staging Area             changes to include in the next commit
        │  git commit
        ▼
Local Repository         committed historical snapshots
        │  git push
        ▼
Remote                   GitHub / Gitee, etc.
```

- **Working directory**: the files you can directly see in the folder.
- **Staging area**: a "to-be-committed list"; `git add` puts changes into it.
- **Local repository**: the `.git` directory, storing all history.
- **Remote repository**: the copy shared by the team.

## A commit workflow

```bash
git status            # see which files changed
git add .             # put changes into the staging area
git commit -m "message"  # create a snapshot
git push              # sync to remote
```

## Notes

| Page                       | Content                                                    |
| -------------------------- | ---------------------------------------------------------- |
| [Basic Commands](/ops/git/basic) | Configuration, init, `status` / `add` / `commit` / `log` |
| [Branching](/ops/git/branch)   | Create, switch, merge branches; resolve conflicts          |
| [Undo & Reset](/ops/git/undo)  | Discard changes, unstage, `reset` vs `revert`              |
| [Remote Repositories](/ops/git/remote) | `clone` / `fetch` / `pull` / `push`                |
