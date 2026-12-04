# 安装

## Windows（本地开发）

装 **Docker Desktop**，它依赖 WSL2：

1. 装 WSL2：管理员 PowerShell 执行 `wsl --install`，重启电脑。
2. 从 [Docker 官网](https://www.docker.com/products/docker-desktop/)下载 Docker Desktop 安装，安装时勾选 **Use WSL 2 based engine**。
3. 启动 Docker Desktop，右下角鲸鱼图标变稳定后即可用。

验证：

```bash
docker --version
```

## Linux（服务器）

一条命令装好（阿里云镜像源）：

```bash
curl -fsSL https://get.docker.com | bash -s docker --mirror Aliyun
systemctl enable docker --now   # 开机自启并立即启动
```

普通用户想免 sudo 用 docker，把用户加进 docker 组后重新登录：

```bash
sudo usermod -aG docker $USER
```

## 镜像加速（国内必须）

Docker Hub 在国内直连很慢甚至拉不下来，配置 registry mirror。**Windows 和 Linux 配置位置不同**：

**Windows（Docker Desktop）**：`Settings → Docker Engine`，在 JSON 里加：

```json
{
  "registry-mirrors": ["https://docker.m.daocloud.io"]
}
```

**Linux**：编辑 `/etc/docker/daemon.json`（没有就新建），内容同上，然后：

```bash
systemctl restart docker
```

## 验证

```bash
docker run hello-world
```

看到 `Hello from Docker!` 说明装好了。

## 常见坑

**1. Docker Desktop 起不来**：基本都是 WSL2 没装好，先 `wsl --status` 确认，或 PowerShell 里 `wsl --update`。

**2. 拉镜像超时**：镜像加速没配，或配了没重启 Docker。

**3. Linux 上 docker 命令权限不够**：忘了 `usermod -aG docker`，或加了没重新登录。
