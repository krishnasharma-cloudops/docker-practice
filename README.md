# Docker Practice

A hands-on guide to learning Docker fundamentals: running containers, building images, managing persistent data, and using Docker Compose.

## Prerequisites

- [Docker Desktop](https://www.docker.com/products/docker-desktop/) (Windows or macOS), or Docker Engine (Linux)
- Docker Compose v2, included with current Docker Desktop and Docker Engine installations

Check your installation:

```bash
docker --version
docker compose version
```

## 1. Run your first container

Download and run Docker's test image:

```bash
docker run hello-world
```

Run an Nginx web server in the background and publish it on port 8080:

```bash
docker run --name practice-web -d -p 8080:80 nginx
```

Open <http://localhost:8080> in your browser. Useful commands:

```bash
docker ps                  # List running containers
docker ps -a               # List all containers
docker logs practice-web   # View container logs
docker stop practice-web   # Stop the container
docker rm practice-web     # Remove the stopped container
```

## 2. Build an image

Create a file named `index.html`:

```html
<h1>Hello from Docker!</h1>
<p>This page is served by an image built from this project.</p>
```

Create a `Dockerfile` in the same directory:

```dockerfile
FROM nginx:alpine
COPY index.html /usr/share/nginx/html/index.html
```

Build the image and run a container from it:

```bash
docker build -t docker-practice-web .
docker run --name practice-built-web -d -p 8080:80 docker-practice-web
```

Visit <http://localhost:8080>, then clean up:

```bash
docker stop practice-built-web
docker rm practice-built-web
```

## 3. Use Docker Compose

Save this as `compose.yaml` to run the same web server with Compose:

```yaml
services:
  web:
    image: nginx:alpine
    ports:
      - "8080:80"
```

Start and stop the service with:

```bash
docker compose up -d
docker compose ps
docker compose logs
docker compose down
```

## 4. Persist data with a volume

A named volume keeps data separate from a container's writable layer. This example starts a database and stores its data in a Docker-managed volume:

```bash
docker volume create practice-data
docker run --name practice-db -d \
  -e MYSQL_ROOT_PASSWORD=practice-password \
  -v practice-data:/var/lib/mysql \
  mysql:8
```

> This password is for local practice only. Do not use it for production or commit real credentials to a repository.

Inspect the volume and remove the practice container when finished:

```bash
docker volume inspect practice-data
docker stop practice-db
docker rm practice-db
```

The volume remains until you explicitly remove it:

```bash
docker volume rm practice-data
```

## Handy Docker commands

```bash
docker images                 # List local images
docker pull nginx:alpine      # Download an image
docker inspect practice-web   # Inspect a container or image
docker image rm nginx:alpine  # Remove an image
docker system df              # Show Docker disk usage
```

## Suggested learning path

1. Run and inspect containers; practice starting, stopping, and removing them.
2. Build an image from a `Dockerfile` and experiment with `COPY` and `FROM`.
3. Publish ports and compare container ports with host ports.
4. Use named volumes to keep data beyond a container's lifetime.
5. Define and manage multiple services with Docker Compose.

## Notes

- The commands above use port `8080`; if it is already in use, replace it with another available host port.
- Remove containers before reusing a container name.
- Avoid storing secrets in Dockerfiles, Compose files, or source control.
