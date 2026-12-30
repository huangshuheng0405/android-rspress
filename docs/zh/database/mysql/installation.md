---
title: 安装
description: MySQL 安装方式：Docker 安装（推荐）与直接下载安装包安装。
---

# MySQL 安装

两种方式：

| 方式                          | 适合场景                          | 特点                               |
| ----------------------------- | --------------------------------- | ---------------------------------- |
| [Docker 安装](#docker-安装)   | 本地开发、学习                    | 一条命令启动，卸载干净，不污染系统 |
| [直接下载安装](#直接下载安装) | 长期固定使用、生产或不想装 Docker | 装在本机，随系统服务启动           |

---

## Docker 安装

### 1. 拉取镜像

```bash
docker pull mysql:8.0
```

> 不写版本号默认拉 `latest`（目前是 8.x 最新版），学习或项目里建议写死版本，避免以后行为不一致。

### 2. 启动容器

```bash
docker run -d \
  --name mysql \
  -p 3306:3306 \
  -e MYSQL_ROOT_PASSWORD=123456 \
  -v mysql-data:/var/lib/mysql \
  mysql:8.0
```

参数说明：

| 参数                            | 作用                                              |
| ------------------------------- | ------------------------------------------------- |
| `-d`                            | 后台运行                                          |
| `--name mysql`                  | 容器名，方便 `docker stop mysql` 等操作           |
| `-p 3306:3306`                  | 宿主机 3306 映射到容器 3306，本机客户端可以直接连 |
| `-e MYSQL_ROOT_PASSWORD=123456` | root 密码，**必填**，不填容器会直接启动失败       |
| `-v mysql-data:/var/lib/mysql`  | 数据卷存数据，删掉容器数据不丢                    |

> Windows PowerShell 里换行是反引号 `` ` ``，或者干脆写成一行。

### 3. 进入 MySQL

```bash
# 进入容器终端
docker exec -it mysql bash
# 登录
mysql -u root -p 3306
123456
```

### 4. 创建普通用户（可选）

```sql
CREATE USER 'dev'@'%' IDENTIFIED BY 'dev123456';
GRANT ALL PRIVILEGES ON *.* TO 'dev'@'%' WITH GRANT OPTION;
FLUSH PRIVILEGES;
```

### 5. 常用管理命令

```bash
docker start mysql        # 启动
docker stop mysql         # 停止
docker rm -f mysql        # 删除容器（数据卷还在）
docker logs -f mysql      # 看日志（启动报错先看这里）
docker volume rm mysql-data  # 删掉数据卷（数据彻底清除）
```

### 用 docker compose 启动（可选）

```yaml
services:
  mysql:
    image: mysql:8.0
    container_name: mysql
    restart: unless-stopped
    ports:
      - '3306:3306'
    environment:
      MYSQL_ROOT_PASSWORD: 123456
      TZ: Asia/Shanghai
    volumes:
      - mysql-data:/var/lib/mysql

volumes:
  mysql-data:
```

`docker compose up -d` 即可启动。

---

## 直接下载安装

### Windows

1. 打开官网 [MySQL Installer](https://dev.mysql.com/downloads/installer/)，下载 **MySQL Installer for Windows**（选 `mysql-installer-community-xxxx.msi`，体积较大的那个，包含服务端）。
2. 运行安装器，类型选 **Server only** 或 **Developer Default**（会连带装 Workbench）。
3. 一路 Next，在 **Type and Networking** 保持默认端口 `3306`。
4. 设置 root 密码，建议勾选 **Configure MySQL Server as a Windows Service**（开机自启）。
5. 安装完验证：

```bash
mysql -uroot -p
```

如果没有 `mysql` 命令，用开始菜单里的 **MySQL 8.0 Command Line Client**，或把 `C:\Program Files\MySQL\MySQL Server 8.0\bin` 加进环境变量 `Path`。

### Linux（以 Ubuntu/Debian 为例）

```bash
# 更新源并安装
sudo apt update
sudo apt install -y mysql-server

# 启动并设置开机自启
sudo systemctl enable --now mysql

# 设置 root 密码 / 切换认证方式
sudo mysql
```

在 `mysql>` 里执行：

```sql
ALTER USER 'root'@'localhost' IDENTIFIED WITH caching_sha2_password BY '123456';
FLUSH PRIVILEGES;
```

CentOS/RHEL 系用 `sudo yum install -y mysql-server`，或直接装 MariaDB，命令基本一样。

> 要让外部机器连得上，还要改 `/etc/mysql/mysql.conf.d/mysqld.cnf` 里的 `bind-address = 0.0.0.0`（或防火墙放行 3306），并给用户授权 `'root'@'%'`。

### macOS

```bash
brew install mysql
brew services start mysql    # 开机自启
mysql_secure_installation    # 初始安全设置
```

### 验证安装

```sql
SELECT VERSION();
STATUS;
```

能看到版本号和 `Connection id`、端口等信息就说明成功了。

---

## 常见坑

**1. 容器启动后马上退出**：`docker logs mysql` 看原因，绝大多数是没传 `MYSQL_ROOT_PASSWORD`。

**2. 端口被占用**：本机已经装过 MySQL 在跑 3306。要么停掉本机服务，要么换端口 `-p 3307:3306`（连接时也写 3307，后面可加 `--port 3307`）。

**3. 连接报 `Public Key Retrieval is not allowed`**：MySQL 8 默认 `caching_sha2_password`，用旧客户端（如 DBeaver/Navicat 老版本）连接时，在连接参数里加 `allowPublicKeyRetrieval=true`，或把用户改成 `mysql_native_password`：

```sql
ALTER USER 'root'@'%' IDENTIFIED WITH mysql_native_password BY '123456';
```

**4. `docker stop` 后数据没了？** 没挂 `-v` 数据卷；数据在容器内，删容器就没了。加 `-v` 重新启动一次。

**5. 中文乱码 / 时区不对**：启动时加 `-e TZ=Asia/Shanghai`，字符集 MySQL 8 默认已经是 `utf8mb4`。
