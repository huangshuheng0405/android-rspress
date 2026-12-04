# 远程仓库

远程仓库是团队共享的副本，本地和它之间靠 `fetch` / `pull` / `push` 同步。

## 管理远程地址

```bash
git remote -v                         # 查看已配置的远程仓库
git remote add origin <url>           # 添加一个名为 origin 的远程
git remote remove origin              # 移除
```

`origin` 只是远程仓库的默认别名，叫什么都行，习惯上第一个远程都叫 `origin`。

## 抓取与拉取

```bash
git fetch            # 只下载远程的新提交，不动本地分支
git pull             # = git fetch + git merge，下载并合并到当前分支
```

区别很重要：

- `fetch` 安全，下载后可以先看远程改了什么再决定要不要合并。
- `pull` 一步到位，但可能直接触发合并甚至冲突。

查看 `fetch` 下来的内容：

```bash
git log --oneline HEAD..origin/main   # 本地比远程少了哪些提交
```

## 推送

```bash
git push                    # 推送当前分支到已跟踪的远程分支
git push -u origin main     # 首次推送并建立跟踪关系
```

`-u`（`--set-upstream`）把本地分支和远程分支绑定，之后直接 `git push` 就行。

## 跟踪分支

克隆仓库后，本地 `main` 会自动跟踪 `origin/main`：

```bash
git branch -vv          # 查看每个本地分支跟踪的远程分支
git status              # 会提示 ahead / behind 多少个提交
```

## 常见场景

| 场景                       | 命令                              |
| -------------------------- | --------------------------------- |
| 第一次拉取项目             | `git clone <url>`                 |
| 本地分支推上去新建远程分支 | `git push -u origin <branch>`     |
| 远程删了分支，本地同步删除 | `git fetch -p`                    |
| 只想看远程有啥新东西       | `git fetch`                       |

## 注意

- 推之前先 `git pull`，能减少被拒绝（non-fast-forward）的情况。
- 不要对已经推送的公共分支使用 `git push --force`，会覆盖别人的提交。
