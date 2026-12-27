# Quick start

## dependency

Add the OpenFeign starter to the caller's `pom.xml`; the version is managed by the Spring Cloud BOM:

```xml title="pom.xml"
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-openfeign</artifactId>
</dependency>
```

## open Feign

Add `@EnableFeignClients` to the startup class, then create an interface and declare the **service name** you want to call with `@FeignClient`. Method annotations are identical to the Spring MVC annotations you write in a Controller:

```java
@SpringBootApplication
@EnableFeignClients
public class OrderServiceApplication {
    public static void main(String[] args) {
        SpringApplication.run(OrderServiceApplication.class, args);
    }
}
```

```java
@FeignClient(name = "service-user")          // matches the service name registered in Nacos
public interface UserClient {

    @GetMapping("/user/{id}")
    User findById(@PathVariable("id") Long id);
}
```

You do not write any implementation for this interface. Feign looks up the service's instance list in Nacos and assembles the full request path from `@GetMapping("/user/{id}")`.

## call

Inject `UserClient` like a regular Spring Bean and call its methods directly:

```java
@Service
public class OrderService {

    @Autowired
    private UserClient userClient;

    public OrderDetail getOrderDetail(Long orderId) {
        User user = userClient.findById(1L);   // looks like a local call
        // ...
    }
}
```

With `RestTemplate`, you would have to assemble `http://server-user/user/1` yourself; Feign hides that process.
