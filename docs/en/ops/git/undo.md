# Undo & Reset

First figure out **which step** you want to undo; the command differs completely at each stage.

## Discard changes in the working directory

If you have not run `add` yet and want to restore a file to its last committed state:

```bash
git restore <file>          # discard working directory changes
git restore .               # discard all working directory changes
```

> This is not easily recoverable; make sure you really do not need the file before running it.

## Unstage

If you already ran `add` but want to remove the file from the staging area (keeping the changes themselves):

```bash
git restore --staged <file>
```

## Amend the last commit

Forgot a file, or wrote a wrong commit message:

```bash
git add <forgotten-file>
git commit --amend -m "new commit message"
```

`amend` **replaces** the previous commit; do not use it on commits that have already been pushed (unless you are sure nobody has pulled them).

## reset: move the branch pointer

`reset` moves the current branch back to a commit. The three modes differ in **whether the staging area and working directory change too**:

| Command             | History | Staging area       | Working directory   |
| ------------------- | ------- | ------------------ | ------------------- |
| `git reset --soft`  | moved back | changes kept    | changes kept        |
| `git reset --mixed` | moved back | cleared (default) | changes kept      |
| `git reset --hard`  | moved back | cleared          | **changes discarded** |

```bash
git reset --soft HEAD~1     # undo the last commit, keep changes staged
git reset --hard HEAD~1     # undo the commit and discard all changes (dangerous)
```

`--hard` really deletes working directory content; confirm before running it.

## revert: create an inverse commit

When a commit has already been pushed and others may have pulled it, use `revert`. It does not delete history; it adds a new "cancelling" commit:

```bash
git revert <commit>     # create an inverse commit
```

| Scenario                                  | Recommended command |
| ----------------------------------------- | ------------------- |
| Local, unpushed, want to rewrite history  | `reset`             |
| Already pushed, need a safe undo          | `revert`            |
| Just want to discard working changes      | `restore`           |

## reflog: the safety net

If you realize you deleted the wrong thing after `reset --hard`, you can still recover from the operation log:

```bash
git reflog                  # view HEAD movement history
git reset --hard <hash>     # go back to a commit in the reflog
```

`reflog` records local operation history and keeps recent steps; use it first thing after a mistake.
