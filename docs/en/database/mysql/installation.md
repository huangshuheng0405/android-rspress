---
title: Installation
description: How to install MySQL: with Docker (recommended) or by downloading the installer directly.
---

# MySQL Installation

Two options:

| Method | Best for | Notes |
| ------ | -------- | ----- |
| [Docker](#docker-installation) | Local development, learning | Start with one command, clean uninstall, no system pollution |
| [Direct download](#direct-download) | Long-term local use, production, or no Docker | Installed on the machine, runs as a system service |

---

## Docker installation

### 1. Pull the image

```bash
docker pull mysql:8.0
```

> Omitting the version pulls `latest` (currently the newest 8.x). Pinning a version is recommended so behavior stays consistent.

### 2. Start the container

```bash
docker run -d \
  --name mysql \
  -p 3306:3306 \
  -e MYSQL_ROOT_PASSWORD=123456 \
  -v mysql-data:/var/lib/mysql \
  mysql:8.0
```

Options:

| Option | Meaning |
| ------ | ------- |
| `-d` | Run in the background |
| `--name mysql` | Container name, used by `docker stop mysql` etc. |
| `-p 3306:3306` | Map host port 3306 to container port 3306 so local clients can connect |
| `-e MYSQL_ROOT_PASSWORD=123456` | Root password, **required**; the container exits without it |
| `-v mysql-data:/var/lib/mysql` | Named volume for data; data survives container removal |

> In Windows PowerShell, line continuation uses a backtick `` ` `` — or just write the command on one line.

### 3. Connect

```bash
# Open a shell in the container
docker exec -it mysql bash
# Log in
mysql -uroot -p123456
```

Or run a query directly:

```bash
docker exec -it mysql mysql -uroot -p123456 -e "SELECT VERSION();"
```

### 4. Create a regular user (optional)

```sql
CREATE USER 'dev'@'%' IDENTIFIED BY 'dev123456';
GRANT ALL PRIVILEGES ON *.* TO 'dev'@'%' WITH GRANT OPTION;
FLUSH PRIVILEGES;
```

### 5. Common management commands

```bash
docker start mysql           # start
docker stop mysql            # stop
docker rm -f mysql           # remove container (volume remains)
docker logs -f mysql         # view logs (check here first if startup fails)
docker volume rm mysql-data  # remove volume (data is gone for good)
```

### Start with docker compose (optional)

```yaml
services:
  mysql:
    image: mysql:8.0
    container_name: mysql
    restart: unless-stopped
    ports:
      - "3306:3306"
    environment:
      MYSQL_ROOT_PASSWORD: 123456
      TZ: Asia/Shanghai
    volumes:
      - mysql-data:/var/lib/mysql

volumes:
  mysql-data:
```

Run `docker compose up -d`.

---

## Direct download

### Windows

1. Open the official [MySQL Installer](https://dev.mysql.com/downloads/installer/) page and download **MySQL Installer for Windows** (`mysql-installer-community-xxxx.msi`, the larger one that includes the server).
2. Run it and pick **Server only** or **Developer Default** (also installs Workbench).
3. Keep clicking Next; on **Type and Networking** leave port `3306`.
4. Set the root password and tick **Configure MySQL Server as a Windows Service**.
5. Verify:

```bash
mysql -uroot -p
```

If `mysql` is not recognized, use **MySQL 8.0 Command Line Client** from the Start menu, or add `C:\Program Files\MySQL\MySQL Server 8.0\bin` to `Path`.

### Linux (Ubuntu/Debian)

```bash
sudo apt update
sudo apt install -y mysql-server

sudo systemctl enable --now mysql

sudo mysql
```

Then inside `mysql>`:

```sql
ALTER USER 'root'@'localhost' IDENTIFIED WITH caching_sha2_password BY '123456';
FLUSH PRIVILEGES;
```

On CentOS/RHEL use `sudo yum install -y mysql-server`, or install MariaDB — commands are essentially the same.

> For remote connections, set `bind-address = 0.0.0.0` in `/etc/mysql/mysql.conf.d/mysqld.cnf` (or open port 3306 in the firewall) and grant the user `'root'@'%'`.

### macOS

```bash
brew install mysql
brew services start mysql    # start at login
mysql_secure_installation    # initial security setup
```

### Verify

```sql
SELECT VERSION();
STATUS;
```

If you see the version, `Connection id`, and port, you're good to go.

---

## Common pitfalls

**1. Container exits right after starting**: run `docker logs mysql`. Most likely `MYSQL_ROOT_PASSWORD` was not passed.

**2. Port already in use**: a local MySQL is already listening on 3306. Stop it, or map another port with `-p 3307:3306` (connect with 3307 too, or `--port 3307`).

**3. `Public Key Retrieval is not allowed`**: MySQL 8 defaults to `caching_sha2_password`. Old clients (DBeaver/Navicat) need `allowPublicKeyRetrieval=true`, or switch the user to `mysql_native_password`:

```sql
ALTER USER 'root'@'%' IDENTIFIED WITH mysql_native_password BY '123456';
```

**4. Data gone after removing the container?** You didn't mount `-v`. Data lived inside the container. Recreate the container with `-v`.

**5. Garbled Chinese / wrong timezone**: pass `-e TZ=Asia/Shanghai`; MySQL 8 already defaults to `utf8mb4`.
