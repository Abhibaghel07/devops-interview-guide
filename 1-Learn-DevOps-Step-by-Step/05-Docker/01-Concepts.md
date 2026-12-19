# 01 - Docker and Containers: Concepts

Each concept below follows the same pattern:

- **In simple words**: a short explanation with an analogy
- **How it works**: the important details
- **Example**: commands or a Dockerfile
- **Why it matters in DevOps / how it connects**: the link to CI/CD, Kubernetes, and security

Concepts go from basic to advanced. Read them in order the first time.

---

## Part 1: Foundations

### Why containers

**In simple words:** A container packages an application together with everything it needs (libraries, runtime, config) so it runs the same way everywhere. Think of a shipping container: the ship does not care what is inside, it only needs the standard box shape.

**How it works:**
- Before containers, teams said "it works on my machine". The server had a different OS version, Python version, or library version.
- A container image freezes the app and its dependencies into one artifact.
- The same image runs on a laptop, in CI, in staging, and in production.
- Containers start in milliseconds to seconds because they do not boot a full operating system.
- Many containers can share one host, so you use hardware more efficiently.

**Example:**
```bash
# Run a specific version of Python without installing it on your machine
docker run --rm python:3.12-slim python -c "import sys; print(sys.version)"
```

**Why it matters in DevOps / how it connects:** Containers give you one immutable artifact that moves through the whole pipeline: build once, test it, scan it, then promote the exact same image to production. This is the base for CI/CD, microservices, and Kubernetes.

---

### Containers vs virtual machines

**In simple words:** A virtual machine (VM) is a full computer inside a computer, with its own kernel. A container is just an isolated process that shares the host kernel. A VM is like a separate house; a container is like an apartment in a shared building.

**How it works:**
- VM: hardware -> hypervisor (KVM, Hyper-V, ESXi) -> guest OS with its own kernel -> app.
- Container: hardware -> host OS kernel -> container runtime -> isolated processes.
- VMs are measured in GBs and boot in tens of seconds or minutes. Containers are often MBs and start in under a second.
- VMs give stronger isolation (separate kernel). Containers give weaker isolation (shared kernel), so a kernel bug can affect all containers.
- Linux containers need a Linux kernel. On Windows and macOS, Docker Desktop runs a small Linux VM in the background.
- They are not enemies: in the cloud, containers usually run inside VMs (for example, EC2 nodes in an EKS cluster).

| | Virtual machine | Container |
|---|---|---|
| Kernel | Own guest kernel | Shares host kernel |
| Size | GBs | MBs |
| Start time | Tens of seconds to minutes | Milliseconds to seconds |
| Isolation | Strong (hardware level) | Process level (namespaces, cgroups) |
| Typical use | Different OS, strong isolation, legacy apps | Microservices, CI jobs, cloud-native apps |

**Example:**
```bash
# A container is just a process on the host (Linux host)
docker run -d --name web nginx:1.27-alpine
ps -ef | grep "nginx: master"     # you can see it from the host
docker top web                    # same process, seen through Docker
```

**Why it matters in DevOps / how it connects:** Knowing the difference helps you choose the right tool. Sandboxed runtimes such as gVisor and Kata Containers (lightweight VMs) exist to add stronger isolation when you run untrusted workloads in Kubernetes.

---

### How containers work: namespaces

**In simple words:** Namespaces control what a process can **see**. Each container gets its own "view" of the system, like wearing glasses that only show your own room.

**How it works:**
- Linux namespaces isolate system resources. The main ones:
  - `pid`: the container has its own process tree; its first process is PID 1.
  - `net`: its own network interfaces, IP addresses, routing table, ports.
  - `mnt`: its own mount points and root filesystem.
  - `uts`: its own hostname.
  - `ipc`: its own shared memory and message queues.
  - `user`: maps user IDs inside to different IDs outside (root inside can be non-root outside).
  - `cgroup`: its own view of the cgroup tree.
- The kernel calls `clone()` / `unshare()` / `setns()` to create or join namespaces.
- `docker exec` works by joining the namespaces of an existing container.

**Example:**
```bash
docker run --rm alpine ps aux          # only shows processes inside the container
docker run --rm alpine hostname        # random container hostname

# On a Linux host, create a PID namespace yourself without Docker
sudo unshare --pid --fork --mount-proc sh -c 'ps aux'
```

**Why it matters in DevOps / how it connects:** In Kubernetes, all containers in a Pod share the same network namespace. That is why they can talk over `localhost`. Options like `--network host` or `hostPID: true` remove isolation and are security risks.

---

### How containers work: cgroups

**In simple words:** Control groups (cgroups) control how much a process can **use**: CPU, memory, disk I/O, and number of processes. Namespaces are the walls; cgroups are the electricity and water meters with limits.

**How it works:**
- The kernel groups processes and applies limits and accounting to the group.
- Memory limit: if the container uses more than the limit, the kernel OOM killer kills a process (exit code 137).
- CPU limit: the container is throttled, not killed.
- PIDs limit: stops fork bombs.
- Modern Linux distributions use cgroup v2 (one unified hierarchy). Docker supports both v1 and v2.

**Example:**
```bash
docker run -d --name limited --memory 256m --cpus 0.5 --pids-limit 100 nginx:1.27-alpine
docker stats --no-stream limited
docker inspect -f '{{.HostConfig.Memory}} {{.HostConfig.NanoCpus}}' limited
```

**Why it matters in DevOps / how it connects:** Kubernetes `resources.requests` and `resources.limits` are implemented with cgroups. An `OOMKilled` Pod is the same kernel OOM kill you see in Docker.

---

### How containers work: union / overlay filesystem

**In simple words:** An image is a stack of read-only layers. When a container starts, Docker adds one thin writable layer on top. It is like stacking transparent sheets: you see all of them together, but you only write on the top sheet.

**How it works:**
- Docker's default storage driver on Linux is `overlay2` (OverlayFS).
- Lower layers (`lowerdir`) are the read-only image layers. The upper layer (`upperdir`) is the writable container layer. The merged view is what the container sees.
- Copy-on-write: when a container changes a file from a lower layer, the file is copied up to the writable layer first, then changed.
- Deleting a file in the container creates a "whiteout" marker; the file still exists in the lower layer.
- Many containers from the same image share the same read-only layers, which saves disk space.
- The writable layer is deleted when the container is removed. That is why you need volumes for data.

**Example:**
```bash
docker info --format '{{.Driver}}'                 # usually overlay2
docker run -d --name c1 nginx:1.27-alpine
docker exec c1 sh -c 'echo hello > /tmp/new.txt'
docker diff c1                                     # A = added, C = changed, D = deleted
docker inspect -f '{{json .GraphDriver.Data}}' c1  # shows LowerDir, UpperDir, MergedDir
```

**Why it matters in DevOps / how it connects:** Understanding layers explains image size, build caching, and why "deleting a file in a later layer does not make the image smaller". It also explains why containers should be treated as disposable (stateless).

---

### OCI (Open Container Initiative)

**In simple words:** OCI is a set of open standards for containers, so images and runtimes from different vendors work together. It is like the standard size of a shipping container that every port accepts.

**How it works:**
- **Image spec**: the format of an image (manifest, config, layers as tar files, media types).
- **Runtime spec**: how to run a container from a filesystem bundle plus a `config.json`. `runc` is the reference implementation.
- **Distribution spec**: the HTTP API to push and pull images to/from a registry.
- An image built by Docker can be run by containerd, CRI-O, Podman, or Kubernetes, because they all follow OCI.
- Registries can also store other OCI artifacts: Helm charts, SBOMs, signatures.

**Example:**
```bash
# Look at an image manifest (multi-platform index)
docker buildx imagetools inspect nginx:1.27-alpine
```

**Why it matters in DevOps / how it connects:** Kubernetes removed "dockershim" in version 1.24, but Docker-built images still work in Kubernetes. The reason is OCI: the image format is a standard, not a Docker-only format.

---

### Docker architecture (CLI, dockerd, containerd, runc)

**In simple words:** Docker is several programs working together. The CLI is the remote control, `dockerd` is the manager, `containerd` is the supervisor of containers, and `runc` is the worker that actually creates the container and then leaves.

**How it works:**
- `docker` CLI: sends REST API calls to the daemon over a Unix socket (`/var/run/docker.sock`) or TCP.
- `dockerd` (Docker Engine): handles the API, image builds (via BuildKit), networks, volumes, and logging.
- `containerd`: a CNCF-graduated runtime that manages the container lifecycle, image pull/storage, and snapshots.
- `containerd-shim-runc-v2`: one shim per container; it keeps the container running even if containerd or dockerd restarts, and holds its stdio and exit code.
- `runc`: low-level OCI runtime; it sets up namespaces and cgroups, starts the process, then exits.
- Registry: where images are stored (Docker Hub, ECR, Harbor, etc.).

```
docker CLI --(REST API)--> dockerd --(gRPC)--> containerd --> shim --> runc --> your process
```

**Example:**
```bash
docker version            # shows Client and Server (Engine, containerd, runc) versions
docker info               # storage driver, cgroup driver, cgroup version, runtimes
ls -l /var/run/docker.sock
```

**Why it matters in DevOps / how it connects:** Kubernetes nodes usually run containerd directly (through the CRI plugin) without dockerd. Also, access to `/var/run/docker.sock` equals root access on the host, so never mount it into untrusted containers or CI jobs without care.

---

### Images vs containers

**In simple words:** An image is a read-only template; a container is a running (or stopped) instance of that image. An image is like a class in programming, and a container is like an object created from that class.

**How it works:**
- Image = layers + config (default command, env vars, user, exposed ports, labels).
- Container = image layers + a writable layer + runtime settings (name, network, volumes, limits) + a process.
- You can run many containers from one image.
- Container states: created, running, paused, restarting, exited, dead.
- Stopped containers still use disk until you remove them (`docker rm`, or `--rm` on run).

**Example:**
```bash
docker pull nginx:1.27-alpine
docker image ls
docker run -d --name web1 -p 8081:80 nginx:1.27-alpine
docker run -d --name web2 -p 8082:80 nginx:1.27-alpine
docker ps -a
docker rm -f web1 web2
```

**Why it matters in DevOps / how it connects:** In CI/CD, you build and store images. In production, an orchestrator (Kubernetes, ECS) creates and replaces containers from those images. Containers are cattle, not pets.

---

### Basic container lifecycle commands

**In simple words:** A small set of commands lets you start, stop, look at, and remove containers.

**How it works:**
- `docker run` = `docker create` + `docker start` (and pulls the image if needed).
- `-d` runs in the background (detached). `-it` gives an interactive terminal.
- `-p HOST:CONTAINER` publishes a port. `--name` gives a fixed name. `--rm` deletes the container on exit.
- `docker stop` sends SIGTERM, waits (default 10 seconds), then sends SIGKILL.
- `docker kill` sends SIGKILL immediately (or another signal with `--signal`).

**Example:**
```bash
docker run -d --name web -p 8080:80 nginx:1.27-alpine
curl -I http://localhost:8080
docker logs web
docker stop web && docker start web
docker rm -f web
docker run -it --rm ubuntu:24.04 bash    # interactive shell, removed on exit
```

**Why it matters in DevOps / how it connects:** These commands are the daily tools for local development and for debugging. Kubernetes has matching ideas: `kubectl logs`, `kubectl exec`, and graceful termination with `terminationGracePeriodSeconds`.

---

## Part 2: Images and the Dockerfile

### Image layers and build cache

**In simple words:** Each instruction in a Dockerfile that changes files creates a new layer. Docker remembers (caches) layers, so if nothing changed, it reuses them instead of rebuilding. It is like a recipe where you keep already-cooked steps in the fridge.

**How it works:**
- `RUN`, `COPY`, and `ADD` create filesystem layers. Other instructions (`ENV`, `CMD`, `EXPOSE`, `LABEL`) only change image metadata.
- Cache rule: if an instruction and its inputs are the same as before, the cached layer is reused.
- For `COPY`/`ADD`, Docker checks the content (checksums) of the copied files.
- For `RUN`, Docker checks only the command text, not what it downloads. `RUN apt-get update` can be cached with old data.
- Once one layer changes, **all layers after it are rebuilt**. So put things that change rarely at the top and things that change often (your source code) at the bottom.
- Deleting files in a later layer does not shrink earlier layers. Clean up in the **same** `RUN` instruction.

**Example:**
```dockerfile
# Good order: dependencies first, code last
FROM python:3.12-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
CMD ["python", "app.py"]
```
```bash
docker history myapp:1.0          # see layers and their sizes
docker build --no-cache -t myapp:1.0 .   # ignore cache completely
```

**Why it matters in DevOps / how it connects:** Good layer order can turn a 5-minute CI build into a 20-second build. In CI, you can share cache between runs with BuildKit cache exports (`--cache-from` / `--cache-to`).

---

### Dockerfile basics

**In simple words:** A Dockerfile is a text file with step-by-step instructions to build an image. It is the "source code" of your image.

**How it works:**
- Instructions run from top to bottom.
- `docker build -t name:tag .` sends the **build context** (the `.` folder) to the builder and runs the instructions.
- Use `-f` to point to a different Dockerfile name.
- The first line can be a parser directive like `# syntax=docker/dockerfile:1` to use the latest stable Dockerfile frontend features.

**Example:**
```dockerfile
# syntax=docker/dockerfile:1
FROM node:22-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --omit=dev
COPY . .
EXPOSE 3000
USER node
CMD ["node", "server.js"]
```
```bash
docker build -t myapp:1.0 .
docker build -f docker/Dockerfile.prod -t myapp:prod .
```

**Why it matters in DevOps / how it connects:** The Dockerfile lives in Git next to the code, so the build environment is versioned and reviewable. CI pipelines simply run `docker build` (or `docker buildx build`).

---

### FROM

**In simple words:** `FROM` chooses the base image, the starting point of your image. It is like choosing which kind of bread to start your sandwich with.

**How it works:**
- Every Dockerfile (and every stage) starts with `FROM`.
- Pick an official or trusted image, and pin a specific version tag (`python:3.12-slim`, not `python:latest`).
- For maximum reproducibility, pin by digest: `FROM python:3.12-slim@sha256:...`.
- `FROM scratch` is an empty image, used for static binaries (for example, Go).
- `FROM image AS name` names a stage for multi-stage builds.
- `--platform` selects the CPU architecture (for example `linux/amd64` vs `linux/arm64`).

**Example:**
```dockerfile
FROM python:3.12-slim AS base
FROM --platform=linux/amd64 alpine:3.20
FROM scratch
```

**Why it matters in DevOps / how it connects:** The base image decides most of the image size and most of the vulnerabilities. Many security findings in scans come from the base image, so updating the base image is a regular maintenance task (often automated with Dependabot or Renovate).

---

### RUN

**In simple words:** `RUN` executes a command at **build time** and saves the result as a new layer. Use it to install packages or compile code.

**How it works:**
- Runs during `docker build`, never when the container starts.
- Combine related commands with `&&` and clean up in the same step to keep layers small.
- BuildKit supports cache mounts (`RUN --mount=type=cache,...`) and secret mounts (`RUN --mount=type=secret,...`).

**Example:**
```dockerfile
RUN apt-get update \
 && apt-get install -y --no-install-recommends curl ca-certificates \
 && rm -rf /var/lib/apt/lists/*
```

**Why it matters in DevOps / how it connects:** Running `apt-get update` in a separate `RUN` from `apt-get install` is a classic bug: the update layer gets cached and later installs use an old package index. Clean `RUN` steps keep images small and builds predictable.

---

### COPY vs ADD

**In simple words:** Both put files into the image. `COPY` just copies. `ADD` copies too, but has extra "magic": it can extract local tar archives and download from URLs. Prefer `COPY` because it is simple and predictable.

**How it works:**
- `COPY src dest`: copies files from the build context (or from another stage with `--from`).
- `ADD src dest`: same, plus:
  - A local `.tar`, `.tar.gz`, etc. is automatically **extracted**.
  - A remote URL is downloaded (remote archives are not extracted). It can also add a Git repository.
- `--chown=user:group` and `--chmod` set ownership and permissions while copying.
- Best practice: use `COPY` by default. Use `ADD` only when you really want auto-extraction of a local tar. For downloads, `RUN curl ...` with checksum verification, or `ADD --checksum=sha256:...`, is clearer.

| | COPY | ADD |
|---|---|---|
| Copy local files | Yes | Yes |
| Auto-extract local tar | No | Yes |
| Download URL | No | Yes |
| Recommended default | Yes | Only for special cases |

**Example:**
```dockerfile
COPY --chown=app:app src/ /app/src/
ADD rootfs.tar.gz /           # extracted into /
COPY --from=build /out/app /usr/local/bin/app
```

**Why it matters in DevOps / how it connects:** Predictable builds are easier to audit. Hidden extraction or downloads can introduce surprises and supply-chain risks.

---

### CMD vs ENTRYPOINT

**In simple words:** Both define what runs when the container starts. `ENTRYPOINT` is the fixed main program; `CMD` gives default arguments (or a default command) that the user can easily replace.

**How it works:**
- `CMD` alone: the default command. Anything after the image name in `docker run` **replaces** it.
- `ENTRYPOINT` alone: always runs. Arguments from `docker run` are **appended** to it.
- Both together (exec form): `ENTRYPOINT` is the program and `CMD` is its default arguments.
- Override `ENTRYPOINT` at runtime with `docker run --entrypoint`.
- Only the last `CMD` and last `ENTRYPOINT` in a Dockerfile count.

| Dockerfile | `docker run img` runs | `docker run img -v` runs |
|---|---|---|
| `CMD ["curl","--help"]` | `curl --help` | `-v` (error: replaces CMD) |
| `ENTRYPOINT ["curl"]` | `curl` | `curl -v` |
| `ENTRYPOINT ["curl"]` + `CMD ["--help"]` | `curl --help` | `curl -v` |

**Example:**
```dockerfile
FROM alpine:3.20
RUN apk add --no-cache curl
ENTRYPOINT ["curl"]
CMD ["--help"]
```
```bash
docker build -t mycurl .
docker run --rm mycurl                       # curl --help
docker run --rm mycurl -sI https://example.com   # curl -sI https://example.com
docker run --rm --entrypoint sh mycurl -c 'echo hi'
```

**Why it matters in DevOps / how it connects:** In Kubernetes, `command:` overrides `ENTRYPOINT` and `args:` overrides `CMD`. Knowing this mapping avoids confusing startup failures.

---

### Exec form vs shell form, PID 1, and signals

**In simple words:** Exec form (`["node","server.js"]`) runs your program directly as PID 1. Shell form (`node server.js`) runs it through `/bin/sh -c`, so the shell becomes PID 1 and may not pass stop signals to your app. That means your app may not shut down cleanly.

**How it works:**
- Exec form: JSON array, no shell. No variable expansion like `$HOME`, but signals go straight to your app.
- Shell form: `/bin/sh -c "..."`. Variable expansion works, but the shell is PID 1.
- `docker stop` sends SIGTERM to PID 1. If PID 1 ignores it, Docker sends SIGKILL after the timeout (default 10 seconds). Result: slow stops and no graceful shutdown.
- PID 1 is special in Linux: it does not get default signal handlers (signals without a handler are ignored), and it must reap zombie (dead child) processes.
- Fixes:
  - Use exec form for `CMD` and `ENTRYPOINT`.
  - In entrypoint shell scripts, end with `exec "$@"` so your app replaces the shell.
  - Use a tiny init like `tini` (`docker run --init` adds one) to forward signals and reap zombies.
  - Handle SIGTERM in your app code.
  - `STOPSIGNAL` in the Dockerfile changes the stop signal if your app expects a different one (for example, SIGQUIT for nginx graceful stop).

**Example:**
```dockerfile
# Bad: sh is PID 1, SIGTERM may never reach python
CMD python app.py

# Good: python is PID 1
CMD ["python", "app.py"]
```
```bash
#!/bin/sh
# docker-entrypoint.sh
set -e
echo "Running setup..."
exec "$@"          # replace the shell with the real process
```
```bash
docker run --init -d myapp:1.0     # tini as PID 1
time docker stop <container>        # ~10s means the signal was ignored
```

**Why it matters in DevOps / how it connects:** Kubernetes sends SIGTERM during rolling updates and scale-down, waits `terminationGracePeriodSeconds` (default 30), then sends SIGKILL. If your app ignores SIGTERM, users see dropped requests during every deployment.

---

### ENV vs ARG

**In simple words:** `ARG` is a build-time variable, only available while building. `ENV` is an environment variable that is saved in the image and is available when the container runs.

**How it works:**
- `ARG NAME=default`: set with `docker build --build-arg NAME=value`. Gone after build (not in the running container).
- An `ARG` declared before `FROM` can be used in `FROM` but must be declared again inside the stage to use it there.
- `ENV NAME=value`: available in later build steps **and** at runtime. Can be overridden with `docker run -e NAME=value`.
- Neither is safe for secrets: `ARG` values can appear in `docker history` and image metadata, and `ENV` values are visible with `docker inspect`. Use BuildKit secret mounts for build secrets and runtime secret injection for runtime secrets.

| | ARG | ENV |
|---|---|---|
| Available during build | Yes | Yes (after it is declared) |
| Available in running container | No | Yes |
| Set from CLI | `--build-arg` | `-e` / `--env-file` (runtime) |
| Good for secrets | No | No |

**Example:**
```dockerfile
ARG PYTHON_VERSION=3.12
FROM python:${PYTHON_VERSION}-slim
ARG APP_VERSION=dev
ENV APP_ENV=production \
    APP_VERSION=${APP_VERSION}
```
```bash
docker build --build-arg APP_VERSION=1.4.2 -t myapp:1.4.2 .
docker run --rm -e APP_ENV=staging myapp:1.4.2 env | grep APP_
```

**Why it matters in DevOps / how it connects:** CI pipelines pass the Git commit or version via `--build-arg`. Runtime config comes from `ENV`, which in Kubernetes maps to `env:` from ConfigMaps and Secrets (12-factor app style: config in the environment).

---

### EXPOSE

**In simple words:** `EXPOSE` is documentation. It tells people which port the app listens on. It does **not** open or publish the port.

**How it works:**
- `EXPOSE 8080` records the port in image metadata.
- To reach the container from the host you still need `-p 8080:8080` (or `-P` to publish all exposed ports to random host ports).
- Containers on the same Docker network can reach each other on any listening port, whether it is exposed or not.

**Example:**
```dockerfile
EXPOSE 8080
```
```bash
docker run -d -P --name web myapp:1.0
docker port web
```

**Why it matters in DevOps / how it connects:** In Kubernetes, `containerPort` is also mostly informational. The real routing comes from Services and the app listening on the correct port and on `0.0.0.0` (not `127.0.0.1`).

---

### WORKDIR

**In simple words:** `WORKDIR` sets the current folder for the following instructions and for the running container. It is like `cd`, but permanent and safe.

**How it works:**
- Creates the folder if it does not exist.
- Affects `RUN`, `CMD`, `ENTRYPOINT`, `COPY`, and `ADD` that come after it.
- Use absolute paths. Avoid `RUN cd /app && ...` patterns, which only affect that single `RUN`.

**Example:**
```dockerfile
WORKDIR /app
COPY . .          # copies into /app
```

**Why it matters in DevOps / how it connects:** Clear working directories make images predictable and make volume mounts and debugging (`docker exec`) easier.

---

### USER

**In simple words:** `USER` sets which Linux user runs the following commands and the container process. By default it is root, which is risky.

**How it works:**
- Create a user with a fixed UID, give it ownership of the files it needs, then switch with `USER`.
- Root inside a container is the same UID 0 as on the host (unless user namespaces or rootless mode are used). If the container escapes, it is root on the host.
- Inside the image, a non-root user cannot install packages or write to root-owned folders. Do all installs **before** the `USER` line.
- On a normal Linux host, non-root users cannot bind ports below 1024. Docker Engine 20.10+ relaxes this inside containers (it sets `net.ipv4.ip_unprivileged_port_start=0`), but other runtimes and clusters may not, so listening on a high port such as 8080 is the portable choice.
- Use a numeric UID (`USER 10001`) so Kubernetes `runAsNonRoot: true` can verify it.

**Example:**
```dockerfile
FROM python:3.12-slim
RUN groupadd --system --gid 10001 app \
 && useradd --system --uid 10001 --gid app --no-create-home app
WORKDIR /app
COPY --chown=app:app . .
USER 10001
CMD ["python", "app.py"]
```
```bash
docker run --rm myapp:1.0 id     # uid=10001(app)
```

**Why it matters in DevOps / how it connects:** Many Kubernetes clusters enforce Pod Security Standards ("restricted") that reject root containers. Running as non-root is one of the first things security reviewers check.

---

### HEALTHCHECK

**In simple words:** `HEALTHCHECK` tells Docker how to test whether the app inside is really working, not just whether the process is alive.

**How it works:**
- Docker runs the check command inside the container at an interval.
- Exit code 0 = healthy, 1 = unhealthy.
- Options: `--interval`, `--timeout`, `--start-period`, `--retries`.
- Status appears in `docker ps` as `(healthy)`, `(unhealthy)`, or `(health: starting)`.
- Plain Docker does not restart unhealthy containers by itself. Docker Compose can use health status in `depends_on: condition: service_healthy`, and Swarm replaces unhealthy tasks.
- The check tool (curl, wget) must exist in the image. In minimal images, use a small built-in check in your app or a static binary.

**Example:**
```dockerfile
HEALTHCHECK --interval=30s --timeout=3s --start-period=10s --retries=3 \
  CMD wget -qO- http://localhost:8080/health || exit 1
```
```bash
docker ps        # STATUS shows (healthy)
docker inspect -f '{{json .State.Health}}' web
```

**Why it matters in DevOps / how it connects:** Kubernetes **ignores** the Dockerfile `HEALTHCHECK`. It uses its own `livenessProbe`, `readinessProbe`, and `startupProbe`. The idea is the same, so learning it here helps.

---

### Other useful instructions: LABEL, VOLUME, SHELL, STOPSIGNAL, ONBUILD

**In simple words:** These are less common, but you should know what they do.

**How it works:**
- `LABEL`: key/value metadata, for example OCI labels like `org.opencontainers.image.source` and `org.opencontainers.image.revision`.
- `VOLUME /data`: marks a path as a volume. Docker creates an anonymous volume at runtime if you do not mount one. Changes to that path in later build steps are discarded.
- `SHELL ["/bin/bash", "-o", "pipefail", "-c"]`: changes the shell used by shell-form instructions.
- `STOPSIGNAL SIGQUIT`: changes the signal sent by `docker stop`.
- `ONBUILD`: an instruction that runs later, when another image uses this one as a base. Rarely used today.

**Example:**
```dockerfile
LABEL org.opencontainers.image.source="https://github.com/example/app" \
      org.opencontainers.image.revision="abc1234"
SHELL ["/bin/bash", "-o", "pipefail", "-c"]
STOPSIGNAL SIGTERM
```

**Why it matters in DevOps / how it connects:** Labels connect an image back to its source code commit, which helps during incidents and audits.

---

### .dockerignore

**In simple words:** `.dockerignore` lists files that should **not** be sent to the builder. It works like `.gitignore` but for the build context.

**How it works:**
- Placed next to the Dockerfile (root of the build context).
- Makes builds faster (less data to send), images smaller, and prevents leaking secrets (`.env`, keys, `.git`).
- Also prevents unneeded cache busting: if `COPY . .` includes changing files like logs, the cache breaks every time.

**Example:**
```
# .dockerignore
.git
.gitignore
node_modules
__pycache__/
*.pyc
.env
*.pem
Dockerfile*
docker-compose*.yml
dist/
coverage/
*.log
```

**Why it matters in DevOps / how it connects:** A missing `.dockerignore` is a common reason secrets end up inside published images. Secret-scanning tools and image scanners often find `.env` files baked into images.

---

## Part 3: Building better images

### Multi-stage builds

**In simple words:** A multi-stage build uses one stage with all the heavy build tools to compile your app, and then copies only the final result into a small, clean runtime stage. It is like cooking in a big kitchen but serving only the plate.

**How it works:**
- A Dockerfile can have several `FROM` lines. Each starts a new stage.
- `COPY --from=<stage>` copies files from an earlier stage.
- Only the last stage (or the one you choose with `--target`) becomes the final image.
- Compilers, dev dependencies, and source code stay out of the final image.
- BuildKit builds only the stages needed for the target, and can build independent stages in parallel.

**Example:**
```dockerfile
# syntax=docker/dockerfile:1
FROM golang:1.23 AS build
WORKDIR /src
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 go build -o /out/app ./cmd/app

FROM gcr.io/distroless/static-debian12:nonroot
COPY --from=build /out/app /app
USER nonroot:nonroot
ENTRYPOINT ["/app"]
```
```bash
docker build -t goapp:1.0 .
docker build --target build -t goapp:build .   # stop at the build stage (e.g. for tests)
docker image ls goapp
```

**Why it matters in DevOps / how it connects:** Smaller images pull faster (faster scaling and deployments in Kubernetes), cost less to store, and have fewer vulnerabilities. You can also use a `test` stage in CI with `--target test`.

---

### BuildKit and buildx

**In simple words:** BuildKit is Docker's modern build engine. It is faster, smarter with cache, and supports features like secret mounts and multi-platform builds. `docker buildx` is the CLI for its advanced features.

**How it works:**
- BuildKit is the default builder in Docker Engine 23.0+ and Docker Desktop. `docker build` uses it (it is an alias of `docker buildx build`).
- Builds a dependency graph and runs independent steps in parallel; skips unused stages.
- Cache mounts: keep package manager caches between builds without putting them in the image.
- Secret mounts: give a secret to one `RUN` step without storing it in any layer.
- SSH mounts: use your SSH agent to clone private repositories during build.
- Remote cache: `--cache-to` / `--cache-from` (registry, local, GitHub Actions cache, etc.).
- Multi-platform builds: `--platform linux/amd64,linux/arm64` (needs a builder that supports it, plus QEMU emulation or native nodes).
- Can produce SBOM and provenance attestations (`--sbom=true`, `--provenance=true`).

**Example:**
```dockerfile
# syntax=docker/dockerfile:1
FROM python:3.12-slim
WORKDIR /app
COPY requirements.txt .
RUN --mount=type=cache,target=/root/.cache/pip \
    pip install -r requirements.txt
RUN --mount=type=secret,id=npmrc,target=/root/.npmrc \
    echo "secret is available only in this step"
```
```bash
docker build --secret id=npmrc,src=$HOME/.npmrc -t app:1.0 .
docker buildx create --name multi --use
docker buildx build --platform linux/amd64,linux/arm64 -t registry.example.com/app:1.0 --push .
docker buildx build --cache-to type=registry,ref=registry.example.com/app:cache,mode=max \
                    --cache-from type=registry,ref=registry.example.com/app:cache -t app:1.0 .
```

**Why it matters in DevOps / how it connects:** CI runners are often fresh machines with no local cache. Remote cache makes CI builds fast. Multi-platform images matter because many clusters now use ARM nodes (for example AWS Graviton).

---

### Image size: slim, alpine, distroless, scratch

**In simple words:** The smaller the base image, the less you download and the fewer things an attacker can use. But very small images can be harder to debug.

**How it works:**
- `ubuntu`, `debian`, `python:3.12`: full images, many tools, large (hundreds of MB to ~1 GB).
- `*-slim`: Debian-based with fewer packages. A good default for most apps.
- `*-alpine`: very small, uses musl libc instead of glibc. Some binaries and Python wheels behave differently or need compiling.
- Distroless (for example `gcr.io/distroless/...`): only your app and its runtime. No shell, no package manager. `:nonroot` variants run as a non-root user. `:debug` variants include a busybox shell.
- Other minimal hardened image families exist too (for example Chainguard/Wolfi images).
- `scratch`: empty. Only for fully static binaries.
- Tips: multi-stage builds, `--no-install-recommends`, clean package caches in the same `RUN`, `.dockerignore`, `npm ci --omit=dev`, `pip --no-cache-dir`.

**Example:**
```bash
docker pull python:3.12
docker pull python:3.12-slim
docker pull python:3.12-alpine
docker image ls python
```

**Why it matters in DevOps / how it connects:** Image size affects node startup time, autoscaling speed, registry storage cost, and vulnerability count. Fewer packages also mean fewer CVE alerts to triage.

---

### Image security: non-root, least privilege, and runtime hardening

**In simple words:** Build the image so that even if an attacker gets in, they can do very little. Run as a normal user, with only the permissions you really need.

**How it works:**
- Run as non-root (`USER 10001`).
- Read-only root filesystem: `--read-only`, with `--tmpfs /tmp` for scratch space.
- Drop Linux capabilities: `--cap-drop ALL`, then add back only what is needed (`--cap-add NET_BIND_SERVICE`).
- Block privilege escalation: `--security-opt no-new-privileges`.
- Never use `--privileged` unless you fully understand why (it gives almost full host access).
- Do not mount `/var/run/docker.sock` into containers.
- Seccomp and AppArmor/SELinux profiles are applied by default; do not disable them.
- Rootless Docker or user namespace remapping (`userns-remap`) maps container root to an unprivileged host user.
- Never bake secrets into images.

**Example:**
```bash
docker run -d --name safe \
  --read-only --tmpfs /tmp \
  --cap-drop ALL \
  --security-opt no-new-privileges \
  --user 10001:10001 \
  -p 8080:8080 myapp:1.0
```

**Why it matters in DevOps / how it connects:** These flags map directly to Kubernetes `securityContext` (`runAsNonRoot`, `readOnlyRootFilesystem`, `capabilities.drop`, `allowPrivilegeEscalation: false`). Policy tools such as Kyverno or OPA Gatekeeper enforce them.

---

### Image scanning with Trivy

**In simple words:** A scanner reads the packages inside your image and compares them with databases of known vulnerabilities (CVEs). Trivy is a popular open-source scanner.

**How it works:**
- Trivy detects OS packages (apk, deb, rpm) and language packages (pip, npm, Go modules, Maven, etc.).
- It reports CVEs with severity: LOW, MEDIUM, HIGH, CRITICAL.
- It can also find misconfigurations (Dockerfile, Kubernetes YAML, Terraform) and secrets.
- In CI, use `--exit-code 1 --severity HIGH,CRITICAL` to fail the pipeline on serious issues.
- `--ignore-unfixed` hides CVEs that have no fix yet (useful to reduce noise).
- A `.trivyignore` file can document accepted risks.
- Other scanners: Grype, Docker Scout, Snyk, registry scanners (ECR, Harbor).

**Example:**
```bash
trivy image nginx:1.27-alpine
trivy image --severity HIGH,CRITICAL --exit-code 1 --ignore-unfixed myapp:1.0
trivy config .            # scan Dockerfile and IaC for misconfigurations
trivy fs --scanners secret .

# Without installing Trivy
docker run --rm -v /var/run/docker.sock:/var/run/docker.sock \
  aquasec/trivy:latest image myapp:1.0
```

**Why it matters in DevOps / how it connects:** Scanning is a standard "shift-left" security gate in CI/CD. Images should be scanned at build time and re-scanned regularly in the registry, because new CVEs are published every day.

---

### SBOM (Software Bill of Materials)

**In simple words:** An SBOM is a list of every component and version inside your image, like the ingredient label on food.

**How it works:**
- Common formats: SPDX and CycloneDX.
- Tools: Syft, Trivy, Docker Scout, and BuildKit (`--sbom=true` attaches an SBOM attestation to the image).
- When a new vulnerability is announced, you can search your SBOMs to find which images are affected, without rescanning everything.

**Example:**
```bash
trivy image --format cyclonedx --output sbom.cdx.json myapp:1.0
syft myapp:1.0 -o spdx-json > sbom.spdx.json
docker buildx build --sbom=true --provenance=true -t registry.example.com/app:1.0 --push .
```

**Why it matters in DevOps / how it connects:** SBOMs are increasingly required by customers and regulations. They are part of software supply-chain security frameworks such as SLSA.

---

### Image signing and verification

**In simple words:** Signing an image proves who built it and that it was not changed. Verification checks the signature before running it. It is like a sealed, signed package.

**How it works:**
- Sigstore **Cosign** is the most common tool. It can sign with a key pair or "keyless" using an OIDC identity (for example a CI workload identity).
- The signature is stored in the registry next to the image, linked to the image **digest**.
- Notation (Notary Project) is another standard. Docker Content Trust (Notary v1) is the older approach.
- Admission controllers (Kyverno, Sigstore policy-controller, Gatekeeper) can block unsigned images in Kubernetes.

**Example:**
```bash
cosign generate-key-pair
cosign sign --key cosign.key registry.example.com/app@sha256:<digest>
cosign verify --key cosign.pub registry.example.com/app@sha256:<digest>
```

**Why it matters in DevOps / how it connects:** Signing protects against tampered or unknown images reaching production. Always sign and deploy by digest, because tags can be changed.

---

### Tags vs digests

**In simple words:** A tag is a human-friendly name that can move (like a sticky note). A digest is a SHA-256 hash of the image manifest that never changes (like a fingerprint).

**How it works:**
- Full reference: `registry/namespace/repo:tag@sha256:digest`.
- If you do not give a tag, Docker uses `latest`. `latest` is just a normal tag; it does not mean "newest".
- The same tag can be pushed again and point to a different image. A digest always points to exactly the same content.
- Common tagging strategy: semantic version (`1.4.2`), Git commit SHA (`abc1234`), and optionally a moving tag (`1.4`, `stable`).
- Some registries (ECR, Harbor) support immutable tags so a tag cannot be overwritten.

**Example:**
```bash
docker pull nginx:1.27-alpine
docker image inspect --format '{{index .RepoDigests 0}}' nginx:1.27-alpine
docker pull nginx@sha256:<digest>
docker tag myapp:1.0 registry.example.com/team/myapp:1.0
docker tag myapp:1.0 registry.example.com/team/myapp:$(git rev-parse --short HEAD)
```

**Why it matters in DevOps / how it connects:** Deploying `latest` makes rollbacks and audits hard, and different nodes may run different versions. GitOps and Kubernetes manifests should reference a fixed version or digest.

---

### Registries: Docker Hub, Amazon ECR, Harbor

**In simple words:** A registry is a storage and distribution server for images, like GitHub but for container images.

**How it works:**
- **Docker Hub**: the default public registry (`docker.io`). Has official images and verified publishers. Anonymous and free accounts have pull rate limits.
- **Amazon ECR**: private registry in AWS. Authentication uses IAM. Supports image scanning, immutable tags, lifecycle policies (auto-delete old images), cross-region replication, and pull-through cache.
- **Harbor**: open-source (CNCF graduated) self-hosted registry. Projects, RBAC, built-in Trivy scanning, replication, quotas, robot accounts, proxy cache.
- Others: GitHub Container Registry (`ghcr.io`), Google Artifact Registry, Azure Container Registry, GitLab registry, Nexus, Artifactory.
- Login stores credentials in `~/.docker/config.json` (better: use a credential helper).

**Example:**
```bash
# Docker Hub
docker login
docker push myuser/myapp:1.0

# Amazon ECR
aws ecr get-login-password --region us-east-1 \
  | docker login --username AWS --password-stdin 123456789012.dkr.ecr.us-east-1.amazonaws.com
docker tag myapp:1.0 123456789012.dkr.ecr.us-east-1.amazonaws.com/myapp:1.0
docker push 123456789012.dkr.ecr.us-east-1.amazonaws.com/myapp:1.0

# Harbor
docker login harbor.example.com
docker push harbor.example.com/myproject/myapp:1.0

# Local registry for practice
docker run -d -p 5000:5000 --name registry registry:2
docker tag myapp:1.0 localhost:5000/myapp:1.0
docker push localhost:5000/myapp:1.0
```

**Why it matters in DevOps / how it connects:** CI pushes images to a registry; Kubernetes nodes pull from it (using `imagePullSecrets` or cloud IAM). Mirroring or caching public images protects you from rate limits and outages.

---

## Part 4: Networking

### Docker networking overview and port publishing

**In simple words:** Each container usually gets its own private IP address on a virtual network inside the host. To reach it from outside the host, you "publish" a port, which forwards traffic from a host port to a container port.

**How it works:**
- Docker creates a Linux bridge (`docker0`) and connects each container with a virtual ethernet (veth) pair.
- Outgoing traffic is NATed (masqueraded) through the host IP.
- `-p 8080:80` creates forwarding rules (iptables/nftables, plus a userland proxy) so `host:8080` goes to `container:80`.
- `-p 127.0.0.1:8080:80` publishes only on localhost (safer for development).
- Network drivers: `bridge` (default), `host`, `none`, `overlay`, `macvlan`, `ipvlan`.
- Important: Docker's published ports can bypass host firewall rules like UFW, because Docker inserts its own iptables rules. Bind to `127.0.0.1` when you do not want public exposure.

**Example:**
```bash
docker network ls
docker run -d --name web -p 8080:80 nginx:1.27-alpine
docker port web
docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' web
```

**Why it matters in DevOps / how it connects:** Kubernetes uses a different model (every Pod gets a routable IP through a CNI plugin, and Services provide stable addresses), but the building blocks (veth pairs, bridges, NAT, iptables) are the same.

---

### Bridge network (default) vs user-defined bridge network

**In simple words:** The default bridge lets containers talk only by IP address. A user-defined bridge network adds automatic DNS, so containers can find each other by name. Always create your own network for multi-container apps.

**How it works:**
- Default `bridge` network: no name-based DNS between containers (the old `--link` flag is legacy). All containers without a `--network` flag share it.
- User-defined bridge (`docker network create mynet`):
  - Built-in DNS server at `127.0.0.11` inside each container resolves container names and network aliases.
  - Better isolation: only containers on the same network can talk.
  - You can connect and disconnect containers on the fly.
- A container can be attached to several networks.

**Example:**
```bash
docker network create appnet
docker run -d --name db --network appnet -e POSTGRES_PASSWORD=example postgres:16-alpine
docker run --rm --network appnet alpine:3.20 ping -c 2 db     # works by name
docker run --rm alpine:3.20 ping -c 2 db                       # fails on default bridge
docker network inspect appnet
```

**Why it matters in DevOps / how it connects:** Docker Compose creates a user-defined network per project automatically, which is why services can use names like `db` as a hostname. Kubernetes gives the same experience with Service DNS names (CoreDNS).

---

### Host and none networks

**In simple words:** `host` removes network isolation: the container uses the host's network directly. `none` gives the container no network at all, only loopback.

**How it works:**
- `--network host`: no NAT, no port publishing (`-p` is ignored); the app's port is the host's port. Best network performance, but port conflicts and less isolation. Full support is on Linux; Docker Desktop has limited support.
- `--network none`: only `lo`. Useful for batch jobs that must not reach any network, or for security testing.

**Example:**
```bash
docker run -d --name hostweb --network host nginx:1.27-alpine   # listens on host port 80 (Linux)
docker run --rm --network none alpine:3.20 ip addr               # only lo
```

**Why it matters in DevOps / how it connects:** Some monitoring agents and network tools (for example node exporters, CNI plugins) use host networking. In Kubernetes this is `hostNetwork: true`, which security policies usually restrict.

---

### Overlay network

**In simple words:** An overlay network connects containers running on **different hosts** as if they were on the same local network.

**How it works:**
- Uses VXLAN tunnels to wrap container traffic inside host-to-host traffic.
- Used by Docker Swarm (`docker network create -d overlay`). Needs Swarm mode to manage the cluster state.
- `--attachable` allows standalone containers to join a Swarm overlay network.
- Option to encrypt traffic (`--opt encrypted`).

**Example:**
```bash
docker swarm init
docker network create -d overlay --attachable myoverlay
docker service create --name web --network myoverlay --replicas 2 nginx:1.27-alpine
```

**Why it matters in DevOps / how it connects:** Many Kubernetes CNI plugins (Flannel VXLAN mode, Calico in VXLAN mode, Cilium) use the same overlay idea to give each Pod a cluster-wide IP.

---

## Part 5: Storage

### Volumes vs bind mounts vs tmpfs

**In simple words:** The container's writable layer disappears when the container is removed. To keep data or share files, you mount storage from outside. Volumes are managed by Docker, bind mounts are any folder from the host, and tmpfs lives only in memory.

**How it works:**
- **Volume** (`-v mydata:/data` or `--mount type=volume,src=mydata,dst=/data`):
  - Stored under Docker's directory (`/var/lib/docker/volumes/` on Linux).
  - Managed with `docker volume` commands. Portable, easy to back up, works the same on all platforms.
  - A new empty volume is pre-filled with the image content at that path.
  - Best for databases and persistent app data.
- **Bind mount** (`-v /host/path:/container/path` or `--mount type=bind,...`):
  - Maps an exact host path. The host content hides what was in the image at that path.
  - Great for local development (live code reload) and for config files.
  - Depends on host folder structure and permissions (UID mismatch issues are common).
- **tmpfs** (`--tmpfs /tmp` or `--mount type=tmpfs,dst=/tmp`):
  - Stored in host memory, never written to disk, gone when the container stops.
  - Good for temporary or sensitive files, and with `--read-only` root filesystems.
- Add `:ro` (or `readonly` in `--mount`) to mount read-only.
- `--mount` syntax is more explicit and recommended; `-v` is shorter.

| | Volume | Bind mount | tmpfs |
|---|---|---|---|
| Location | Managed by Docker | Any host path | Host memory |
| Survives container removal | Yes | Yes (it is a host folder) | No |
| Best for | Databases, persistent data | Dev source code, config files | Temp or sensitive data |
| Pre-filled from image | Yes (when empty) | No (hides image content) | No |

**Example:**
```bash
docker volume create pgdata
docker run -d --name db -e POSTGRES_PASSWORD=example \
  --mount type=volume,src=pgdata,dst=/var/lib/postgresql/data postgres:16-alpine

docker run --rm -v "$(pwd)":/app -w /app python:3.12-slim python app.py

docker run --rm --read-only --tmpfs /tmp alpine:3.20 sh -c 'echo ok > /tmp/x && cat /tmp/x'

docker volume ls
docker volume inspect pgdata
docker volume prune         # removes unused anonymous volumes (add -a for all unused)
```

**Why it matters in DevOps / how it connects:** In Kubernetes, volumes become `PersistentVolume` and `PersistentVolumeClaim` (backed by EBS, EFS, etc.), `hostPath` is like a bind mount, and `emptyDir` with `medium: Memory` is like tmpfs. Stateless containers plus external storage is the basic cloud-native pattern.

---

## Part 6: Running containers in practice

### Resource limits

**In simple words:** Limits stop one container from using all the CPU or memory and hurting others on the same host ("noisy neighbor").

**How it works:**
- `--memory 512m`: hard limit. Above it, the OOM killer kills the process; exit code 137 and `OOMKilled: true`.
- `--memory-swap`: total memory plus swap. Set equal to `--memory` to disable swap for the container.
- `--memory-reservation`: soft limit used under memory pressure.
- `--cpus 1.5`: at most 1.5 CPUs worth of time (CFS quota). Exceeding it causes throttling, not killing.
- `--cpu-shares`: relative weight when CPUs are busy.
- `--cpuset-cpus 0,1`: pin to specific CPUs.
- `--pids-limit 200`: max processes.
- `docker update` can change some limits on a running container.
- Runtimes like JVM, Node, and Go are container-aware in modern versions, but you may still tune heap size (for example `-XX:MaxRAMPercentage`, `--max-old-space-size`).

**Example:**
```bash
docker run -d --name api --memory 512m --memory-swap 512m --cpus 1 --pids-limit 200 myapp:1.0
docker stats
docker inspect -f '{{.State.OOMKilled}} {{.State.ExitCode}}' api
docker update --cpus 2 api
```

**Why it matters in DevOps / how it connects:** Kubernetes `requests` drive scheduling and `limits` become cgroup limits. Wrong memory limits are a top cause of `OOMKilled` and `CrashLoopBackOff` in production.

---

### Restart policies

**In simple words:** A restart policy tells Docker what to do when a container stops: leave it stopped, or start it again.

**How it works:**
- `no` (default): never restart.
- `on-failure[:max-retries]`: restart only if the exit code is non-zero.
- `always`: always restart; also starts again when the Docker daemon starts. If you stop it manually, it stays stopped until the daemon restarts.
- `unless-stopped`: like `always`, but if you stopped it manually, it stays stopped even after a daemon restart.
- Docker uses an increasing delay between restarts to avoid flooding.
- A restart policy does not react to "unhealthy" status; it only reacts to the process exiting.

**Example:**
```bash
docker run -d --name web --restart unless-stopped nginx:1.27-alpine
docker update --restart on-failure:5 web
docker inspect -f '{{.HostConfig.RestartPolicy.Name}} {{.RestartCount}}' web
```

**Why it matters in DevOps / how it connects:** On a single host, restart policies give basic self-healing. In Kubernetes, `restartPolicy` (Always, OnFailure, Never) plus controllers like Deployments do this at cluster level, with backoff shown as `CrashLoopBackOff`.

---

### Logs and logging drivers

**In simple words:** Containers should write logs to stdout and stderr. Docker captures them, and you read them with `docker logs`.

**How it works:**
- Default driver: `json-file` (stored on the host). Docker Desktop and some setups use `local`.
- Without rotation, `json-file` logs can fill the disk. Set `max-size` and `max-file`.
- Other drivers: `local`, `journald`, `syslog`, `fluentd`, `awslogs`, `gelf`, `splunk`, etc.
- Writing logs to files inside the container is an anti-pattern: they are hidden and grow the writable layer.

**Example:**
```bash
docker logs web
docker logs -f --tail 100 --timestamps web
docker logs --since 10m web
docker run -d --log-driver json-file --log-opt max-size=10m --log-opt max-file=3 nginx:1.27-alpine
```
Daemon-wide default, in `/etc/docker/daemon.json` (restart Docker after editing):

```json
{
  "log-driver": "json-file",
  "log-opts": { "max-size": "10m", "max-file": "3" }
}
```

**Why it matters in DevOps / how it connects:** In Kubernetes, `kubectl logs` reads the same stdout/stderr streams, and log agents (Fluent Bit, Vector, the OpenTelemetry Collector) ship them to central systems such as Elasticsearch, Loki, or CloudWatch.

---

### docker exec and docker inspect

**In simple words:** `docker exec` runs a command inside a running container (like opening a door into it). `docker inspect` shows every detail about a container, image, network, or volume as JSON.

**How it works:**
- `docker exec -it <c> sh`: opens a shell (use `bash` if available).
- `docker exec` only works on a **running** container. It joins the container's namespaces.
- `-u 0` runs as root inside the container (useful for debugging non-root images).
- `docker inspect` supports Go templates with `-f` / `--format` to extract one value.
- Related: `docker top`, `docker stats`, `docker diff`, `docker cp`, `docker events`, `docker port`.

**Example:**
```bash
docker exec -it web sh
docker exec web cat /etc/nginx/nginx.conf
docker exec -u 0 -it api sh
docker inspect web
docker inspect -f '{{.State.Status}} {{.State.ExitCode}}' web
docker inspect -f '{{json .Config.Env}}' web
docker inspect -f '{{json .Mounts}}' web
docker cp web:/etc/nginx/nginx.conf ./nginx.conf
docker events --since 10m
```

**Why it matters in DevOps / how it connects:** These are your first debugging tools. Kubernetes equivalents: `kubectl exec`, `kubectl describe`, `kubectl get -o yaml`, and `kubectl cp`.

---

### Cleaning up disk space

**In simple words:** Images, stopped containers, unused volumes, and build cache pile up and can fill the disk. Docker has "prune" commands to clean them.

**How it works:**
- `docker system df` shows usage.
- `docker container prune`, `docker image prune` (dangling only; `-a` for all unused), `docker volume prune`, `docker builder prune`, `docker network prune`.
- `docker system prune -a --volumes` removes a lot. Be careful on servers.
- Dangling images (`<none>:<none>`) are old layers left after rebuilding a tag.

**Example:**
```bash
docker system df
docker image prune -f
docker builder prune --filter until=72h -f
```

**Why it matters in DevOps / how it connects:** CI runners and build agents often fail with "no space left on device". Scheduled pruning is a common maintenance task. Kubernetes kubelet does image garbage collection automatically.

---

## Part 7: Multi-container apps and tooling

### Docker Compose (v2)

**In simple words:** Docker Compose lets you define a multi-container application (app, database, cache) in one YAML file and start it with one command.

**How it works:**
- Compose v2 is a Docker CLI plugin: use `docker compose` (with a space). The old Python `docker-compose` (v1) is end-of-life.
- Default file name: `compose.yaml` (also accepts `docker-compose.yml`). The top-level `version:` key is obsolete and ignored.
- Compose creates a project network, so services reach each other by service name.
- Key fields: `services`, `image`, `build`, `ports`, `environment`, `env_file`, `volumes`, `networks`, `depends_on`, `healthcheck`, `restart`, `deploy.resources`, `profiles`, `secrets`.
- `depends_on` with `condition: service_healthy` waits until a dependency is healthy, not just started.
- Variable substitution from a `.env` file in the project folder.
- `compose.override.yaml` is merged automatically, useful for dev settings.
- `docker compose watch` can sync code changes into running containers during development.

**Example:**
```yaml
# compose.yaml
services:
  web:
    build: .
    ports:
      - "8000:8000"
    environment:
      DATABASE_URL: postgresql://app:secret@db:5432/app
      REDIS_URL: redis://cache:6379/0
    depends_on:
      db:
        condition: service_healthy
      cache:
        condition: service_started
    restart: unless-stopped

  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_USER: app
      POSTGRES_PASSWORD: secret
      POSTGRES_DB: app
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U app -d app"]
      interval: 5s
      timeout: 3s
      retries: 10

  cache:
    image: redis:7-alpine

volumes:
  pgdata:
```
```bash
docker compose up -d --build
docker compose ps
docker compose logs -f web
docker compose exec db psql -U app -d app
docker compose config          # show the final merged config
docker compose down            # remove containers and network
docker compose down -v         # also remove named volumes (data loss)
```

**Why it matters in DevOps / how it connects:** Compose is ideal for local development and integration tests in CI (spin up dependencies, run tests, tear down). It is not a production orchestrator for multi-host clusters; that is where Kubernetes comes in. Tools like Kompose can convert Compose files to Kubernetes manifests as a starting point.

---

### Secrets and configuration at runtime

**In simple words:** Keep secrets out of images and out of Git. Give them to the container when it runs.

**How it works:**
- Build time: BuildKit `--secret` mounts (never `ARG`/`ENV`/`COPY` for secrets).
- Runtime options: environment variables (`-e`, `--env-file`) are simple but visible in `docker inspect`; files mounted read-only are safer; Compose and Swarm `secrets` mount files under `/run/secrets/`.
- In production, use a secret manager (Vault, AWS Secrets Manager, Kubernetes Secrets with encryption, External Secrets Operator).

**Example:**
```yaml
services:
  app:
    image: myapp:1.0
    secrets:
      - db_password
secrets:
  db_password:
    file: ./db_password.txt
```

**Why it matters in DevOps / how it connects:** Leaked secrets in images or logs are a common real-world incident. Image layers are easy to extract, so anything copied in can be read by anyone who can pull the image.

---

### Debugging containers

**In simple words:** Debugging follows a simple order: what is the state, what do the logs say, what does the config look like, and what happens inside.

**How it works:**
1. `docker ps -a`: is it running, restarting, or exited? What is the exit code?
2. `docker logs <c>`: the app's own error message.
3. `docker inspect <c>`: exit code, `OOMKilled`, command, env, mounts, networks, health.
4. Common exit codes: `0` normal exit, `1` app error, `125` Docker run error, `126` command not executable, `127` command not found, `137` SIGKILL (often OOM), `139` segmentation fault, `143` SIGTERM.
5. Exited container? Override the entrypoint to get a shell: `docker run -it --entrypoint sh <image>`.
6. Running but broken? `docker exec -it <c> sh`, then check processes, files, env, network.
7. No shell in the image (distroless)? Use `docker debug` (Docker Desktop), or attach a tools container to its namespaces: `docker run -it --rm --network container:<c> --pid container:<c> nicolaka/netshoot`.
8. Network issues: check the app listens on `0.0.0.0`, not `127.0.0.1`; check the published port; check both containers are on the same user-defined network; test DNS with `nslookup`.
9. Build issues: `docker build --progress=plain --no-cache .` to see full output.
10. `docker events` shows starts, stops, kills, and OOM events.

**Example:**
```bash
docker ps -a --filter name=api
docker logs --tail 50 api
docker inspect -f 'exit={{.State.ExitCode}} oom={{.State.OOMKilled}} err={{.State.Error}}' api
docker run -it --rm --entrypoint sh myapp:1.0
docker run -it --rm --network container:api nicolaka/netshoot
docker exec api sh -c 'netstat -tlnp 2>/dev/null || ss -tlnp'
```

**Why it matters in DevOps / how it connects:** The same thinking works in Kubernetes: `kubectl get pods`, `kubectl logs --previous`, `kubectl describe pod`, `kubectl exec`, and `kubectl debug` with ephemeral containers.

---

### Alternatives: containerd (nerdctl/ctr), CRI-O, and Podman

**In simple words:** Docker is the most popular tool, but not the only one. Because of OCI standards, other tools can build and run the same images.

**How it works:**
- **containerd**: the runtime under Docker and most Kubernetes nodes. `ctr` is a low-level debug CLI; `nerdctl` is a Docker-compatible CLI for containerd; `crictl` talks to any CRI runtime on Kubernetes nodes.
- **CRI-O**: a lightweight runtime built only for Kubernetes (common in OpenShift).
- **Podman**: daemonless and rootless by default. Mostly the same CLI as Docker (`alias docker=podman` often works). Supports pods (groups of containers sharing namespaces), generates Kubernetes YAML (`podman kube generate`) and systemd units (Quadlet).
- **Buildah**, **Kaniko**, BuildKit (standalone): build images without the Docker daemon, useful inside CI and Kubernetes pods.

**Example:**
```bash
podman run -d --name web -p 8080:80 docker.io/library/nginx:1.27-alpine
nerdctl run -d -p 8080:80 nginx:1.27-alpine
sudo crictl ps          # on a Kubernetes node
sudo crictl images
```

**Why it matters in DevOps / how it connects:** On Kubernetes nodes you will usually find containerd and `crictl`, not `docker`. Daemonless builders avoid giving CI jobs access to the Docker socket.

---

### How this leads to Kubernetes

**In simple words:** Docker runs containers on one machine. Kubernetes runs containers across many machines and keeps them in the desired state automatically.

**How it works:**
- What Docker alone does not solve well at scale: scheduling across many hosts, self-healing across nodes, rolling updates, service discovery and load balancing across hosts, autoscaling, and declarative config.
- Mapping of ideas:

| Docker concept | Kubernetes concept |
|---|---|
| Container | Container inside a Pod |
| `docker run` flags | Pod spec (YAML) |
| `CMD` / `ENTRYPOINT` | `args` / `command` |
| `-e`, `--env-file` | `env`, ConfigMap, Secret |
| Volume / bind mount / tmpfs | PVC / hostPath / emptyDir (Memory) |
| `--memory`, `--cpus` | `resources.limits` / `requests` |
| `HEALTHCHECK` | liveness / readiness / startup probes |
| `--restart` | `restartPolicy` + Deployment controller |
| User-defined network DNS | Service + CoreDNS |
| `-p` port publish | Service (NodePort / LoadBalancer), Ingress / Gateway |
| Compose file | Deployment + Service + PVC manifests, or a Helm chart |
| `--user`, `--cap-drop`, `--read-only` | `securityContext` |

- Kubernetes uses containerd (or CRI-O) through the Container Runtime Interface (CRI). Your Docker-built images work unchanged.

**Example:**
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: web
spec:
  containers:
    - name: web
      image: registry.example.com/team/web:1.4.2
      ports:
        - containerPort: 8080
      resources:
        requests: { cpu: "250m", memory: "256Mi" }
        limits: { memory: "512Mi" }
      securityContext:
        runAsNonRoot: true
        readOnlyRootFilesystem: true
        allowPrivilegeEscalation: false
```

**Why it matters in DevOps / how it connects:** Almost every Kubernetes problem (image pull errors, OOMKilled, CrashLoopBackOff, probes failing, permission denied) is really a container problem. Strong Docker skills make Kubernetes debugging much easier. Continue with `../06-CI-CD/` to build and ship images automatically, and then `../07-Kubernetes/`.

---

## Summary

- A container is an isolated Linux process: namespaces (what it sees), cgroups (what it uses), overlay filesystem (its files).
- An image is a stack of read-only layers following the OCI format; a container adds a writable layer.
- Write Dockerfiles for cache (dependencies first, code last), small size (multi-stage, slim/distroless), and security (non-root, no secrets, scanned, signed).
- Use exec form so your app is PID 1 and receives SIGTERM.
- Use user-defined networks for name-based DNS, volumes for persistent data, and limits for stable hosts.
- Deploy by fixed tag or digest, never `latest`.
- Docker skills transfer directly to Kubernetes.

