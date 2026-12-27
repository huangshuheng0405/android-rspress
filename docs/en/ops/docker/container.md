# Container

A container is a running instance of an image. The core command is just `run`, plus a few daily management commands.

## Running a container

```bash
docker run -d -p 8080:80 --name web nginx
```

Common options:

| Option   | Description                                                     |
| -------- | --------------------------------------------------------------- |
| `-d`     | Run in the background without occupying the terminal            |
| `-p`     | Port mapping, `host-port:container-port`                        |
| `--name` | Name the container; random if omitted                           |
| `-v`     | Mount a data volume, `host-dir:container-dir`                   |
| `-e`     | Environment variable, e.g. `-e MYSQL_ROOT_PASSWORD=123456`      |
| `-it`    | Interactive mode; `-it ubuntu bash` opens a shell inside        |
| `--rm`   | Automatically remove the container on exit; handy for one-off tasks |

## Daily management

```bash
docker ps            # running containers
docker ps -a         # all containers (including exited ones)

docker stop web      # stop
docker start web     # start
docker restart web   # restart

docker logs -f web   # follow logs in real time
docker exec -it web bash     # enter the container
docker cp web:/app/a.txt .   # copy files between container and host

docker rm web        # remove a container
docker container prune -f    # remove all exited containers
```

## Where data lives

Files inside a container are **all lost** when the container is removed. Persist data by mounting it out:

```bash
docker run -d -v /data/mysql:/var/lib/mysql mysql:8
```

The left side of `-v` is the host directory, the right side is the container directory; both stay in sync in real time. Databases, logs and uploaded files must be mounted.

## Common pitfalls

**1. `-p` order reversed**: `-p 8080:80` means "host 8080 → container 80"; reversing it makes the service unreachable from outside.

**2. Data not mounted**: after `docker rm` the database is gone. Rule of thumb: only put data in a container if you would not mind losing it when the container is deleted.

**3. Container name conflict**: containers cannot share a name; remove the old one with `docker rm` first, or omit `--name` to get a random name.

**4. No response when running in background**: forgot `-d`, so the terminal is occupied; or the container exits right after starting — check `docker logs` for the exit reason; commonly the `CMD` finishes and the container ends.
