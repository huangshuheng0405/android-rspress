# Quick start

## dependency

在调用方的`pom.xml`加入OpenFeign的starter，版本由Spring Cloud BOM管理

```xml title="pom.xml"
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-openfeign</artifactId>
</dependency>
```

## open Feign

在启动类上添加`@EnableFeignClients`，然后创建一个接口，用`@FeignClient`声明你要调用的**服务名**，方法上的注解与你在Controller中写的Spring MVC注解完全一致：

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
@FeignClient(name = "service-user")          // 对应 Nacos 中注册的服务名
public interface UserClient {

    @GetMapping("/user/{id}")
    User findById(@PathVariable("id") Long id);
}
```

这个接口不需要你写任何实现类，Feign会去Nacos查找该服务的实例列表，再根据`@GetMapping("/user/{id}")`拼接出完整的请求路径

## call

把`UserClient`像普通的Spring Bean一样注入，直接调用方法即可：

```java
@Service
public class OrderService {

    @Autowired
    private UserClient userClient;

    public OrderDetail getOrderDetail(Long orderId) {
        User user = userClient.findById(1L);   // 看起来像本地调用
        // ...
    }
}
```

`RestTemplate`需要你收到拼接`http://server-user/user/1`，Feign把这个过程隐藏了