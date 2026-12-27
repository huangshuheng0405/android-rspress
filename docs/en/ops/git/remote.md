# Remote Repositories

A remote repository is the team-shared copy; local and remote stay in sync via `fetch` / `pull` / `push`.

## Managing remotes

```bash
git remote -v                         # list configured remotes
git remote add origin <url>           # add a remote named origin
git remote remove origin              # remove it
```

`origin` is just the default alias for a remote; any name works, but by convention the first remote is called `origin`.

## Fetch and pull

```bash
git fetch            # only download new remote commits, leaving local branches untouched
git pull             # = git fetch + git merge: download and merge into the current branch
```

The difference matters:

- `fetch` is safe: after downloading you can inspect what changed remotely before deciding whether to merge.
- `pull` does it all at once, but may immediately trigger a merge or even conflicts.

Inspect what was fetched:

```bash
git log --oneline HEAD..origin/main   # commits the remote has that local does not
```

## Push

```bash
git push                    # push the current branch to its tracked remote branch
git push -u origin main     # first push and set up tracking
```

`-u` (`--set-upstream`) binds the local branch to the remote branch; afterwards plain `git push` is enough.

## Tracking branches

After cloning a repository, local `main` automatically tracks `origin/main`:

```bash
git branch -vv          # see which remote branch each local branch tracks
git status              # shows how many commits ahead / behind
```

## Common scenarios

| Scenario                                   | Command                         |
| ------------------------------------------ | ------------------------------- |
| First time pulling a project               | `git clone <url>`               |
| Push a local branch to create a remote one | `git push -u origin <branch>`   |
| Remote deleted a branch; delete it locally too | `git fetch -p`              |
| Just want to see what's new remotely       | `git fetch`                     |

## Notes

- Run `git pull` before pushing to reduce rejections (non-fast-forward).
- Do not use `git push --force` on shared branches that have already been pushed; it overwrites others' commits.
