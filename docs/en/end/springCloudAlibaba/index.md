---
title: Overview
description: Overview of Spring Cloud Alibaba study notes: what Nacos, OpenFeign, Sentinel, Gateway, and Seata do, plus a learning path.
overview: true
---

# Spring Cloud Alibaba

Spring Cloud Alibaba is Alibaba's open-source microservice solution. Built on the Spring Cloud standard, it brings together the capabilities commonly needed in microservice development — service registration and discovery, configuration management, traffic governance, and more — into an all-in-one solution for building distributed microservice systems.

## What Problems It Solves

Once a monolith is split into multiple microservices, a new set of problems appears:

- The IP and port of service instances change dynamically — how do callers find each other? — **Registry**
- Configuration is scattered across services — how do you manage it centrally and refresh it dynamically? — **Config Center**
- When one service slows down or fails, how do you stop the failure from spreading and taking down the whole system? — **Rate limiting, circuit breaking, fallback**
- How do external requests enter through a single entry point with unified authentication and rate limiting? — **API Gateway**
- How do services make remote calls more easily? — **Declarative calls**
- How do you keep data consistent when one business action spans multiple services and databases? — **Distributed transactions**

## What This Series Covers

| Component | Role | Description |
| --- | --- | --- |
| [Nacos](./nacos/index.md) | Registry + Config Center | Service registration and discovery, health checks, centralized configuration, and dynamic refresh |
| [OpenFeign](./openFeign/index.md) | Declarative service calls | Makes HTTP calls via interfaces and annotations, with built-in load balancing, timeout, and logging support |
| [Sentinel](./sentinel/index.md) | Traffic governance | Rate limiting, circuit breaking, fallback, and hot-parameter protection |
| [Gateway](./gateway/index.md) | API Gateway | A unified entry point built on Spring WebFlux, handling routing, predicates, and filters |
| [Seata](./seata/index.md) | Distributed transactions | Wraps cross-service calls in a global transaction and compensates automatically on failure |

> OpenFeign and Gateway are official Spring Cloud components. They are often used together with Nacos and Sentinel in the Spring Cloud Alibaba stack, so they are organized together here.

## Learning Path

1. **Nacos**: register services with the registry first, then learn about the config center
2. **OpenFeign**: make service-to-service calls easier
3. **Sentinel**: add rate limiting, circuit breaking, and fallback to services
4. **Gateway**: route all external requests through a single gateway
5. **Seata**: add global transactions to business actions that span services
