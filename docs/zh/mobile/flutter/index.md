---
title: Flutter
description: Flutter 入门笔记，从环境搭建到 Widget 基础，结合 Vue / Compose 的知识做类比。
overview: true
---

# Flutter

Google 的跨平台 UI 框架：一套 Dart 代码编译成 Android / iOS / Web / 桌面应用。UI 由框架自己绘制（Skia / Impeller），不走 WebView，各端观感一致。

## 一句话理解

Flutter = **Dart 语言** + **声明式 Widget UI** + **自带渲染引擎**

## 和你熟悉的技术栈类比

| 你的知识             | Flutter 对应物                            |
| -------------------- | ----------------------------------------- |
| Vue 组件             | Widget（一切都是 Widget，样式也是）       |
| 响应式数据驱动更新   | 声明式 UI，`setState` 触发重建            |
| CSS flexbox          | `Column` / `Row` / `Stack` 等布局 Widget  |
| Element Plus 组件    | Material 3 / Cupertino 两套内置组件库     |
| H5 热更新            | 热重载（Hot Reload），秒级生效            |

## 笔记目录

| 页面                        | 内容                                         |
| --------------------------- | -------------------------------------------- |
| [环境搭建](./setup.md)      | SDK 安装、国内镜像、`flutter doctor`、跑起来 |
| [Widget 基础](./widget.md)  | 两种 Widget、布局、常用组件                  |

## TODO

- 状态管理（`setState` → Provider / Riverpod）
- 路由与导航
- 网络请求（http / dio）
- Flutter 与 Vue / Compose 思维对照的深入篇
