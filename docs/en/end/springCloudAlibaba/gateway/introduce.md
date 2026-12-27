# Introduction

## What is Gateway

Spring Cloud Gateway is the **API gateway** in a microservice architecture. It sits between all external requests and internal microservices, taking on the role of the **single entry point**.

It **does not handle business logic** itself; it only does three things:

| Responsibility         | Description                                                                                  |
| ---------------------- | -------------------------------------------------------------------------------------------- |
| **Routing & Forwarding** | Forwards requests to the corresponding microservice based on conditions such as path, method, and headers |
| **Load Balancing**       | Obtains the instance list from the registry via `lb://service-name` and distributes requests |
| **Unified Governance**   | Authentication, rate limiting, CORS, logging, path rewriting, etc. are handled centrally at the gateway layer |

## WebFlux

Gateway is built on **Spring WebFlux** (reactive, non-blocking) and is **mutually exclusive** with Spring MVC (`spring-boot-starter-web`).

Principles:

- Gateway should be an **independent Maven module**, not mixed into the same module as your microservices
- `spring-boot-starter-web` **must not appear** in the dependencies of the Gateway module
- Business microservices (Spring MVC) and Gateway (WebFlux) are **two separate processes** and do not affect each other

If MVC dependencies end up on the classpath, they are usually pulled in transitively by other components, and you will see an error like this:

```
Spring MVC found on classpath, which is incompatible with Spring Cloud Gateway.
```

## Core Model

A route (Route) consists of the following parts:

| Part       | Purpose                                                                    | Key Fields                              |
| ---------- | -------------------------------------------------------------------------- | --------------------------------------- |
| id         | Unique identifier of the route                                             | User-defined, e.g. `user-service`       |
| uri        | Target address                                                             | `lb://service-name` goes through registry load balancing |
| predicates | Assertions: the route matches only when the conditions are met             | `Path`, `Method`, `Header`, etc.        |
| filters    | Filters: process the request/response before and after forwarding          | `StripPrefix`, `AddRequestHeader`, etc. |
