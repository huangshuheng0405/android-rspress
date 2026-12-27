# stash

`git stash` temporarily saves **uncommitted changes** in the working directory and staging area, returning the working directory to a clean state, and can restore them later. It fits scenarios like "I'm halfway through something and need to switch branches / pull code / fix an urgent bug".

## Common commands

```bash
# Save current changes (by default only tracked file changes are saved)
git stash

# With a message (recommended)
git stash push -m "wip: login page styles"

# Include untracked files
git stash push -u -m "wip: save new files too"

# Include untracked and .gitignore-ignored files (use with care)
git stash push -a -m "wip: include ignored"

# Save only specific files
git stash push -m "wip: some files" -- src/a.js src/b.js

# List stashes
git stash list
# stash@{0}: On main: wip: login page styles
# stash@{1}: On dev: ...

# Show change stats of a stash
git stash show

# Show the actual diff
git stash show -p stash@{0}

# Restore and drop the stash (most common)
git stash pop

# Restore but keep the stash
git stash apply

# Restore and try to preserve the original staging state
git stash apply --index
git stash pop --index

# Drop a stash
git stash drop stash@{0}

# Clear all stashes (dangerous)
git stash clear
```

## Typical workflow

```bash
# Working on something, suddenly need to switch branches
git stash push -u -m "wip: current work"

git switch main
# handle the urgent issue
git switch feature/xxx

# restore
git stash pop
```

## Notes

1. Untracked files are not saved by default

   Newly created files that have not been `git add`ed require `git stash push -u`.

2. `pop` = `apply` + `drop`

   `pop` deletes the stash after a successful restore. On conflict the stash is usually not deleted; resolve the conflict and then run `git stash drop` manually.

3. Staging state is not restored by default

   To keep which files were staged, use `--index`:

   ```bash
   git stash pop --index
   ```

4. stash is a local stack; it is never pushed to remote
