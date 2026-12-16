# stash

`git stash` 用来临时保存当前工作区和暂存区中**未提交的修改**，让工作区回到干净状态，之后可以再恢复。适合“改到一半要切分支/拉代码/修紧急 bug”的场景

## 常用命令

```bash
# 保存当前修改（默认只保存已跟踪文件的修改）
git stash

# 带说明，推荐
git stash push -m "wip: 登录页样式"

# 连未跟踪文件一起保存
git stash push -u -m "wip: 新文件也保存"

# 连未跟踪和 .gitignore 忽略的文件也保存（慎用）
git stash push -a -m "wip: 包含 ignored"

# 只保存指定文件
git stash push -m "wip: 部分文件" -- src/a.js src/b.js

# 查看 stash 列表
git stash list
# stash@{0}: On main: wip: 登录页样式
# stash@{1}: On dev: ...

# 查看某个 stash 的改动统计
git stash show

# 查看具体 diff
git stash show -p stash@{0}

# 恢复并删除该 stash（最常用）
git stash pop

# 恢复但保留 stash
git stash apply

# 恢复并尽量保留原来的暂存区状态
git stash apply --index
git stash pop --index

# 删除某个 stash
git stash drop stash@{0}

# 清空所有 stash（危险）
git stash clear
```

## 典型流程

```bash
# 正在开发 突然要切分支
git stash push -u -m "wip: 当前开发"

git switch main
# 处理紧急问题
git switch feature/xxx

# 恢复
git stash pop
```

## 注意点

1. 默认不保存未跟踪文件

​	新建但没`git add`的文件，需要`git stash push -u`

 2. `pop`=`apply`+`drop`

    `pop`恢复成功后删除`stash`；如果冲突，stash通常不会删除，解决冲突后手动`git stash drop`

 3. 默认不恢复暂存区状态

    想保留原来哪些文件已暂存，用`--index`:

    ```bash
    git stash pop --index
    ```

 4. stash是本地栈，不会push到远程

