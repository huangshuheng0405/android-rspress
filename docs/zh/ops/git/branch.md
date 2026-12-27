# 分支

分支本质上只是一个**指向某个提交的指针**。新建分支几乎零成本，所以 Git 鼓励"一个功能一个分支"。

## 查看与切换

```bash
git branch              # 列出本地分支，带 * 的是当前分支
git branch -a           # 连远程分支一起列出
git switch main         # 切换到 main 分支
git switch -c feature   # 新建 feature 分支并切过去
```

> 老写法 `git checkout main` 也能用，`switch` 是专门管切换分支的新命令，语义更清楚。

## 合并

把 `feature` 合并进 `main`：

```bash
git switch main
git merge feature
```

两种结果：

- **Fast-forward**：`main` 没有新提交，直接把指针往前移到 `feature`，不产生新的合并提交。
- **三方合并**：`main` 和 `feature` 都有新提交，Git 会生成一个合并提交把两条历史连起来。

## 解决冲突

两个人改了同一行，合并时 Git 无法自动决定保留哪一个，就会冲突。`git status` 会列出冲突文件，打开后能看到标记：

```text
<<<<<<< HEAD
当前分支（main）的内容
=======
被合并分支（feature）的内容
>>>>>>> feature
```

处理步骤：

1. 手动编辑文件，删掉 `<<<<<<<`、`=======`、`>>>>>>>` 这些标记，留下最终想要的内容。
2. `git add <file>` 告诉 Git 已解决。
3. `git commit` 完成这次合并。

想放弃这次合并，回到合并前：

```bash
git merge --abort
```

## 删除分支

```bash
git branch -d feature   # 已合并的分支可以删
git branch -D feature   # 未合并也想强删（会丢提交，慎用）
```

## 常见误区

- 删除分支只是删指针，提交本身还在，用 `git reflog` 还能找回。
- 合并前先 `git pull` 拉取最新 `main`，能减少冲突。
