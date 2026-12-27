# Image

An image is the template for a container. Official images live on Docker Hub; pulling them in China relies on the registry mirror configured in the previous section.

## Pulling and listing

```bash
docker pull nginx            # without a tag, defaults to latest
docker pull nginx:1.25       # explicitly specify a version

docker images                # all local images
```

In production, **always specify an explicit version**, never rely on latest — it can be replaced at any time, and you will not be able to find the matching version for a rollback.

## Deleting

```bash
docker rmi nginx:1.25        # delete by name
docker image prune -f        # clean up dangling images not referenced by anything
```

## tag and push

To push to your own registry, first tag it as "username/name:version":

```bash
docker tag myapp:latest username/myapp:1.0
docker push username/myapp:1.0     # requires docker login first
```

## Building your own: Dockerfile

A Dockerfile is a build instruction manual. Common instructions:

| Instruction | Purpose                                                    |
| ----------- | ---------------------------------------------------------- |
| `FROM`      | Which base image to use; must be the first line            |
| `WORKDIR`   | Set the working directory; subsequent commands run here    |
| `RUN`       | Run commands at build time, e.g. to install dependencies   |
| `COPY`      | Copy files from the host into the image                    |
| `EXPOSE`    | Declare a port the container listens on (documentation only, does not actually map it) |
| `CMD`       | Default command run when the container starts              |

A simple example (a static site served by nginx):

```dockerfile
FROM nginx:1.25
COPY dist/ /usr/share/nginx/html/
EXPOSE 80
```

Build it:

```bash
docker build -t myapp:1.0 .
```

`-t` is the image name and tag; the final `.` is the build context (the directory containing the Dockerfile).

## Common pitfalls

**1. Build context too large**: `docker build` sends the whole directory to Docker, including `node_modules` and `.git`. Create `.dockerignore` in the project:

```text
node_modules
.git
dist
```

**2. Layer cache order is wrong**: COPY `package.json` first and `RUN npm install`, and only COPY the code last — when you change code, the dependency layer does not need reinstalling:

```dockerfile
FROM node:20
WORKDIR /app
COPY package.json ./
RUN npm install
COPY . .
CMD ["npm", "start"]
```

**3. `EXPOSE` is not port mapping**: `EXPOSE` is only a note for users; actual mapping is done with `docker run -p`, see [Container](./container.md).
