# 介绍

## Nacos是什么

Nacos（Dynamic Naming and Configuration Service），是一个集**服务发现与配置管理**于一体的平台。

在Spring Cloud Alibaba体系中，Nacos同时充当：

| 角色         | 对应 starter                                   | 作用                                     |
| :----------- | :--------------------------------------------- | :--------------------------------------- |
| **注册中心** | `spring-cloud-starter-alibaba-nacos-discovery` | 服务注册与发现、健康检查、负载均衡的基础 |
| **配置中心** | `spring-cloud-starter-alibaba-nacos-config`    | 集中管理配置、动态刷新、版本回滚         |

> Nacos 3.x 还新增了 **AI 管理中心**（MCP Server、Agent、Prompt 等）

# 端口

| 端口     | 用途                  | 谁在用                                         |
| :------- | :-------------------- | :--------------------------------------------- |
| **8080** | **控制台（Console）** | 浏览器访问管理后台                             |
| **8848** | **HTTP API 主端口**   | 微服务客户端（登录、部分 OpenAPI 调用）        |
| **9848** | **gRPC 端口**         | 微服务客户端（服务发现、配置监听等长连接通信） |

