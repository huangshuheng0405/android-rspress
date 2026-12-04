# 基础命令

## 首次配置

装好 Git 后先设置身份，提交记录里会带上这些信息：

```bash
git config --global user.name "你的名字"
git config --global user.email "你的邮箱"
```

全局配置存在 `~/.gitconfig`，用 `git config --list` 查看全部配置。

## 创建仓库

```bash
git init          # 在当前目录初始化一个仓库，生成 .git 文件夹
git clone <url>   # 把远程仓库完整下载到本地
```

## 查看状态与差异

```bash
git status              # 哪些文件改动了、哪些已暂存
git diff                # 工作区 vs 暂存区（还没 add 的改动）
git diff --staged       # 暂存区 vs 上次提交（已经 add 的改动）
```

## 提交

```bash
git add <file>          # 暂存指定文件
git add .               # 暂存当前目录所有改动
git commit -m "说明"    # 把暂存区内容提交为一个快照
git commit -am "说明"   # 跳过 add，直接提交已跟踪文件的改动（不含新文件）
```

提交信息尽量写清"为什么改"，而不是"改了什么"：

```bash
git commit -m "fix: 修复登录页在 iOS 下键盘遮挡输入框的问题"
```

## 查看历史

```bash
git log                 # 完整历史
git log --oneline       # 一行一个提交
git log --oneline --graph --all   # 带分支图形的历史
git show <commit>       # 查看某次提交的具体改动
```

## 忽略文件

在项目根目录建 `.gitignore`，写进去的文件不会被 Git 跟踪：

```text
node_modules/
dist/
.env
*.log
```

已经提交过的文件，只加进 `.gitignore` 不会生效，需要先从索引里移除：

```bash
git rm --cached <file>
```

## 小结

日常最常用的就四步：`status` 看状态 → `add` 暂存 → `commit` 提交 → `push` 推送。
