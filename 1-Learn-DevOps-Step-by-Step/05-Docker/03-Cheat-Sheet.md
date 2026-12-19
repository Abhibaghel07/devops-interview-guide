# 03 - Docker Cheat Sheet

One-page revision. For explanations, see [01-Concepts.md](01-Concepts.md).

---

## Core idea in 4 lines

- Container = Linux process + **namespaces** (what it sees) + **cgroups** (what it can use) + **overlay filesystem** (its files).
- Image = read-only layers + config (OCI format). Container = image + thin writable layer.
- Flow: `docker` CLI -> `dockerd` -> `containerd` -> `containerd-shim` -> `runc` -> your process.
- Build once, scan, sign, push, deploy the same digest everywhere.

---

## Command table

### Containers

| Task | Command |
|---|---|
| Run in background with port | `docker run -d --name web -p 8080:80 nginx:1.27-alpine` |
| Run interactive, auto-remove | `docker run -it --rm ubuntu:24.04 bash` |
| List running / all | `docker ps` / `docker ps -a` |
| Stop (SIGTERM, then SIGKILL after 10s) | `docker stop web` (`-t 30` for 30s) |
| Kill immediately | `docker kill web` |
| Start / restart | `docker start web` / `docker restart web` |
| Remove (force) | `docker rm -f web` |
| Logs (follow, last 100) | `docker logs -f --tail 100 web` |
| Shell inside | `docker exec -it web sh` |
| Shell as root | `docker exec -u 0 -it web sh` |
| Shell in an image with broken entrypoint | `docker run -it --rm --entrypoint sh myimg:1.0` |
| Details (one field) | `docker inspect -f '{{.State.ExitCode}}' web` |
| Was it OOM killed? | `docker inspect -f '{{.State.OOMKilled}}' web` |
| Processes / live usage | `docker top web` / `docker stats` |
| Changed files | `docker diff web` |
| Copy files | `docker cp web:/path ./local` |
| Ports | `docker port web` |
| Change limits live | `docker update --memory 512m --cpus 1 web` |
| Events | `docker events --since 10m` |

### Images and builds

| Task | Command |
|---|---|
| Build | `docker build -t app:1.0 .` |
| Build other Dockerfile / stage | `docker build -f Dockerfile.prod --target runtime -t app:1.0 .` |
| Build args / secrets | `--build-arg VERSION=1.0` / `--secret id=npmrc,src=.npmrc` |
| No cache, full output | `docker build --no-cache --progress=plain .` |
| Always pull newer base | `docker build --pull -t app:1.0 .` |
| Multi-platform build and push | `docker buildx build --platform linux/amd64,linux/arm64 -t reg/app:1.0 --push .` |
| List / remove images | `docker image ls` / `docker rmi app:1.0` |
| Layers | `docker history app:1.0` |
| Tag / push / pull | `docker tag app:1.0 reg/app:1.0` / `docker push reg/app:1.0` / `docker pull reg/app:1.0` |
| Pull by digest | `docker pull nginx@sha256:<digest>` |
| Show digest | `docker image inspect -f '{{index .RepoDigests 0}}' nginx:1.27-alpine` |
| Inspect manifest / platforms | `docker buildx imagetools inspect nginx:1.27-alpine` |
| Save / load tar | `docker save app:1.0 -o app.tar` / `docker load -i app.tar` |
| Login | `docker login reg.example.com` |
| ECR login | `aws ecr get-login-password --region <r> \| docker login -u AWS --password-stdin <acct>.dkr.ecr.<r>.amazonaws.com` |

### Networks, volumes, cleanup

| Task | Command |
|---|---|
| Create network / attach | `docker network create appnet` / `docker network connect appnet web` |
| Run on network with alias | `docker run -d --network appnet --network-alias api app:1.0` |
| Create / list volumes | `docker volume create data` / `docker volume ls` |
| Named volume | `-v data:/var/lib/data` or `--mount type=volume,src=data,dst=/var/lib/data` |
| Bind mount read-only | `-v "$(pwd)/conf":/etc/app:ro` |
| tmpfs | `--tmpfs /tmp` |
| Disk usage | `docker system df` |
| Cleanup | `docker container prune`, `docker image prune -a`, `docker builder prune`, `docker volume prune` |

### Docker Compose (v2: `docker compose`, with a space)

| Task | Command |
|---|---|
| Start (build if needed) | `docker compose up -d --build` |
| Status / logs | `docker compose ps` / `docker compose logs -f web` |
| Exec into a service | `docker compose exec db psql -U app` |
| One-off command | `docker compose run --rm web python manage.py migrate` |
| Show merged config | `docker compose config` |
| Stop and remove | `docker compose down` (`-v` also deletes named volumes) |
| Scale a service | `docker compose up -d --scale worker=3` |
| Live code sync (dev) | `docker compose watch` |

### Security tools

| Task | Command |
|---|---|
| Scan image | `trivy image --severity HIGH,CRITICAL app:1.0` |
| CI gate | `trivy image --exit-code 1 --severity CRITICAL --ignore-unfixed app:1.0` |
| Scan Dockerfile / IaC | `trivy config .` |
| Scan for secrets | `trivy fs --scanners secret .` |
| SBOM | `trivy image --format cyclonedx -o sbom.json app:1.0` or `syft app:1.0 -o spdx-json` |
| Sign / verify | `cosign sign --key cosign.key reg/app@sha256:...` / `cosign verify --key cosign.pub reg/app@sha256:...` |

---

## Dockerfile best-practices checklist

- [ ] Pin the base image version (`python:3.12-slim`), never `latest`. Pin digest for strict reproducibility.
- [ ] Use a small, trusted base (official, slim, distroless).
- [ ] Use multi-stage builds; the final stage has only runtime files.
- [ ] Order layers: rarely changing first (OS packages, dependencies), source code last.
- [ ] Copy dependency files (`requirements.txt`, `package*.json`, `go.mod`) before the rest of the code.
- [ ] Combine `apt-get update && apt-get install -y --no-install-recommends ... && rm -rf /var/lib/apt/lists/*` in one `RUN`.
- [ ] Use `COPY`, not `ADD` (unless you need local tar extraction).
- [ ] Add a `.dockerignore` (`.git`, `node_modules`, `.env`, keys, logs).
- [ ] No secrets in `COPY`, `ARG`, or `ENV`. Use `RUN --mount=type=secret` at build time and inject at runtime.
- [ ] Run as non-root with a numeric UID (`USER 10001`). Install everything before `USER`.
- [ ] Use exec form for `CMD`/`ENTRYPOINT`. In entrypoint scripts, end with `exec "$@"`.
- [ ] Handle SIGTERM in the app (or use `--init` / tini).
- [ ] Set `WORKDIR` with an absolute path.
- [ ] Add `HEALTHCHECK` for Docker/Compose (Kubernetes uses probes instead).
- [ ] Add OCI labels (`org.opencontainers.image.source`, `.revision`, `.version`).
- [ ] Log to stdout/stderr.
- [ ] Listen on `0.0.0.0`, on a non-privileged port (for example 8080).
- [ ] Scan in CI (Trivy), produce an SBOM, sign the image, tag with version + Git SHA.
- [ ] Rebuild regularly to pick up base image security patches.
- [ ] Use a `# syntax=docker/dockerfile:1` line to get current BuildKit features.

---

## CMD vs ENTRYPOINT

| Dockerfile | `docker run img` | `docker run img arg1` |
|---|---|---|
| `CMD ["app","--default"]` | `app --default` | `arg1` (CMD replaced) |
| `ENTRYPOINT ["app"]` | `app` | `app arg1` (appended) |
| `ENTRYPOINT ["app"]` + `CMD ["--default"]` | `app --default` | `app arg1` |
| `ENTRYPOINT app` (shell form) | `/bin/sh -c app` | `/bin/sh -c app` (args ignored) |
| Override entrypoint | `docker run --entrypoint sh img` | |

| Item | CMD | ENTRYPOINT |
|---|---|---|
| Purpose | Default command or default args | Fixed main executable |
| Replaced by `docker run` args | Yes | No (args are appended) |
| Override flag | Just pass args | `--entrypoint` |
| Kubernetes field | `args` | `command` |

**Exec vs shell form:** `["a","b"]` runs directly as PID 1 and receives signals. `a b` runs as `/bin/sh -c "a b"`; the shell may be PID 1 and not forward SIGTERM. Exec form does not expand `$VARS`.

---

## Other "this vs that" pairs

| Pair | Short answer |
|---|---|
| COPY vs ADD | COPY just copies. ADD also extracts local tars and downloads URLs. Prefer COPY. |
| ARG vs ENV | ARG = build time only. ENV = build time and runtime. Neither for secrets. |
| EXPOSE vs `-p` | EXPOSE is documentation. `-p` actually publishes the port. |
| Image vs container | Template (read-only layers) vs running instance (+ writable layer). |
| Tag vs digest | Tag is a movable name. Digest (`sha256:`) is immutable content ID. |
| `docker stop` vs `kill` | stop = SIGTERM, wait, SIGKILL. kill = SIGKILL now. |
| `exec` vs `attach` | exec starts a new process inside. attach connects to the main process stdio. |
| `docker run` vs `docker start` | run creates a new container. start restarts an existing one. |
| `-v` vs `--mount` | Same features; `--mount` is explicit and errors if a bind source is missing. |
| VM vs container | Own kernel, strong isolation, GBs vs shared kernel, process isolation, MBs. |
| Compose vs Kubernetes | Single host, dev/test vs multi-node, self-healing, production orchestration. |
| `always` vs `unless-stopped` | Both restart; after a manual stop, `always` comes back on daemon restart, `unless-stopped` does not. |

---

## Networking comparison

| Driver | Scope | DNS by name | Isolation | Use case |
|---|---|---|---|---|
| Default `bridge` | Single host | No | Basic | Quick single containers |
| User-defined bridge | Single host | Yes (127.0.0.11) | Per network | Multi-container apps on one host (Compose default) |
| `host` | Single host | Host DNS | None (shares host network) | Max performance, network tools (Linux) |
| `none` | Single host | No | Full (only loopback) | Batch jobs with no network |
| `overlay` | Multi-host (Swarm) | Yes | Per network, VXLAN | Swarm services across nodes |
| `macvlan` / `ipvlan` | Single host, LAN | Optional | Container gets LAN IP | Legacy apps that need a real LAN address |

Remember:
- `localhost` inside a container = the container itself.
- Containers on the same network reach each other on any port; `-p` is only for traffic from outside.
- `-p 127.0.0.1:8080:80` limits exposure to the local machine. Published ports can bypass host firewalls like UFW.
- App must listen on `0.0.0.0` to be reachable through a published port.

---

## Storage comparison

| Type | Where data lives | Survives `docker rm` | Managed by Docker | Best for |
|---|---|---|---|---|
| Writable layer | Container overlay upper dir | No | Yes | Nothing important |
| Named volume | Docker area (`/var/lib/docker/volumes`) | Yes | Yes | Databases, persistent data |
| Anonymous volume | Docker area, random name | Yes (unless `--rm`) | Yes | Rarely what you want |
| Bind mount | Any host path | Yes | No | Dev code, config files |
| tmpfs | Host RAM | No | Yes | Temp/sensitive files, read-only rootfs |

Kubernetes mapping: volume -> PVC, bind mount -> hostPath, tmpfs -> emptyDir (Memory).

---

## Exit codes and states

| Code | Meaning |
|---|---|
| 0 | Normal exit (main process finished) |
| 1 | App error |
| 125 | Docker itself failed to run the container |
| 126 | Command cannot be executed (permissions, format) |
| 127 | Command not found |
| 137 | SIGKILL (128+9): OOM kill or stop timeout |
| 139 | Segmentation fault (128+11) |
| 143 | SIGTERM (128+15): graceful stop |

---

## Resource limits quick view

| Flag | Effect when exceeded |
|---|---|
| `--memory 512m` | OOM kill, exit 137, `OOMKilled=true` |
| `--memory-swap 512m` (= memory) | Disables swap for the container |
| `--cpus 1.5` | Throttled, not killed |
| `--cpu-shares 512` | Relative weight under contention |
| `--pids-limit 200` | New processes fail to fork |

---

## Debugging flow

1. `docker ps -a` -> state and exit code
2. `docker logs --tail 100 <c>` -> app error
3. `docker inspect <c>` -> `State` (ExitCode, OOMKilled, Error, Health), `Config` (Cmd, Env), `Mounts`, `NetworkSettings`
4. `docker exec -it <c> sh` or `docker run -it --entrypoint sh <image>`
5. No shell? `docker debug <c>` (Docker Desktop) or `docker run -it --network container:<c> --pid container:<c> nicolaka/netshoot`
6. Build issue? `docker build --progress=plain --no-cache .`
7. Host issue? `docker system df`, `docker events`, `journalctl -u docker`

---

## 10 things to remember before an interview

1. A container is **just a process** isolated with namespaces and limited with cgroups. It shares the host kernel; a VM does not.
2. Docker flow: CLI -> dockerd -> containerd -> shim -> runc. Kubernetes uses containerd/CRI-O directly; Docker images still work because of **OCI**.
3. Images are layers. **Order matters for caching**: dependencies first, code last. Deleting a file in a later layer does not shrink the image.
4. **Multi-stage builds** + slim/distroless base = small, secure images.
5. **CMD vs ENTRYPOINT**: ENTRYPOINT is the program, CMD is default arguments. Kubernetes `command` = ENTRYPOINT, `args` = CMD.
6. Use **exec form** so the app is PID 1 and gets SIGTERM; otherwise `docker stop` waits 10s and kills (exit 137).
7. **Never bake secrets** into images (not in COPY, ARG, or ENV). Use BuildKit secret mounts and runtime injection.
8. Run as **non-root**, drop capabilities, read-only rootfs, scan with **Trivy**, generate an **SBOM**, sign with **Cosign**, deploy by **digest**.
9. **User-defined networks** give DNS by container name; `localhost` inside a container means the container itself. Use **volumes** for data.
10. Exit code **137 + OOMKilled=true** means memory limit too low or a leak. Same thing appears as `OOMKilled` in Kubernetes.
