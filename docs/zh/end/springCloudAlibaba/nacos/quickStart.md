# 快速开始

## docker

### pull image

```bash
docker pull nacos/nacos-server:latest
```

拉取完成后可以用`docker image | grep nacos`查看

### docker run

Nacos 3.3官方镜像默认开启**客户端API鉴权**，在开启鉴权的情况下，`NACOS_AUTH_TOKEN`、`NACOS_AUTH_IDENTITY_VALUE`、`NACOS_AUTH_IDENTITY_KEY`**这三个环境变量必须提供非空值**，否则服务端会因安全策略校验失败而拒绝启动

因此，一条完整的单机启动命令如下（token替换成自己生产的值）

```bash
docker run --name nacos-standalone \
  -e MODE=standalone \
  -e NACOS_AUTH_TOKEN=你的Base64编码密钥 \
  -e NACOS_AUTH_IDENTITY_KEY=nacosServerIdentity \
  -e NACOS_AUTH_IDENTITY_VALUE=nacosServerIdentityValue \
  -e PREFER_HOST_MODE=hostname \
  -p 8080:8080 \
  -p 8848:8848 \
  -p 9848:9848 \
  -d nacos/nacos-server:v3.3.1
```

说明：

- `MODE=standalone`：开启单机模式
- `NACOS_AUTH_TOKEN`：签发和校验JWT的签名密钥，必须是Base64编码、解码后$\ge$32字节
- `NACOS_AUTH_IDENTITY_KEY/VALUE`：服务端节点间内部通信的身份凭证，开启鉴权时**必须非空**
- `8080`/`8848`/`9848`：控制台 / HTTP API / gRPC 三个端口，**全部需要映射**

### init password

容器启动后，先去控制台完成首次初始化

Nacos 3.3.1 的控制台在**8080**端口，首次打开会引导你为`nacos`管理用户设置密码，浏览器访问`http:localhost:8080`

这个密码就是Spring Boot客户端里`spring.cloud.nacos.username/password`的值，如果跳过这一步，会收到`403 / User not found`错误

### confirm success

用日志确认 Nacos 是否正常启动：

```bash
docker logs -f nacos-standalone
```

看到类似`Nacos started successfully in standalone mode`的输出，

### update Docker Compose

`docker run`适合快速验证，但容器删除后内嵌数据库中的数据会丢失。日常使用建议用Docker Compose，**把data和logs目录挂载到宿主机**，重启或重建容器时配置和服务注册信息不会丢

创建`docker-compose.yml`：

```yaml title="docker-compose.yml"
services:
  nacos:
    image: nacos/nacos-server:v3.3.1
    container_name: nacos-standalone
    environment:
      - MODE=standalone
      - PREFER_HOST_MODE=hostname
      - NACOS_AUTH_TOKEN=你的Base64编码密钥
      - NACOS_AUTH_IDENTITY_KEY=nacosServerIdentity
      - NACOS_AUTH_IDENTITY_VALUE=nacosServerIdentityValue
    ports:
      - '8080:8080'
      - '8848:8848'
      - '9848:9848'
    volumes:
      - ./nacos-data:/home/nacos/data
      - ./nacos-logs:/home/nacos/logs
    restart: unless-stopped
```

在该文件所在的目录执行：

```bash
docker compose up -d
```

- `./nacos-data`存放内嵌数据库数据（服务实例、配置快照），`./nacos-logs`存放启动和运行日志。之后`docker compose down`在`up`，数据仍然保留

### Spring Boot

引入依赖

```xml title="pom.xml"
<!-- 配置中心 -->
<dependency>
    <groupId>com.alibaba.cloud</groupId>
    <artifactId>spring-cloud-starter-alibaba-nacos-config</artifactId>
</dependency>
<!-- 注册中心（服务发现） -->
<dependency>
    <groupId>com.alibaba.cloud</groupId>
    <artifactId>spring-cloud-starter-alibaba-nacos-discovery</artifactId>
</dependency>
```

服务端就绪后，客户端的`application.yaml`需要和客户端的鉴权配置对齐：

```yaml title="application.yaml"
spring:
  application:
    name: service-order # 你的服务名
  config:
    import:
      # 推荐加上 optional:，避免因配置不存在而启动失败
      - optional:nacos:${spring.application.name}.yaml
      # 也可以导入共享配置
      - optional:nacos:common.yaml

  cloud:
    nacos:
      # 通用 Nacos 地址（如果 config 和 discovery 地址相同，可以只写这里）
      server-addr: localhost:8848

      config:
        # 配置中心专用设置
        file-extension: yaml # 默认是 properties，如果你用 yaml 需显式指定
        # group: DEFAULT_GROUP # 默认分组
        # namespace: public # 默认命名空间

      discovery:
        # 注册中心专用设置（地址可继承通用的 server-addr）
        # group: DEFAULT_GROUP
        # namespace: public
```

客户端连的是8848（API端口），不是8080（控制台端口）
