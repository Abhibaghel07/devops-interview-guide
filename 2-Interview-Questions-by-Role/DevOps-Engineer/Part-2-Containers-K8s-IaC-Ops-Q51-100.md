# DevOps Engineer — Part 2: Docker, Kubernetes, IaC, Linux & Operations (Q51–Q100)

> **How to use:** Read the "Answer" part out loud until you can say it in 30–60 seconds without looking.
> Use "Key points" to go deeper only when the interviewer asks for more detail or wants commands.

---

### Q51. What is the difference between a Docker image and a container, and what are image layers?

**Answer (say this, 30–60 sec):** An image is a read-only template. It has the filesystem and metadata like the default command, environment and exposed ports. A container is a running instance of that image, with a thin writable layer on top. The image is built from layers. Each instruction in the Dockerfile that changes the filesystem, like RUN, COPY or ADD, creates a new layer. Layers are cached and shared, so if ten images use the same base, the base is stored only once. That is also why the order of instructions in a Dockerfile matters for build speed.

**Key points / details:**
- Layers are content-addressed (SHA256 digests) and stacked with a union filesystem (overlay2 is the default storage driver).
- Container writes go to the top writable layer (copy-on-write); they are lost when the container is removed unless you use volumes.
- `docker history <image>` shows the layers and their sizes; `docker image inspect` shows the digest and config.
- Deleting a file in a later layer does not shrink the image — the file still exists in the earlier layer.
- Tags are mutable pointers; digests (`image@sha256:...`) are immutable. Use digests for reproducible deploys.

**Follow-up:** *Why does changing one line in the Dockerfile rebuild everything after it?* Because the cache is sequential: once one layer changes, every layer after it has a different parent, so Docker must rebuild them.

---

### Q52. How do containers achieve isolation? Explain namespaces and cgroups.

**Answer (say this, 30–60 sec):** Containers are just Linux processes with two kernel features around them. Namespaces control what a process can see — its own process tree, network stack, mount points, hostname and users. Cgroups control what a process can use — how much CPU, memory, and I/O it can consume. So namespaces give isolation and cgroups give resource limits. Containers share the host kernel, which is why they start fast and are light compared to VMs, but it also means isolation is weaker than a VM.

**Key points / details:**
- Main namespaces: `pid`, `net`, `mnt`, `uts`, `ipc`, `user`, `cgroup` (and `time` on newer kernels).
- cgroups v2 is the default on modern distros; Kubernetes requests/limits map to cgroup settings like `cpu.max` and `memory.max`.
- When a container exceeds its memory limit, the kernel OOM killer kills it (exit code 137).
- Extra hardening: seccomp profiles, AppArmor/SELinux, dropping Linux capabilities, running as non-root, rootless Docker or user namespaces.
- `lsns` and `nsenter -t <pid> -n` let you inspect or enter a container's namespaces from the host.

**Follow-up:** *Is a container as secure as a VM?* No — containers share the kernel, so a kernel exploit can escape. For strong isolation you use VMs or sandboxed runtimes like gVisor or Kata Containers.

---

### Q53. What are your Dockerfile best practices?

**Answer (say this, 30–60 sec):** I start with a small, trusted, pinned base image. I order instructions from least changing to most changing, so dependency installation is cached and only the app code layer rebuilds. I use multi-stage builds so build tools don't go into the final image. I run as a non-root user, add a .dockerignore, combine package install and cleanup in one RUN, and never put secrets in the image.

**Key points / details:**
- Pin versions: `FROM eclipse-temurin:21-jre-alpine` or by digest — avoid `latest`.
- Copy dependency manifests first (`pom.xml`, `package.json`, `requirements.txt`), install, then copy source.
- `.dockerignore` excludes `.git`, `target/`, `node_modules`, local env files.
- `RUN apt-get update && apt-get install -y --no-install-recommends ... && rm -rf /var/lib/apt/lists/*` in one layer.
- Use `USER 10001`, `HEALTHCHECK` (for plain Docker), exec-form `ENTRYPOINT`.
- Build-time secrets: `RUN --mount=type=secret,id=npmrc ...` with BuildKit, not `ARG`/`ENV`.

**Follow-up:** *Why not pass a token with ARG?* Build args are visible in `docker history` and image metadata, so the secret leaks; BuildKit secret mounts are not stored in any layer.

---

### Q54. What is a multi-stage build and why use it?

**Answer (say this, 30–60 sec):** A multi-stage build has more than one FROM in the same Dockerfile. The first stage has the full toolchain — JDK, Maven, compilers — and builds the artifact. The final stage starts from a small runtime image and copies only the artifact from the build stage. So the final image is smaller, has fewer packages, and fewer vulnerabilities. It also means the build is reproducible inside Docker, and the CI agent doesn't need every tool installed.

**Key points / details:**
- `COPY --from=build` copies files from a named stage.
- `docker build --target build` lets you stop at a stage (useful for running tests).
- Final stage can be `distroless` or alpine/slim; distroless has no shell, which is good for security but harder to debug.
- BuildKit builds independent stages in parallel and skips unused stages.

```dockerfile
FROM maven:3.9-eclipse-temurin-21 AS build
WORKDIR /src
COPY pom.xml .
RUN mvn -q dependency:go-offline
COPY src ./src
RUN mvn -q package -DskipTests

FROM eclipse-temurin:21-jre-alpine
WORKDIR /app
COPY --from=build /src/target/app.jar app.jar
USER 10001
ENTRYPOINT ["java","-jar","/app/app.jar"]
```

**Follow-up:** *How do you speed up the Maven stage in CI?* Use a BuildKit cache mount like `RUN --mount=type=cache,target=/root/.m2 mvn package`, or a registry-based build cache.

---

### Q55. What is the difference between CMD and ENTRYPOINT?

**Answer (say this, 30–60 sec):** ENTRYPOINT defines the main executable of the container. CMD gives default arguments, or a default command if there is no ENTRYPOINT. If you pass arguments to docker run, they replace CMD but are appended to ENTRYPOINT. A common pattern is ENTRYPOINT for the binary and CMD for default flags. I always use the exec form, the JSON array, so the process runs as PID 1 and receives signals like SIGTERM correctly for graceful shutdown.

**Key points / details:**
- Exec form: `ENTRYPOINT ["nginx","-g","daemon off;"]`. Shell form `ENTRYPOINT nginx ...` runs under `/bin/sh -c`, and signals don't reach the app.
- Override at runtime: `docker run --entrypoint sh image`; in Kubernetes, `command` overrides ENTRYPOINT and `args` overrides CMD.
- Wrapper scripts should end with `exec "$@"` so the app replaces the shell as PID 1.
- For zombie reaping, use `docker run --init` or `tini`.

```dockerfile
ENTRYPOINT ["python", "app.py"]
CMD ["--port", "8080"]
# docker run img --port 9090  -> python app.py --port 9090
```

**Follow-up:** *Why does my container take 10 seconds to stop?* The app isn't receiving SIGTERM (often shell form), so Docker waits for the timeout and sends SIGKILL.

---

### Q56. Explain Docker networking modes.

**Answer (say this, 30–60 sec):** By default, containers attach to a bridge network. They get a private IP and reach outside through NAT, and you publish ports with -p to make them reachable from the host. On a user-defined bridge network, containers can resolve each other by name through Docker's embedded DNS, which the default bridge does not do. Host mode removes network isolation, so the container uses the host's network directly. None means no networking. Overlay networks connect containers across hosts, mainly used in Swarm.

**Key points / details:**
- `docker network create app-net` then `docker run --network app-net --name db ...` — other containers reach it as `db`.
- `-p 8080:80` publishes container port 80 on host port 8080 (via iptables/nftables rules).
- `host` mode: best performance, but port conflicts and less isolation; Linux only in the traditional sense.
- `macvlan`/`ipvlan`: give containers an IP on the physical network.
- Debug: `docker network inspect`, `docker exec <c> getent hosts db`, or run `nicolaka/netshoot` in the same network namespace: `docker run --rm -it --network container:<c> nicolaka/netshoot`.

**Follow-up:** *Two containers on the default bridge can't reach each other by name — why?* The default bridge has no embedded DNS for names; create a user-defined network and attach both.

---

### Q57. What is the difference between volumes, bind mounts and tmpfs?

**Answer (say this, 30–60 sec):** A container's writable layer is temporary, so for data that must survive, we use storage outside it. A named volume is managed by Docker, stored under Docker's directory, and is the recommended way for persistent data like databases. A bind mount maps a specific host path into the container — useful for local development or mounting config, but it depends on the host's folder structure and permissions. tmpfs is stored in memory only, good for temporary or sensitive files that should never hit disk.

**Key points / details:**
- Volume: `docker run -v pgdata:/var/lib/postgresql/data postgres:16`.
- Bind mount: `docker run --mount type=bind,src=$(pwd)/conf,dst=/etc/app,readonly app`.
- tmpfs: `--tmpfs /tmp:rw,size=64m`.
- Common issue: permission denied because host UID differs from the container user UID; fix with matching UID or `chown` in the image.
- Clean up unused volumes with `docker volume prune` (careful in shared hosts).
- In Kubernetes, the equivalents are PersistentVolumeClaims, `hostPath` (avoid in prod), and `emptyDir` with `medium: Memory`.

**Follow-up:** *How do you back up a named volume?* Run a temporary container that mounts the volume and tars it out, e.g. `docker run --rm -v pgdata:/data -v $(pwd):/backup alpine tar czf /backup/pgdata.tgz -C /data .` — for databases, prefer a native dump.

---

### Q58. How do you reduce Docker image size and make images more secure?

**Answer (say this, 30–60 sec):** For size, I use a slim or distroless base, multi-stage builds, a good .dockerignore, and I clean package caches in the same layer. For security, I run as non-root, pin base images, remove shells and package managers when I can, and scan every image in CI. We fail the pipeline on critical vulnerabilities that have a fix. I also rebuild images regularly so base image patches get picked up.

**Key points / details:**
- Scanners: Trivy (`trivy image --severity CRITICAL,HIGH --exit-code 1 --ignore-unfixed img:tag`), Grype, Harbor's built-in Trivy.
- Generate an SBOM (`syft`, `docker buildx build --sbom=true`) and sign images (`cosign sign`).
- Runtime hardening in Kubernetes: `runAsNonRoot: true`, `readOnlyRootFilesystem: true`, `allowPrivilegeEscalation: false`, `capabilities: drop: ["ALL"]`.
- `dive <image>` shows wasted space per layer.
- Fewer packages = smaller attack surface and fewer CVE alerts.

**Follow-up:** *Distroless has no shell — how do you debug it?* Use `kubectl debug -it <pod> --image=busybox --target=<container>` to attach an ephemeral debug container that shares the process namespace.

---

### Q59. A container exits immediately after starting. How do you debug it?

**Answer (say this, 30–60 sec):** First I check the exit code and logs. docker ps -a shows the status and exit code, and docker logs shows what the app printed before it died. The exit code tells me a lot — 1 is usually an app error, 127 means command not found, 137 means it was killed, often for memory. Then I inspect the config — entrypoint, command, environment variables, mounts. If it's still not clear, I override the entrypoint with a shell and run the start command by hand to see the error directly.

**Key points / details:**
- `docker ps -a`, `docker logs <c>`, `docker inspect <c> --format '{{.State.ExitCode}} {{.State.OOMKilled}}'`.
- Exit codes: `0` finished normally (no long-running process), `1` app error, `126` not executable, `127` not found, `137` SIGKILL/OOM, `139` segfault, `143` SIGTERM.
- Override: `docker run -it --entrypoint sh image` and run the command manually.
- Common causes: missing env var/config, wrong path in CMD, CRLF line endings in shell scripts, wrong architecture (`exec format error` — arm64 vs amd64), process running in background (daemon mode) so PID 1 exits.
- `docker events` shows lifecycle events in real time.

**Follow-up:** *What does "exec format error" mean?* The binary or image was built for a different CPU architecture; rebuild with `docker buildx build --platform linux/amd64` or publish a multi-arch image.

---

### Q60. What is Docker Compose and when do you use it?

**Answer (say this, 30–60 sec):** Docker Compose defines a multi-container application in one YAML file — services, networks, volumes, environment and dependencies — and starts everything with one command. I use it for local development and integration testing, for example an app plus a database plus a message queue. It creates a shared network so services talk to each other by service name. For production on many hosts, we use Kubernetes instead, because Compose doesn't give self-healing across nodes, autoscaling or rolling updates in the same way.

**Key points / details:**
- Commands: `docker compose up -d`, `docker compose logs -f api`, `docker compose down -v`.
- `depends_on` with `condition: service_healthy` waits for a healthcheck, not just container start.
- Use `.env` files and profiles (`--profile debug`) for optional services; override files (`compose.override.yaml`) for env-specific changes.
- The `version:` key is obsolete in the Compose Specification — you can drop it.

```yaml
services:
  api:
    build: .
    ports: ["8080:8080"]
    environment:
      DB_HOST: db
    depends_on:
      db: { condition: service_healthy }
  db:
    image: postgres:16
    environment: { POSTGRES_PASSWORD: example }
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 5s
    volumes: [pgdata:/var/lib/postgresql/data]
volumes:
  pgdata: {}
```

**Follow-up:** *How do you use Compose in CI?* Start dependencies with `docker compose up -d --wait`, run integration tests, then always run `docker compose down -v` in a post/cleanup step.

---

### Q61. Explain the Kubernetes architecture.

**Answer (say this, 30–60 sec):** Kubernetes has a control plane and worker nodes. The control plane has the API server, which is the front door for everything; etcd, which stores the cluster state; the scheduler, which decides which node a pod goes to; and the controller manager, which runs loops that keep actual state equal to desired state. On each worker node, the kubelet talks to the API server and runs pods through a container runtime like containerd, and kube-proxy or a CNI like Cilium handles service networking.

**Key points / details:**
- Everything goes through the API server; components watch it — they don't talk to etcd directly (except the API server).
- Declarative model: you submit desired state; controllers reconcile.
- Container runtime via CRI (containerd, CRI-O). Dockershim was removed in 1.24.
- CNI plugin (Calico, Cilium, Flannel, AWS VPC CNI) gives pod networking; CoreDNS gives service discovery.
- Managed services (EKS, AKS, GKE) run the control plane for you; on-prem you must back up etcd (`etcdctl snapshot save`).
- `cloud-controller-manager` integrates with cloud load balancers and volumes.

**Follow-up:** *What happens when you run `kubectl apply -f deployment.yaml`?* The API server authenticates, authorizes and admits it, stores it in etcd; the Deployment controller creates a ReplicaSet, which creates Pods; the scheduler assigns nodes; the kubelet pulls images and starts containers.

---

### Q62. When do you use a Deployment, StatefulSet, DaemonSet, or Job?

**Answer (say this, 30–60 sec):** A Pod is the smallest unit, but we rarely create pods directly. A Deployment is for stateless apps — it manages ReplicaSets and gives rolling updates and rollback. A StatefulSet is for stateful apps like databases or Kafka, where each pod needs a stable name, stable network identity and its own persistent volume. A DaemonSet runs one pod on every node, or selected nodes — used for log agents, node exporters or CNI. A Job runs a task to completion, and a CronJob runs a Job on a schedule, like backups or reports.

**Key points / details:**
- Deployment pods are interchangeable: random names (`api-7d9f8-x2k`), shared PVC only if RWX.
- StatefulSet pods: `db-0`, `db-1`, ordered start/stop, `volumeClaimTemplates`, needs a headless Service for stable DNS (`db-0.db.ns.svc.cluster.local`).
- DaemonSet respects node selectors and tolerations — add tolerations to run on control-plane or tainted nodes.
- Job: `backoffLimit`, `activeDeadlineSeconds`, `ttlSecondsAfterFinished` for cleanup.
- CronJob: `concurrencyPolicy: Forbid` to avoid overlapping runs; `timeZone` field is GA.

**Follow-up:** *Would you run a production database in Kubernetes?* It's possible with a StatefulSet and a good operator, but many teams prefer a managed DB like RDS because backups, failover and upgrades are handled for you.

---

### Q63. Explain Kubernetes Service types and Ingress.

**Answer (say this, 30–60 sec):** Pods come and go and their IPs change, so a Service gives a stable virtual IP and DNS name, and load-balances to pods selected by labels. ClusterIP is internal only and is the default. NodePort opens a port on every node. LoadBalancer asks the cloud to create an external load balancer. Headless services, with clusterIP None, return pod IPs directly — used with StatefulSets. Ingress is a layer-7 entry point: one load balancer with host and path rules that route HTTP traffic to many services, plus TLS termination. It needs an ingress controller like NGINX or Traefik to actually work.

**Key points / details:**
- Service → EndpointSlices → pod IPs; if the selector doesn't match pod labels, there are no endpoints.
- `port` = service port, `targetPort` = container port, `nodePort` = 30000–32767 range.
- `ExternalName` maps to an external DNS name (CNAME).
- Gateway API (GA since 2023) is the modern successor to Ingress with role-separated `Gateway` and `HTTPRoute`; the community ingress-nginx project was retired in March 2026, so new setups should consider Gateway API or another controller.
- TLS: reference a Secret of type `kubernetes.io/tls`; cert-manager automates certificates.

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata: { name: api }
spec:
  ingressClassName: nginx
  tls: [{ hosts: [api.example.com], secretName: api-tls }]
  rules:
  - host: api.example.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend: { service: { name: api, port: { number: 80 } } }
```

**Follow-up:** *Ingress vs LoadBalancer Service?* A LoadBalancer Service is one cloud LB per service at L4; Ingress shares one LB across many services with L7 routing, which is cheaper and more flexible for HTTP.

---

### Q64. How do ConfigMaps and Secrets work, and are Secrets secure?

**Answer (say this, 30–60 sec):** ConfigMaps store non-sensitive config, and Secrets store sensitive data like passwords and tokens. Both can be injected as environment variables or mounted as files. The important point is that Secrets are only base64-encoded, not encrypted, by default. So I make sure etcd encryption at rest is enabled, RBAC restricts who can read secrets, and real secrets come from an external store.

**Key points / details:**
- Env vars don't update when the ConfigMap changes; mounted files do update (eventually), but the app must reload. `subPath` mounts never update.
- Trigger a rollout on config change: checksum annotation in Helm (`checksum/config: {{ include (print $.Template.BasePath "/configmap.yaml") . | sha256sum }}`) or `kubectl rollout restart`.
- `immutable: true` protects config and reduces API server load.
- External secret options: Vault Agent Injector, Vault Secrets Operator, External Secrets Operator, Secrets Store CSI Driver; Sealed Secrets/SOPS for GitOps.
- Enable `EncryptionConfiguration` (or KMS provider) for etcd at rest.

**Follow-up:** *Anyone with `get pods` can see secrets?* Not directly, but anyone who can create pods in a namespace can mount any secret in that namespace — so pod create permission is effectively secret read permission.

---

### Q65. Explain liveness, readiness and startup probes.

**Answer (say this, 30–60 sec):** Readiness tells Kubernetes if the pod can receive traffic. If it fails, the pod is removed from the service endpoints but not restarted. Liveness tells Kubernetes if the container is stuck. If it fails, the kubelet restarts the container. Startup probe is for slow-starting apps — it disables the other probes until the app has started, so liveness doesn't kill it during boot. A common mistake is making liveness check a database; if the DB is down, all pods restart in a loop. Liveness should check only the process itself.

**Key points / details:**
- Probe types: `httpGet`, `tcpSocket`, `exec`, `grpc`.
- Tunables: `initialDelaySeconds`, `periodSeconds`, `timeoutSeconds`, `failureThreshold`, `successThreshold`.
- Readiness can check critical dependencies; liveness should be cheap and local.
- Startup budget = `failureThreshold × periodSeconds` (e.g. 30 × 10s = 5 min).

```yaml
startupProbe:
  httpGet: { path: /actuator/health/liveness, port: 8080 }
  failureThreshold: 30
  periodSeconds: 10
livenessProbe:
  httpGet: { path: /actuator/health/liveness, port: 8080 }
  periodSeconds: 10
readinessProbe:
  httpGet: { path: /actuator/health/readiness, port: 8080 }
  periodSeconds: 5
```

**Follow-up:** *No readiness probe — what happens during a rollout?* Pods get traffic as soon as the container starts, before the app is ready, which causes errors like 502/503 during deployments.

---

### Q66. What are resource requests and limits, and what are QoS classes?

**Answer (say this, 30–60 sec):** Requests are what the scheduler reserves for the pod — it places the pod only on a node with that much free allocatable capacity. Limits are the maximum the container can use. For CPU, going over the limit causes throttling. For memory, going over the limit means the container is OOMKilled. Based on these, a pod gets a QoS class: Guaranteed when requests equal limits for all containers, Burstable when some requests are set, and BestEffort when nothing is set. Under node pressure, BestEffort pods are evicted first.

**Key points / details:**
- CPU in cores/millicores (`500m`), memory in bytes (`512Mi`).
- Many teams set memory limit = request (predictable) and skip CPU limits to avoid throttling, while still setting CPU requests.
- Set JVM heap relative to the container: `-XX:MaxRAMPercentage=75`.
- Use real usage data (Prometheus, `kubectl top`, VPA in recommendation mode) to right-size.
- In-place pod resize (changing resources without restart) is beta and enabled by default from 1.33.
- LimitRange can apply defaults per namespace.

**Follow-up:** *Pod is slow but not using full CPU limit on average?* It may be CPU throttled in short bursts; check `container_cpu_cfs_throttled_periods_total` and raise or remove the CPU limit.

---

### Q67. How does the Horizontal Pod Autoscaler work?

**Answer (say this, 30–60 sec):** HPA automatically changes the replica count of a Deployment or StatefulSet based on metrics. By default it uses CPU or memory utilization from metrics-server, calculated as a percentage of the pod's requests. So requests must be set, otherwise HPA can't calculate utilization. It checks roughly every 15 seconds and uses a formula: desired replicas equals current replicas times current metric divided by target. You can also scale on custom metrics like requests per second or queue length, using Prometheus Adapter or KEDA.

**Key points / details:**
- Formula: `desired = ceil(current × currentMetric / targetMetric)`.
- `behavior` controls scaling speed; default scale-down stabilization window is 300s to avoid flapping.
- Don't set `replicas` in the Deployment manifest when HPA manages it (GitOps/Helm will fight HPA).
- KEDA scales on event sources (Kafka lag, SQS, cron) and can scale to zero.
- HPA scales pods; Cluster Autoscaler or Karpenter scales nodes when pods are Pending.

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata: { name: api }
spec:
  scaleTargetRef: { apiVersion: apps/v1, kind: Deployment, name: api }
  minReplicas: 3
  maxReplicas: 10
  metrics:
  - type: Resource
    resource: { name: cpu, target: { type: Utilization, averageUtilization: 70 } }
```

**Follow-up:** *HPA shows `<unknown>` for targets — why?* metrics-server is missing/unhealthy, or the pods have no CPU requests set.

---

### Q68. How do rolling updates and rollbacks work in Kubernetes?

**Answer (say this, 30–60 sec):** When I change the pod template, for example the image tag, the Deployment creates a new ReplicaSet and slowly scales it up while scaling the old one down. maxSurge controls how many extra pods can be created, and maxUnavailable controls how many can be down. New pods must pass readiness before old pods are removed, so good probes are key. If something goes wrong, kubectl rollout undo goes back to the previous ReplicaSet. In practice, with Helm I use helm rollback, and with GitOps I revert the Git commit.

**Key points / details:**
- `kubectl rollout status deploy/api --timeout=5m` — use in CI to fail the pipeline if rollout doesn't finish.
- `kubectl rollout history deploy/api`, `kubectl rollout undo deploy/api --to-revision=3`.
- `revisionHistoryLimit` controls how many old ReplicaSets are kept.
- `progressDeadlineSeconds` marks the rollout as failed (but doesn't auto-rollback).
- `minReadySeconds` waits before treating a new pod as available.
- Strategy `Recreate` kills all old pods first — downtime, but needed when two versions can't run together.
- Advanced: canary/blue-green with Argo Rollouts or Flagger.

```yaml
strategy:
  type: RollingUpdate
  rollingUpdate: { maxSurge: 25%, maxUnavailable: 0 }
```

**Follow-up:** *Does rollback revert ConfigMap changes?* No — `rollout undo` only reverts the pod template; separate ConfigMaps are not versioned, which is one reason Helm or GitOps rollback is safer.

---

### Q69. What is a PodDisruptionBudget and why do you need it?

**Answer (say this, 30–60 sec):** A PodDisruptionBudget protects an application from voluntary disruptions, like a node drain during upgrades or the autoscaler removing a node. It says, for example, at least two pods must always be available, or at most one can be unavailable. When someone drains a node, the eviction API checks the PDB and blocks the eviction if it would break the budget. Without a PDB, a drain could take down all replicas at once if they're on the same node. It does not protect against involuntary failures like a node crash.

**Key points / details:**
- Use `minAvailable` or `maxUnavailable` (one or the other), as a number or percentage.
- A PDB with `maxUnavailable: 0` or `minAvailable` equal to replicas blocks drains forever — a common cause of stuck node upgrades.
- Works best with multiple replicas plus `topologySpreadConstraints` or pod anti-affinity across nodes/zones.
- `unhealthyPodEvictionPolicy: AlwaysAllow` lets already-unhealthy pods be evicted so they don't block drains.
- `kubectl get pdb` shows `ALLOWED DISRUPTIONS`.

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata: { name: api-pdb }
spec:
  maxUnavailable: 1
  selector: { matchLabels: { app: api } }
```

**Follow-up:** *A node drain is stuck — what do you check?* `kubectl get pdb -A` for budgets with 0 allowed disruptions, then scale up the app or fix unhealthy pods rather than force-deleting.

---

### Q70. Explain Kubernetes RBAC basics.

**Answer (say this, 30–60 sec):** RBAC controls who can do what in the cluster. A Role defines permissions — verbs like get, list, create — on resources like pods or deployments, inside one namespace. A ClusterRole is the same but cluster-wide, or reusable across namespaces. A RoleBinding or ClusterRoleBinding attaches those permissions to a subject — a user, a group, or a ServiceAccount. I follow least privilege: for example, a CI deployer service account only gets rights in its own namespace, not cluster-admin.

**Key points / details:**
- RBAC is additive only — there are no deny rules.
- Pods use ServiceAccounts; tokens are short-lived projected tokens (no auto-created long-lived secrets since 1.24).
- Set `automountServiceAccountToken: false` when a pod doesn't need API access.
- Test permissions: `kubectl auth can-i create deployments -n team-a --as=system:serviceaccount:team-a:deployer`.
- Avoid wildcards (`*`) and avoid giving `escalate`, `bind`, or `impersonate`.
- On EKS, map IAM to Kubernetes with EKS access entries (or the older `aws-auth` ConfigMap); IRSA/Pod Identity for pod-to-AWS access.

```yaml
kind: Role
apiVersion: rbac.authorization.k8s.io/v1
metadata: { name: deployer, namespace: team-a }
rules:
- apiGroups: ["apps"]
  resources: ["deployments"]
  verbs: ["get","list","create","update","patch"]
```

**Follow-up:** *Role vs ClusterRole with a RoleBinding?* A RoleBinding can reference a ClusterRole to grant those permissions only inside that one namespace — useful for reusing standard roles like `edit` or `view`.

---

### Q71. How do you use namespaces, ResourceQuotas and LimitRanges?

**Answer (say this, 30–60 sec):** Namespaces logically separate teams, apps or environments in a cluster. They are the boundary for RBAC, quotas and many policies. A ResourceQuota caps the total resources a namespace can use — total CPU and memory requests, number of pods, PVCs, services of type LoadBalancer, and so on. A LimitRange sets default and min/max requests and limits per container, so pods without resources still get sensible values. Together they stop one team from consuming the whole cluster.

**Key points / details:**
- When a quota for CPU/memory exists, every pod must specify those resources (or get defaults from a LimitRange), otherwise creation is rejected.
- Check usage: `kubectl describe quota -n team-a`.
- Namespaces are not a hard security boundary on their own — add NetworkPolicies (default-deny), Pod Security Admission labels (`pod-security.kubernetes.io/enforce: restricted`), and RBAC.
- Some resources are cluster-scoped (nodes, PVs, ClusterRoles, StorageClasses) — check with `kubectl api-resources --namespaced=false`.

```yaml
apiVersion: v1
kind: ResourceQuota
metadata: { name: team-a-quota, namespace: team-a }
spec:
  hard:
    requests.cpu: "10"
    requests.memory: 20Gi
    limits.memory: 40Gi
    pods: "50"
```

**Follow-up:** *Deployment exists but no pods are created — quota related?* Yes, check `kubectl describe rs` or events; you'll see "exceeded quota" or "must specify limits" errors on the ReplicaSet, not on pods.

---

### Q72. A pod is in CrashLoopBackOff. How do you troubleshoot it?

**Answer (say this, 30–60 sec):** CrashLoopBackOff means the container starts, crashes, and Kubernetes keeps restarting it with increasing delay. First I run kubectl describe pod to see the last state, the exit code and the events. Then kubectl logs with --previous, because the current container may have just restarted and have no logs yet. The exit code guides me — 1 is usually an application error like a missing config or failed DB connection, 137 is OOMKilled or killed by a failing liveness probe.

**Key points / details:**
- `kubectl describe pod <p>` → `Last State: Terminated, Reason, Exit Code`, events.
- `kubectl logs <p> -c <container> --previous`.
- Check liveness probe — too aggressive probes kill healthy-but-slow apps (add a startupProbe).
- Check env/config: `kubectl get pod <p> -o yaml`, referenced ConfigMaps/Secrets exist, mounted paths correct.
- Debug interactively: `kubectl debug <p> -it --copy-to=dbg --container=app -- sh` (copy with a shell), or temporarily override command to `sleep infinity`.
- Check recent changes: `helm history`, `kubectl rollout history`, Argo CD diff.

**Follow-up:** *Logs are empty — what then?* The process may fail before logging (bad entrypoint, missing binary, permissions); check the exit code (127/126), run the image locally, or use a debug copy with a shell to start the command by hand.

---

### Q73. A pod is stuck in Pending. What could be the reasons?

**Answer (say this, 30–60 sec):** Pending means the pod is accepted but not running yet — usually the scheduler can't place it. I run kubectl describe pod and read the scheduler event, which normally says exactly why, like "0/5 nodes are available: insufficient memory". Common reasons are not enough CPU or memory for the requests, node selectors or affinity that no node matches, taints without matching tolerations, or a PVC that isn't bound. If the cluster has an autoscaler, I check if it's adding a node or if it's hitting a max size limit.

**Key points / details:**
- `kubectl describe pod <p>` → `FailedScheduling` event.
- Capacity: `kubectl describe node <n>` (Allocated resources), `kubectl top nodes`.
- Taints: `kubectl get nodes -o custom-columns=NAME:.metadata.name,TAINTS:.spec.taints`.
- PVC: `kubectl get pvc` — `Pending` PVC may be wrong StorageClass, no provisioner, or zone mismatch (`volumeBindingMode: WaitForFirstConsumer` helps).
- Quota issues usually block pod creation entirely, not Pending.
- Too-large requests (bigger than any node) will never schedule — right-size them.
- Cluster Autoscaler / Karpenter logs show why a node wasn't added.

**Follow-up:** *Pod scheduled but stuck in `ContainerCreating`?* That's after scheduling — check events for volume mount failures, CNI IP exhaustion, or missing Secrets/ConfigMaps referenced as volumes.

---

### Q74. How do you fix ImagePullBackOff or ErrImagePull?

**Answer (say this, 30–60 sec):** This means the kubelet can't pull the image. I describe the pod and read the exact error in events. Usually it's one of three things: the image name or tag is wrong, the registry needs authentication and the imagePullSecret is missing or wrong, or the node can't reach the registry because of network, proxy, DNS or certificate problems.

**Key points / details:**
- Error text: `not found` / `manifest unknown` → wrong tag; `unauthorized` / `401` → credentials; `x509` → certificate trust; `i/o timeout` → network/proxy.
- Create pull secret: `kubectl create secret docker-registry harbor-cred --docker-server=harbor.example.com --docker-username='robot$ci' --docker-password=... -n team-a`, then reference via `imagePullSecrets` or attach it to the ServiceAccount.
- Test from a node: `crictl pull harbor.example.com/team/app:1.2.3`.
- Docker Hub rate limits cause `429 Too Many Requests` — use a proxy cache (Harbor/Nexus).
- Architecture mismatch shows as `no matching manifest for linux/arm64`.

**Follow-up:** *Why avoid `imagePullPolicy: Always` with `latest`?* `latest` is mutable, so pods in the same Deployment may run different code; use immutable version tags or digests and `IfNotPresent`.

---

### Q75. A pod keeps getting OOMKilled. What do you do?

**Answer (say this, 30–60 sec):** OOMKilled with exit code 137 means the container used more memory than its limit, and the kernel killed it. First I confirm it in kubectl describe pod — Last State shows Reason OOMKilled. Then I look at the memory graph in Grafana to see if it's a steady leak, a spike under load, or just a limit that's too small. For Java apps, a very common cause is the heap plus non-heap memory being bigger than the container limit. The fix is either to right-size the limit, tune the runtime, or fix the memory leak in the code — not just keep raising the limit blindly.

**Key points / details:**
- Metric: `container_memory_working_set_bytes` vs limit (this is what the kubelet/OOM uses), not RSS alone.
- Java: use `-XX:MaxRAMPercentage=70-75`; remember metaspace, threads, direct buffers.
- Node-level OOM or eviction (`Evicted`, `The node was low on resource: memory`) is different from container-limit OOM — check node pressure.
- Steady growth over hours → leak; take a heap dump (`jcmd <pid> GC.heap_dump`) before the kill.
- Set memory request = limit for critical pods (Guaranteed QoS) to reduce eviction risk.
- Alert on `kube_pod_container_status_last_terminated_reason{reason="OOMKilled"}`.

**Follow-up:** *Can a pod be OOMKilled without hitting its limit?* Yes — if the node runs out of memory, the kernel may kill processes based on OOM score, and BestEffort/Burstable pods are the first targets.

---

### Q76. A Service is unreachable from another pod. How do you troubleshoot?

**Answer (say this, 30–60 sec):** I go layer by layer. First, does the Service have endpoints? If kubectl get endpointslices shows no IPs, the selector doesn't match pod labels or the pods aren't ready. Second, is the port mapping right — service port to targetPort to the actual container port? Third, does DNS resolve the service name from the client pod? Fourth, can I reach the pod IP directly — if yes, the problem is the Service or kube-proxy; if no, it's the app or network. Finally I check NetworkPolicies, because a default-deny policy silently blocks traffic.

**Key points / details:**
- `kubectl get svc api -o wide`, `kubectl get endpointslices -l kubernetes.io/service-name=api`.
- Compare `kubectl get svc api -o jsonpath='{.spec.selector}'` with `kubectl get pods --show-labels`.
- From a debug pod: `kubectl run tmp --rm -it --image=nicolaka/netshoot -- bash` then `nslookup api.team-a.svc.cluster.local`, `curl -v api.team-a:80/health`, `curl -v <podIP>:8080/health`.
- App listens on `127.0.0.1` instead of `0.0.0.0` → reachable inside the pod only.
- Cross-namespace: use `svc.namespace` name; check `kubectl get networkpolicy -A`.
- CoreDNS issues: `kubectl logs -n kube-system -l k8s-app=kube-dns`.

**Follow-up:** *Works by pod IP but not by service IP?* Look at kube-proxy (or Cilium) health and iptables/IPVS rules on the node, and confirm `targetPort` matches the container port.

---

### Q77. What is a Helm chart and how do you manage values for different environments?

**Answer (say this, 30–60 sec):** Helm is the package manager for Kubernetes. A chart is a package of templated manifests, with a Chart.yaml for metadata, a values.yaml with defaults, and a templates folder. When you install a chart, Helm renders the templates with values and creates a release that it tracks with revisions. For environments, I keep one chart and separate values files, like values-dev, values-qa and values-prod, with only the differences — replicas, resources, ingress host, image tag.

**Key points / details:**
- Layering: `helm upgrade --install api ./chart -f values.yaml -f values-prod.yaml --set image.tag=1.4.2` — later files win.
- Validate: `helm lint`, `helm template . -f values-prod.yaml | kubeconform -strict`, `helm diff upgrade` (plugin).
- Add `values.schema.json` to validate value types and required fields.
- Don't store secrets in values files in Git; use Vault/External Secrets or SOPS (`helm-secrets`).
- Publish charts as OCI artifacts: `helm push chart-1.0.0.tgz oci://harbor.example.com/charts`.
- Use `_helpers.tpl` for common labels and names.

**Follow-up:** *Chart version vs appVersion?* `version` is the chart package version (bump on any chart change, SemVer); `appVersion` is informational — the app version it deploys by default.

---

### Q78. What does `helm upgrade --install --atomic` do, and how do you roll back?

**Answer (say this, 30–60 sec):** upgrade --install installs the release if it doesn't exist, or upgrades it if it does, so the same command works for first and later deployments — great for CI. --atomic means: wait until resources are ready, and if the upgrade fails or times out, automatically roll back to the previous revision. It implies --wait. In Helm 4, this flag was renamed to --rollback-on-failure, so I check which Helm version our agents use. For manual rollback, I run helm history to see revisions, then helm rollback to the good revision.

**Key points / details:**
- Typical CI command (Helm 3): `helm upgrade --install api ./chart -n team-a -f values-prod.yaml --atomic --timeout 10m --history-max 10`.
- Helm 4: `--rollback-on-failure` replaces `--atomic`; `--force` was also renamed to `--force-replace`.
- `helm history api -n team-a`, `helm rollback api 7 -n team-a --wait`.
- Rollback does not undo external changes like database migrations — design backward-compatible migrations.
- Stuck release (`another operation is in progress`, status `pending-upgrade`): check `helm history`, then roll back to the last deployed revision.
- `--wait` relies on readiness — without probes, "ready" means little.

**Follow-up:** *Why set `--history-max`?* Each revision is stored as a Secret in the namespace; limiting history keeps etcd clean and `helm history` fast.

---

### Q79. What is a Helm library chart and when would you use one?

**Answer (say this, 30–60 sec):** A library chart has type library in Chart.yaml. It can't be installed on its own — it only contains reusable named templates, like a standard Deployment, Service or labels. Application charts add it as a dependency and call those templates. I'd use it when many microservices have almost the same manifests, so we don't copy-paste the same YAML into fifty charts. It's the same idea as Jenkins shared libraries.

**Key points / details:**
- `Chart.yaml`: `type: library`; consumers list it under `dependencies:` and run `helm dependency update`.
- Templates live in files starting with `_` (e.g. `_deployment.tpl`) and are called with `include` or `template`.
- Version the library with SemVer; services pin a version and upgrade deliberately.
- Keep it flexible with sane defaults; allow overrides via values (`extraEnv`, `extraVolumes`).
- Alternative: one "umbrella"/generic application chart used by all services with different values.

```yaml
# app chart templates/deployment.yaml
{{- include "common.deployment" . }}
```

**Follow-up:** *Library chart vs umbrella chart?* A library shares template code and deploys nothing itself; an umbrella chart bundles several sub-charts so they install together as one release.

---

### Q80. What is GitOps and how does Argo CD work?

**Answer (say this, 30–60 sec):** GitOps means Git is the single source of truth for the desired state of the cluster. Instead of CI pushing to the cluster with kubectl or Helm, an agent inside the cluster — Argo CD — pulls from Git and continuously reconciles. If someone changes something manually, Argo CD detects drift and can revert it with self-heal. Rollback becomes a Git revert, and every change has an audit trail through pull requests. CI still builds and tests the image, then updates the image tag in the config repo, and Argo CD deploys it.

**Key points / details:**
- Argo CD `Application` = source (repo, path, Helm/Kustomize) + destination (cluster, namespace) + sync policy.
- `syncPolicy.automated: { prune: true, selfHeal: true }`; status shows Synced/OutOfSync and Healthy/Degraded.
- ApplicationSet generates many Applications (per cluster, per env, per folder).
- App-of-apps pattern for bootstrapping; sync waves (`argocd.argoproj.io/sync-wave`) and hooks for ordering.
- Secrets: don't put plain secrets in Git — use External Secrets, Vault plugin, or Sealed Secrets.
- Separate app source repo and config/deploy repo; Argo CD Image Updater can automate tag bumps.

**Follow-up:** *Push-based (Jenkins + Helm) vs pull-based GitOps?* Push is simple but CI needs cluster credentials and drift isn't detected; pull keeps credentials inside the cluster and continuously corrects drift.

---

### Q81. What is Terraform state, and why do you need remote state and locking?

**Answer (say this, 30–60 sec):** The state file is Terraform's record of which real resources map to which resources in the code, with their attributes and IDs. Terraform compares code, state and real infrastructure to make a plan. If state is only on my laptop, nobody else can work safely, so we keep it in a remote backend like S3, with versioning and encryption. Locking makes sure only one apply runs at a time, otherwise two people could corrupt the state. With S3, Terraform 1.10 and later supports native locking with use_lockfile, so a DynamoDB table is no longer required.

**Key points / details:**
- State can contain secrets in plain text → encrypt the bucket, restrict IAM access, never commit `terraform.tfstate` to Git.
- Enable S3 bucket versioning so you can recover a bad state.
- Stuck lock after a crashed run: `terraform force-unlock <LOCK_ID>` — only after confirming nobody else is running.
- Inspect: `terraform state list`, `terraform state show <addr>`; avoid manual edits.
- Split state per environment/component to reduce blast radius and speed up plans.
- `dynamodb_table` locking is deprecated in favor of `use_lockfile`.

```hcl
terraform {
  backend "s3" {
    bucket       = "acme-tfstate"
    key          = "prod/network/terraform.tfstate"
    region       = "us-east-1"
    encrypt      = true
    use_lockfile = true
  }
}
```

**Follow-up:** *How do you read outputs of another state?* Use the `terraform_remote_state` data source or, better, publish values to SSM Parameter Store and read them with a data source to reduce coupling.

---

### Q82. What are Terraform modules and how do you design good ones?

**Answer (say this, 30–60 sec):** A module is a folder of Terraform code with inputs, called variables, and outputs. Every configuration is a root module, and it can call child modules to reuse patterns like a VPC, an EKS cluster or an S3 bucket with standard security settings. Good modules do one thing well, have clear typed variables with validation, sensible secure defaults, and useful outputs. I version modules with Git tags or a private registry, so each environment pins a version and upgrades in a controlled way.

**Key points / details:**
- Source with version pin: `source = "git::https://git.example.com/tf-modules.git//vpc?ref=v1.4.0"` or registry `version = "~> 5.0"`.
- Use `variable` `type`, `validation`, `description`, `sensitive = true`.
- Don't configure providers inside reusable modules — pass them from the root (`providers = { aws = aws.us_east_1 }`).
- Avoid over-wrapping: a module that just renames every argument of one resource adds little value.
- Test modules: `terraform validate`, `tflint`, `terraform test` (native tests), or Terratest.
- Document with `terraform-docs`.

**Follow-up:** *How do you upgrade a module used by many teams?* Release a new SemVer tag with a changelog; teams bump the ref, review the plan, and breaking changes come with `moved` blocks to avoid recreation.

---

### Q83. What is the difference between `count` and `for_each`?

**Answer (say this, 30–60 sec):** Both create multiple instances of a resource. count uses a number, and instances are addressed by index — zero, one, two. The problem is if I remove an item from the middle of a list, all the indexes after it shift, and Terraform wants to destroy and recreate those resources. for_each uses a map or a set of strings, and instances are addressed by key, like a user name or a bucket name. So removing one item affects only that item. I use count mainly for on-off conditions, like count equals var.enabled ? 1 : 0, and for_each for real collections.

**Key points / details:**
- `count` address: `aws_iam_user.u[0]`; `for_each` address: `aws_iam_user.u["alice"]`.
- `for_each` needs a map or `set(string)` — convert lists with `toset()`.
- Keys must be known at plan time — you can't use values that are only known after apply (like generated IDs) as keys.
- Use `each.key` / `each.value`; `count.index` for count.
- Migrating from count to for_each: use `moved` blocks per instance so nothing is recreated.

```hcl
variable "buckets" { type = set(string) }

resource "aws_s3_bucket" "this" {
  for_each = var.buckets
  bucket   = "acme-${each.key}"
}
```

**Follow-up:** *Can you use for_each on modules?* Yes, since Terraform 0.13 both `count` and `for_each` work on module blocks.

---

### Q84. Terraform workspaces vs separate directories for environments — which do you prefer?

**Answer (say this, 30–60 sec):** CLI workspaces let one configuration have multiple state files, like dev and prod, using the same code and backend. It's simple, but it's easy to apply to the wrong workspace, and all environments must have the same structure and the same backend credentials. Separate directories per environment, each with its own backend and variables, calling the same versioned modules, give clear separation, different access controls, and you can promote a module version from dev to prod step by step. For production, I prefer separate directories or separate stacks; workspaces are fine for short-lived, identical copies like feature environments.

**Key points / details:**
- Workspaces: `terraform workspace new dev`, `terraform workspace select prod`; `terraform.workspace` in code.
- Directory layout example: `envs/dev/`, `envs/prod/`, `modules/` — each env has `backend.tf` + `terraform.tfvars`.
- Separate state per env = smaller blast radius and separate IAM roles (prod role only usable by the prod pipeline).
- Tools like Terragrunt help keep env directories DRY.
- HCP Terraform "workspaces" are a different concept — closer to a separate directory with its own state, variables and permissions.

**Follow-up:** *How do you stop someone applying dev changes to prod?* Use separate backends and IAM roles per environment, apply only through the pipeline, and require approval for the prod stage.

---

### Q85. How do you handle drift, import existing resources, and refactor without recreating?

**Answer (say this, 30–60 sec):** Drift is when real infrastructure differs from code, usually because someone changed it in the console. I detect it by running terraform plan on a schedule, for example a nightly pipeline, and alerting when the plan isn't empty. Then I either update the code to match or apply to bring it back. To bring existing resources under Terraform, I use import blocks, which are declarative and reviewable in a plan. When I rename or move resources into modules, I use moved blocks so Terraform updates the state address instead of destroying and recreating.

**Key points / details:**
- Drift-only check: `terraform plan -refresh-only`; `terraform plan -detailed-exitcode` returns 2 when changes exist — good for CI alerts.
- Import block (1.5+) plus `terraform plan -generate-config-out=generated.tf` to generate starter code.
- `removed` block (1.7+) stops managing a resource without destroying it (`lifecycle { destroy = false }`).
- Older imperative commands: `terraform import`, `terraform state mv`, `terraform state rm` — prefer blocks because they're reviewed in PRs.
- `lifecycle { ignore_changes = [tags["LastModified"]] }` for attributes changed by other systems.

```hcl
import {
  to = aws_s3_bucket.logs
  id = "acme-prod-logs"
}

moved {
  from = aws_s3_bucket.logs
  to   = module.logging.aws_s3_bucket.this
}
```

**Follow-up:** *Can you remove `moved` blocks later?* Yes, once every state that used the old address has been applied, but in shared modules keep them for a while because consumers may upgrade later.

---

### Q86. What does a good Terraform CI/CD workflow look like?

**Answer (say this, 30–60 sec):** On a pull request, the pipeline runs fmt check, init, validate, linting and security scanning, then terraform plan, and posts the plan to the PR for review. After the PR is approved and merged, the pipeline applies the exact saved plan file, so what was reviewed is what gets applied. Production needs a manual approval step. The pipeline uses short-lived credentials, like OIDC or an assumed role, not static access keys. Nobody applies to prod from a laptop.

**Key points / details:**
- Stages: `terraform fmt -check -recursive` → `init -input=false` → `validate` → `tflint` → `checkov`/`trivy config` → `plan -out=tfplan` → approval → `apply tfplan`.
- `terraform show -json tfplan` lets you run policy checks (OPA/Conftest, Sentinel).
- Pin versions: `required_version` and providers in `required_providers`; commit `.terraform.lock.hcl`.
- Concurrency: one apply per state at a time (pipeline lock + state lock).
- Ephemeral resources/write-only arguments (1.10/1.11+) help keep secrets out of state.
- Scheduled drift detection job.

**Follow-up:** *Why apply the saved plan instead of running apply again?* Because infrastructure or code may change between plan and apply; applying the saved plan guarantees the reviewed changes, and Terraform refuses if the state has changed since.

---

### Q87. Explain Ansible inventory, playbooks and roles.

**Answer (say this, 30–60 sec):** Ansible is agentless — it connects over SSH, or WinRM for Windows, and runs modules on the target hosts. The inventory lists the hosts and groups them, like web servers and db servers, and can hold variables per group or host. It can be a static file or dynamic, pulled from AWS for example. A playbook is a YAML file with plays; each play maps a group of hosts to a list of tasks. Roles are a standard folder structure to package tasks, handlers, templates, defaults and variables, so we can reuse them across playbooks, like a role for nginx or for a Java runtime.

**Key points / details:**
- Inventory: INI or YAML; `group_vars/` and `host_vars/`; dynamic plugin `amazon.aws.aws_ec2`.
- Role layout: `tasks/`, `handlers/`, `templates/`, `files/`, `defaults/`, `vars/`, `meta/`; create with `ansible-galaxy role init nginx`.
- Handlers run once at the end of a play, only when notified (e.g. restart nginx after config change).
- Collections package modules and roles (`ansible-galaxy collection install community.general`).
- Useful flags: `--limit web01`, `--tags deploy`, `-e env=prod`, `--check --diff`.

```yaml
- hosts: web
  become: true
  roles:
    - role: nginx
      vars: { nginx_port: 8080 }
```

**Follow-up:** *Variable precedence — role defaults vs extra vars?* Role `defaults` are the lowest priority and `-e` extra vars are the highest, so defaults are meant to be overridden.

---

### Q88. What is idempotency in Ansible, and how do you manage secrets with Ansible Vault?

**Answer (say this, 30–60 sec):** Idempotency means running the same playbook many times gives the same result — the first run makes changes, the next runs report "ok" with no changes. Most Ansible modules, like package, copy, template and service, are idempotent by design because they check state first. The risk is with command and shell tasks, which run every time, so I add creates, removes or changed_when conditions. For secrets, Ansible Vault encrypts variable files or single values with AES-256, so they can live in Git, and we pass the vault password from a secure source at runtime.

**Key points / details:**
- Prefer modules over `shell`; if you must use `shell`, add `creates:` or `changed_when: false` for read-only commands.
- Test with `--check --diff` and run twice in CI (Molecule's idempotence test).
- Vault commands: `ansible-vault create`, `edit`, `encrypt_string 'S3cr3t' --name db_password`, `rekey`.
- Run: `ansible-playbook site.yml --vault-password-file ~/.vault_pass` or `--ask-vault-pass`; multiple vault IDs per env (`--vault-id prod@prompt`).
- Use `no_log: true` on tasks handling secrets so they don't print.
- For central secret management, read from HashiCorp Vault with the `community.hashi_vault` lookup instead.

**Follow-up:** *How do you store the vault password in Jenkins?* As a Jenkins secret file credential, injected with `withCredentials([file(credentialsId: 'ansible-vault', variable: 'VAULT_PASS')])` and passed as `--vault-password-file $VAULT_PASS`.

---

### Q89. Terraform vs Ansible — when do you use each?

**Answer (say this, 30–60 sec):** Terraform is a declarative provisioning tool. It creates and manages infrastructure — networks, VMs, load balancers, managed databases, Kubernetes clusters — and keeps state to know what exists. Ansible is mainly a configuration management and automation tool. It configures what's inside servers — packages, files, services — and runs procedural tasks like patching or app deployments, without state. In practice they work together: Terraform builds the servers, and Ansible configures them. For Kubernetes workloads, I'd use Helm or GitOps rather than either of them.

**Key points / details:**
- Terraform: declarative, plan before apply, state file, strong dependency graph, great for cloud APIs.
- Ansible: agentless, push-based, ordered tasks, no state (checks live system each run), great for OS config and orchestration steps.
- Overlap exists (Ansible has cloud modules; Terraform has provisioners) but Terraform provisioners are a last resort.
- Handoff: Terraform outputs IPs/tags → Ansible dynamic inventory reads them.
- Immutable approach: bake images with Packer + Ansible, deploy with Terraform — less config drift.

**Follow-up:** *Terraform vs CloudFormation?* CloudFormation is AWS-only and AWS manages state; Terraform is multi-cloud with a huge provider ecosystem, but you manage state yourself.

---

### Q90. A Linux server has high CPU or high memory usage. How do you troubleshoot?

**Answer (say this, 30–60 sec):** I start with a quick overview: uptime for load average, then top or htop to see which processes use CPU and memory. I check if CPU time is user, system, or iowait — high iowait means the disk is the bottleneck, not the CPU. For memory, I use free -h and look at "available", not "free", because Linux uses spare memory for cache. I check dmesg for OOM killer messages and whether swap is being used heavily. Once I find the process, I check its logs, recent changes, and whether it's a real load increase or a bug like an infinite loop or memory leak.

**Key points / details:**
- Load average vs CPU count: `nproc`; load 8 on 8 cores is busy, on 2 cores is overloaded.
- `top` (press `P` for CPU, `M` for memory, `1` for per-core), `ps aux --sort=-%cpu | head`, `pidstat 1`.
- `vmstat 1` → `r` (run queue), `si/so` (swapping), `wa` (iowait); `iostat -xz 1` for disk.
- Memory: `free -h`, `ps aux --sort=-rss | head`, `smem`, `cat /proc/meminfo`, `dmesg -T | grep -i oom`.
- Threads in Java: `top -H -p <pid>` + `jstack <pid>` to find the hot thread.
- On Kubernetes nodes: `kubectl top pods -A --sort-by=cpu`.

**Follow-up:** *High load but low CPU usage — what does it mean?* Processes are waiting in uninterruptible I/O (D state), often slow disk or NFS; check `iostat`, `ps -eo state,pid,cmd | grep ^D`.

---

### Q91. A disk is full on a Linux server. How do you find and fix it?

**Answer (say this, 30–60 sec):** First I check which filesystem is full with df -h, and also df -i, because running out of inodes gives the same "no space left" error. Then I find what's big with du, going down directory by directory, or with ncdu. Common causes are logs without rotation, old Docker images and build caches, core dumps, or temp files. One tricky case: a deleted file that a process still has open — df shows full, but du doesn't find it. lsof +L1 shows those, and restarting the process or truncating the file frees the space. After fixing, I add log rotation and disk alerts so it doesn't happen again.

**Key points / details:**
- `df -hT`, `df -i`, `du -xh --max-depth=1 / | sort -h | tail`, `ncdu -x /`.
- Find big files: `find / -xdev -type f -size +1G -exec ls -lh {} +`.
- Deleted-but-open: `lsof +L1`; free without restart: `: > /proc/<pid>/fd/<fd>`.
- Safe truncation of a live log: `truncate -s 0 app.log` (don't `rm` a file a process is writing).
- journald: `journalctl --disk-usage`, `journalctl --vacuum-size=500M`.
- Docker: `docker system df`, `docker system prune -af --filter "until=72h"`, `docker builder prune`.
- Prevention: `logrotate`, alert at 80/90% with node_exporter `node_filesystem_avail_bytes`.

**Follow-up:** *Why does root still have a little space when users get "disk full"?* ext4 reserves about 5% of blocks for root by default (`tune2fs -m`), so system services can still run.

---

### Q92. How do you manage services with systemd and read logs with journalctl? How do Linux permissions work?

**Answer (say this, 30–60 sec):** systemd is the init system that starts and supervises services. I use systemctl to start, stop, restart, enable at boot, and check status. Each service is defined in a unit file, and I can set restart policies, users and resource limits there. journalctl reads the logs collected by journald — I filter by unit, by time, or follow live. For permissions, every file has an owner, a group, and read, write, execute bits for owner, group and others. I follow least privilege: services run as their own non-root user, and secrets files are 600 or 640.

**Key points / details:**
- `systemctl status|start|restart|enable --now app`, `systemctl daemon-reload` after editing units, `systemctl list-units --failed`.
- Override without editing vendor file: `systemctl edit app` (creates a drop-in).
- `journalctl -u app -f`, `journalctl -u app --since "1 hour ago" -p err`, `journalctl -b -1` (previous boot).
- Unit options: `Restart=on-failure`, `User=app`, `MemoryMax=1G`, `EnvironmentFile=`.
- Permissions: `chmod 640 file` (rw-r-----), `chown app:app file`, directories need `x` to enter.
- Special bits: setuid (`4xxx`), setgid (`2xxx`, inherit group on dirs), sticky bit (`1777` on `/tmp`); `umask` sets defaults; ACLs via `setfacl`.

**Follow-up:** *Permission denied but chmod looks correct?* Check every parent directory's execute bit, SELinux/AppArmor (`ls -Z`, `ausearch -m avc`), and mount options like `noexec`.

---

### Q93. Write a safe bash script. What does `set -euo pipefail` do, and how do you schedule it with cron?

**Answer (say this, 30–60 sec):** set -e exits the script when a command fails, set -u treats unset variables as errors, and pipefail makes a pipeline fail if any command in it fails, not just the last one. Together they stop a script from silently continuing in a broken state — for example, rm -rf with an empty variable. I also quote all variables, use a trap for cleanup, and log with timestamps. For scheduling, cron runs it at a fixed time; I always use full paths, redirect output to a log, and use flock so two runs don't overlap.

**Key points / details:**
- `set -e` has exceptions (commands in `if`, `&&`, `||`), so still check critical commands explicitly.
- `${VAR:?message}` fails fast if a required variable is missing.
- Lint with `shellcheck`.
- Cron format: `min hour day month weekday`; cron has a minimal `PATH` and environment.
- On systemd hosts, systemd timers are an alternative with logging in journald.

```bash
#!/usr/bin/env bash
set -euo pipefail
IFS=$'\n\t'

BACKUP_DIR="${BACKUP_DIR:?BACKUP_DIR is required}"
RETENTION_DAYS="${RETENTION_DAYS:-7}"
log() { echo "$(date '+%F %T') $*"; }
trap 'log "ERROR at line $LINENO"' ERR

log "Cleaning files older than ${RETENTION_DAYS} days in ${BACKUP_DIR}"
find "$BACKUP_DIR" -type f -name '*.tar.gz' -mtime +"$RETENTION_DAYS" -print -delete
log "Done"
```

```cron
0 2 * * * BACKUP_DIR=/data/backups /usr/bin/flock -n /var/lock/cleanup.lock /opt/scripts/cleanup.sh >> /var/log/cleanup.log 2>&1
```

**Follow-up:** *Script works manually but not in cron — why?* Usually environment: different `PATH`, no `HOME`/profile, relative paths, or missing permissions; use absolute paths and set needed variables in the crontab.

---

### Q94. Explain DNS resolution and the TCP handshake. Which tools do you use to debug network issues?

**Answer (say this, 30–60 sec):** When an app calls a hostname, the resolver checks /etc/hosts and its cache, then asks the configured DNS server, which follows the chain from root to the TLD to the authoritative server, and returns a record like A or CNAME with a TTL. Then the client opens a TCP connection with a three-way handshake: SYN, SYN-ACK, ACK. For HTTPS, a TLS handshake follows. When debugging, I split the problem: does the name resolve — dig; is the port open and listening — ss and nc; does HTTP work — curl -v; and if still unclear, tcpdump to see the packets.

**Key points / details:**
- `dig +short api.example.com`, `dig @10.0.0.2 api.example.com`, `dig +trace example.com`; check `/etc/resolv.conf`.
- In Kubernetes, `ndots:5` causes many search-domain lookups — use FQDNs with a trailing dot for external names if latency matters.
- `ss -tlnp` (listening ports + process), `ss -tan state established`.
- `curl -v --connect-timeout 5 https://api.example.com/health`; `curl -w '%{time_namelookup} %{time_connect} %{time_starttransfer}\n' -o /dev/null -s URL` for timing.
- `nc -zv host 443` for port check; `openssl s_client -connect host:443 -servername host` for TLS/cert issues.
- `tcpdump -i any -nn host 10.1.2.3 and port 443`; `mtr`/`traceroute` for path.
- Connection refused = host reachable but nothing listening; timeout = firewall/security group/routing dropping packets.

**Follow-up:** *What is TIME_WAIT and why so many?* After a connection closes, the side that closed first keeps the socket in TIME_WAIT for a while to handle late packets; many short connections cause lots of them — use connection pooling/keep-alive.

---

### Q95. How do you set up monitoring and alerting with Prometheus and Grafana?

**Answer (say this, 30–60 sec):** Prometheus pulls metrics by scraping HTTP endpoints, stores them as time series, and we query with PromQL. Exporters expose metrics for things that don't do it natively — node_exporter for hosts, kube-state-metrics for Kubernetes objects. Grafana builds dashboards on top of it. Alertmanager receives alerts from Prometheus rules and handles grouping, silencing and routing to email, Slack or PagerDuty. I alert on symptoms users feel, like error rate and latency, more than on causes like CPU.

**Key points / details:**
- On Kubernetes, kube-prometheus-stack (Prometheus Operator) with `ServiceMonitor`/`PodMonitor` CRDs.
- Golden signals / RED: rate, errors, duration; USE for resources: utilization, saturation, errors.
- Use `for:` to avoid flapping alerts; add `runbook_url` annotations.
- Watch label cardinality (no user IDs or request IDs as labels).
- Long-term storage/HA: Thanos, Mimir, or VictoriaMetrics.

```yaml
- alert: HighErrorRate
  expr: |
    sum by (service) (rate(http_server_requests_seconds_count{status=~"5.."}[5m]))
    / sum by (service) (rate(http_server_requests_seconds_count[5m])) > 0.05
  for: 10m
  labels: { severity: critical }
  annotations:
    summary: "{{ $labels.service }} 5xx rate above 5%"
```

**Follow-up:** *What is alert fatigue and how do you reduce it?* Too many noisy, non-actionable alerts make people ignore them; keep only actionable alerts with runbooks, tune thresholds and `for`, and route warnings to tickets instead of pages.

---

### Q96. How does centralized logging work with ELK or EFK?

**Answer (say this, 30–60 sec):** In ELK, Elasticsearch stores and indexes logs, Logstash parses and transforms them, and Kibana is the UI for searching and dashboards. In EFK, Fluentd or Fluent Bit replaces Logstash as the collector, which is common in Kubernetes because Fluent Bit is very light. Usually a DaemonSet agent on each node reads container logs from /var/log/containers, adds Kubernetes metadata like namespace and pod, and ships them to Elasticsearch. Apps should log to stdout in structured JSON, with a correlation ID, so we can trace one request across services.

**Key points / details:**
- Agents: Fluent Bit, Filebeat, Fluentd, Vector, or OpenTelemetry Collector.
- Index lifecycle management (ILM): hot → warm → delete after N days to control disk cost.
- Parse at the edge (JSON logs) to avoid heavy grok patterns.
- Never log secrets or PII; mask at the agent if needed.
- Alternatives: Grafana Loki (indexes labels only, cheaper), OpenSearch (open-source fork of Elasticsearch).
- Missing logs troubleshooting: agent pod logs, buffer/backpressure, index mapping conflicts, log rotation by kubelet.

**Follow-up:** *Logs vs metrics vs traces?* Metrics tell you something is wrong (cheap, aggregated), logs tell you what happened in detail, and traces show where time is spent across services — together they form observability.

---

### Q97. How do you manage secrets with HashiCorp Vault?

**Answer (say this, 30–60 sec):** Vault is a central place to store and control access to secrets. Applications and pipelines authenticate with an auth method — for example Kubernetes service accounts, AppRole for CI, or cloud IAM — and get a token tied to policies that say which paths they can read. Secrets can be static in the KV engine, or dynamic, where Vault creates short-lived database credentials on demand and revokes them after the lease ends. Everything is audited.

**Key points / details:**
- Auth methods: `kubernetes`, `approle` (role_id + secret_id), `jwt/oidc`, `aws`.
- Policies are deny by default; grant least privilege, e.g. `path "secret/data/team-a/*" { capabilities = ["read"] }`.
- KV v2 is versioned: `vault kv get secret/team-a/db`, `vault kv put ...`, `vault kv rollback`.
- Kubernetes integration: Vault Agent Injector (sidecar writes files), Vault Secrets Operator (syncs to K8s Secrets), or CSI driver.
- Jenkins: HashiCorp Vault plugin or AppRole login in a shared library step, mask output.
- Ops: unseal with auto-unseal (KMS), HA with integrated Raft storage, enable audit devices, rotate root tokens.

**Follow-up:** *What is "secret zero"?* It's the first credential an app needs to log in to Vault; we avoid hardcoding it by using platform identity like Kubernetes service account tokens or cloud IAM roles.

---

### Q98. Scenario: a deployment just broke production. What do you do?

**Answer (say this, 30–60 sec):** My first goal is to restore service, not find the root cause. I confirm the impact from dashboards and alerts, tell the team in the incident channel, and check if the timing matches the deployment. If it does, I roll back right away — helm rollback, a Git revert in Argo CD, or redeploying the last good image tag — and confirm metrics recover. Only after the service is stable do I investigate: logs, diff between versions, config and secret changes, database migrations. Then we write a blameless RCA with action items.

**Key points / details:**
- Mitigate first: rollback, feature flag off, scale up, or shift traffic back (blue-green/canary).
- Quick checks: `kubectl rollout history`, `helm history`, `kubectl get events --sort-by=.lastTimestamp`, error-rate dashboard.
- Watch for non-reversible changes — a DB migration may need a forward fix instead of rollback.
- Communicate status regularly to stakeholders.
- RCA: timeline, root cause (5 whys), what detected it, what slowed recovery, action items with owners.
- Prevention: canary releases, automated smoke tests post-deploy, `--atomic`/`--rollback-on-failure`, better readiness probes.

**Follow-up:** *What if rollback also fails?* Then it's probably not the code — check shared dependencies like config, secrets, DB, or infrastructure changes made at the same time, and escalate to the owning team.

---

### Q99. Scenario: users see 502 errors for a short time during every deployment. How do you fix it?

**Answer (say this, 30–60 sec):** 502s during rollouts usually mean traffic is sent to pods that are not ready yet, or to pods that are already shutting down. For new pods, I make sure there's a proper readiness probe, so they get traffic only when the app is really ready. For old pods, the problem is a race: Kubernetes sends SIGTERM and removes the pod from endpoints at the same time, but the load balancer or ingress may still send requests for a few seconds. So I add a short preStop sleep, make the app handle SIGTERM gracefully, and set terminationGracePeriodSeconds long enough. I also set maxUnavailable to zero so capacity never drops.

**Key points / details:**
- Readiness probe on a real health endpoint; `minReadySeconds` for extra safety.
- `preStop` sleep (5–15s) so endpoints and LB update before the app stops; Kubernetes 1.30+ also supports a native `sleep` action in lifecycle hooks.
- App must stop accepting new requests and finish in-flight ones on SIGTERM (e.g. Spring Boot `server.shutdown=graceful`).
- `terminationGracePeriodSeconds` > preStop + drain time.
- Check keep-alive timeouts: the upstream app's idle timeout should be longer than the proxy/LB idle timeout.
- With AWS ALB in IP mode, tune deregistration delay and use pod readiness gates.

```yaml
spec:
  terminationGracePeriodSeconds: 45
  containers:
  - name: api
    lifecycle:
      preStop:
        sleep: { seconds: 10 }
```

**Follow-up:** *How do you prove it's fixed?* Run a load test (e.g. `k6` or `hey`) against the service during a rollout and confirm zero 5xx in ingress metrics.

---

### Q100. Scenario: your Jenkins pipeline is slow and agents keep failing with "disk full". How do you fix both?

**Answer (say this, 30–60 sec):** For speed, I first measure — look at stage durations to find the slowest stages instead of guessing. Common fixes are caching dependencies like the Maven repository, using Docker layer cache, running independent stages in parallel, running only affected tests, and using shallow Git clones. For disk full, I find what fills the disk — usually old workspaces, Docker images and build cache, or archived artifacts. I add cleanup in a post block, scheduled Docker prune, build discarder for old builds, and disk-space monitoring on agents. Better still, use ephemeral agents, like Kubernetes pod agents, that start clean every time.

**Key points / details:**
- Speed: `parallel` stages, `options { timeout(...) }`, shallow clone (`depth: 1`), `RUN --mount=type=cache` for builds, artifact repo proxy (Nexus) close to agents.
- Avoid heavy work on the controller; run builds only on agents (0 executors on controller).
- Disk: `cleanWs()` in `post { always { } }`, `buildDiscarder(logRotator(numToKeepStr: '20', artifactNumToKeepStr: '5'))`.
- Agent cron: `docker system prune -af --filter "until=48h"` and `docker builder prune -f`.
- Monitor agent disk with node_exporter + alert; Jenkins can mark nodes offline below a free-space threshold.

```groovy
pipeline {
  agent { label 'docker' }
  options { buildDiscarder(logRotator(numToKeepStr: '20')); timeout(time: 30, unit: 'MINUTES') }
  stages {
    stage('Test') {
      parallel {
        stage('Unit') { steps { sh 'mvn -B -q test' } }
        stage('Lint') { steps { sh 'mvn -B -q checkstyle:check' } }
      }
    }
  }
  post { always { cleanWs() } }
}
```

**Follow-up:** *How do you find which stage is slow across many pipelines?* Use the Pipeline Stage View or export build metrics (Prometheus plugin) to Grafana and compare stage durations over time.
