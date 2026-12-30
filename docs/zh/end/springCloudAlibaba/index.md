---
title: Overview
description: Spring Cloud Alibaba 学习笔记概览：Nacos、OpenFeign、Sentinel、Gateway、Seata 的定位与学习路线。
overview: true
---

# Spring Cloud Alibaba

Spring Cloud Alibaba 是阿里巴巴开源的微服务解决方案，基于 Spring Cloud 标准，把微服务开发中常用的服务注册与发现、配置管理、流量治理等能力整合在一起，是构建分布式微服务系统的一站式方案。

## 解决什么问题

单体应用拆成多个微服务后，会多出一批新的问题：

- 服务实例的地址和端口是动态变化的，调用方如何找到对方？——**注册中心**
- 配置分散在各个服务里，如何集中管理并动态刷新？——**配置中心**
- 某个服务变慢或挂掉，如何避免故障扩散、拖垮整个系统？——**限流、熔断、降级**
- 外部请求如何统一进入、统一鉴权和限流？——**API 网关**
- 服务之间如何更简单地发起远程调用？——**声明式调用**
- 一次业务跨多个服务、多个数据库，如何保证数据一致？——**分布式事务**

## 本系列包含的内容

| 组件 | 定位 | 说明 |
| --- | --- | --- |
| [Nacos](./nacos/index.md) | 注册中心 + 配置中心 | 服务注册与发现、健康检查、集中配置与动态刷新 |
| [OpenFeign](./openFeign/index.md) | 声明式服务调用 | 用接口 + 注解发起 HTTP 调用，内置负载均衡、超时与日志支持 |
| [Sentinel](./sentinel/index.md) | 流量治理 | 限流、熔断、降级、热点参数保护 |
| [Gateway](./gateway/index.md) | API 网关 | 基于 Spring WebFlux 的统一入口，负责路由转发、断言与过滤器 |
| [Seata](./seata/index.md) | 分布式事务 | 把跨服务调用纳入全局事务，失败时自动补偿回滚 |

> OpenFeign 和 Gateway 属于 Spring Cloud 官方组件，在 Spring Cloud Alibaba 体系中经常与 Nacos、Sentinel 搭配使用，所以这里放在一起整理。

## 学习路线

1. **Nacos**：先把服务注册到注册中心，再了解配置中心
2. **OpenFeign**：让服务之间的调用更方便
3. **Sentinel**：给服务加上限流、熔断、降级
4. **Gateway**：把所有外部请求收口到统一网关
5. **Seata**：给跨服务的业务加上全局事务
