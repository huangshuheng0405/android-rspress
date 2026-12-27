# 介绍

## Gateway 是什么

Spring Cloud Gateway是微服务架构中的**API网关**，位于所有外部请求与内部微服务之间，承担**统一入口**的职责

本身**不处理业务逻辑**，只做三件事：

| 职责         | 说明                                                   |
| ------------ | ------------------------------------------------------ |
| **路由转发** | 根据路径、方法、请求头等条件，把请求转发到对应的微服务 |
| **负载均衡** | 通过`lb://服务名`从注册中心获取实例列表并分发请求      |
| **统一治理** | 鉴权、限流、跨域、日志、路径重写等集中在网关层处理     |

## WebFlux

Gateway基于 **Spring WebFlux**（响应式、非阻塞）构建，与 Spring MVC（`spring-boot-starter-web`）**互斥**

原则：

- Gateway应该是一个**独立的Maven模块**，不和微服务混在同一个模块
- Gateway的模块的依赖中**不应出现**`spring-boot-starter-web`
- 业务微服务（Spring MVC）和 Gateway（WebFlux）是**两个独立进程**，互不影响

如果项目混入了MVC依赖，通常是其他组件传递引入的，会出现如下报错

```
Spring MVC found on classpath, which is incompatible with Spring Cloud Gateway.
```

## 核心模型

一条路由（Route）由三部分组成：

| 组成       | 作用                              | 关键字段                             |
| ---------- | --------------------------------- | ------------------------------------ |
| id         | 路由唯一标识                      | 自定义，如`user-service`             |
| uri        | 目标地址                          | `lb://服务名`表示走注册中心负载均衡  |
| predicates | 断言：满足条件才匹配这条路由      | `Path`、`Method`、`Header`等         |
| filters    | 过滤器：转发前后对请求/响应做加工 | `StripPrefix`、`AddRequestHeader` 等 |
