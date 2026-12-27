# Quick start

## docker

### pull image

```bash
docker pull nacos/nacos-server:latest
```

After pulling, you can check it with `docker image | grep nacos`.

### docker run

The official Nacos 3.3 image enables **client API authentication** by default. With authentication on, the three environment variables `NACOS_AUTH_TOKEN`, `NACOS_AUTH_IDENTITY_VALUE` and `NACOS_AUTH_IDENTITY_KEY` **must be non-empty**, otherwise the server refuses to start after failing its security policy check.

A complete standalone startup command looks like this (replace the token with your own generated value):

```bash
docker run --name nacos-standalone \
  -e MODE=standalone \
  -e NACOS_AUTH_TOKEN=your-base64-encoded-secret \
  -e NACOS_AUTH_IDENTITY_KEY=nacosServerIdentity \
  -e NACOS_AUTH_IDENTITY_VALUE=nacosServerIdentityValue \
  -e PREFER_HOST_MODE=hostname \
  -p 8080:8080 \
  -p 8848:8848 \
  -p 9848:9848 \
  -d nacos/nacos-server:v3.3.1
```

Notes:

- `MODE=standalone`: enable standalone mode
- `NACOS_AUTH_TOKEN`: signing secret for issuing and verifying JWTs; must be Base64-encoded and at least 32 bytes after decoding
- `NACOS_AUTH_IDENTITY_KEY/VALUE`: identity credentials for internal communication between server nodes; **must be non-empty** when authentication is enabled
- `8080`/`8848`/`9848`: console / HTTP API / gRPC ports — **all three must be mapped**

### init password

After the container starts, complete the first-time initialization in the console.

The Nacos 3.3.1 console runs on port **8080**. On first visit it guides you through setting a password for the `nacos` admin user; open `http://localhost:8080` in a browser.

This password is the `spring.cloud.nacos.username/password` used by the Spring Boot client. If you skip this step, you will get a `403 / User not found` error.

### confirm success

Check the logs to confirm Nacos started correctly:

```bash
docker logs -f nacos-standalone
```

Look for output like `Nacos started successfully in standalone mode`.

### update Docker Compose

`docker run` is fine for a quick test, but data in the embedded database is lost when the container is removed. For daily use, prefer Docker Compose and **mount the data and logs directories to the host** so configuration and service registrations survive restarts or container recreation.

Create `docker-compose.yml`:

```yaml title="docker-compose.yml"
services:
  nacos:
    image: nacos/nacos-server:v3.3.1
    container_name: nacos-standalone
    environment:
      - MODE=standalone
      - PREFER_HOST_MODE=hostname
      - NACOS_AUTH_TOKEN=your-base64-encoded-secret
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

Run the following in the directory containing this file:

```bash
docker compose up -d
```

- `./nacos-data` stores embedded database data (service instances, config snapshots), and `./nacos-logs` stores startup and runtime logs. After `docker compose down` and `up` again, the data is still preserved.

### Spring Boot

Add the dependencies:

```xml title="pom.xml"
<!-- Config center -->
<dependency>
    <groupId>com.alibaba.cloud</groupId>
    <artifactId>spring-cloud-starter-alibaba-nacos-config</artifactId>
</dependency>
<!-- Registry (service discovery) -->
<dependency>
    <groupId>com.alibaba.cloud</groupId>
    <artifactId>spring-cloud-starter-alibaba-nacos-discovery</artifactId>
</dependency>
```

Once the server is ready, the client's `application.yaml` must match the server-side authentication configuration:

```yaml title="application.yaml"
spring:
  application:
    name: service-order # your service name
  config:
    import:
      # Adding optional: is recommended so startup does not fail when the config is missing
      - optional:nacos:${spring.application.name}.yaml
      # You can also import shared configuration
      - optional:nacos:common.yaml

  cloud:
    nacos:
      # Common Nacos address (if config and discovery share the same address, set it only here)
      server-addr: localhost:8848

      config:
        # Config-center-specific settings
        file-extension: yaml # defaults to properties; specify explicitly if you use yaml
        # group: DEFAULT_GROUP # default group
        # namespace: public # default namespace

      discovery:
        # Registry-specific settings (address inherited from the common server-addr)
        # group: DEFAULT_GROUP
        # namespace: public
```

The client connects to 8848 (the API port), not 8080 (the console port).
