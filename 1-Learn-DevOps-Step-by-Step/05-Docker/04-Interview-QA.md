# 04 - Docker Interview Questions and Answers

How to use this file:

- Questions go from **easy** to **hard**, and the last section is **troubleshooting scenarios**.
- Read the question, answer **out loud** first, then compare with the "Answer (say this)" part.
- The answers are written in first person, the way you would speak in an interview. Adapt them to your own experience.

Sections:
- Basics: Q1 - Q14
- Intermediate: Q15 - Q30
- Advanced: Q31 - Q40
- Troubleshooting scenarios: Q41 - Q48

---

## Basics

### Q1. What is Docker, and why do we use containers?

**Answer (say this):** Docker is a platform to build, ship, and run applications in containers. A container packages the application with its runtime, libraries, and configuration, so it runs the same way on my laptop, in CI, and in production. This removes the "works on my machine" problem. Containers are lightweight because they share the host kernel, so they start in seconds and I can run many of them on one server. In DevOps, the big benefit is that the image becomes one immutable artifact: I build it once in the pipeline, test and scan it, and then promote the exact same image through every environment.

**Key points:**
- Consistent environments from dev to prod
- Lightweight and fast to start compared to VMs
- Immutable artifact for CI/CD
- Foundation for Kubernetes and microservices

**Follow-up:** Is Docker the same as containers? No. Containers are a Linux kernel feature set (namespaces, cgroups); Docker is one tool that makes them easy, and others like Podman and containerd exist.

---

### Q2. What is the difference between a container and a virtual machine?

**Answer (say this):** A virtual machine runs on a hypervisor and has its own full guest operating system and kernel, so it is heavy, usually gigabytes, and takes time to boot. A container is just an isolated process on the host, sharing the host kernel. Isolation comes from namespaces and resource control from cgroups, so containers are small and start in under a second. The trade-off is isolation: a VM has a stronger security boundary because the kernel is separate, while all containers on a host share one kernel. In practice we combine both: for example, Kubernetes worker nodes are usually VMs, and many containers run on each of them.

**Key points:**
- VM: own kernel, hypervisor, strong isolation, GBs
- Container: shared kernel, namespaces + cgroups, MBs
- Containers are faster and denser; VMs isolate better
- Often used together

**Follow-up:** Can you run a Windows container on a Linux host? No, a Windows container needs a Windows kernel; Docker Desktop on Windows or macOS runs Linux containers inside a small Linux VM.

---

### Q3. What is the difference between an image and a container?

**Answer (say this):** An image is a read-only template. It is a stack of filesystem layers plus metadata, such as the default command, environment variables, exposed ports, and user. A container is a running or stopped instance of that image. When I start a container, Docker adds a thin writable layer on top of the image layers and starts a process with its own namespaces and limits. I can run many containers from the same image, and they share the read-only layers. If I delete a container, its writable layer is gone, but the image stays. A good comparison is a class and an object in programming.

**Key points:**
- Image = read-only layers + config
- Container = image + writable layer + running process
- Many containers can share one image
- Container data is lost on removal unless stored in volumes

**Follow-up:** Can you create an image from a container? Yes, with `docker commit`, but it is not reproducible, so I always use a Dockerfile instead.

---

### Q4. What is a Dockerfile, and what are the most common instructions?

**Answer (say this):** A Dockerfile is a text file with step-by-step instructions to build an image, so it is the source code of the image and lives in Git next to the application. The most common instructions are FROM to choose a base image, WORKDIR to set the working folder, COPY to add files, RUN to execute commands at build time like installing packages, ENV and ARG for variables, EXPOSE to document the port, USER to switch to a non-root user, HEALTHCHECK to define a health test, and CMD or ENTRYPOINT to define what runs when the container starts. I build it with `docker build -t name:tag .`.

**Key points:**
- Declarative, versioned build recipe
- RUN = build time; CMD/ENTRYPOINT = run time
- RUN, COPY, ADD create layers; most others only change metadata
- Built with `docker build` (BuildKit by default)

**Follow-up:** What is the build context? It is the set of files sent to the builder, usually the current folder; `.dockerignore` controls what is excluded.

---

### Q5. What is a container registry? Give some examples.

**Answer (say this):** A registry is a server that stores and distributes container images, similar to how Git hosting stores code. Images are organized into repositories with tags. Docker Hub is the default public registry and has official images, but it has pull rate limits. In AWS, I use Amazon ECR, which authenticates with IAM and supports scanning, immutable tags, lifecycle policies to delete old images, and replication. For self-hosted or on-premises setups, Harbor is a popular open-source option with projects, RBAC, built-in Trivy scanning, replication, and proxy caching. In a pipeline, CI pushes the image to the registry and Kubernetes nodes pull it from there.

**Key points:**
- Stores and serves images using the OCI distribution API
- Docker Hub (public), ECR (AWS, IAM), Harbor (self-hosted, CNCF)
- Others: GHCR, GCR/Artifact Registry, ACR, Nexus, Artifactory
- Use private registries and pull-through caches in production

**Follow-up:** How does Kubernetes pull from a private registry? With `imagePullSecrets` on the Pod or service account, or with cloud node IAM roles, for example EKS nodes pulling from ECR.

---

### Q6. What is the difference between `docker run` and `docker start`, and between `docker stop` and `docker kill`?

**Answer (say this):** `docker run` creates a new container from an image and starts it, pulling the image first if needed. `docker start` starts an existing container that was stopped, keeping its writable layer and settings. For stopping, `docker stop` sends SIGTERM to the main process, waits for a grace period, by default 10 seconds, and then sends SIGKILL if the process is still running. That gives the app a chance to shut down cleanly. `docker kill` sends SIGKILL immediately by default, so there is no graceful shutdown. I use `stop` normally and `kill` only when a container is stuck.

**Key points:**
- run = create + start (new container)
- start = restart an existing container
- stop = SIGTERM, wait, then SIGKILL
- kill = SIGKILL immediately (or a chosen signal)

**Follow-up:** How do you give an app more time to shut down? Use `docker stop -t 30`, or `stop_grace_period` in Compose; in Kubernetes it is `terminationGracePeriodSeconds`.

---

### Q7. What is the difference between EXPOSE and publishing a port with `-p`?

**Answer (say this):** EXPOSE in a Dockerfile is only documentation. It records in the image metadata which port the application listens on, but it does not open anything. Publishing with `-p host:container`, for example `-p 8080:80`, actually creates forwarding rules so traffic to port 8080 on the host goes to port 80 in the container. The `-P` flag publishes all exposed ports to random host ports. Also, containers on the same Docker network can talk to each other on any port without publishing. So I only publish ports that must be reachable from outside the host, and I bind to `127.0.0.1` when it is only for local access.

**Key points:**
- EXPOSE = metadata only
- `-p` = real port mapping (iptables/nftables + proxy)
- Container-to-container traffic on a shared network needs no `-p`
- `-p 127.0.0.1:8080:80` limits exposure

**Follow-up:** Why can a published port be reachable even when the host firewall blocks it? Docker inserts its own iptables rules, which can bypass tools like UFW, so bind to localhost or use the `DOCKER-USER` chain.

---

### Q8. What is the difference between COPY and ADD?

**Answer (say this):** Both instructions copy files into the image. COPY simply copies files and folders from the build context, or from another build stage with `--from`. ADD does the same but has extra behavior: if the source is a local tar archive, it automatically extracts it, and it can download files from a URL or even a Git repository. Because this extra behavior can be surprising and harder to audit, the best practice is to use COPY by default. I use ADD only when I really want automatic extraction of a local tar file. For downloads, I prefer `RUN curl` with checksum verification, or `ADD --checksum`.

**Key points:**
- COPY: plain, predictable, recommended
- ADD: extracts local tars, downloads URLs
- Both support `--chown` and `--chmod`
- `COPY --from=<stage>` is key for multi-stage builds

**Follow-up:** Does ADD extract a tar downloaded from a URL? No, only local archives are extracted; remote files are just downloaded.

---

### Q9. What is the difference between ARG and ENV?

**Answer (say this):** ARG defines a build-time variable. I can pass it with `docker build --build-arg`, and it is available only while the image is being built; it does not exist in the running container. ENV defines an environment variable that is stored in the image, so it is available both in later build steps and at runtime, and I can override it with `docker run -e`. A common pattern is to pass the version or Git commit as an ARG and then copy it into an ENV or a label. Neither should be used for secrets, because ARG values can appear in the image history and ENV values are visible with `docker inspect`.

**Key points:**
- ARG: build time only, `--build-arg`
- ENV: build time and runtime, `-e` to override
- ARG before FROM must be redeclared inside the stage
- Not for secrets: use BuildKit `--secret`

**Follow-up:** How do you pass a secret during a build then? Use `RUN --mount=type=secret,id=...` and `docker build --secret`, so the secret is never written into a layer.

---

### Q10. What is the difference between CMD and ENTRYPOINT?

**Answer (say this):** Both define what runs when the container starts. ENTRYPOINT defines the main executable, and arguments given to `docker run` are appended to it. CMD defines the default command or default arguments, and anything I pass after the image name in `docker run` replaces it. The common pattern is to use both in exec form: ENTRYPOINT is the program, and CMD holds default arguments. For example, ENTRYPOINT `["curl"]` with CMD `["--help"]` runs `curl --help` by default, while `docker run image -I example.com` runs `curl -I example.com`. To replace the entrypoint itself, I use `--entrypoint`. In Kubernetes, `command` overrides ENTRYPOINT and `args` overrides CMD.

**Key points:**
- ENTRYPOINT = fixed executable; args are appended
- CMD = defaults; replaced by run arguments
- Use exec (JSON) form for both
- Kubernetes: `command` = ENTRYPOINT, `args` = CMD

**Follow-up:** What happens if ENTRYPOINT is in shell form? It runs as `/bin/sh -c`, CMD and run arguments are ignored, and the shell becomes PID 1, so signals may not reach the app.

---

### Q11. What is `.dockerignore` and why is it important?

**Answer (say this):** `.dockerignore` is a file in the root of the build context that lists files and folders that should not be sent to the builder, similar to `.gitignore`. It matters for three reasons. First, speed: excluding things like `.git` and `node_modules` makes the context smaller and the build faster. Second, caching: if changing files like logs are included, `COPY . .` invalidates the cache on every build. Third, and most important, security: without it, files like `.env`, private keys, or credentials can end up inside the image, and anyone who can pull the image can read them. I add a `.dockerignore` to every project that has a Dockerfile.

**Key points:**
- Smaller, faster build context
- Better cache hits
- Prevents leaking secrets into images
- Typical entries: `.git`, `node_modules`, `.env`, `*.pem`, logs

**Follow-up:** Can `.dockerignore` exclude the Dockerfile itself? Yes, and the build still works, because the builder reads the Dockerfile separately; it just will not be copied into the image.

---

### Q12. What is the difference between volumes, bind mounts, and tmpfs?

**Answer (say this):** All three put storage into a container from outside its writable layer. A named volume is managed by Docker, stored in Docker's own directory, and created and listed with `docker volume` commands. It survives container removal and is the best choice for databases and persistent data. A bind mount maps a specific host path into the container. It is great for local development, like mounting source code for live reload, or for config files, but it depends on the host folder structure and permissions. tmpfs is stored only in memory and disappears when the container stops, which is good for temporary or sensitive data and works well with a read-only root filesystem.

**Key points:**
- Volume: Docker-managed, persistent, portable
- Bind mount: exact host path, great for dev and config
- tmpfs: in memory, not persistent
- Kubernetes equivalents: PVC, hostPath, emptyDir (Memory)

**Follow-up:** What happens when you mount an empty named volume over a folder that has files in the image? Docker copies the image content into the new volume first; a bind mount would instead hide the image content.

---

### Q13. What is Docker Compose, and when would you use it?

**Answer (say this):** Docker Compose lets me define a multi-container application in one YAML file, usually `compose.yaml`, with services, networks, volumes, environment variables, health checks, and dependencies. Then I start everything with `docker compose up -d` and remove it with `docker compose down`. Compose creates a dedicated network, so services can reach each other by service name. I use it mostly for local development, for example an app with Postgres and Redis, and in CI for integration tests where I need real dependencies for a short time. It runs on a single host, so for production at scale I use Kubernetes or a managed service like ECS. Today it is Compose v2, run as `docker compose` with a space.

**Key points:**
- Declarative multi-container setup in YAML
- Service-name DNS on a project network
- Great for dev and CI integration tests
- v2 plugin: `docker compose`; `version:` key is obsolete

**Follow-up:** How do you have different settings for dev and prod? Use `compose.override.yaml`, multiple `-f` files, profiles, or `.env` variable substitution.

---

### Q14. What is the difference between a tag and a digest, and why should you avoid `latest`?

**Answer (say this):** A tag is a human-readable label, like `1.4.2` or `latest`, that points to an image. Tags are mutable: someone can push a different image with the same tag. A digest is the SHA-256 hash of the image manifest, like `sha256:abc...`, and it always refers to exactly the same content. `latest` is just a default tag name; it does not mean newest. If I deploy `latest`, I do not know exactly what is running, different nodes may pull different versions, and rollback becomes hard. So I tag images with a version and the Git commit SHA, use immutable tags in the registry, and pin by digest for critical deployments.

**Key points:**
- Tag = movable pointer; digest = immutable content ID
- `latest` is the default tag, not the newest version
- Use semver + Git SHA tags, immutable tags in ECR/Harbor
- Signatures are attached to digests

**Follow-up:** How do you find an image's digest? `docker image inspect -f '{{index .RepoDigests 0}}' image:tag` or `docker buildx imagetools inspect image:tag`.

---

## Intermediate

### Q15. How do containers work under the hood? Explain namespaces and cgroups.

**Answer (say this):** A container is a normal Linux process with two kernel features applied. Namespaces control what the process can see. The PID namespace gives it its own process tree, so the app is PID 1; the network namespace gives it its own interfaces, IP, and ports; the mount namespace gives it its own root filesystem; UTS gives its own hostname; IPC isolates shared memory; and the user namespace can map root inside to an unprivileged user outside. Control groups, or cgroups, control what the process can use: memory, CPU, I/O, and number of processes. On top of that, the filesystem comes from an overlay of image layers. So a container is isolation plus limits, not a small VM.

**Key points:**
- Namespaces: pid, net, mnt, uts, ipc, user, cgroup
- cgroups: memory, CPU, I/O, PIDs limits and accounting
- Overlay filesystem for the root filesystem
- Plus security layers: capabilities, seccomp, AppArmor/SELinux

**Follow-up:** How does `docker exec` work then? It starts a new process and joins it to the existing namespaces and cgroup of the running container.

---

### Q16. What is a union or overlay filesystem, and what is copy-on-write?

**Answer (say this):** Docker uses a union filesystem, by default overlay2 on Linux, to combine many read-only image layers into a single view. When a container starts, Docker adds a thin writable layer on top. When the container reads a file, it sees the top-most version of it. When it modifies a file that exists in a lower layer, the file is first copied up into the writable layer and then changed; that is copy-on-write. Deleting a lower-layer file only adds a whiteout marker. This design lets many containers share the same image layers, which saves disk space and makes container start fast. It also explains why deleting files in a later Dockerfile step does not make the image smaller.

**Key points:**
- overlay2: lowerdir (image), upperdir (container), merged view
- Copy-on-write on first modification
- Whiteouts for deletions
- Write-heavy data belongs in volumes, not the writable layer

**Follow-up:** Why should databases use volumes instead of the writable layer? Volumes bypass the overlay copy-on-write overhead, give better I/O, and keep data when the container is removed.

---

### Q17. Explain the Docker architecture: CLI, dockerd, containerd, shim, and runc.

**Answer (say this):** When I type a `docker` command, the CLI sends a REST API call to the Docker daemon, `dockerd`, usually over the Unix socket `/var/run/docker.sock`. `dockerd` handles high-level features: builds through BuildKit, networks, volumes, and the API. For running containers, it calls `containerd` over gRPC. containerd manages the container lifecycle, images, and snapshots. For each container, containerd starts a shim process, which then calls `runc`. runc is the low-level OCI runtime: it creates the namespaces and cgroups, starts the process, and exits. The shim stays as the parent, holding stdio and the exit code, so containers keep running even if dockerd or containerd restarts.

**Key points:**
- CLI -> dockerd (REST) -> containerd (gRPC) -> shim -> runc
- runc creates the container and exits
- Shim enables daemon restarts without killing containers (with live-restore)
- Kubernetes talks to containerd via CRI without dockerd

**Follow-up:** Why is access to `docker.sock` dangerous? Anyone who can call the Docker API can start a privileged container that mounts the host root filesystem, which is equal to root on the host.

---

### Q18. What is OCI, and why do Docker images still work after Kubernetes removed dockershim?

**Answer (say this):** OCI, the Open Container Initiative, defines open standards for containers. There are three specifications: the image spec, which defines the image format with its manifest, config, and layers; the runtime spec, which defines how to run a container from a filesystem bundle, with runc as the reference implementation; and the distribution spec, which defines the registry API. Kubernetes removed dockershim in version 1.24, which means kubelet no longer talks to the Docker daemon. But images built by Docker are standard OCI images, so containerd or CRI-O can pull and run them without any change. So developers can keep using Docker to build images, and clusters run them through a CRI runtime.

**Key points:**
- Image, runtime, and distribution specs
- runc is the reference runtime
- dockershim removal affected the node runtime, not the image format
- Registries also store other OCI artifacts (Helm charts, SBOMs, signatures)

**Follow-up:** What is CRI? The Container Runtime Interface is the gRPC API kubelet uses to talk to runtimes such as containerd and CRI-O.

---

### Q19. How does the Docker build cache work, and how do you make builds faster?

**Answer (say this):** Each Dockerfile instruction produces a layer, and Docker caches it. If an instruction and its inputs have not changed, the cached layer is reused. For COPY and ADD, Docker compares file checksums; for RUN, it compares only the command text. Once one layer changes, every layer after it is rebuilt. So I order the Dockerfile from least to most frequently changing: base image and system packages first, then copy only dependency manifests like `requirements.txt` or `package-lock.json` and install dependencies, and copy the source code last. I also use `.dockerignore`, BuildKit cache mounts for package managers, and in CI I export and import cache from a registry with `--cache-to` and `--cache-from`, because CI runners usually start empty.

**Key points:**
- Cache invalidation cascades to all later steps
- Dependencies before source code
- `.dockerignore` avoids accidental cache busting
- BuildKit cache mounts and remote cache for CI

**Follow-up:** Why can `RUN apt-get update` give stale results? Because Docker caches it by command text, so it can reuse an old package index; combine update and install in one RUN, or build with `--no-cache` or `--pull` periodically.

---

### Q20. What is a multi-stage build, and why use it?

**Answer (say this):** A multi-stage build is a Dockerfile with more than one FROM. Each FROM starts a new stage. I use an early stage with full build tools, like a compiler, SDK, or dev dependencies, to build the application, and then in the final stage I start from a small runtime base and use `COPY --from=build` to copy only the compiled output. The final image does not contain the compiler, source code, or build caches. For example, a Go service can go from about 900 MB with the golang image to under 20 MB on distroless. Benefits are smaller images, faster pulls, fewer vulnerabilities, and one Dockerfile for everything. I can also use `--target` to build a test stage in CI.

**Key points:**
- Many FROM lines; only the final (or target) stage is shipped
- `COPY --from=<stage>` moves artifacts
- Smaller, more secure images
- `--target` for test or debug stages; BuildKit skips unused stages

**Follow-up:** Can you copy from an external image instead of a stage? Yes, `COPY --from=nginx:1.27-alpine /etc/nginx/nginx.conf /tmp/` works with any image reference.

---

### Q21. How do you reduce the size of a Docker image?

**Answer (say this):** First, I choose a smaller base image: slim variants, Alpine when compatible, or distroless for compiled languages. Second, I use multi-stage builds so build tools stay out of the final image. Third, I keep layers clean: install with `--no-install-recommends`, remove package manager caches in the same RUN instruction, and use flags like `pip --no-cache-dir` or `npm ci --omit=dev`. Fourth, a good `.dockerignore` stops large or unnecessary files from being copied. I check results with `docker history` and tools like `dive` to see which layer is big. Smaller images pull faster, which speeds up scaling and deployments, and they have a smaller attack surface.

**Key points:**
- Slim/alpine/distroless/scratch base
- Multi-stage builds
- Clean up in the same layer; no dev dependencies
- `.dockerignore`; inspect with `docker history` or dive

**Follow-up:** What is a risk with Alpine? It uses musl instead of glibc, so some binaries or Python wheels behave differently or need compiling, which can make builds slower or cause runtime issues.

---

### Q22. What is the difference between exec form and shell form, and why does PID 1 matter?

**Answer (say this):** Exec form is a JSON array, like `CMD ["python", "app.py"]`; Docker runs the program directly, so it becomes PID 1. Shell form is a plain string, like `CMD python app.py`; Docker runs it as `/bin/sh -c`, so the shell may become PID 1. This matters for signals. When I run `docker stop`, or Kubernetes terminates a Pod, SIGTERM is sent to PID 1. Many shells do not forward it, and PID 1 also ignores signals that have no handler. So the app never gets SIGTERM, Docker waits the grace period, then SIGKILLs it, and in-flight requests are lost. I use exec form, end entrypoint scripts with `exec "$@"`, handle SIGTERM in the app, and use `--init` or tini when the process spawns children.

**Key points:**
- Exec form: app is PID 1, gets signals; no variable expansion
- Shell form: `/bin/sh -c`; signals may not reach the app
- PID 1 has no default signal handlers and must reap zombies
- Fixes: exec form, `exec "$@"`, tini/`--init`, SIGTERM handling

**Follow-up:** What is a zombie process? A child that has exited but was not reaped by its parent; if PID 1 does not reap them, they fill the process table, and tini solves that.

---

### Q23. What network drivers does Docker provide?

**Answer (say this):** Docker has several network drivers. Bridge is the default: containers get private IPs on a Linux bridge on the host and use NAT to go out, and I publish ports to reach them from outside. Host removes network isolation, so the container uses the host's network stack directly; it is fast but can cause port conflicts. None gives only a loopback interface, for fully isolated jobs. Overlay connects containers across multiple hosts using VXLAN, and is used with Docker Swarm. Macvlan and ipvlan give containers addresses directly on the physical network, for legacy apps that need to look like real hosts. For most single-host applications, I create a user-defined bridge network.

**Key points:**
- bridge (default), host, none, overlay, macvlan, ipvlan
- Bridge uses veth pairs, a Linux bridge, and NAT
- Overlay = multi-host via VXLAN (Swarm)
- Use user-defined bridges for apps

**Follow-up:** Does `-p` work with host networking? No, published ports are ignored because the container already uses the host's ports directly.

---

### Q24. How do containers communicate with each other? Why use a user-defined network?

**Answer (say this):** Containers on the same Docker network can talk to each other directly using their IP and the port the app listens on, without publishing ports. But IPs change when containers are recreated, so I want names. On the default bridge network there is no automatic DNS between containers. When I create a user-defined bridge with `docker network create`, Docker provides an embedded DNS server at 127.0.0.11 inside each container, so containers can reach each other by container name or network alias, for example `db:5432`. It also gives better isolation, since only containers on that network can talk to each other. Docker Compose creates such a network automatically, which is why service names work as hostnames.

**Key points:**
- Default bridge: no name resolution (legacy `--link`)
- User-defined bridge: DNS by name and alias, better isolation
- No `-p` needed for container-to-container traffic
- `localhost` inside a container is the container itself

**Follow-up:** Can a container be on two networks? Yes, with `docker network connect`; this is how you build a proxy that sits on both a frontend and a backend network.

---

### Q25. What restart policies does Docker support?

**Answer (say this):** Docker has four restart policies. `no` is the default, so the container is not restarted. `on-failure` restarts the container only when it exits with a non-zero code, and I can add a maximum retry count, like `on-failure:5`. `always` restarts the container whenever it stops, and also starts it when the Docker daemon starts. `unless-stopped` is similar to `always`, except that if I stopped the container manually, it stays stopped after a daemon restart. Docker adds an increasing delay between restarts. One important detail: restart policies react only to the process exiting, not to an unhealthy health check. For real self-healing across machines, I rely on an orchestrator like Kubernetes.

**Key points:**
- no, on-failure[:N], always, unless-stopped
- Increasing backoff between restarts
- Not triggered by unhealthy status
- Kubernetes: restartPolicy + controllers, CrashLoopBackOff

**Follow-up:** Which one do you use for a long-running service on a single host? Usually `unless-stopped`, so it survives reboots but respects a manual stop during maintenance.

---

### Q26. How do you limit CPU and memory for a container, and what happens when the limit is reached?

**Answer (say this):** I set limits with flags like `--memory 512m`, `--memory-swap`, `--cpus 1.5`, and `--pids-limit`, which are applied using cgroups. Memory and CPU behave differently. Memory is a hard limit: if the container goes above it, the kernel's OOM killer kills a process, the container usually exits with code 137, and `docker inspect` shows `OOMKilled` true. CPU is compressible: if the container wants more CPU than allowed, it is throttled and becomes slower, but it is not killed. I set memory-swap equal to memory to avoid unpredictable swapping. I base limits on measured usage from `docker stats` or monitoring, plus headroom. In Kubernetes, the same idea appears as requests and limits.

**Key points:**
- Memory over limit -> OOM kill (137)
- CPU over limit -> throttling
- `--pids-limit` prevents fork bombs
- Kubernetes requests/limits map to cgroups

**Follow-up:** Why might a Java app get OOM killed even with a correct heap size? The JVM also uses non-heap memory like metaspace, threads, and native buffers, so set the heap as a percentage of the container limit with `-XX:MaxRAMPercentage` and leave headroom.

---

### Q27. What is HEALTHCHECK, and how does it relate to Kubernetes probes?

**Answer (say this):** HEALTHCHECK in a Dockerfile defines a command that Docker runs inside the container at an interval to check that the application really works, for example calling a `/health` endpoint. Exit code zero means healthy, and non-zero means unhealthy. I can tune interval, timeout, start period, and retries. The status shows in `docker ps`, and Docker Compose can use it with `depends_on` and `condition: service_healthy` to start services in the right order. Plain Docker does not restart unhealthy containers by itself. Kubernetes ignores the Dockerfile HEALTHCHECK completely and uses its own liveness, readiness, and startup probes, which are more flexible.

**Key points:**
- Exit 0 healthy, 1 unhealthy
- Options: interval, timeout, start-period, retries
- Compose `service_healthy`, Swarm replaces unhealthy tasks
- Kubernetes uses probes instead

**Follow-up:** What is the difference between liveness and readiness probes? Liveness failure restarts the container; readiness failure only removes the Pod from Service endpoints until it is ready again.

---

### Q28. How does logging work in Docker?

**Answer (say this):** The best practice is that the application writes logs to standard output and standard error, not to files inside the container. Docker captures these streams through a logging driver. The default is `json-file`, which stores logs on the host, and I read them with `docker logs`, using options like `-f`, `--tail`, and `--since`. The main operational risk is that json-file logs are not rotated by default, so they can fill the disk; I set `max-size` and `max-file`, either per container or globally in `daemon.json`. Other drivers like `local`, `journald`, `fluentd`, `awslogs`, or `gelf` can send logs elsewhere. In Kubernetes, a log agent like Fluent Bit collects stdout logs from every node and ships them centrally.

**Key points:**
- Log to stdout/stderr
- Default json-file driver; rotate with max-size/max-file
- Other drivers: local, journald, fluentd, awslogs, gelf
- Centralize logs with agents (Fluent Bit, Vector, OTel Collector)

**Follow-up:** Why does `docker logs` sometimes show nothing for a Python app? Output is buffered; set `PYTHONUNBUFFERED=1` or use `python -u`.

---

### Q29. How do you handle secrets with Docker?

**Answer (say this):** The first rule is to never put secrets in the image: not with COPY, not in ARG, and not in ENV, because image layers and metadata can be read by anyone who can pull the image, and deleting a file in a later layer does not remove it. At build time, for example when I need a private package registry token, I use a BuildKit secret mount: `RUN --mount=type=secret` with `docker build --secret`, so the secret is available only during that step. At runtime, I inject secrets from outside: environment variables for simple cases, or better, files mounted read-only, Compose or Swarm secrets under `/run/secrets`, and in production a secret manager like Vault or AWS Secrets Manager, or Kubernetes Secrets.

**Key points:**
- Never in COPY, ARG, ENV, or Git
- Build time: BuildKit `--secret` and `--ssh`
- Runtime: mounted files, secret managers, Kubernetes Secrets
- Scan images and repos for leaked secrets; rotate if leaked

**Follow-up:** Why are environment variables not ideal for secrets? They show in `docker inspect`, can leak into logs or crash reports, and are inherited by child processes.

---

### Q30. How does `depends_on` work in Docker Compose? Does it wait for the database to be ready?

**Answer (say this):** By default, `depends_on` controls only the start order: Compose starts the database container before the app container, but it does not wait until the database is actually ready to accept connections. To wait for readiness, I add a healthcheck to the database service, for example `pg_isready` for Postgres, and use the long syntax `depends_on` with `condition: service_healthy`. There is also `service_completed_successfully` for one-time jobs like migrations. Even with this, I make the application itself retry connections with backoff, because in production, and especially in Kubernetes, there is no start-order guarantee and dependencies can restart at any time.

**Key points:**
- Short syntax = start order only
- `condition: service_healthy` + healthcheck = readiness wait
- `service_completed_successfully` for init/migration jobs
- App should still retry connections

**Follow-up:** How is this handled in Kubernetes? With readiness probes, init containers, and application-level retries, since Kubernetes has no direct `depends_on`.

---

## Advanced

### Q31. What are the most important container security best practices?

**Answer (say this):** I think about security in three places: the image, the runtime, and the supply chain. For the image, I use a minimal trusted base like slim or distroless, multi-stage builds, no secrets, and a non-root user with a numeric UID. At runtime, I avoid `--privileged`, drop all Linux capabilities and add back only what is needed, set `no-new-privileges`, use a read-only root filesystem with tmpfs for temporary files, keep the default seccomp and AppArmor or SELinux profiles, set resource limits, and never mount the Docker socket into application containers. For the supply chain, I scan images in CI, generate SBOMs, sign images, deploy by digest, and rebuild regularly to get patches. Rootless Docker or user namespaces add another layer.

**Key points:**
- Image: minimal base, non-root, no secrets
- Runtime: cap-drop ALL, read-only, no-new-privileges, no privileged, no docker.sock
- Supply chain: scan, SBOM, sign, pin digests, rebuild often
- Kubernetes: securityContext + Pod Security Standards

**Follow-up:** What does `--privileged` actually do? It gives all capabilities, access to all host devices, and disables seccomp and AppArmor confinement, so the container can easily take over the host.

---

### Q32. How do you integrate image scanning into a CI/CD pipeline, and how do you handle the findings?

**Answer (say this):** In the pipeline, after building the image, I run a scanner like Trivy before pushing or before promoting the image. I typically fail the build on fixable HIGH and CRITICAL vulnerabilities, for example `trivy image --exit-code 1 --severity HIGH,CRITICAL --ignore-unfixed`, and I also run `trivy config` on the Dockerfile and a secret scan on the repository. For findings, I first check whether a newer base image or dependency version fixes the problem, because most CVEs come from the base image. If there is no fix, or the vulnerable code is not reachable, I document an exception with an expiry date in an ignore file rather than silently skipping it. I also re-scan images in the registry regularly, because new CVEs appear after the build.

**Key points:**
- Scan after build, gate before push/deploy
- Fail on fixable HIGH/CRITICAL; avoid noise with `--ignore-unfixed`
- Fix by updating base image/dependencies; document exceptions
- Continuous registry scanning (ECR, Harbor) and automated base updates

**Follow-up:** How do you keep base images up to date automatically? Use Dependabot or Renovate to open pull requests for new base image tags or digests, and rebuild on a schedule.

---

### Q33. What is an SBOM, and how does image signing work?

**Answer (say this):** An SBOM, or software bill of materials, is a machine-readable list of every package and version inside an image, usually in SPDX or CycloneDX format. I generate it with tools like Syft or Trivy, or BuildKit can attach it with `--sbom=true`. When a new vulnerability is announced, I can quickly search SBOMs to see which images are affected. Image signing proves who built an image and that it has not been changed. With Sigstore Cosign, I sign the image digest, either with a key or keyless using the CI system's OIDC identity, and the signature is stored in the registry. Then an admission controller like Kyverno verifies signatures and blocks unsigned images in Kubernetes.

**Key points:**
- SBOM formats: SPDX, CycloneDX
- Tools: Syft, Trivy, BuildKit attestations
- Cosign signs digests; keyless uses OIDC + transparency log
- Enforce with Kyverno, Sigstore policy-controller, or Gatekeeper

**Follow-up:** What is provenance? It is a signed attestation describing how and where the image was built (source, builder, parameters), as described by SLSA; BuildKit can add it with `--provenance`.

---

### Q34. What is BuildKit, and what features does it add?

**Answer (say this):** BuildKit is the modern build engine behind `docker build`, and it is the default since Docker Engine 23. It builds the Dockerfile as a dependency graph, so independent stages run in parallel and unused stages are skipped. It has better caching, including cache export and import to a registry or CI cache, which is important for fresh CI runners. It adds special RUN mounts: cache mounts to keep package manager caches between builds, secret mounts to use credentials without saving them in layers, and SSH mounts to clone private repositories. With buildx, it supports multi-platform builds, and it can attach SBOM and provenance attestations. It also has cleaner output and build checks that warn about bad Dockerfile patterns.

**Key points:**
- Default builder; `docker build` = `docker buildx build`
- Parallel stages, skips unused stages
- `--mount=type=cache|secret|ssh`
- Remote cache, multi-platform, attestations

**Follow-up:** How do you see the full output of a failing RUN step? Use `--progress=plain`, and add `--no-cache` if you need the step to run again.

---

### Q35. How do you build multi-architecture images, and why would you need them?

**Answer (say this):** Many environments now mix CPU architectures: developers on ARM laptops, and servers on amd64 or ARM instances like AWS Graviton, which are often cheaper. A multi-architecture image is a manifest list, or image index, that points to one image per platform under the same tag. The runtime automatically pulls the right one for the node. I build it with `docker buildx build --platform linux/amd64,linux/arm64 --push`, using either QEMU emulation, native builder nodes for each architecture, or cross-compilation in the Dockerfile using the `BUILDPLATFORM` and `TARGETARCH` build arguments, which is much faster for languages like Go. I check the result with `docker buildx imagetools inspect`.

**Key points:**
- Image index with one manifest per platform
- buildx with QEMU, native nodes, or cross-compilation
- `TARGETPLATFORM`, `TARGETARCH`, `BUILDPLATFORM` args
- Wrong architecture causes `exec format error`

**Follow-up:** Why is emulated building slow? QEMU translates every CPU instruction, so heavy compile steps can be many times slower; cross-compiling or native ARM runners avoids that.

---

### Q36. How do you build Docker images inside CI, and what are the risks of mounting the Docker socket or using Docker-in-Docker?

**Answer (say this):** There are a few options. Mounting the host's `/var/run/docker.sock` into the CI job is simple and fast, but any job can then control the host's Docker daemon, start privileged containers, and see other jobs' containers, so it is effectively root on the build host. Docker-in-Docker runs a separate daemon inside a privileged container, which isolates jobs from each other but requires `--privileged`, which is also risky and has caching challenges. Safer alternatives are daemonless or rootless builders: BuildKit in rootless mode, Kaniko, or Buildah, which build images without a privileged Docker daemon. On managed CI, ephemeral VM-based runners also reduce the risk because each job gets a fresh machine.

**Key points:**
- docker.sock mount = root on the host, no isolation
- DinD needs privileged mode
- Prefer rootless BuildKit, Kaniko, Buildah, or ephemeral VM runners
- Use remote cache to keep daemonless builds fast

**Follow-up:** How do you build images in Kubernetes-based CI runners? Use a rootless BuildKit pod or a remote BuildKit service, or Kaniko/Buildah, instead of mounting the node's container runtime socket.

---

### Q37. What is rootless Docker, and how is it different from running as a non-root user in the container?

**Answer (say this):** These are two different layers. `USER` in the Dockerfile controls the user inside the container; without user namespaces, UID 0 inside is UID 0 on the host, so running as non-root inside reduces damage if the app is compromised. Rootless Docker runs the Docker daemon and containers entirely as an unprivileged host user, using user namespaces. Even root inside the container maps to a normal user on the host, so a container escape gives the attacker only that user's permissions. A middle option is `userns-remap` on a normal daemon. Rootless mode has some limitations, like certain networking features and privileged ports, but it greatly reduces risk. Podman is rootless by default.

**Key points:**
- `USER` = identity inside the container
- Rootless = daemon and containers run as unprivileged host user
- User namespaces map container root to a high host UID
- Best: both non-root in the image and rootless/userns on the host

**Follow-up:** How does Kubernetes support this? With `runAsNonRoot`, `runAsUser`, and newer user namespace support for Pods (`hostUsers: false`).

---

### Q38. What are alternatives to Docker, such as containerd and Podman, and when would you use them?

**Answer (say this):** containerd is the runtime that Docker itself uses under the hood, and it is the most common runtime on Kubernetes nodes. On a node, I use `crictl` to inspect containers and images, and `nerdctl` gives a Docker-like CLI for containerd. CRI-O is a lightweight runtime made only for Kubernetes and is used, for example, in OpenShift. Podman is a daemonless, rootless-by-default alternative to the Docker CLI with almost the same commands, plus support for pods and generating Kubernetes YAML and systemd units. For building, Buildah and Kaniko build images without a daemon. Because they all follow OCI standards, images move freely between them, so the choice depends on security needs and environment.

**Key points:**
- containerd: default Kubernetes runtime; crictl, nerdctl
- CRI-O: Kubernetes-only runtime
- Podman: daemonless, rootless, Docker-compatible CLI
- Buildah/Kaniko: daemonless image builds

**Follow-up:** You SSH into a Kubernetes node and `docker ps` does not work. What do you use? `crictl ps` and `crictl logs`, since the node runs containerd or CRI-O without the Docker daemon.

---

### Q39. How do Docker concepts map to Kubernetes?

**Answer (say this):** Kubernetes runs the same OCI images, but at cluster level and declaratively. A container runs inside a Pod, which is one or more containers sharing a network namespace. The `docker run` flags become the Pod spec: ENTRYPOINT and CMD map to `command` and `args`; environment variables come from `env`, ConfigMaps, and Secrets; volumes become PersistentVolumeClaims, bind mounts are like hostPath, and tmpfs is like an emptyDir in memory. `--memory` and `--cpus` become resource requests and limits. HEALTHCHECK becomes liveness, readiness, and startup probes. Restart policies become controllers like Deployments, and user-defined network DNS becomes Services with CoreDNS. Security flags like `--user` and `--cap-drop` map to `securityContext`.

**Key points:**
- Pod = group of containers sharing network (and optionally other namespaces)
- Docker flags -> Pod spec fields
- Compose file -> Deployments, Services, PVCs, or a Helm chart
- Same images, same cgroups, same debugging ideas

**Follow-up:** What does Kubernetes add that Docker alone does not have? Multi-node scheduling, self-healing, rolling updates and rollbacks, autoscaling, service discovery and load balancing across nodes, and declarative desired state.

---

### Q40. Explain how a container gets network access on a bridge network, step by step.

**Answer (say this):** When a container starts on a bridge network, Docker creates a new network namespace for it. Then it creates a virtual ethernet pair: one end goes inside the container as `eth0`, and the other end is attached to a Linux bridge on the host, like `docker0` or a bridge for a user-defined network. Docker's IPAM assigns the container an IP from the network subnet and sets the bridge as the default gateway. For outbound traffic, iptables or nftables masquerade rules NAT the container IP to the host IP. For published ports, DNAT rules forward traffic from the host port to the container IP and port, with a userland proxy as a fallback. On user-defined networks, the embedded DNS at 127.0.0.11 resolves container names.

**Key points:**
- Network namespace + veth pair + Linux bridge
- IPAM assigns IP and gateway
- MASQUERADE for outbound, DNAT for published ports
- Embedded DNS on user-defined networks

**Follow-up:** Why can't containers on two different user-defined networks talk? Each network is a separate bridge, and Docker adds isolation rules that drop traffic between them unless a container is connected to both.

---

## Troubleshooting scenarios

### Q41. A container exits immediately after you start it. How do you troubleshoot?

**Answer (say this):** First I remember that a container lives only as long as its main process. So I run `docker ps -a` to see the exit code, and `docker logs` to read any error. Exit code 0 usually means the main process simply finished, for example the image's default command is `bash` without a terminal, or the app started as a background daemon and the foreground process ended. Then the fix is to run the service in the foreground, like `nginx -g 'daemon off;'`. A non-zero code means an error: 1 is usually an app or config error, 127 means the command was not found, and 126 means it is not executable. I use `docker inspect` to check the command and environment, and `docker run -it --entrypoint sh image` to get inside and test manually.

**Key points:**
- Container = main process lifetime
- `docker ps -a`, `docker logs`, `docker inspect`
- Exit 0: process finished or daemonized; non-zero: error
- Debug with `--entrypoint sh`

**Follow-up:** What does exit code 127 usually mean in a Docker context? The command or entrypoint file was not found, for example a typo, a missing binary in a slim image, or a script with Windows line endings.

---

### Q42. A container keeps restarting with exit code 137. What is happening?

**Answer (say this):** Exit code 137 means the process was killed with SIGKILL, because 137 is 128 plus 9. The two common causes are an out-of-memory kill or a forced stop after the grace period. I check `docker inspect -f '{{.State.OOMKilled}}'`. If it is true, the container went over its memory limit. Then I look at `docker stats` and monitoring to see real memory usage, check for memory leaks, and check runtime settings, for example a JVM heap that is too large for the container limit. The fix is either to raise the limit to a realistic value with headroom, or to reduce the app's memory use. If OOMKilled is false, it might be a `docker stop` or `docker kill`, or the host's own OOM killer, so I check `docker events` and `dmesg` on the host.

**Key points:**
- 137 = 128 + SIGKILL (9)
- Check `State.OOMKilled`, `docker stats`, `dmesg`
- Fix limit or memory usage (heap tuning, leaks)
- Same as `OOMKilled` / CrashLoopBackOff in Kubernetes

**Follow-up:** What is the difference between exit 137 and 143? 143 is 128 plus 15, meaning the process exited on SIGTERM, which is a normal graceful stop.

---

### Q43. The app works inside the container, but you cannot reach it from the host. What do you check?

**Answer (say this):** I check the path step by step. First, is the port published? `docker ps` or `docker port` should show something like `0.0.0.0:8080->80/tcp`; EXPOSE alone is not enough. Second, is the mapping correct, meaning the container-side port is the one the app really listens on? Third, and very common, is the app listening on 127.0.0.1 inside the container? Then it only accepts connections from inside, so I change it to listen on 0.0.0.0. I can confirm with `ss -tlnp` inside the container or with a netshoot container in the same network namespace. Fourth, I check host-level issues: another process on the host port, firewall or security group rules, and on Docker Desktop, that I use localhost correctly.

**Key points:**
- Published port present and mapped to the right container port
- App bound to `0.0.0.0`, not `127.0.0.1`
- Verify with `ss -tlnp` or netshoot
- Host firewall, cloud security groups, port conflicts

**Follow-up:** How do you test from inside the container namespace if the image has no tools? `docker run --rm -it --network container:<name> nicolaka/netshoot` and then use `curl`, `ss`, or `dig`.

---

### Q44. Two containers cannot talk to each other. How do you debug it?

**Answer (say this):** First I check that both containers are on the same user-defined network, using `docker inspect` or `docker network inspect`. If they are on the default bridge, name resolution will not work, so I create a network and attach both. Next I check what hostname the client uses. A very common mistake is using `localhost`, which inside a container means the container itself; it should be the service or container name. Then I test DNS and the port from the client side, for example with `nslookup db` and `nc -zv db 5432`, or from a netshoot container on the same network. I also confirm the server listens on 0.0.0.0 and on the expected port, and that it is actually ready, not still starting.

**Key points:**
- Same user-defined network?
- Use service/container name, not localhost
- Test DNS (`nslookup`) and port (`nc -zv`)
- Server binding and readiness; Compose `service_healthy`

**Follow-up:** In Compose, the app fails at startup because the DB is not ready. Fix? Add a DB healthcheck with `depends_on: condition: service_healthy`, and add connection retries in the app.

---

### Q45. `docker stop` always takes about 10 seconds, and the app does not shut down cleanly. Why?

**Answer (say this):** The 10 seconds is Docker's default grace period. It means SIGTERM did not stop the main process, so Docker waited and then sent SIGKILL, and the exit code is usually 137. The common reasons are that the Dockerfile uses shell form, so `/bin/sh` is PID 1 and does not forward the signal; an entrypoint script starts the app without `exec`, so the shell stays PID 1; or the app runs as PID 1 and has no SIGTERM handler, because PID 1 ignores signals without handlers. I check with `docker exec <c> ps` to see what PID 1 is. Fixes are exec form, `exec "$@"` at the end of entrypoint scripts, handling SIGTERM in the app, or adding an init with `--init` or tini.

**Key points:**
- Default timeout 10s, then SIGKILL (exit 137)
- Shell form or missing `exec` -> shell is PID 1
- PID 1 ignores unhandled signals
- Fix: exec form, `exec "$@"`, signal handling, tini

**Follow-up:** Why does this matter for Kubernetes deployments? During rolling updates, Pods get SIGTERM; if it is ignored, they are killed after the grace period and in-flight requests fail.

---

### Q46. The Docker host is running out of disk space. What do you do?

**Answer (say this):** First I measure with `docker system df` and `docker system df -v` to see whether images, containers, volumes, or the build cache use the space, and I also check container log files, because json-file logs without rotation are a very common cause. Then I clean up safely: `docker container prune` for stopped containers, `docker image prune`, or with `-a` for all unused images, and `docker builder prune` for build cache. I am careful with `docker volume prune`, because volumes can contain real data. To prevent it from happening again, I configure log rotation in `daemon.json`, schedule pruning on CI agents, use smaller images, and add disk usage alerts. If needed, I move Docker's data root to a larger disk.

**Key points:**
- Measure: `docker system df -v`, log sizes
- Prune containers, images, build cache; volumes with care
- Log rotation (`max-size`, `max-file`)
- Scheduled cleanup and monitoring on CI hosts

**Follow-up:** Where are container logs stored by default? With the json-file driver on Linux, under `/var/lib/docker/containers/<id>/<id>-json.log`.

---

### Q47. An image works on a developer's laptop but fails on the server with `exec format error`. Why?

**Answer (say this):** `exec format error` means the kernel cannot execute the binary format, and in Docker this is almost always a CPU architecture mismatch. For example, the developer built the image on an ARM-based laptop, so the image is `linux/arm64`, and the server is `linux/amd64`, or the opposite. I confirm with `docker image inspect -f '{{.Architecture}}'` and `uname -m` on the server. The fix is to build for the right platform with `--platform linux/amd64`, or better, build a multi-architecture image with buildx in CI so each node pulls the correct variant. Another less common cause is an entrypoint script without a proper shebang line, or with Windows CRLF line endings.

**Key points:**
- Usually arm64 vs amd64 mismatch
- Check image architecture vs host `uname -m`
- Build with `--platform` or multi-arch in CI
- Also check shebang and line endings in scripts

**Follow-up:** Why should images be built in CI and not on laptops? CI gives a controlled, reproducible build environment and platform, plus scanning, signing, and traceability to a commit.

---

### Q48. A non-root container gets "Permission denied" when writing to a mounted volume or bind mount. How do you fix it?

**Answer (say this):** This usually comes from a UID mismatch. The process runs as, for example, UID 10001, but the mounted folder is owned by root or by another UID on the host, and Linux checks numeric IDs, not names. I check with `docker exec <c> id` and `ls -ln` on the mount path. For a bind mount, I change the ownership on the host to the UID the container uses, or run the container with `--user` matching the host user. For named volumes, I make sure the folder exists in the image and is owned by the app user before the volume is first created, because Docker copies ownership from the image into a new volume. I do not fix it by running as root. On SELinux hosts, I also check labels and use the `:z` or `:Z` mount option.

**Key points:**
- Numeric UID/GID mismatch between container user and files
- Check `id` and `ls -ln`
- chown host folder, match `--user`, or prepare folder ownership in the image
- SELinux: `:z` / `:Z`; Kubernetes: `fsGroup`

**Follow-up:** How is this solved in Kubernetes? Set `securityContext.fsGroup` so the volume is group-owned by that GID, or use an init container to fix permissions.

---

## Final tips for the interview

- Start answers with a one-line definition, then explain how it works, then give a real example from a pipeline or cluster.
- When you troubleshoot, say your steps in order: state, logs, inspect, get inside, fix, prevent.
- Connect Docker answers to Kubernetes and CI/CD whenever possible; interviewers like seeing the bigger picture.
- If you do not know something, say how you would find out (docs, `docker inspect`, a quick test) instead of guessing.

Back to the [module index](README.md).

