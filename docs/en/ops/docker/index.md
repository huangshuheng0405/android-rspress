---
title: Docker
description: Docker container basics: core concepts, installation, and common commands for images and containers.
overview: true
---

# Docker

Docker packages an application together with its dependencies (runtime, system libraries, configuration) into an **image** that runs identically on any machine with Docker installed — ending the "it works on my machine" problem.

## Core concepts

| Concept          | Analogy                      | Description                                                     |
| ---------------- | ---------------------------- | --------------------------------------------------------------- |
| Image            | npm package / installer      | Read-only template: code + runtime + dependencies               |
| Container        | a running process            | A running instance of an image; processes and filesystems are isolated |
| Registry         | npm registry                 | Where images are stored; Docker Hub is the official one, use a mirror in China |
| Dockerfile       | package.json + build script  | A text file describing how to build an image                    |

Relationship: a `Dockerfile` builds an `Image`; an `Image` runs as a `Container`; an `Image` can be pushed to a `Registry` to share.

## Image layering

Each instruction in a Dockerfile (`RUN`, `COPY`…) creates a layer; layers can be cached and reused:

- Change one line of code: only that layer and the ones after it are rebuilt; earlier layers come from cache.
- Multiple images share the same base layers, saving disk space.

So instruction order matters: **put rarely changing steps first** (installing dependencies) and changing steps last (copying code).

## Notes

| Page                  | Content                                                  |
| --------------------- | -------------------------------------------------------- |
| [Install](./install.md) | Windows / Linux, registry mirrors                     |
| [Image](./image.md)   | pull / build / tag / push, Dockerfile                    |
| [Container](./container.md) | run / exec / logs, port mapping, data volumes      |
