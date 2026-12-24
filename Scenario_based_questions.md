# Docker Interview Scenarios

## 1. Container exits immediately after starting

A container runs only as long as its main process (PID 1). Check the logs and exit code.

```bash
docker ps -a
docker logs <container>
docker inspect <container> --format '{{.State.ExitCode}} {{.Config.Cmd}}'
```

## 2. Container is running but the application is inaccessible

Check the port mapping, and that the app listens on `0.0.0.0`, not `127.0.0.1`.

```bash
docker port <container>
docker logs <container>
docker run -d -p 8080:80 myapp
```

## 3. Container is consuming 100% CPU

Find the busy process first. A CPU limit contains the problem but doesn't fix it.

```bash
docker stats
docker top <container>
docker update --cpus="1.5" <container>
```

## 4. Container is OOMKilled

Exit code 137 means SIGKILL, so confirm it was OOM. Check for memory leaks before raising the limit.

```bash
docker inspect <container> --format '{{.State.OOMKilled}}'
docker stats
docker run --memory=512m --memory-swap=512m myapp
```

## 5. Data is lost when the container is recreated

The writable layer survives a restart but is deleted with the container. Use a volume.

```bash
docker volume create appdata
docker run -d -v appdata:/data myapp
```

## 6. Two containers can't talk to each other

The default bridge has no name-based DNS. Put both on a user-defined network and connect by container name.

```bash
docker network create appnet
docker run -d --name db --network appnet -e POSTGRES_PASSWORD=example postgres:16
docker run -d --name api --network appnet myapp
```

## 7. "Port is already allocated"

Another container or host process holds the port. Stop it or map a different one.

```bash
docker ps --filter "publish=8080"
sudo ss -ltnp | grep 8080
docker run -d -p 8081:80 myapp
```

## 8. Image is too large

Use a multi-stage build, a small base image and a `.dockerignore`.

```dockerfile
FROM node:22-alpine AS build
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM nginx:alpine
COPY --from=build /app/dist /usr/share/nginx/html
```

## 9. Builds are slow because dependencies reinstall every time

Copy the dependency file before the source code so the layer stays cached.

```dockerfile
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY . .
```

## 10. App starts before the database is ready

`depends_on` alone waits for the container to start, not to be ready. Add a health check.

```yaml
services:
  db:
    image: postgres:16
    environment:
      POSTGRES_PASSWORD: example
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 5s
      retries: 5
  api:
    build: .
    depends_on:
      db:
        condition: service_healthy
```

## 11. Host disk is full

See what's using space before pruning. `prune -a` removes all unused images.

```bash
docker system df
docker image prune -a
docker builder prune
```

Also rotate logs:

```bash
docker run -d --log-opt max-size=10m --log-opt max-file=3 myapp
```

## 12. `docker stop` takes 10 seconds

PID 1 isn't handling SIGTERM, so Docker kills it after the timeout. Use the exec form and handle the signal in the app, or add `--init`.

```dockerfile
CMD ["node", "server.js"]
```

## 13. Secrets are baked into the image

`ENV`, `ARG` and copied files can be recovered from the image. Rotate any exposed secret, then use build secrets or inject at runtime.

```bash
docker history --no-trunc myapp
docker build --secret id=npmrc,src=$HOME/.npmrc .
```
