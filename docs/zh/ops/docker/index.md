---
title: Docker
description: Docker 容器基础：核心概念、安装、镜像与容器的常用命令。
overview: true
---

# Docker

Docker 把应用和它依赖的环境（运行时、系统库、配置）打包成一个**镜像**，在任何装了 Docker 的机器上都能原样跑起来——终结"我本地能跑啊"。

## 核心概念

| 概念                    | 类比               | 说明                                     |
| ----------------------- | ------------------ | ---------------------------------------- |
| 镜像 Image              | npm 包 / 安装包    | 只读模板：代码 + 运行时 + 依赖           |
| 容器 Container          | 跑起来的进程       | 镜像的运行实例，进程和文件系统互相隔离   |
| 仓库 Registry           | npm registry       | 存镜像的地方；官方是 Docker Hub，国内要用镜像加速 |
| Dockerfile              | package.json + 构建脚本 | 描述怎么构建镜像的文本文件         |

三者关系：`Dockerfile` 构建出 `Image`，`Image` 运行成 `Container`，`Image` 可以推到 `Registry` 共享。

## 镜像分层

Dockerfile 里每一条指令（`RUN`、`COPY`…）生成一层，层可以缓存、可以复用：

- 改一行代码，只重建这一层及之后的层，之前的直接用缓存。
- 多个镜像共享相同的基础层，省磁盘。

所以 Dockerfile 的指令顺序有讲究：**不常变动的放前面**（装依赖），常变动的放后面（拷代码）。

## 笔记目录

| 页面                  | 内容                           |
| --------------------- | ------------------------------ |
| [安装](./install.md)  | Windows / Linux、镜像加速      |
| [镜像](./image.md)    | pull / build / tag / push、Dockerfile |
| [容器](./container.md) | run / exec / logs、端口映射、数据卷 |
