# Registry

After microservices are split up, the **IP and port of service instances are dynamic** (scaling up or down, restarts, and migrations all change them). Callers cannot hard-code addresses in code.

A registry takes care of three things:

| Responsibility        | Description                                                                                       |
| :-------------------- | :------------------------------------------------------------------------------------------------ |
| **Service Registration** | A service registers its own address with the registry when it starts up                         |
| **Service Discovery**    | Callers look up the list of available instances by **service name**                              |
| **Health Check**         | Unhealthy instances are automatically removed from the list and re-added once they recover       |

## Core Concepts

- **Service**: a logical service name, e.g. `service-user`
- **Instance**: a concrete running node of that service, including `ip`, `port`, `weight`, `healthy`, `metadata`, etc.

A service can have multiple instances. Callers receive the **instance list** and then pick one via a load balancer.

## Data Model

```
Namespace (environment isolation, defaults to public)
  └── Group (grouping, defaults to DEFAULT_GROUP)
        └── Service (service name)
              └── Cluster (cluster, defaults to DEFAULT)
                    └── Instance (instance: ip + port + metadata)
```

| Level         | Purpose                                                        | Default         |
| :------------ | :------------------------------------------------------------- | :-------------- |
| **Namespace** | Isolate dev / test / prod                                      | `public`        |
| **Group**     | Group by business or team                                      | `DEFAULT_GROUP` |
| **Cluster**   | Group by data center/region; affects load balancing preference | `DEFAULT`       |

## Client Configuration

Dependency

```xml
<dependency>
    <groupId>com.alibaba.cloud</groupId>
    <artifactId>spring-cloud-starter-alibaba-nacos-discovery</artifactId>
</dependency>
```

Minimal configuration

```yaml
spring:
  application:
    name: service-user        # Service name, the name registered in Nacos

  cloud:
    nacos:
      discovery:
        server-addr: localhost:8848
        username: nacos
        password: your-nacos-password
        # namespace: public       # public by default
        # group: DEFAULT_GROUP    # DEFAULT_GROUP by default
```

Common optional settings

| Configuration item | Description                                                       | Default         |
| :----------------- | :---------------------------------------------------------------- | :-------------- |
| `namespace`        | Namespace, for environment isolation                              | `public`        |
| `group`            | Group                                                             | `DEFAULT_GROUP` |
| `cluster-name`     | Cluster name; affects load balancing preference                   | `DEFAULT`       |
| `ephemeral`        | Whether the instance is ephemeral                                 | `true`          |
| `weight`           | Instance weight; affects load balancing ratio                     | `1.0`           |
| `metadata`         | Custom metadata                                                   | Empty           |
| `register-enabled` | Whether to register with Nacos                                    | `true`          |
