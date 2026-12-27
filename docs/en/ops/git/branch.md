# Branching

A branch is essentially just a **pointer to a commit**. Creating a branch costs almost nothing, so Git encourages "one feature, one branch".

## Viewing and switching

```bash
git branch              # list local branches; * marks the current one
git branch -a           # list remote branches too
git switch main         # switch to main
git switch -c feature   # create and switch to a new feature branch
```

> The old `git checkout main` still works, but `switch` is the newer command dedicated to switching branches, with clearer semantics.

## Merging

Merge `feature` into `main`:

```bash
git switch main
git merge feature
```

Two possible outcomes:

- **Fast-forward**: `main` has no new commits, so the pointer simply moves forward to `feature`, with no new merge commit.
- **Three-way merge**: both `main` and `feature` have new commits, so Git creates a merge commit connecting the two histories.

## Resolving conflicts

When two people edit the same line, Git cannot automatically decide which one to keep, so a conflict occurs. `git status` lists conflicted files; open them to see markers:

```text
<<<<<<< HEAD
content on the current branch (main)
=======
content from the branch being merged (feature)
>>>>>>> feature
```

Steps to resolve:

1. Edit the file manually, delete the `<<<<<<<`, `=======`, `>>>>>>>` markers, and keep the final content you want.
2. `git add <file>` tells Git the conflict is resolved.
3. `git commit` completes the merge.

To abandon the merge and return to the pre-merge state:

```bash
git merge --abort
```

## Deleting branches

```bash
git branch -d feature   # delete a merged branch
git branch -D feature   # force-delete even if unmerged (loses commits; use with care)
```

## Common misconceptions

- Deleting a branch only deletes the pointer; the commits remain and can be recovered with `git reflog`.
- Run `git pull` to get the latest `main` before merging; this reduces conflicts.
