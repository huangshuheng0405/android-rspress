# Install

## Windows (local development)

Install **Docker Desktop**, which requires WSL2:

1. Install WSL2: run `wsl --install` in an administrator PowerShell, then reboot.
2. Download Docker Desktop from the [Docker website](https://www.docker.com/products/docker-desktop/) and install it, checking **Use WSL 2 based engine** during setup.
3. Start Docker Desktop; once the whale icon in the bottom-right corner is stable, it is ready.

Verify:

```bash
docker --version
```

## Linux (server)

One command installs it (using the Aliyun mirror source):

```bash
curl -fsSL https://get.docker.com | bash -s docker --mirror Aliyun
systemctl enable docker --now   # start on boot and start now
```

To use docker as a regular user without sudo, add the user to the docker group and log in again:

```bash
sudo usermod -aG docker $USER
```

## Registry mirror (required in China)

Docker Hub is very slow or unreachable directly from China; configure a registry mirror. **The configuration location differs between Windows and Linux**:

**Windows (Docker Desktop)**: `Settings → Docker Engine`, add to the JSON:

```json
{
  "registry-mirrors": ["https://docker.m.daocloud.io"]
}
```

**Linux**: edit `/etc/docker/daemon.json` (create it if missing) with the same content, then:

```bash
systemctl restart docker
```

## Verify

```bash
docker run hello-world
```

Seeing `Hello from Docker!` means the installation works.

## Common pitfalls

**1. Docker Desktop won't start**: almost always WSL2 is not set up properly; check with `wsl --status` or run `wsl --update` in PowerShell.

**2. Image pull times out**: the registry mirror is not configured, or Docker was not restarted after configuring it.

**3. Permission denied for docker on Linux**: forgot `usermod -aG docker`, or did not log in again after adding it.
