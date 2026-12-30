---
title: Overview
description: Seata 学习笔记，先从分布式事务的问题和 TC/TM/RM 三个角色开始。
overview: true
---

# Seata

Seata 是一款开源的分布式事务解决方案，用于解决微服务架构下跨服务、跨数据库的数据一致性问题。

它把一次跨服务的业务调用纳入同一个**全局事务**：由 TC（事务协调者）、TM（事务管理器）、RM（资源管理器）协作，任何一步失败，已经执行成功的分支事务都会被补偿撤销。

默认的 **AT 模式**对业务代码侵入很小，核心用法就是在入口方法上加一个 `@GlobalTransactional`。

## 笔记目录

- [快速开始](./quickStart.md)：启动 Seata Server、建 `undo_log` 表、引入依赖、配置并写出第一个全局事务
