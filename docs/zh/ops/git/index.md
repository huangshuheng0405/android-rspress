---
title: Git
description: Git 学习笔记，从工作区、暂存区的心智模型，到分支、撤销和远程协作的常用命令。
overview: true
---

# Git

Git 记录的是文件的**快照**，不是差异。每次 `commit` 都相当于给当前整个项目拍一张照片，之后可以随时回到任意一张。

## 三个区域

理解 Git 先把这三个地方分清楚：

```text
工作区 (Working Directory)   你正在编辑的文件
        │  git add
        ▼
暂存区 (Staging Area)        下次提交要包含的改动
        │  git commit
        ▼
本地仓库 (Local Repository)  已提交的历史快照
        │  git push
        ▼
远程仓库 (Remote)            GitHub / Gitee 等
```

- **工作区**：目录里能直接看到的文件。
- **暂存区**：一个"待提交清单"，`git add` 把改动放进来。
- **本地仓库**：`.git` 目录，存放所有历史。
- **远程仓库**：团队共享的副本。

## 一次提交流程

```bash
git status            # 看改了哪些文件
git add .             # 把改动放进暂存区
git commit -m "说明"  # 生成一个快照
git push              # 同步到远程
```

## 笔记目录

| 页面              | 内容                                             |
| ----------------- | ------------------------------------------------ |
| [基础命令](/ops/git/basic)   | 配置、初始化、`status` / `add` / `commit` / `log` |
| [分支](/ops/git/branch)      | 创建、切换、合并分支，解决冲突                   |
| [撤销与回退](/ops/git/undo)  | 撤销修改、取消暂存、`reset` 与 `revert`          |
| [远程仓库](/ops/git/remote)  | `clone` / `fetch` / `pull` / `push`              |
