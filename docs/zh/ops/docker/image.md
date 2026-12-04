# 镜像

镜像（Image）是容器的模板。官方镜像都在 Docker Hub，国内拉取靠上一节配的镜像加速。

## 拉取与查看

```bash
docker pull nginx            # 不带 tag 默认 latest
docker pull nginx:1.25       # 显式指定版本

docker images                # 本机所有镜像
```

生产环境**永远显式写版本号**，不要依赖 latest——它随时会被替换，回滚都找不到对应的版本。

## 删除

```bash
docker rmi nginx:1.25        # 按名字删
docker image prune -f        # 清理没被引用的悬空镜像
```

## tag 与 push

要推到自己的仓库，先打上「用户名/名字:版本」的标签：

```bash
docker tag myapp:latest username/myapp:1.0
docker push username/myapp:1.0     # 需要先 docker login
```

## 自己构建：Dockerfile

Dockerfile 是一份构建说明书，常用指令：

| 指令      | 作用                                         |
| --------- | -------------------------------------------- |
| `FROM`    | 基于哪个基础镜像，必须是第一行               |
| `WORKDIR` | 设置工作目录，后面命令都在这个目录下执行     |
| `RUN`     | 构建时执行命令，用于装依赖                   |
| `COPY`    | 把宿主机文件拷进镜像                         |
| `EXPOSE`  | 声明容器监听的端口（只是文档，不真正映射）   |
| `CMD`     | 容器启动时默认执行的命令                     |

一个简单例子（静态站点用 nginx 托管）：

```dockerfile
FROM nginx:1.25
COPY dist/ /usr/share/nginx/html/
EXPOSE 80
```

构建：

```bash
docker build -t myapp:1.0 .
```

`-t` 是镜像名和 tag，最后的 `.` 是构建上下文（Dockerfile 所在目录）。

## 常见坑

**1. 构建上下文太大**：`docker build` 会把整个目录发给 Docker，`node_modules`、`.git` 都算。项目里建 `.dockerignore`：

```text
node_modules
.git
dist
```

**2. 层缓存顺序错**：先把 `package.json` COPY 进去 `RUN npm install`，最后才 COPY 代码——改代码时依赖层不用重装：

```dockerfile
FROM node:20
WORKDIR /app
COPY package.json ./
RUN npm install
COPY . .
CMD ["npm", "start"]
```

**3. `EXPOSE` 不等于端口映射**：`EXPOSE` 只是给使用者看的说明，真正映射靠 `docker run -p`，见 [容器](./container.md)。
