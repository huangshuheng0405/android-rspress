# Introduce

## What is Nacos

Nacos (Dynamic Naming and Configuration Service) is a platform that combines **service discovery and configuration management**.

In the Spring Cloud Alibaba ecosystem, Nacos serves as both:

| Role              | Starter                                        | Purpose                                                           |
| :---------------- | :--------------------------------------------- | :---------------------------------------------------------------- |
| **Registry**      | `spring-cloud-starter-alibaba-nacos-discovery` | Foundation for service registration and discovery, health checks, and load balancing |
| **Config Center** | `spring-cloud-starter-alibaba-nacos-config`    | Centralized configuration management, dynamic refresh, and version rollback |

> Nacos 3.x also adds an **AI Management Center** (MCP Server, Agent, Prompt, etc.)

# Ports

| Port     | Purpose                 | Used by                                                          |
| :------- | :---------------------- | :--------------------------------------------------------------- |
| **8080** | **Console**             | Browser access to the admin panel                                |
| **8848** | **Main HTTP API port**  | Microservice clients (login, some OpenAPI calls)                 |
| **9848** | **gRPC port**           | Microservice clients (long-lived connections for service discovery, config listening, etc.) |
