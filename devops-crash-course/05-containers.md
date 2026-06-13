# Module 5 — Containers (Docker)

> Containers are the unit of modern deployment. Master Docker before Kubernetes — k8s just orchestrates containers, so this is the prerequisite. Expect heavy Docker questioning in every interview.

Topics: Why containers exist · Docker architecture · Images · Containers · Volumes · Networks · Docker Compose · plus a full app build, Dockerfile best practices, and debugging.

---

## 5.1 Why containers exist

**What it is.** A container packages an app **with all its dependencies** (libraries, runtime, config) into a single, portable, isolated unit that runs the same everywhere.

**The problem they solve:** *"It works on my machine."* Apps behaved differently across dev/staging/prod due to environment differences. Containers eliminate that by shipping the environment *with* the app.

**Containers vs Virtual Machines (the #1 container interview question):**

| | Container | VM |
|---|-----------|-----|
| Isolation | Process-level (shares host kernel) | Full OS (own kernel) |
| Size | MBs | GBs |
| Startup | Milliseconds–seconds | Minutes |
| Overhead | Minimal | Heavy (hypervisor + guest OS) |
| Density | Hundreds per host | Few per host |

> 💡 Containers **share the host OS kernel** and isolate via Linux primitives: **namespaces** (isolation — PID, network, mount, user) and **cgroups** (resource limits — CPU, memory). VMs virtualize hardware and run a full guest OS. This is *the* answer interviewers want.

**Why companies use them.** Portability, consistency, density/efficiency, fast startup, fits microservices, foundation for k8s, immutable deployments.

**🎯 Interview questions.** "Container vs VM?" · "How do containers achieve isolation?" (namespaces + cgroups) · "Do containers have their own OS?" (no — share host kernel; the image bundles userland libs) · "Are containers more secure than VMs?" (weaker isolation — shared kernel; trade-off).

---

## 5.2 Docker Architecture

**Components:**
- **Docker CLI** (`docker`) — what you type.
- **Docker daemon (`dockerd`)** — the engine that builds/runs/manages containers.
- **REST API** — CLI ↔ daemon.
- **Images** — read-only templates.
- **Containers** — running instances of images.
- **Registry** — stores images (Docker Hub, GHCR, AWS ECR).
- **containerd / runc** — the lower-level runtime the daemon uses (OCI standard).

```
docker CLI → dockerd (daemon) → containerd → runc → container (process)
                              ↘ pulls/pushes images ↔ Registry
```

**Image vs Container (key distinction):** An **image** is the blueprint (read-only, layered). A **container** is a running (or stopped) instance of an image with a thin writable layer on top. *Class vs object*, *recipe vs cake*.

**🎯 Interview questions.** "Walk me through Docker's architecture." · "Image vs container?" · "What's a registry?" · "What is containerd/runc?" · "What's the writable layer?".

---

## 5.3 Images

**What it is.** A layered, read-only filesystem snapshot built from a **Dockerfile**. Each instruction creates a **layer**; layers are cached and shared between images (storage + build efficiency).

**Essential commands:**
```bash
docker pull nginx:1.27           # download image
docker images                    # list local images
docker build -t myapp:1.0 .      # build from Dockerfile in .
docker tag myapp:1.0 user/myapp:1.0
docker push user/myapp:1.0       # push to registry
docker rmi myapp:1.0             # remove image
docker history myapp:1.0         # see layers
docker image prune -a            # clean unused images
```
**Tags:** `repo:tag` (e.g. `myapp:1.0`). `latest` is just a default tag — **don't rely on it in production** (it's not "newest", it's mutable and ambiguous). Pin versions / use immutable tags (commit SHA).

**Layer caching:** Docker reuses cached layers if an instruction + its inputs are unchanged. Order Dockerfile instructions **least-changing first** (e.g., copy dependency manifests and install *before* copying source) so caches survive code edits.

**🎯 Interview questions.** "What's an image layer?" · "How does layer caching work and how do you optimize it?" · "Why avoid `latest` in prod?" · "What's a base image?" (the `FROM`).

---

## 5.4 Containers (lifecycle)

```bash
docker run -d --name web -p 8080:80 nginx        # run detached, map host:container port
docker run -it ubuntu bash                        # interactive shell
docker ps                                          # running containers
docker ps -a                                        # all (incl stopped)
docker stop web / docker start web / docker restart web
docker rm web                                       # remove (stopped)
docker rm -f web                                    # force remove
docker logs -f web                                  # view/follow logs
docker exec -it web bash                            # shell INTO a running container
docker inspect web                                  # full JSON details
docker stats                                        # live resource usage
docker cp web:/etc/nginx/nginx.conf .              # copy file out
docker run -e ENV=prod --env-file .env myapp        # env vars
docker run --memory=512m --cpus=1 myapp             # resource limits (cgroups)
docker run --restart=unless-stopped myapp           # restart policy
```
**`-p host:container`** publishes a port. **`-d`** detached. **`-it`** interactive TTY. **`--rm`** auto-remove on exit.

**🎯 Interview questions.** "`docker run` vs `docker start`?" (run = create+start new; start = restart existing) · "How do you get a shell in a running container?" (`docker exec -it`) · "`exec` vs `attach`?" (exec = new process; attach = connect to PID 1) · "How do you set resource limits?" · "What's a restart policy?".

---

## 5.5 Volumes (persistent data)

**What it is.** Containers are **ephemeral** — data inside dies with the container. **Volumes** persist data outside the container's lifecycle.

**Types:**
- **Named volumes** (managed by Docker, preferred for data): `docker volume create data; docker run -v data:/var/lib/mysql mysql`
- **Bind mounts** (map a host path, great for dev): `docker run -v $(pwd):/app node`
- **tmpfs** (in-memory, ephemeral).

```bash
docker volume create dbdata
docker volume ls
docker run -v dbdata:/var/lib/postgresql/data postgres
docker run -v $(pwd)/code:/app myapp     # bind mount for live dev
docker volume inspect dbdata
docker volume prune                      # remove unused
```

**Why it matters.** Databases, uploads, anything stateful needs volumes. Losing data because you didn't mount a volume is a classic painful lesson.

**🎯 Interview questions.** "Why are volumes needed?" (containers are ephemeral) · "Named volume vs bind mount?" (Docker-managed/portable vs host-path/dev) · "Where does container data go without a volume?" (writable layer, lost on removal) · "How do you persist a database in Docker?".

---

## 5.6 Networks

**What it is.** Docker networking lets containers talk to each other and the outside world.

**Network drivers:**
- **bridge** (default) — private internal network on the host; containers on the same user-defined bridge can reach each other **by name** (built-in DNS).
- **host** — container shares host's network stack (no isolation, no port mapping needed).
- **none** — no networking.
- **overlay** — multi-host networking (Swarm/clusters).

```bash
docker network create appnet
docker run -d --name db --network appnet postgres
docker run -d --name api --network appnet myapi   # api can reach "db:5432" by name
docker network ls
docker network inspect appnet
```

> 💡 On a **user-defined bridge network**, containers resolve each other by **container name** via Docker's embedded DNS. On the *default* bridge they can't (only by IP / legacy `--link`). Common interview gotcha.

**Port publishing** (`-p 8080:80`) exposes a container port to the host. Inside a network, containers use the *container* port directly.

**🎯 Interview questions.** "Docker network types?" · "How do containers communicate by name?" (user-defined bridge + DNS) · "host vs bridge network?" · "Difference between EXPOSE and `-p`?" (EXPOSE = documentation/metadata; `-p` actually publishes).

---

## 5.7 Dockerfile & best practices

**A good Dockerfile (multi-stage, for a Node app):**
```dockerfile
# ---- Build stage ----
FROM node:20-alpine AS build
WORKDIR /app
COPY package*.json ./        # copy manifests first (cache-friendly)
RUN npm ci                    # install deps (cached unless manifests change)
COPY . .
RUN npm run build

# ---- Runtime stage ----
FROM node:20-alpine AS runtime
WORKDIR /app
ENV NODE_ENV=production
# create + use a non-root user
RUN addgroup -S app && adduser -S app -G app
COPY package*.json ./
RUN npm ci --omit=dev
COPY --from=build /app/dist ./dist     # copy only built artifacts
USER app                                # don't run as root!
EXPOSE 3000
HEALTHCHECK --interval=30s --timeout=3s CMD wget -qO- http://localhost:3000/health || exit 1
CMD ["node", "dist/server.js"]
```

**Key instructions:** `FROM` (base), `WORKDIR`, `COPY`/`ADD` (prefer COPY), `RUN` (build-time command), `ENV`, `ARG` (build-time var), `EXPOSE`, `CMD` (default command), `ENTRYPOINT` (the executable), `HEALTHCHECK`, `USER`.

**`CMD` vs `ENTRYPOINT`:** ENTRYPOINT is the fixed executable; CMD is the default arguments (overridable). Common pattern: `ENTRYPOINT ["python"]` + `CMD ["app.py"]`.

**✅ Dockerfile best practices (interview & real):**
1. **Use small base images** — `alpine`, `slim`, or distroless → smaller, fewer CVEs.
2. **Multi-stage builds** — build with full toolchain, ship only the artifact → tiny final image.
3. **Order layers least→most changing** — deps before source for cache hits.
4. **Combine `RUN` commands** with `&&` and clean caches in the same layer (`apt-get clean`, `rm -rf /var/lib/apt/lists/*`).
5. **`.dockerignore`** — exclude `node_modules`, `.git`, secrets from the build context.
6. **Run as non-root** (`USER`).
7. **Pin versions** (base image + deps); avoid `latest`.
8. **One process per container** (let the orchestrator handle the rest).
9. **No secrets in the image** (they persist in layers — use build secrets / runtime env).
10. **Add a `HEALTHCHECK`.**

**🎯 Interview questions.** "What is a multi-stage build and why?" (smaller, more secure images) · "CMD vs ENTRYPOINT?" · "COPY vs ADD?" (ADD has extra magic — auto-extract/URL; prefer COPY) · "How do you reduce image size?" · "Why run as non-root?" · "What is `.dockerignore`?" · "How do layers and caching affect build speed?".

**⚠️ Beginner mistakes.** Using huge base images (`ubuntu` for a static binary); putting `COPY . .` before installing deps (kills cache); running as root; baking secrets into images; not using `.dockerignore` (slow builds, leaked files); using `latest`.

---

## 5.8 Docker Compose

**What it is.** Define and run **multi-container** apps with a single YAML file (`compose.yaml`) and one command. Perfect for local dev and small deployments.

### Complete app: web + API + Postgres + Redis
`compose.yaml`:
```yaml
services:
  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_USER: app
      POSTGRES_PASSWORD: ${DB_PASSWORD}    # from .env
      POSTGRES_DB: appdb
    volumes:
      - dbdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U app"]
      interval: 5s
      retries: 5

  redis:
    image: redis:7-alpine

  api:
    build: ./api
    environment:
      DATABASE_URL: postgres://app:${DB_PASSWORD}@db:5432/appdb
      REDIS_URL: redis://redis:6379
    depends_on:
      db:
        condition: service_healthy
      redis:
        condition: service_started
    ports:
      - "3000:3000"

  web:
    build: ./web
    ports:
      - "8080:80"
    depends_on:
      - api

volumes:
  dbdata:
```
**Commands:**
```bash
docker compose up -d           # build/start everything detached
docker compose ps              # status
docker compose logs -f api     # logs for one service
docker compose exec api sh     # shell into a service
docker compose down            # stop + remove (add -v to delete volumes)
docker compose build           # rebuild images
docker compose up --scale api=3   # scale a service
```

**Why it matters.** This is your local development environment and a great teaching tool for service dependencies. Services reach each other by **service name** (`db`, `redis`) thanks to Compose's network + DNS.

**🎯 Interview questions.** "What's Docker Compose for?" · "How do services find each other?" (service name DNS on the Compose network) · "What does `depends_on` do — and what doesn't it do?" (controls start order, NOT readiness — use healthchecks) · "Compose vs Kubernetes?" (single-host dev/simple vs multi-host production orchestration).

---

## 5.9 Debugging containers

A systematic toolkit (asked in interviews as "container won't start — what do you do?"):
```bash
docker ps -a                       # is it running or exited? exit code?
docker logs <container>            # #1 first look — app errors/stack traces
docker logs --tail 100 -f <c>
docker inspect <container>         # config, mounts, env, network, exit code
docker exec -it <container> sh     # poke around inside (if running)
docker stats                       # CPU/mem (OOM?)
docker events                      # daemon-level events
docker run --entrypoint sh -it <image>   # override entrypoint to debug a crashing image
```
**Common failures & causes:**
- **Container exits immediately** → main process finished/crashed (check `logs`, exit code; CMD wrong; no long-running process; `it` not used for shell).
- **Exit code 137** → OOM killed (raise memory / fix leak) or SIGKILL.
- **Exit code 1/126/127** → app error / not executable / command not found.
- **Port not reachable** → forgot `-p`, app bound to `127.0.0.1` instead of `0.0.0.0`, wrong port.
- **Can't reach another container** → not on the same user-defined network / wrong name.
- **Permission denied on volume** → UID mismatch / SELinux / non-root user can't write the mount.
- **Image huge / slow build** → no multi-stage, no `.dockerignore`, bad layer order.

> 💡 "App works locally but not in container" → almost always: binding to localhost not `0.0.0.0`, missing env var, or a path/permission difference.

**🎯 Interview questions.** "Container exits immediately — how do you debug?" · "What's exit code 137?" (OOM/SIGKILL) · "App in container unreachable from host — causes?" · "How do you debug an image whose entrypoint crashes?" (override entrypoint to a shell).

---

## Module 5 capstone — build a complete application
1. Write a small API (Node/Python/Go) with a `/health` endpoint that talks to Postgres + Redis.
2. Write a **multi-stage Dockerfile** (non-root, small base, healthcheck, `.dockerignore`).
3. Write a **compose.yaml** wiring API + web + Postgres + Redis with named volumes and healthchecks.
4. `docker compose up`, verify the stack, persist DB data across restarts.
5. Push the API image to GHCR/Docker Hub tagged with a version.
6. Practice the debugging toolkit: intentionally break the port binding and the DB URL and diagnose each.

## Module 5 checklist
- [ ] Explain containers vs VMs (namespaces/cgroups).
- [ ] Explain Docker architecture and image vs container.
- [ ] Build optimized multi-stage images; explain caching.
- [ ] Persist data with volumes; explain named vs bind mounts.
- [ ] Connect containers via user-defined networks (DNS by name).
- [ ] Write a real Docker Compose stack with healthchecks/depends_on.
- [ ] Debug a failing container methodically (logs, inspect, exec, exit codes).
- [ ] List Dockerfile best practices from memory.

Next → [06-kubernetes.md](./06-kubernetes.md)
