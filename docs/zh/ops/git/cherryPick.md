# cherry-pick

`git cherry-pick`：把指定的某一次（或几次）提交“摘”过来，应用到当前分支上

可以理解为，你不想合并整个分支，只是想把某个提交的改动复制到当前分支

## 基本用法

```bash
git cherry-pick <commit-hash>
```

例如

```bash
git checkout main
git cherry-pick a1b2c3
```

这会把`a1b2c3`这次提交的改动应用到`main`上，并在`main`上生成一个新的提交。**提交内容一样，但是commit hash会变**

## 常用形式

```bash
# 摘一个提交
git cherry-pick a1b2c3d

# 摘多个提交
git cherry-pick a1b2c3d e4f5g6h

# 摘一个范围：从 A 之后到 B，包含 B
git cherry-pick A..B

# 只应用改动，不自动提交
git cherry-pick -n a1b2c3d
```

## 典型场景

比如

- `dev`分支上修复了一个bug，提交时`abc123`

- 你只想把这个bug修复到`main`，不想合并`dev`的全部内容

- 就可以在`main`上：

  ```bash
  git cherry-pick abc123
  ```

  ## 冲突

  如果 cherry-pick 时冲突：

  ```bash
  git status
  # 手动解决冲突
  git add <冲突文件>
  git cherry-pick --continue
  ```

  想放弃：

  ```bash
  git cherry-pick --abort
  ```