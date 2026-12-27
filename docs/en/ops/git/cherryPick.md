# cherry-pick

`git cherry-pick`: "pick" one (or several) specific commits and apply them to the current branch.

Think of it as: you do not want to merge a whole branch, just copy the changes of one commit onto the current branch.

## Basic usage

```bash
git cherry-pick <commit-hash>
```

For example:

```bash
git checkout main
git cherry-pick a1b2c3
```

This applies the changes from commit `a1b2c3` onto `main` and creates a new commit on `main`. **The content is the same, but the commit hash changes.**

## Common forms

```bash
# Pick a single commit
git cherry-pick a1b2c3d

# Pick multiple commits
git cherry-pick a1b2c3d e4f5g6h

# Pick a range: after A up to and including B
git cherry-pick A..B

# Apply changes only, without auto-committing
git cherry-pick -n a1b2c3d
```

## Typical scenario

For example:

- A bug was fixed on the `dev` branch in commit `abc123`.
- You only want that fix on `main`, not everything in `dev`.
- On `main`, simply run:

  ```bash
  git cherry-pick abc123
  ```

  ## Conflicts

  If a conflict occurs during cherry-pick:

  ```bash
  git status
  # resolve conflicts manually
  git add <conflicted-file>
  git cherry-pick --continue
  ```

  To abandon it:

  ```bash
  git cherry-pick --abort
  ```
