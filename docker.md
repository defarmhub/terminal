# Docker

## Install

### macOS

Download [Docker Desktop](https://www.docker.com/products/docker-desktop/) or:

```bash
brew install --cask docker
```

### Ubuntu/Debian

```bash
# Official install script
curl -fsSL https://get.docker.com | sh

# Run without sudo
sudo usermod -aG docker $USER
# Then log out and back in

# Verify
docker --version
docker compose version
```

## Core concepts

- **Image** — a read-only template (like a class)
- **Container** — a running instance of an image (like an object)
- **Volume** — persistent storage that survives container restarts
- **Network** — how containers talk to each other
- **Dockerfile** — recipe to build an image
- **docker-compose.yml** — recipe to run multiple containers together

## Essential commands

### Images

```bash
docker images                       # list images
docker pull nginx                   # download image
docker build -t myapp .             # build from Dockerfile
docker rmi image_name               # remove image
docker image prune                  # remove unused images
```

### Containers

```bash
docker ps                           # running containers
docker ps -a                        # all containers (including stopped)
docker run -d --name web nginx      # run in background
docker run -it ubuntu bash          # interactive shell
docker run -p 8080:80 nginx         # map port 8080 (host) -> 80 (container)
docker run -v $(pwd):/app node      # mount current dir to /app
docker stop web                     # stop container
docker start web                    # start stopped container
docker rm web                       # remove container
docker logs web                     # view logs
docker logs -f web                  # follow logs (like tail -f)
docker exec -it web bash            # shell into running container
docker inspect web                  # detailed info (IP, mounts, etc)
```

### Cleanup

```bash
docker system prune                 # remove stopped containers, unused networks, dangling images
docker system prune -a              # also remove all unused images (not just dangling)
docker volume prune                 # remove unused volumes
docker system df                    # show disk usage
```

## Docker Compose

Compose defines multi-container apps in a YAML file.

### Example `docker-compose.yml`

```yaml
services:
  web:
    build: .
    ports:
      - "3000:3000"
    volumes:
      - .:/app
    environment:
      - NODE_ENV=development
    depends_on:
      - db

  db:
    image: postgres:16
    environment:
      POSTGRES_PASSWORD: secret
      POSTGRES_DB: myapp
    volumes:
      - pgdata:/var/lib/postgresql/data
    ports:
      - "5432:5432"

volumes:
  pgdata:
```

### Compose commands

```bash
docker compose up                   # start all services
docker compose up -d                # start in background
docker compose up --build           # rebuild images first
docker compose down                 # stop and remove containers
docker compose down -v              # also remove volumes
docker compose ps                   # list running services
docker compose logs -f web          # follow logs for "web"
docker compose exec web bash        # shell into "web"
docker compose pull                 # pull latest images
```

## Dockerfile basics

```dockerfile
FROM node:22-alpine

WORKDIR /app

# Copy dependency files first (better cache)
COPY package.json package-lock.json ./
RUN npm ci

# Copy rest of code
COPY . .

EXPOSE 3000

CMD ["node", "server.js"]
```

### .dockerignore

```
node_modules
.git
.env
```

## Networking

```bash
docker network ls                   # list networks
docker network create mynet         # create network
docker run --network mynet ...      # attach container to network
```

Containers on the same compose file or network can reach each other by service name (e.g., `db:5432`).

## Volumes

```bash
docker volume ls                    # list volumes
docker volume create mydata         # create named volume
docker run -v mydata:/data ...      # use named volume
docker run -v $(pwd):/app ...       # bind mount (host dir)
```

## Useful patterns

```bash
# One-off command in a fresh container
docker run --rm -it python:3.12 python -c "print('hello')"

# Run a database for local dev
docker run -d --name pg \
  -e POSTGRES_PASSWORD=dev \
  -p 5432:5432 \
  postgres:16

# Check what's eating disk
docker system df
```
