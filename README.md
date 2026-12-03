# Docker: Zero to Advanced

A practical, step-by-step Docker learning path—from your first container to production-minded workflows. Each section introduces a concept, explains why it matters, and gives you commands or exercises to try. Work through the topics in order, and use the [glossary](#glossary) and [command reference](#quick-command-reference) as you go.

> **Safety note:** Examples are for local learning. Never use example passwords in real systems, commit credentials, or expose databases and Docker daemon access to untrusted networks. Review images, permissions, and configuration before using them in production.

## Table of contents

- [Learning path](#learning-path)
- [0. Prerequisites and setup](#0-prerequisites-and-setup)
- [1. Docker concepts](#1-docker-concepts)
- [2. Your first containers](#2-your-first-containers)
- [3. Images and registries](#3-images-and-registries)
- [4. Write a Dockerfile](#4-write-a-dockerfile)
- [5. Container networking](#5-container-networking)
- [6. Persistent data](#6-persistent-data)
- [7. Docker Compose](#7-docker-compose)
- [8. Configuration and secrets](#8-configuration-and-secrets)
- [9. Logs, inspection, and troubleshooting](#9-logs-inspection-and-troubleshooting)
- [10. Image quality and build optimization](#10-image-quality-and-build-optimization)
- [11. Security fundamentals](#11-security-fundamentals)
- [12. Multi-platform builds and publishing](#12-multi-platform-builds-and-publishing)
- [13. Production-minded operations](#13-production-minded-operations)
- [14. Advanced topics](#14-advanced-topics)
- [Practice projects](#practice-projects)
- [Quick command reference](#quick-command-reference)
- [Glossary](#glossary)
- [Further learning](#further-learning)

## Learning path

1. Install Docker and learn the client, daemon, images, and containers.
2. Run containers, inspect their lifecycle, and publish ports.
3. Pull images, build your own with a Dockerfile, and understand image layers.
4. Add networks and volumes; then run a multi-service app with Compose.
5. Improve configuration, troubleshooting, build efficiency, and security.
6. Practice publishing and operating images, then explore advanced topics.

## 0. Prerequisites and setup

You need a terminal and a Docker environment:

- **Windows/macOS:** [Docker Desktop](https://www.docker.com/products/docker-desktop/)
- **Linux:** Docker Engine and the Docker CLI, installed using the official instructions for your distribution
- **Compose:** Docker Compose v2 (the `docker compose` subcommand)

Check that the client and daemon are available:

```bash
docker --version
docker compose version
docker info
```

If `docker info` cannot connect to the daemon, start Docker Desktop or the Docker service for your OS. On Linux, access to the Docker socket is highly privileged; do not grant it casually.

## 1. Docker concepts

- **Image:** Read-only template made of layers; used to create containers.
- **Container:** A running or stopped instance of an image, with an isolated process environment and a writable layer.
- **Registry:** Service that stores and distributes images, such as Docker Hub or a private registry.
- **Dockerfile:** Instructions for building an image.
- **Volume:** Docker-managed persistent data storage.
- **Network:** A virtual network that lets containers communicate.
- **Compose:** A way to define and run a multi-container application from a YAML file.

Docker packages an application and its dependencies, but it does not automatically make an app secure, highly available, or ready for production.

## 2. Your first containers

Run Docker's test image:

```bash
docker run hello-world
```

Run a web server in the background. The host's port `8080` forwards to port `80` in the container:

```bash
docker run --name practice-web -d -p 8080:80 nginx:alpine
```

Open <http://localhost:8080>, then inspect and clean up:

```bash
docker ps
docker ps -a
docker logs practice-web
docker inspect practice-web
docker stop practice-web
docker rm practice-web
```

Useful lifecycle concepts:

- `docker run` creates and starts a container; `docker start` starts an existing stopped container.
- `docker exec -it <container> sh` opens a shell in a running container when the image includes one.
- `docker stop` asks a container to stop gracefully; `docker kill` sends an immediate kill signal.
- A container's writable layer is temporary. Use a volume or bind mount for data that must persist.

**Try it:** run `nginx:alpine` with a different host port, view its logs, stop it, and start the same container again.

## 3. Images and registries

List, download, and inspect images:

```bash
docker image ls
docker pull nginx:alpine
docker image inspect nginx:alpine
docker image history nginx:alpine
```

Image references usually have the form `registry/namespace/name:tag`. Tags are convenient labels, but may be moved; for reproducible deployments, use trusted images and consider pinning a version or digest. Keep images updated and check their provenance and vulnerabilities.

Remove an image only when no container depends on it:

```bash
docker image rm nginx:alpine
docker system df
```

## 4. Write a Dockerfile

Create a folder with an `index.html` file:

```html
<h1>Hello from my Docker image</h1>
<p>Built locally with Docker.</p>
```

Save this as `Dockerfile` in that folder:

```dockerfile
FROM nginx:alpine
COPY index.html /usr/share/nginx/html/index.html
```

Build and run it:

```bash
docker build -t docker-practice-web:1.0 .
docker run --name practice-built-web -d -p 8080:80 docker-practice-web:1.0
```

Visit <http://localhost:8080>, then clean up:

```bash
docker stop practice-built-web
docker rm practice-built-web
```

Common Dockerfile instructions:

- `FROM` selects a base image.
- `WORKDIR` sets the working directory for later instructions.
- `COPY` copies files from the build context into the image.
- `RUN` executes commands while building the image.
- `ENV` sets environment variables in the image; do not use it for secrets.
- `EXPOSE` documents a container port; it does not publish that port on the host.
- `CMD` provides the default command; `ENTRYPOINT` configures the executable.

**Try it:** edit the HTML, rebuild the image, and run a new container. A container created from the old image does not change just because you rebuilt a tag.

## 5. Container networking

Containers on the same user-defined network can discover one another by container or service name. Published ports are for access from outside that network (for example, from your host).

```bash
docker network create practice-net
docker run --name practice-web --network practice-net -d nginx:alpine
docker network ls
docker network inspect practice-net
docker stop practice-web
docker rm practice-web
docker network rm practice-net
```

- `-p HOST_PORT:CONTAINER_PORT` publishes a port. Use the smallest necessary exposure.
- Containers in one Compose project are normally placed on a shared project network.
- A container's `localhost` refers to that container, not another container or your host.
- Avoid publishing database ports unless you specifically need host access.

## 6. Persistent data

A **named volume** is managed by Docker and is commonly used for database or application data:

```bash
docker volume create practice-data
docker volume ls
docker volume inspect practice-data
```

A **bind mount** maps a host path into a container and is useful for source code or local development. Be careful: the container can read or modify the mapped host files according to mount settings and permissions.

Example disposable database (local practice only):

```bash
docker volume create practice-db-data
docker run --name practice-db -d \
  -e MYSQL_ROOT_PASSWORD=local-only-example \
  -v practice-db-data:/var/lib/mysql \
  mysql:8
```

> This password is deliberately for local practice only. Do not reuse it, commit real credentials, or expose this database publicly.

Removing the container does not remove a named volume. Remove the practice container and, only when you no longer need its data, remove the volume:

```bash
docker stop practice-db
docker rm practice-db
docker volume rm practice-db-data
```

Back up important data and test restores. A volume is persistence, not a backup.

## 7. Docker Compose

Compose describes related services in `compose.yaml`. This example runs a web server:

```yaml
services:
  web:
    image: nginx:alpine
    ports:
      - "8080:80"
```

Start it, check status and logs, and stop it:

```bash
docker compose up -d
docker compose ps
docker compose logs -f web
docker compose down
```

Add a database and a named volume (example only; configure real credentials securely):

```yaml
services:
  web:
    image: nginx:alpine
    ports:
      - "8080:80"
    depends_on:
      - db
  db:
    image: mysql:8
    environment:
      MYSQL_DATABASE: app
      MYSQL_USER: app
      MYSQL_PASSWORD: local-only-example
      MYSQL_ROOT_PASSWORD: local-only-root-example
    volumes:
      - db-data:/var/lib/mysql
volumes:
  db-data:
```

`depends_on` controls startup order, not necessarily application readiness. For reliable startup, add health checks and make application behavior resilient to a database that is not ready yet. Do not use the example passwords outside local practice.

Useful Compose commands:

```bash
docker compose config          # Validate and render configuration
docker compose up --build      # Build and start services
docker compose down            # Stop and remove project containers/networks
docker compose down -v         # Also removes project volumes; destructive
```

## 8. Configuration and secrets

- Keep environment-specific configuration out of the image; configure services at runtime.
- A `.env` file can provide local Compose interpolation values. Add it to `.gitignore` if it contains sensitive values.
- Never bake passwords, tokens, private keys, or certificates into Dockerfiles or image layers.
- For production, use your deployment platform's secret manager or an appropriate secret mechanism. Compose secrets have specific scope and implementation behavior; understand the target platform before relying on them.
- Provide safe defaults, validate required settings, and avoid logging credentials.

## 9. Logs, inspection, and troubleshooting

```bash
docker ps -a
docker logs --tail 100 <container>
docker logs -f <container>
docker inspect <container>
docker stats
docker events
```

A practical debugging sequence:

1. Check whether the container is running or exited: `docker ps -a`.
2. Read its output: `docker logs <container>`.
3. Check configuration, mounts, ports, and state: `docker inspect <container>`.
4. Confirm the image and command; verify the host port is available.
5. From a Compose project, inspect `docker compose ps`, `docker compose logs`, and `docker compose config`.
6. Use `docker exec -it <container> sh` only for a running container and only if a shell exists in the image.

Common issues include a host port already in use, incorrect container paths, missing environment variables, file permission errors, and applications binding only to `127.0.0.1` inside the container.

## 10. Image quality and build optimization

Use a `.dockerignore` file to exclude irrelevant or sensitive files from the build context:

```gitignore
.git
.env
node_modules
*.log
```

Good practices:

- Choose a trusted, maintained base image and a suitable version.
- Order Dockerfile instructions to make effective use of layer caching; copy dependency manifests before frequently changing source files when appropriate.
- Combine related package-install steps and remove package-manager caches when applicable.
- Use multi-stage builds to keep compilers and build tools out of the final runtime image.
- Run as a non-root user when the application supports it.
- Keep the build context small; never include secrets in it.
- Rebuild and test after updating base images and dependencies.

BuildKit is enabled by default in many current Docker installations. Build secrets should be passed through a supported build-secret mechanism, not regular `ARG` or `ENV` values. See the official Docker documentation for your builder and framework-specific recommendations.

## 11. Security fundamentals

- Prefer trusted, maintained images; minimize installed packages and regularly rebuild for security updates.
- Do not run as root unless necessary. Do not use `--privileged` as a general troubleshooting shortcut.
- Avoid mounting the Docker socket into application containers; access to it can effectively grant host-level control.
- Limit published ports, Linux capabilities, writable mounts, and host filesystem access.
- Never put secrets in an image, source repository, build argument, or logs.
- Scan images and dependencies with maintained tools, review findings, and establish an update process.
- Treat images, Dockerfiles, Compose files, and downloaded build dependencies as supply-chain inputs.
- Use resource limits and runtime protections appropriate to your environment; defaults and available controls vary by platform.

## 12. Multi-platform builds and publishing

Before publishing, choose a registry and repository, authenticate using a secure credential method, and verify that the image contains no secrets. Do not put registry credentials in scripts or source control.

```bash
docker build -t <registry>/<namespace>/<image>:<tag> .
docker login <registry>
docker push <registry>/<namespace>/<image>:<tag>
```

For multi-architecture images, Buildx can build and publish for multiple target platforms. Exact setup and supported platforms depend on your builder and environment; consult Docker's Buildx documentation. Test the published image by pulling it into a clean environment.

## 13. Production-minded operations

Before deploying an image, consider:

- **Reproducibility:** pin and document image versions; record how images were built.
- **Health:** implement health checks that test meaningful readiness, not just process existence.
- **Graceful shutdown:** handle termination signals and allow enough time for in-flight work to finish.
- **Persistence:** use appropriate external storage and a tested backup/restore plan.
- **Observability:** send logs to a managed logging system and monitor resource use and application health.
- **Resilience:** design for restarts, transient dependency failures, and safe retries.
- **Security:** apply least privilege, secret management, network controls, vulnerability review, and timely updates.
- **Orchestration:** Docker Compose is useful for local development and some deployments. Larger or highly available systems may need an orchestrator; choose based on operational requirements.

A container is not a virtual machine: it shares the host kernel. Docker alone does not provide orchestration, automatic backups, or high availability.

## 14. Advanced topics

Explore these after you are comfortable with the fundamentals:

- Multi-stage Dockerfiles and BuildKit caching/secrets
- Buildx, multi-platform images, and image manifests
- Health checks, graceful shutdown, and restart policies
- Resource constraints, capabilities, namespaces, and security profiles
- Rootless Docker and user namespace remapping (platform-dependent)
- Container image scanning, signing, SBOMs, and provenance
- Private registries and image retention policies
- Compose profiles, overrides, and development workflows
- CI pipelines that build, test, scan, and publish immutable images
- Container orchestration concepts such as scheduling, service discovery, and rolling deployments

## Practice projects

1. **Static website:** build a custom Nginx image and serve your own page.
2. **Development environment:** containerize a small app, use a bind mount, and configure a non-default host port.
3. **Two-service app:** use Compose for an application and database on a private project network; persist database data in a named volume.
4. **Production-ready image:** use a multi-stage build, a non-root runtime user, a `.dockerignore`, and a health check.
5. **Publish safely:** build and test an image in CI, scan it, and publish it to a registry without exposing credentials.

For every project, document how to build, run, test, inspect logs, and clean up. Mark destructive commands clearly and keep real secrets out of the repository.

## Quick command reference

```bash
docker run --name <name> -d -p <host-port>:<container-port> <image>
docker ps                         # Running containers
docker ps -a                      # All containers
docker logs -f <container>        # Follow logs
docker exec -it <container> sh    # Open a shell if available
docker stop <container>
docker rm <container>
docker image ls
docker build -t <name>:<tag> .
docker image rm <image>
docker volume ls
docker network ls
docker system df                   # Disk usage
docker compose up -d
docker compose logs -f
docker compose down
```

Review before running cleanup commands: `docker system prune` and especially volume-removal options can delete data you still need.

## Glossary

- **Build context:** Files made available to the image builder for a build.
- **Layer:** A filesystem change recorded as part of an image.
- **Bind mount:** A mapping between a host path and a container path.
- **Named volume:** Docker-managed persistent storage.
- **Port mapping:** Forwarding a host port to a container port.
- **Tag:** A human-readable image reference label; it may be mutable.
- **Health check:** A command or probe that reports whether a service is healthy.
- **Orchestrator:** A system that schedules and manages containers across one or more hosts.

## Further learning

- [Docker documentation](https://docs.docker.com/)
- [Docker Get Started](https://docs.docker.com/get-started/)
- [Dockerfile reference](https://docs.docker.com/reference/dockerfile/)
- [Docker Compose documentation](https://docs.docker.com/compose/)
- [Docker security](https://docs.docker.com/engine/security/)

---

This repository is a learning resource. Adapt examples to your application and environment, and verify current official documentation before relying on platform-specific behavior.
