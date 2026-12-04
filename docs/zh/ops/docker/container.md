# 容器

容器（Container）是镜像的运行实例。核心命令就 `run` 一个，加上几个日常管理命令。

## 运行容器

```bash
docker run -d -p 8080:80 --name web nginx
```

常用参数：

| 参数      | 说明                                   |
| --------- | -------------------------------------- |
| `-d`      | 后台运行，不占用终端                   |
| `-p`      | 端口映射，`宿主机端口:容器端口`        |
| `--name`  | 给容器起名，不写就是随机名             |
| `-v`      | 挂载数据卷，`宿主机目录:容器目录`      |
| `-e`      | 环境变量，如 `-e MYSQL_ROOT_PASSWORD=123456` |
| `-it`     | 交互模式，`-it ubuntu bash` 直接进终端 |
| `--rm`    | 容器退出后自动删除，适合一次性任务     |

## 日常管理

```bash
docker ps            # 运行中的容器
docker ps -a         # 所有容器（含已退出的）

docker stop web      # 停止
docker start web     # 启动
docker restart web   # 重启

docker logs -f web   # 实时看日志
docker exec -it web bash     # 进入容器内部
docker cp web:/app/a.txt .   # 容器和宿主机之间拷文件

docker rm web        # 删除容器
docker container prune -f    # 清理所有已退出的容器
```

## 数据放哪

容器删除后，容器内的文件**全部丢失**。需要持久化的数据要挂载出来：

```bash
docker run -d -v /data/mysql:/var/lib/mysql mysql:8
```

`-v` 左边是宿主机目录，右边是容器目录，两边内容实时同步。数据库、日志、上传文件必须挂载。

## 常见坑

**1. `-p` 顺序记反**：`-p 8080:80` 是「宿主机 8080 → 容器 80」，反了外面访问不到。

**2. 数据没挂载**：`docker rm` 之后数据库全没了。判断标准：删了容器也不心疼的数据才放容器里。

**3. 容器名冲突**：同名容器不能重复创建，旧的要先 `docker rm`，或者不要 `--name` 用随机名。

**4. 后台跑没反应**：忘了 `-d`，终端被占用；或者容器启动后立刻退出——用 `docker logs` 看退出原因，常见是 `CMD` 执行完就结束了。
