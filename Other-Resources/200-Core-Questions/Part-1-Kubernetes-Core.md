# Part 1 — Kubernetes Core Concepts & Workloads (Q1–Q25)

> **How to use this part:** Say the **Short answer** first (20–30 seconds), then stop and let the interviewer pull you deeper.
> Use the **Detailed explanation** only when they ask "how?" or "why?" — speak it, don't recite it.
> The interviewer is a CKA — expect "what command would you run?" Practise the commands out loud.
> Use **From my experience** lines only if they are true for you; fill in anything in [brackets] with your real details.

---

### Q1. Explain Kubernetes architecture (control plane and worker node components).

**Short answer (say this first, ~20–30 sec):**
Kubernetes has a control plane and worker nodes. The control plane has the kube-apiserver, etcd, the scheduler and the controller manager (plus cloud-controller-manager in the cloud). Every worker node runs the kubelet, a container runtime like containerd, and kube-proxy (or a CNI that replaces it). Everything talks through the API server, and etcd stores the desired state.

**Detailed explanation (how to explain it to the interviewer):**
I explain it as "brain and muscles".

Control plane (the brain):
- **kube-apiserver** — the only component that talks to etcd. It does authentication, authorization (RBAC), admission control (mutating and validating webhooks), and validation. It is stateless, so we run several replicas behind a load balancer.
- **etcd** — a distributed key-value store using the Raft consensus. It holds all cluster objects. We run 3 or 5 members for quorum.
- **kube-scheduler** — watches for pods with no `nodeName`, filters nodes (resources, taints, affinity), scores them, and binds the pod to the best node.
- **kube-controller-manager** — runs control loops: Deployment, ReplicaSet, Node, Job, EndpointSlice, ServiceAccount controllers, etc. Each loop compares desired state with actual state and fixes the gap.
- **cloud-controller-manager** — talks to the cloud API for load balancers, node lifecycle, routes.

Worker node (the muscles):
- **kubelet** — watches the API server for pods assigned to its node, calls the container runtime through CRI, runs probes, and reports status.
- **Container runtime** — containerd or CRI-O. Dockershim was removed in 1.24, so Docker Engine is not used directly anymore (Docker-built images still run fine, they are OCI images).
- **kube-proxy** — programs iptables/IPVS rules for Services. Some CNIs like Cilium replace it with eBPF.
- **CNI plugin** — gives pod IPs and networking (AWS VPC CNI, Calico, Cilium).

Add-ons: CoreDNS, metrics-server, ingress controller.

Useful commands:
```bash
kubectl get --raw='/readyz?verbose'
kubectl get pods -n kube-system
kubectl get nodes -o wide
```
In kubeadm clusters, control plane components run as static pods from `/etc/kubernetes/manifests`. In EKS, AWS manages the control plane and etcd; I only see worker nodes.

**Likely follow-ups:**
- *What if the API server goes down?* — Running pods keep running and kubelet keeps them alive, but no new scheduling, scaling or changes happen until it is back.
- *What if the scheduler goes down?* — Existing pods are fine; new pods stay `Pending` with no node assigned.

---

### Q2. What happens end-to-end when you run `kubectl apply -f deployment.yaml`?

**Short answer (say this first, ~20–30 sec):**
kubectl sends the object to the API server. The API server authenticates, authorizes, runs admission, validates and stores it in etcd. Then the Deployment controller creates a ReplicaSet, the ReplicaSet controller creates Pods, the scheduler binds Pods to nodes, and the kubelet on each node starts the containers through containerd. Finally the pod becomes Ready and gets added to Service endpoints.

**Detailed explanation (how to explain it to the interviewer):**
I walk through it step by step:

1. **kubectl** reads kubeconfig, converts YAML to JSON, and sends a request. With client-side apply it does a PATCH using the `last-applied-configuration` annotation; with `--server-side` it uses server-side apply and field managers.
2. **Authentication** — certificate, token, or on EKS an IAM token mapped through Access Entries.
3. **Authorization** — RBAC checks if this user can `patch deployments` in this namespace.
4. **Mutating admission** — webhooks can inject sidecars, add defaults, labels.
5. **Schema validation**, then **validating admission** — Pod Security Admission, Kyverno/OPA Gatekeeper, ValidatingAdmissionPolicy.
6. **Persist to etcd**. The API server returns success. From here everything is asynchronous.
7. **Deployment controller** sees the new Deployment (via watch) and creates or updates a ReplicaSet with a pod-template-hash.
8. **ReplicaSet controller** creates Pod objects.
9. **Scheduler** sees Pods with no node, filters and scores nodes, writes the binding.
10. **kubelet** on that node sees the pod, calls the CNI for an IP, mounts volumes, pulls the image, runs init containers, then app containers via CRI.
11. **Probes** run. When readiness passes, the **EndpointSlice controller** adds the pod IP, and kube-proxy updates rules.

To debug each step:
```bash
kubectl apply -f deployment.yaml --dry-run=server   # tests admission without saving
kubectl rollout status deploy/myapp
kubectl get rs,pods -l app=myapp
kubectl describe pod <pod>      # scheduling + image pull events
kubectl get events --sort-by=.lastTimestamp
```

The key point: Kubernetes is declarative and event-driven. No component "pushes" to another; all of them watch the API server.

**Likely follow-ups:**
- *Client-side vs server-side apply?* — Server-side apply tracks which manager owns which field in `managedFields`, so it handles conflicts between tools (Helm, controllers, humans) better.
- *Where would a pod get stuck?* — `Pending` = scheduling problem; `ContainerCreating` = CNI, volume or image pull; `CrashLoopBackOff` = the app itself.

---

### Q3. What is etcd, why is it critical, and how is it protected/backed up?

**Short answer (say this first, ~20–30 sec):**
etcd is a strongly consistent, distributed key-value store that keeps the whole cluster state — every Deployment, Secret, ConfigMap, and RBAC rule. If etcd is lost without a backup, the cluster is lost. We protect it with an odd number of members for quorum, TLS everywhere, encryption at rest for Secrets, restricted access, and regular snapshots stored off the node.

**Detailed explanation (how to explain it to the interviewer):**
- etcd uses **Raft**. It needs a majority (quorum) to write. 3 members tolerate 1 failure, 5 tolerate 2. An even number gives no extra benefit.
- Only the API server should talk to etcd. Anyone with direct etcd access can read all Secrets, so we use mutual TLS and firewall port 2379/2380.
- **Encryption at rest:** by default Secrets in etcd are only base64. I enable an `EncryptionConfiguration` on the API server, ideally with a KMS provider (KMS v2). On EKS, envelope encryption with AWS KMS is on by default for new clusters.
- Performance: etcd is sensitive to disk latency, so use fast SSD and monitor `etcd_disk_wal_fsync_duration_seconds`. Default DB size quota is 2 GB (often raised to 8 GB); you need compaction and defrag.

Backup (kubeadm cluster):
```bash
ETCDCTL_API=3 etcdctl snapshot save /backup/etcd-$(date +%F).db \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key

etcdutl snapshot status /backup/etcd-2026-12-09.db -w table
```
Restore:
```bash
etcdutl snapshot restore /backup/etcd.db --data-dir /var/lib/etcd-restore
# then point the etcd static pod manifest hostPath to /var/lib/etcd-restore
```
In newer etcd versions, `etcdutl` is the tool for restore and status; `etcdctl snapshot restore` is deprecated.

I schedule backups with a CronJob or systemd timer, copy them to S3 or another site, and — most important — test the restore regularly. A backup you never restored is only a hope.

On EKS, AWS manages and backs up etcd. There I back up *workloads* with Velero plus GitOps manifests in Git.

**Likely follow-ups:**
- *What happens if etcd loses quorum?* — The API becomes read-only/unavailable for writes; running pods continue, but no changes are possible until quorum is restored.
- *Is a Velero backup the same as an etcd snapshot?* — No. Velero backs up API objects and PV data per namespace through the API; an etcd snapshot is the full raw cluster state.

---

### Q4. Pod vs container; multi-container pod patterns (sidecar, init container, ambassador/adapter, native sidecars).

**Short answer (say this first, ~20–30 sec):**
A container is one process image running in isolation. A Pod is the smallest Kubernetes unit — one or more containers that share the same network namespace (same IP, talk over localhost), can share volumes, and are scheduled together on the same node. We use multi-container pods for helpers that are tightly coupled to the main app: init containers, sidecars, ambassadors and adapters.

**Detailed explanation (how to explain it to the interviewer):**
Patterns:
- **Init container** — runs to completion, in order, before app containers start. Use for DB migrations, waiting for a dependency, fetching config or certs.
- **Sidecar** — runs next to the app for its whole life: log shipper, Envoy/Istio proxy, Vault agent refreshing secrets.
- **Ambassador** — a proxy that represents an outside service to the app, e.g. the app talks to `localhost:6379` and the ambassador routes to the right Redis.
- **Adapter** — converts the app's output to a standard format, e.g. exposing legacy metrics in Prometheus format.

**Native sidecars (beta and on by default since 1.29, GA in 1.33):** the old problem was that a sidecar was a normal container, so it could start after the app, and in Jobs it kept the pod running forever. Now you declare the sidecar as an init container with `restartPolicy: Always`. It starts before the app containers, keeps running, and is stopped *after* the app containers on shutdown.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: web
spec:
  initContainers:
  - name: db-migrate
    image: myrepo/migrate:1.2
    command: ["./migrate", "up"]
  - name: log-shipper          # native sidecar
    image: fluent/fluent-bit:3.1
    restartPolicy: Always
    volumeMounts:
    - { name: logs, mountPath: /var/log/app }
  containers:
  - name: app
    image: myrepo/web:2.0
    volumeMounts:
    - { name: logs, mountPath: /var/log/app }
  volumes:
  - name: logs
    emptyDir: {}
```

Rule of thumb: if two things scale independently, they belong in separate pods, not in one pod.

Debug commands:
```bash
kubectl logs web -c log-shipper
kubectl logs web -c db-migrate
kubectl exec -it web -c app -- sh
kubectl debug -it web --image=busybox --target=app   # ephemeral container
```

**Likely follow-ups:**
- *Pod stuck in `Init:0/1`?* — The init container is failing or waiting; check `kubectl logs <pod> -c <init-name>` and `kubectl describe pod`.
- *Do containers in a pod share the filesystem?* — No, only if you mount a shared volume like `emptyDir`; they do share the network and can share the process namespace with `shareProcessNamespace: true`.

---

### Q5. Deployment vs ReplicaSet vs StatefulSet vs DaemonSet — when to use each.

**Short answer (say this first, ~20–30 sec):**
A ReplicaSet keeps N identical pods running. A Deployment manages ReplicaSets and adds rolling updates and rollback — I use it for stateless apps and almost never create ReplicaSets directly. A StatefulSet gives each pod a stable name, stable network identity and its own persistent volume, for databases, Kafka, ZooKeeper. A DaemonSet runs one pod per node (or per selected node) for agents like log collectors, CNI, node exporters.

**Detailed explanation (how to explain it to the interviewer):**
- **ReplicaSet** — only ensures the count of pods matching a selector. It does not know about versions.
- **Deployment** — on every pod template change it creates a new ReplicaSet and shifts pods from old to new. Old ReplicaSets are kept (`revisionHistoryLimit`, default 10) for rollback. Pods are interchangeable, names are random (`web-7d9f8c-abcde`).
- **StatefulSet**:
  - Stable pod names: `db-0`, `db-1`, `db-2`.
  - Stable DNS through a **headless Service**: `db-0.db-headless.ns.svc.cluster.local`.
  - `volumeClaimTemplates` creates one PVC per pod; the PVC stays with that pod identity even if the pod moves.
  - Ordered start and stop by default (`podManagementPolicy: OrderedReady`); use `Parallel` if order is not needed.
  - Updates go in reverse order; `partition` in `rollingUpdate` lets you do a staged/canary update.
  - Deleting a StatefulSet does not delete PVCs by default (you can control it with `persistentVolumeClaimRetentionPolicy`).
- **DaemonSet** — the scheduler places one pod on every eligible node, including new nodes when they join. It usually needs tolerations to also run on tainted nodes (e.g. control plane). Supports `RollingUpdate` with `maxUnavailable`.

```bash
kubectl get deploy,rs,sts,ds -A
kubectl rollout status sts/db
kubectl rollout restart ds/fluent-bit -n logging
```

My choice in practice:
- Stateless API or web → Deployment.
- Needs stable identity or its own disk → StatefulSet (but for production databases on AWS I prefer managed RDS unless there is a reason).
- Node-level agent → DaemonSet.
- Run-to-completion → Job/CronJob.

**Likely follow-ups:**
- *Why not scale a database with a Deployment?* — All replicas would share or fight for the same volume and have random names, so there is no stable primary/replica identity.
- *StatefulSet pod is stuck after a node failure?* — The StatefulSet will not create a second `db-0` until it is sure the old one is gone; you may need to confirm the node is dead and force-delete the pod carefully.

---

### Q6. Job vs CronJob — how do you handle failures and overlaps (backoffLimit, activeDeadlineSeconds, concurrencyPolicy)?

**Short answer (say this first, ~20–30 sec):**
A Job runs pods until a task completes successfully — for example a migration or a batch report. A CronJob creates Jobs on a schedule. For failures I set `backoffLimit` for retries and `activeDeadlineSeconds` as a hard timeout. For overlaps I set `concurrencyPolicy: Forbid` so a new run does not start while the old one is still running.

**Detailed explanation (how to explain it to the interviewer):**
Job settings I care about:
- `completions` and `parallelism` — how many successful pods and how many at once. `completionMode: Indexed` gives each pod an index for sharded work.
- `backoffLimit` (default 6) — retries with exponential back-off before the Job is marked Failed.
- `activeDeadlineSeconds` — total time limit for the Job; it wins over `backoffLimit`.
- `ttlSecondsAfterFinished` — auto-cleanup of finished Jobs and pods.
- `podFailurePolicy` — e.g. fail fast on exit code 42 (a real bug), but ignore pod disruptions like node drain.
- Pod `restartPolicy` must be `OnFailure` or `Never`.

CronJob settings:
- `schedule` and `timeZone` (e.g. `"Asia/Kolkata"`).
- `concurrencyPolicy`: `Allow` (default), `Forbid` (skip new run if old still running), `Replace` (kill old, start new).
- `startingDeadlineSeconds` — if a run is missed (controller down), how late it may still start.
- `successfulJobsHistoryLimit` / `failedJobsHistoryLimit`.
- `suspend: true` to pause.

```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: nightly-report
spec:
  schedule: "0 2 * * *"
  timeZone: "Asia/Kolkata"
  concurrencyPolicy: Forbid
  startingDeadlineSeconds: 300
  successfulJobsHistoryLimit: 3
  failedJobsHistoryLimit: 3
  jobTemplate:
    spec:
      backoffLimit: 3
      activeDeadlineSeconds: 3600
      ttlSecondsAfterFinished: 86400
      template:
        spec:
          restartPolicy: Never
          containers:
          - name: report
            image: myrepo/report:1.4
```

Useful commands:
```bash
kubectl create job manual-run --from=cronjob/nightly-report   # test now
kubectl get jobs,pods -l job-name=manual-run
kubectl logs job/manual-run
kubectl patch cronjob nightly-report -p '{"spec":{"suspend":true}}'
```

Important: CronJob gives "at least once"-style behaviour; in rare cases a Job can run twice or be skipped. So the job itself should be **idempotent**. I also alert on failed Jobs (kube-state-metrics `kube_job_status_failed`).

**Likely follow-ups:**
- *`restartPolicy: OnFailure` vs `Never`?* — `OnFailure` restarts the container in the same pod (logs get overwritten); `Never` creates a new pod for each retry, so failed pods and logs stay for debugging.
- *Job with a sidecar never finishes?* — Use a native sidecar (init container with `restartPolicy: Always`); it is stopped automatically when the main container completes.

---

### Q7. Kubernetes Service types: ClusterIP, NodePort, LoadBalancer, Headless, ExternalName — how do Services work?

**Short answer (say this first, ~20–30 sec):**
A Service gives a stable virtual IP and DNS name in front of a changing set of pods selected by labels. ClusterIP is internal only. NodePort opens a port (30000–32767) on every node. LoadBalancer asks the cloud for an external load balancer. Headless (`clusterIP: None`) gives no VIP — DNS returns the pod IPs directly, used with StatefulSets. ExternalName is just a DNS CNAME to an outside name.

**Detailed explanation (how to explain it to the interviewer):**
How it works:
1. The Service has a `selector`. The **EndpointSlice controller** keeps a list of IPs of pods that match and are **Ready**.
2. **kube-proxy** (or eBPF in Cilium) on each node programs rules so traffic to `ClusterIP:port` is load-balanced to one of those pod IPs.
3. **CoreDNS** creates `my-svc.my-ns.svc.cluster.local` pointing to the ClusterIP.

Types build on each other: LoadBalancer includes a NodePort, which includes a ClusterIP.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: web
spec:
  type: ClusterIP
  selector:
    app: web
  ports:
  - port: 80          # service port
    targetPort: 8080  # container port
```

On EKS, for `type: LoadBalancer` I use the **AWS Load Balancer Controller**, which creates an NLB, with annotations like:
```yaml
metadata:
  annotations:
    service.beta.kubernetes.io/aws-load-balancer-type: external
    service.beta.kubernetes.io/aws-load-balancer-nlb-target-type: ip
    service.beta.kubernetes.io/aws-load-balancer-scheme: internal
```
With `ip` target type, the NLB sends traffic straight to pod IPs (VPC CNI), skipping the NodePort hop.

Other useful fields:
- `externalTrafficPolicy: Local` — keeps the client source IP and avoids an extra hop, but only nodes with local pods receive traffic.
- `internalTrafficPolicy: Local` — route to pods on the same node only.
- `sessionAffinity: ClientIP` — sticky by client IP.
- Service without a selector — you manage EndpointSlices yourself, e.g. to point to an on-prem DB.

Troubleshooting "Service not working":
```bash
kubectl get svc web -o wide
kubectl get endpointslices -l kubernetes.io/service-name=web
kubectl get pods -l app=web --show-labels
kubectl run tmp --rm -it --image=busybox:1.36 -- wget -qO- http://web.default.svc.cluster.local
```
90% of the time: empty endpoints because of a label mismatch, wrong `targetPort`, or pods not Ready.

**Likely follow-ups:**
- *Why can't I ping a ClusterIP?* — It is a virtual IP that exists only in iptables/IPVS rules for specific ports, so ICMP usually does not work; test with curl/wget on the port.
- *Headless Service DNS?* — It returns A records for every ready pod, and for StatefulSets each pod gets its own record like `db-0.db-headless`.

---

### Q8. How does kube-proxy work (iptables vs IPVS, EndpointSlices)?

**Short answer (say this first, ~20–30 sec):**
kube-proxy runs on every node, watches Services and EndpointSlices, and programs the node's kernel so traffic to a Service IP is load-balanced to backend pod IPs. It does not proxy traffic itself in modern modes. In iptables mode it writes NAT rules with random probability; IPVS mode uses kernel hash tables and scales better; and there is a newer nftables mode. CNIs like Cilium can replace kube-proxy completely with eBPF.

**Detailed explanation (how to explain it to the interviewer):**
- **iptables mode (default):** For each Service there is a `KUBE-SVC-*` chain that jumps to `KUBE-SEP-*` chains (one per endpoint) using `statistic --mode random --probability`. DNAT changes the destination to the pod IP. Problem: rules are checked in sequence, so with thousands of Services rule updates and lookups get slow (O(n)).
- **IPVS mode:** Uses the Linux IP Virtual Server, built for load balancing. Lookups are hash-based (O(1)) and it supports algorithms like round-robin, least-connection. Better for very large clusters. Note: IPVS mode is being de-emphasised upstream in favour of nftables.
- **nftables mode:** Newer backend (beta in 1.31, GA in 1.33), more efficient than iptables, intended to be the long-term replacement.
- **eBPF (Cilium kube-proxy replacement):** No iptables at all; faster and better observability.

**EndpointSlices:** The old `Endpoints` object put all pod IPs of a Service in one big object. With 5,000 pods, every single pod change re-sent the whole object to every node. EndpointSlices split endpoints into chunks (100 per slice by default), so only the changed slice is sent. They also carry `ready`, `serving`, `terminating` conditions and topology (zone) hints. kube-proxy reads EndpointSlices now.

```bash
kubectl -n kube-system get ds kube-proxy
kubectl -n kube-system get cm kube-proxy -o yaml | grep -i mode
kubectl get endpointslices -l kubernetes.io/service-name=web -o yaml
# on the node
sudo iptables -t nat -L KUBE-SERVICES -n | grep web
sudo ipvsadm -Ln
```

Topology-aware routing (`service.kubernetes.io/topology-mode: Auto`, or `trafficDistribution: PreferClose` on newer versions) keeps traffic in the same AZ — useful on AWS to reduce cross-AZ data cost.

**Likely follow-ups:**
- *Is kube-proxy in the data path?* — Not in iptables/IPVS/nftables modes; the kernel forwards packets. kube-proxy only writes the rules.
- *What happens if kube-proxy crashes?* — Existing rules keep working, but new Services or endpoint changes are not applied on that node until it is back.

---

### Q9. Ingress vs Ingress Controller vs Gateway API.

**Short answer (say this first, ~20–30 sec):**
An Ingress is just a Kubernetes object with HTTP routing rules — host and path to a Service, plus TLS. It does nothing by itself; an Ingress Controller like NGINX, Traefik or the AWS Load Balancer Controller reads those rules and actually routes the traffic. Gateway API is the newer, more powerful replacement: it splits roles into GatewayClass, Gateway and HTTPRoute, and supports things like traffic splitting and header matching natively, without vendor annotations.

**Detailed explanation (how to explain it to the interviewer):**
**Ingress** (`networking.k8s.io/v1`):
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: web
spec:
  ingressClassName: nginx
  tls:
  - hosts: ["app.example.com"]
    secretName: app-tls
  rules:
  - host: app.example.com
    http:
      paths:
      - path: /api
        pathType: Prefix
        backend:
          service: { name: api, port: { number: 80 } }
```
Limits of Ingress: only HTTP/HTTPS, and anything advanced (rewrites, canary weights, timeouts) needs controller-specific annotations, so YAML is not portable.

**Ingress Controller:** a pod (usually a Deployment behind a LoadBalancer Service) that watches Ingress objects. On EKS, the **AWS Load Balancer Controller** turns an Ingress into an ALB; `group.name` annotation lets many Ingresses share one ALB. Note: the community **ingress-nginx** project is being retired (best-effort maintenance ended around March 2026), so many teams are planning a move to Gateway API or another controller.

**Gateway API** (`gateway.networking.k8s.io/v1`, GA since 2023):
- **GatewayClass** — which implementation (owned by platform/infra team).
- **Gateway** — the actual listener: ports, TLS, which namespaces may attach (owned by cluster operators).
- **HTTPRoute / GRPCRoute** — routing rules (owned by app teams in their own namespace).
```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: web
spec:
  parentRefs:
  - name: shared-gw
    namespace: infra
  hostnames: ["app.example.com"]
  rules:
  - backendRefs:
    - { name: web-v1, port: 80, weight: 90 }
    - { name: web-v2, port: 80, weight: 10 }
```
That weighted split is a canary with no annotations. Role separation is the big win for multi-team platforms.

```bash
kubectl get ingressclass
kubectl describe ingress web
kubectl get gateway,httproute -A
kubectl logs -n ingress-nginx deploy/ingress-nginx-controller
```

**Likely follow-ups:**
- *Ingress returns 404 or 503?* — 404 usually means host/path/ingressClass not matched; 503 means the backend Service has no ready endpoints.
- *Where does TLS terminate?* — At the controller (cert in a Secret, often from cert-manager) or at the cloud LB (ACM cert on the ALB); re-encrypt to pods only if required.

---

### Q10. ConfigMaps vs Secrets — and how do you roll out a config change without downtime?

**Short answer (say this first, ~20–30 sec):**
Both store configuration outside the image. ConfigMaps are for non-sensitive data; Secrets are for passwords, tokens and certs. But a Secret is only base64-encoded, not encrypted, so I add encryption at rest, tight RBAC, and preferably an external store like Vault or AWS Secrets Manager. For zero-downtime config changes, I change the pod template — usually with a checksum annotation in Helm — so Kubernetes does a normal rolling update.

**Detailed explanation (how to explain it to the interviewer):**
How they are consumed:
- As **env vars** (`env.valueFrom` or `envFrom`) — values are read only at container start. Changing the ConfigMap does nothing to running pods.
- As **mounted volumes** — the kubelet updates files after a delay (up to about a minute), but **not** if you use `subPath`. And the app must re-read the file.

Securing Secrets:
- Encryption at rest (KMS) in etcd.
- RBAC: `get/list` on Secrets only for who really needs it — `list` reveals all values.
- External source: **Vault Agent injector**, **Vault CSI provider**, or **External Secrets Operator** syncing from AWS Secrets Manager.
- On EKS, use **Pod Identity** or IRSA so pods get AWS credentials without static keys.
- `immutable: true` on ConfigMaps/Secrets prevents accidental changes and reduces API server watch load.

Rolling out a config change safely:
1. **Helm checksum annotation** — my standard approach:
```yaml
spec:
  template:
    metadata:
      annotations:
        checksum/config: {{ include (print $.Template.BasePath "/configmap.yaml") . | sha256sum }}
```
When config changes, the hash changes, the pod template changes, and a rolling update starts — with readiness probes, maxUnavailable and rollback all working.
2. **Versioned names** — `app-config-v2`; the Deployment points to the new name. Kustomize `configMapGenerator` adds a hash suffix automatically. Old version stays for rollback.
3. **Manual**: `kubectl rollout restart deploy/web` after updating the ConfigMap.
4. Tools like **Stakater Reloader** watch ConfigMaps/Secrets and trigger restarts.

```bash
kubectl create configmap app-config --from-file=app.properties --dry-run=client -o yaml | kubectl apply -f -
kubectl rollout restart deploy/web
kubectl get secret db-creds -o jsonpath='{.data.password}' | base64 -d
```

**Likely follow-ups:**
- *Size limit?* — 1 MiB per ConfigMap/Secret, because it is stored in etcd.
- *Why not just edit the ConfigMap in place?* — Pods may pick it up at different times or not at all, and there is no rollback history; changing the pod template gives you a controlled rollout.

---

### Q11. Requests vs limits, and QoS classes (Guaranteed/Burstable/BestEffort).

**Short answer (say this first, ~20–30 sec):**
Requests are what the scheduler reserves for a container — it places pods based on requests. Limits are the maximum the container can use at runtime. If a container goes over its CPU limit it is throttled; if it goes over its memory limit it is OOMKilled. Based on these, a pod gets a QoS class — Guaranteed, Burstable or BestEffort — which decides who gets evicted first when the node is under memory pressure.

**Detailed explanation (how to explain it to the interviewer):**
- **CPU** is compressible: over the limit means CFS throttling, the app becomes slow but is not killed. CPU unit: `500m` = half a core.
- **Memory** is not compressible: over the limit means the kernel OOM-kills the container (exit code 137, reason `OOMKilled`).
- Scheduling uses only **requests**. A node can be "full" by requests while actual usage is low — or overcommitted by limits.

QoS classes:
- **Guaranteed** — every container has CPU and memory requests **equal** to limits.
- **Burstable** — at least one request or limit set, but not Guaranteed.
- **BestEffort** — no requests or limits at all.

Under node memory pressure, the kubelet evicts BestEffort first, then Burstable pods using more than their request, and Guaranteed last. QoS also sets the `oom_score_adj` for the kernel OOM killer.

```yaml
resources:
  requests:
    cpu: "250m"
    memory: "512Mi"
  limits:
    memory: "512Mi"
```
This is a common production pattern: **memory limit = memory request** (predictable, no surprise OOM from overcommit) and **no CPU limit or a generous one**, because CPU limits cause throttling even when the node has idle CPU. Some teams keep CPU limits for strict multi-tenancy — it is a trade-off.

Checking:
```bash
kubectl top pods --containers
kubectl describe node <node>     # "Allocated resources" section
kubectl get pod web -o jsonpath='{.status.qosClass}'
kubectl describe pod web | grep -A3 "Last State"   # OOMKilled?
```
For JVM apps, set heap with `-XX:MaxRAMPercentage` so the JVM respects the container memory limit.

Newer feature: **in-place pod resize** (beta and on by default in 1.33, GA in 1.35) lets you change CPU/memory requests without restarting the pod.

**Likely follow-ups:**
- *Pod is Pending with "Insufficient cpu" but the node looks idle?* — Scheduling is based on requests, not usage; the requests on the node are already allocated, so reduce requests or add nodes.
- *How do you pick values?* — From Prometheus/VPA recommendations: request around P90–P95 of real usage, memory limit with some headroom.

---

### Q12. LimitRange vs ResourceQuota.

**Short answer (say this first, ~20–30 sec):**
A ResourceQuota limits the **total** resources a whole namespace can use — total CPU, memory, number of pods, PVCs, LoadBalancers. A LimitRange works **per pod or container** — it sets default requests and limits and min/max values for each container. I use them together: the quota protects the cluster from one team, and the LimitRange makes sure every pod has sane defaults.

**Detailed explanation (how to explain it to the interviewer):**
Both are enforced by admission controllers at create time; they do not affect pods already running.

**ResourceQuota example:**
```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: team-a-quota
  namespace: team-a
spec:
  hard:
    requests.cpu: "20"
    requests.memory: 40Gi
    limits.memory: 60Gi
    pods: "100"
    persistentvolumeclaims: "20"
    services.loadbalancers: "2"
    count/secrets: "50"
```
**LimitRange example:**
```yaml
apiVersion: v1
kind: LimitRange
metadata:
  name: defaults
  namespace: team-a
spec:
  limits:
  - type: Container
    defaultRequest: { cpu: 100m, memory: 128Mi }
    default:        { cpu: 500m, memory: 512Mi }
    max:            { cpu: "2",  memory: 2Gi }
    min:            { cpu: 50m,  memory: 64Mi }
```
`default` is the default **limit**; `defaultRequest` is the default **request**.

Important interaction: if a ResourceQuota includes `requests.cpu` or `limits.memory`, every new pod **must** specify those values, otherwise it is rejected. A LimitRange with defaults fixes that automatically — that's why they go together.

Common gotcha: quota rejection does not appear on the Deployment. The ReplicaSet fails to create pods, so you must look at events:
```bash
kubectl describe quota -n team-a
kubectl describe limitrange -n team-a
kubectl get events -n team-a | grep -i quota
kubectl describe rs <replicaset> -n team-a
```
Error looks like: `exceeded quota: team-a-quota, requested: requests.cpu=500m, used: ..., limited: ...`.

Quotas can also be scoped by PriorityClass (`scopeSelector`), e.g. limit how many high-priority pods a team can create.

**Likely follow-ups:**
- *Deployment shows 0/3 ready but no pods exist?* — Check ReplicaSet events; it is often a quota or admission (Pod Security, policy) rejection.
- *Does LimitRange change existing pods?* — No, only pods created after it exists.

---

### Q13. Liveness vs readiness vs startup probes — common mistakes.

**Short answer (say this first, ~20–30 sec):**
Readiness says "can this pod receive traffic right now?" — if it fails, the pod is removed from Service endpoints but not restarted. Liveness says "is this container stuck?" — if it fails, the kubelet restarts the container. Startup probe protects slow-starting apps: liveness and readiness don't run until the startup probe passes. The biggest mistake is making liveness check external dependencies, which causes restart storms.

**Detailed explanation (how to explain it to the interviewer):**
Probe types: `httpGet`, `tcpSocket`, `exec`, and `grpc`. Key fields: `initialDelaySeconds`, `periodSeconds`, `timeoutSeconds` (default 1s), `failureThreshold`, `successThreshold`.

```yaml
startupProbe:
  httpGet: { path: /healthz, port: 8080 }
  periodSeconds: 5
  failureThreshold: 30        # up to 150s to start
readinessProbe:
  httpGet: { path: /ready, port: 8080 }
  periodSeconds: 5
  failureThreshold: 3
livenessProbe:
  httpGet: { path: /healthz, port: 8080 }
  periodSeconds: 10
  timeoutSeconds: 2
  failureThreshold: 3
```

Common mistakes I look for:
1. **Liveness checks the database or downstream APIs.** DB has a blip → all pods fail liveness → all restart at once → full outage. Liveness should only check the process itself. Dependency checks belong (carefully) in readiness.
2. **Same endpoint and same thresholds for liveness and readiness.** Then the pod is restarted at the same moment it is removed from traffic; readiness should fail first.
3. **No startup probe for slow apps (JVM).** People set a huge `initialDelaySeconds` on liveness instead, which also delays detection of real hangs later. Use startupProbe.
4. **Timeout too short.** Default `timeoutSeconds: 1` fails under GC pauses or load → random restarts.
5. **No readiness probe at all.** Traffic is sent to pods that are still warming up → 5xx errors during every deploy.
6. **Expensive health endpoints** that hit the DB every few seconds from every pod.
7. **exec probes** that spawn heavy processes — costly on busy nodes.

Debugging:
```bash
kubectl describe pod web | grep -iA5 -E "liveness|readiness|startup"
kubectl get events --field-selector reason=Unhealthy
kubectl get pod web -o jsonpath='{.status.containerStatuses[0].restartCount}'
kubectl logs web --previous
```

**Likely follow-ups:**
- *Does readiness failure restart the pod?* — No. It only removes the pod from endpoints; only liveness (or startup) failure restarts the container.
- *Should every app have a liveness probe?* — Not always. If the app crashes cleanly when unhealthy, the kubelet restarts it anyway; add liveness only when the app can hang without exiting.

---

### Q14. Rolling update strategy (maxSurge/maxUnavailable), rollout history and rollback.

**Short answer (say this first, ~20–30 sec):**
A Deployment's default strategy is RollingUpdate. It creates a new ReplicaSet and gradually moves pods from old to new. `maxSurge` is how many extra pods can be created above the desired count, and `maxUnavailable` is how many can be unavailable during the update — both default to 25%. Each change creates a revision, so I can check history and roll back with `kubectl rollout undo`.

**Detailed explanation (how to explain it to the interviewer):**
```yaml
spec:
  replicas: 4
  revisionHistoryLimit: 10
  progressDeadlineSeconds: 600
  minReadySeconds: 10
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
```
- `maxSurge: 1, maxUnavailable: 0` — the safest choice: always full capacity, one extra pod at a time. Needs spare cluster capacity.
- `maxUnavailable: 1, maxSurge: 0` — no extra capacity needed, but temporarily fewer pods.
- Percentages: surge rounds **up**, unavailable rounds **down**.
- `minReadySeconds` — a new pod must stay Ready this long before it counts as available. Catches pods that crash just after start.
- `progressDeadlineSeconds` — if no progress, the Deployment gets condition `Progressing=False` (reason `ProgressDeadlineExceeded`). It does **not** auto-rollback; your pipeline or tool must act.
- `type: Recreate` — kill all old pods first, then start new ones. Downtime, but needed when two versions cannot run together (e.g. a schema lock or RWO volume).

Rollout commands:
```bash
kubectl set image deploy/web web=myrepo/web:2.1
kubectl annotate deploy/web kubernetes.io/change-cause="release 2.1"
kubectl rollout status deploy/web --timeout=5m
kubectl rollout history deploy/web
kubectl rollout history deploy/web --revision=3
kubectl rollout undo deploy/web
kubectl rollout undo deploy/web --to-revision=3
kubectl rollout pause deploy/web     # batch several changes
kubectl rollout resume deploy/web
```
`--record` is deprecated; use the `change-cause` annotation.

Important: only **pod template** changes create a new revision. Scaling replicas does not. A rollback is itself a new revision number.

With Helm, I usually roll back at the Helm level (`helm rollback web 5`) so the whole release — ConfigMaps, Services and Deployment — goes back together, and Helm's history stays consistent. `helm upgrade --atomic` (`--rollback-on-failure` in Helm 4) rolls back automatically if the upgrade fails.

**Likely follow-ups:**
- *Rollout is stuck — what do you check?* — `kubectl rollout status`, then the new ReplicaSet's pods: image pull errors, failing readiness, quota, or no capacity for the surge pod.
- *Does `kubectl rollout undo` also revert the ConfigMap?* — No, only the pod template; that's why versioned configs or Helm rollback are safer.

---

### Q15. How do you achieve zero-downtime deployments (readiness, preStop, SIGTERM, PDB)?

**Short answer (say this first, ~20–30 sec):**
Zero downtime needs both sides handled. On startup: a readiness probe so new pods get traffic only when ready, and a rolling update with `maxUnavailable: 0`. On shutdown: the app must handle SIGTERM gracefully, and I add a short `preStop` sleep so the load balancer and kube-proxy stop sending traffic before the app stops. Plus enough replicas, a PodDisruptionBudget, and spread across nodes and zones.

**Detailed explanation (how to explain it to the interviewer):**
What happens when a pod is deleted — two things happen **in parallel**:
1. kubelet runs the `preStop` hook, then sends **SIGTERM** to the container.
2. The EndpointSlice controller removes the pod from endpoints; kube-proxy, ingress controllers and cloud LBs update **a bit later**.

Because these race, without a delay the app may exit while traffic is still being routed to it → 502/connection resets. Fix:

```yaml
spec:
  terminationGracePeriodSeconds: 60
  containers:
  - name: web
    lifecycle:
      preStop:
        sleep:
          seconds: 15        # native sleep action (1.30+ beta, on by default)
    readinessProbe:
      httpGet: { path: /ready, port: 8080 }
```
On older clusters: `preStop: exec: command: ["sh","-c","sleep 15"]` (needs a shell in the image).

The checklist I use:
- **Readiness probe** that is accurate.
- **Rolling update** with `maxUnavailable: 0`, `maxSurge: 1`, plus `minReadySeconds`.
- **preStop sleep** (~5–15s) so endpoints are removed first.
- **App handles SIGTERM**: stop accepting new requests, finish in-flight ones, close DB connections. Make sure the app is PID 1 or use `exec` in the entrypoint / `tini`, otherwise SIGTERM never reaches it.
- `terminationGracePeriodSeconds` > preStop + drain time. After that, SIGKILL.
- **Replicas ≥ 2**, **PDB** (e.g. `minAvailable: 1` or `maxUnavailable: 1`) so node drains don't take all pods.
- **Topology spread / anti-affinity** across nodes and AZs.
- On AWS ALB/NLB with `ip` targets: enable the LB controller's **pod readiness gates** and tune `deregistration_delay` so the target is drained before the pod stops.
- **Backward-compatible DB changes** (expand/contract) so old and new versions can run together.

Verify:
```bash
# in one terminal
while true; do curl -s -o /dev/null -w "%{http_code}\n" https://app.example.com/health; sleep 0.2; done
# in another
kubectl rollout restart deploy/web
```
If you see no non-200 codes, it really is zero downtime.

**Likely follow-ups:**
- *Why do I get 502s only during deployments?* — Usually the race between endpoint removal and pod shutdown; add preStop sleep and graceful SIGTERM handling.
- *What if the app ignores SIGTERM?* — It is killed with SIGKILL after the grace period, dropping in-flight requests.

---

### Q16. Blue-green and canary deployments on Kubernetes.

**Short answer (say this first, ~20–30 sec):**
Blue-green means running two full environments — blue (current) and green (new) — and switching all traffic at once, usually by changing a Service selector or LB target. Rollback is instant by switching back. Canary means sending a small percentage of traffic to the new version, watching metrics, then increasing step by step. On Kubernetes I implement these with Argo Rollouts or Flagger, using an ingress, Gateway API or service mesh for traffic splitting.

**Detailed explanation (how to explain it to the interviewer):**
**Blue-green — simple native way:**
Two Deployments, `web-blue` (`version: blue`) and `web-green` (`version: green`). The Service selects one:
```bash
kubectl patch svc web -p '{"spec":{"selector":{"app":"web","version":"green"}}}'
```
- Pros: instant switch and instant rollback; you can test green privately before switching.
- Cons: double capacity during the release; DB schema must work for both versions; long-lived connections may stay on blue.

**Canary — native but rough:** run 9 old pods and 1 new pod behind the same Service = ~10% traffic. Not precise, and depends on replica counts.

**Canary — proper way:** traffic weights at the routing layer:
- Gateway API `HTTPRoute` with `weight` on `backendRefs`.
- NGINX Ingress canary annotations (`nginx.ingress.kubernetes.io/canary-weight`).
- AWS ALB weighted target groups.
- Istio/Linkerd for header-based routing (e.g. internal users only).

**Progressive delivery with Argo Rollouts:**
```yaml
apiVersion: argoproj.io/v1alpha1
kind: Rollout
metadata:
  name: web
spec:
  replicas: 5
  strategy:
    canary:
      steps:
      - setWeight: 10
      - pause: { duration: 5m }
      - analysis:
          templates: [{ templateName: success-rate }]
      - setWeight: 50
      - pause: { duration: 10m }
  # selector and template same as a Deployment
```
The `AnalysisTemplate` queries Prometheus (e.g. error rate < 1%, p99 latency); if it fails, the rollout **auto-aborts** and traffic goes back to stable. Flagger does the same with a separate Canary CRD.

How I choose:
- **Blue-green** — when versions cannot mix, or when we need a clean cutover and fast rollback (common in banking release windows).
- **Canary** — for high-traffic services where I want to limit blast radius and decide by real SLO metrics.

**Likely follow-ups:**
- *What metrics do you use for canary analysis?* — The SLIs: HTTP 5xx rate, latency p95/p99, and saturation, compared to the stable version.
- *Biggest risk with both?* — Database changes; use expand-and-contract migrations so both versions work with the same schema.

---

### Q17. Labels, selectors and annotations — differences and uses.

**Short answer (say this first, ~20–30 sec):**
Labels are short key-value pairs used to identify and **select** objects — Services find pods by labels, Deployments own pods by labels, and I filter with `kubectl -l`. Selectors are the queries over labels. Annotations are also key-value metadata, but they are **not** used for selection; they hold extra information for tools — like build info, checksums, or controller settings such as ingress or AWS load balancer options.

**Detailed explanation (how to explain it to the interviewer):**
**Labels:**
- Limited format: key up to 63 chars (with optional prefix), value up to 63 chars.
- Recommended set: `app.kubernetes.io/name`, `app.kubernetes.io/instance`, `app.kubernetes.io/version`, `app.kubernetes.io/component`, `app.kubernetes.io/part-of`, `app.kubernetes.io/managed-by`. Plus team, env, cost-centre for cost allocation.

**Selectors:**
- Equality-based: `app=web,env!=dev`.
- Set-based: `env in (prod,staging)`, `!canary`.
- In YAML: `matchLabels` and `matchExpressions`.
```yaml
selector:
  matchLabels:
    app: web
  matchExpressions:
  - { key: tier, operator: In, values: [frontend] }
```
- A Deployment's `spec.selector` is **immutable** after creation. If you need a different selector, you must create a new Deployment. This is a common Helm upgrade error ("field is immutable").
- Labels are used by: Services, ReplicaSets/Deployments, NetworkPolicies, PDBs, affinity rules, topology spread, node selection, and monitoring (Prometheus ServiceMonitor).

**Annotations:**
- No strict size per value (total metadata up to 256 KB), any string.
- Examples: `kubernetes.io/change-cause`, `checksum/config`, `prometheus.io/scrape` (convention), `service.beta.kubernetes.io/aws-load-balancer-*`, `nginx.ingress.kubernetes.io/*`, git commit SHA, Jenkins build URL, owner contact.

Commands:
```bash
kubectl get pods -l 'app=web,env in (prod)' --show-labels
kubectl get pods -L app,version          # show as columns
kubectl label pod web-abc debug=true
kubectl label pod web-abc debug-         # remove label
kubectl annotate deploy web owner=team-payments
```
Useful trick: remove a label from a misbehaving pod (`kubectl label pod web-abc app-`). The ReplicaSet stops owning it and creates a replacement, but the bad pod stays alive for debugging, out of the Service.

**Likely follow-ups:**
- *Why not put everything in labels?* — Labels are indexed and used for selection; too many or high-cardinality labels add load and can blow up metrics cardinality in Prometheus.
- *Can two Deployments select the same pods?* — They should not; overlapping selectors make controllers fight over pods.

---

### Q18. Namespaces — uses and limitations (not a security boundary by themselves).

**Short answer (say this first, ~20–30 sec):**
Namespaces are a logical way to divide one cluster — by team, application or environment. They give a scope for names, RBAC, ResourceQuotas, LimitRanges, NetworkPolicies and Pod Security levels. But by themselves they are not a security boundary: by default pods in different namespaces can talk to each other, and they share the same nodes, kernel and control plane. Real isolation needs RBAC, NetworkPolicies, Pod Security Admission, and sometimes separate node pools or separate clusters.

**Detailed explanation (how to explain it to the interviewer):**
What namespaces give you:
- Name scoping — two `web` Services can exist in `team-a` and `team-b`.
- **RBAC** — `Role`/`RoleBinding` per namespace.
- **ResourceQuota / LimitRange** per namespace.
- **Pod Security Admission** labels:
```bash
kubectl label ns team-a \
  pod-security.kubernetes.io/enforce=restricted \
  pod-security.kubernetes.io/warn=restricted
```
(PodSecurityPolicy was removed in 1.25; PSA is the built-in replacement, or Kyverno/Gatekeeper for custom rules.)
- **NetworkPolicy** scope.
- DNS: `svc.namespace.svc.cluster.local`.

What namespaces do **not** do:
- No network isolation by default — you need a default-deny NetworkPolicy and a CNI that enforces it (Calico, Cilium; on EKS, VPC CNI supports network policies when enabled).
- Same nodes and same kernel — a container escape affects everyone on that node. For strong isolation: dedicated node pools with taints, sandboxed runtimes (gVisor, Kata), or separate clusters.
- **Cluster-scoped resources** are not namespaced: Nodes, PVs, StorageClasses, CRDs, ClusterRoles, Namespaces, IngressClasses.
- A user who can create pods in a namespace can mount any Secret in that namespace.

Default-deny policy:
```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny
  namespace: team-a
spec:
  podSelector: {}
  policyTypes: [Ingress, Egress]
```
Remember to then allow DNS egress to CoreDNS, otherwise everything breaks.

Other points:
- Deleting a namespace deletes everything in it — protect prod namespaces (RBAC, GitOps, admission policy).
- Namespace stuck in `Terminating` usually means a finalizer on a resource whose controller is gone, often a CRD or an unavailable APIService.
```bash
kubectl api-resources --namespaced=false
kubectl get ns team-a -o json | jq '.spec.finalizers, .status'
kubectl auth can-i list secrets -n team-a --as=dev-user
```

**Likely follow-ups:**
- *Namespace per environment or cluster per environment?* — Namespaces are fine for dev/test; for prod I prefer a separate cluster to limit blast radius, upgrades risk, and for compliance.
- *Can a pod use a Secret from another namespace?* — No, Secrets and ConfigMaps can only be referenced inside the same namespace.

---

### Q19. nodeSelector vs node affinity vs taints & tolerations.

**Short answer (say this first, ~20–30 sec):**
nodeSelector and node affinity **attract** pods to certain nodes based on node labels — nodeSelector is a simple exact match; node affinity supports operators and has "required" and "preferred" rules. Taints and tolerations work the other way: a taint **repels** pods from a node, and only pods with a matching toleration can go there. To dedicate nodes to a workload I use both: a taint to keep others out, and affinity to pull my pods in.

**Detailed explanation (how to explain it to the interviewer):**
**nodeSelector:**
```yaml
nodeSelector:
  node.kubernetes.io/instance-type: m6i.large
```
**Node affinity:**
```yaml
affinity:
  nodeAffinity:
    requiredDuringSchedulingIgnoredDuringExecution:
      nodeSelectorTerms:
      - matchExpressions:
        - { key: topology.kubernetes.io/zone, operator: In, values: [ap-south-1a, ap-south-1b] }
    preferredDuringSchedulingIgnoredDuringExecution:
    - weight: 50
      preference:
        matchExpressions:
        - { key: karpenter.sh/capacity-type, operator: In, values: [spot] }
```
Operators: `In`, `NotIn`, `Exists`, `DoesNotExist`, `Gt`, `Lt`. "IgnoredDuringExecution" means if node labels change later, running pods are not evicted.

**Taints and tolerations:**
```bash
kubectl taint nodes gpu-node-1 dedicated=gpu:NoSchedule
kubectl taint nodes gpu-node-1 dedicated=gpu:NoSchedule-     # remove
```
```yaml
tolerations:
- key: dedicated
  operator: Equal
  value: gpu
  effect: NoSchedule
```
Effects:
- `NoSchedule` — new pods without toleration are not scheduled.
- `PreferNoSchedule` — soft version.
- `NoExecute` — also **evicts** running pods without toleration (optional `tolerationSeconds`).

Built-in taints: `node.kubernetes.io/not-ready`, `node.kubernetes.io/unreachable` (pods get a default toleration of 300 seconds, then are evicted), `node.kubernetes.io/disk-pressure`, `node.kubernetes.io/unschedulable` (cordon), and `node-role.kubernetes.io/control-plane:NoSchedule`.

Key point: a toleration **allows** a pod onto a tainted node but does **not force** it there. That's why for dedicated nodes you need taint + affinity together.

Debugging a Pending pod:
```bash
kubectl describe pod web | sed -n '/Events/,$p'
# "0/6 nodes are available: 3 node(s) had untolerated taint {dedicated: gpu}, 3 node(s) didn't match Pod's node affinity/selector."
kubectl get nodes --show-labels
kubectl describe node <n> | grep -i taints
```

**Likely follow-ups:**
- *Why do DaemonSets run on tainted nodes?* — DaemonSet pods get some tolerations automatically (like not-ready/unreachable, disk-pressure); for custom taints you add tolerations in the DaemonSet spec.
- *What does `kubectl cordon` do?* — Marks the node unschedulable (adds the `unschedulable` taint) without evicting existing pods; `drain` cordons and then evicts.

---

### Q20. Pod affinity/anti-affinity and topologySpreadConstraints.

**Short answer (say this first, ~20–30 sec):**
Pod affinity places pods **near** other pods — for example, a cache on the same node or zone as the app. Pod anti-affinity keeps pods **away** from each other — for example, replicas of the same app on different nodes. topologySpreadConstraints is the more flexible, modern way to spread replicas evenly across zones and nodes with a `maxSkew`. For HA I usually use topology spread across zones and nodes.

**Detailed explanation (how to explain it to the interviewer):**
Pod affinity rules use a `labelSelector` to find other pods and a `topologyKey` to define "near" — `kubernetes.io/hostname` (same node) or `topology.kubernetes.io/zone` (same AZ).

**Anti-affinity (hard):**
```yaml
affinity:
  podAntiAffinity:
    requiredDuringSchedulingIgnoredDuringExecution:
    - labelSelector:
        matchLabels: { app: web }
      topologyKey: kubernetes.io/hostname
```
Problem with hard anti-affinity: with 5 replicas and 3 nodes, 2 pods stay Pending forever. Use `preferred` unless you really need one-per-node. Also, pod affinity is expensive for the scheduler in big clusters.

**topologySpreadConstraints:**
```yaml
topologySpreadConstraints:
- maxSkew: 1
  topologyKey: topology.kubernetes.io/zone
  whenUnsatisfiable: DoNotSchedule
  labelSelector:
    matchLabels: { app: web }
  matchLabelKeys: ["pod-template-hash"]
- maxSkew: 1
  topologyKey: kubernetes.io/hostname
  whenUnsatisfiable: ScheduleAnyway
  labelSelector:
    matchLabels: { app: web }
```
- `maxSkew: 1` — the difference in pod count between the most and least loaded zone is at most 1.
- `whenUnsatisfiable`: `DoNotSchedule` (hard) or `ScheduleAnyway` (soft).
- `matchLabelKeys: [pod-template-hash]` — spreads each rollout's ReplicaSet separately, so a rolling update doesn't get unbalanced.
- `minDomains` — forces spread across at least N zones even if some have no nodes yet (useful with autoscalers).

Important limits:
- Spread is checked only at **scheduling time**. After node failures or scale-down, pods can become uneven; the scheduler does not move them. The **Descheduler** can rebalance.
- With Cluster Autoscaler on AWS, use one node group per AZ so it can scale the right zone; Karpenter understands zone spread natively.
- Zone spread costs cross-AZ traffic on AWS — consider topology-aware routing for chatty services.

Check spread:
```bash
kubectl get pods -l app=web -o wide
kubectl get nodes -L topology.kubernetes.io/zone
```

**Likely follow-ups:**
- *Anti-affinity or topology spread?* — Topology spread for even distribution of replicas; anti-affinity when you need strict "never together" rules, like two DB replicas on one node.
- *Pods are Pending after adding a spread constraint?* — With `DoNotSchedule`, a zone may lack capacity; switch to `ScheduleAnyway` or add nodes in that zone.

---

### Q21. PodDisruptionBudget — what it protects and what it doesn't.

**Short answer (say this first, ~20–30 sec):**
A PodDisruptionBudget limits how many pods of an app can be down at the same time because of **voluntary** disruptions — things that go through the Eviction API, like `kubectl drain`, node upgrades, Cluster Autoscaler or Karpenter consolidation. It does **not** protect against involuntary disruptions like a node crash or OOMKill, and it does not apply to someone directly deleting pods or to a Deployment's own rolling update.

**Detailed explanation (how to explain it to the interviewer):**
```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: web-pdb
spec:
  maxUnavailable: 1        # or minAvailable: 2 (use one, not both)
  selector:
    matchLabels:
      app: web
  unhealthyPodEvictionPolicy: AlwaysAllow
```
How it works: when `kubectl drain` evicts a pod, the API server checks the PDB. If eviction would break the budget, it returns HTTP 429 and drain keeps retrying until another pod is Ready elsewhere.

Protects against (voluntary, via Eviction API):
- `kubectl drain` during node maintenance and cluster upgrades.
- EKS managed node group updates.
- Cluster Autoscaler / Karpenter scale-down and consolidation.

Does **not** protect against:
- Node failure, kernel panic, spot interruption (Karpenter/NTH do try to drain gracefully on spot notice, but the 2-minute notice may not be enough).
- OOMKills, liveness restarts.
- `kubectl delete pod` (bypasses eviction).
- Deployment rolling updates — those are controlled by `maxUnavailable` in the strategy.

Common mistakes:
1. **`minAvailable` equals replicas** (e.g. 1 replica with `minAvailable: 1`, or `maxUnavailable: 0`). Then no pod can ever be evicted, and **node drains hang forever** — this blocks cluster upgrades. EKS managed node group upgrades can fail with PodEvictionFailure because of this.
2. **Percentages with small replicas**, e.g. `minAvailable: 50%` with 1 replica.
3. **Selector not matching** any pods — PDB does nothing.
4. **Unhealthy pods blocking drain** — a CrashLooping pod counts as unavailable, so the budget is already used. `unhealthyPodEvictionPolicy: AlwaysAllow` (GA in 1.31) lets those bad pods be evicted.

Commands:
```bash
kubectl get pdb -A
kubectl describe pdb web-pdb       # look at "Allowed disruptions"
kubectl drain node-1 --ignore-daemonsets --delete-emptydir-data --timeout=10m
```
If `ALLOWED DISRUPTIONS` is 0, the drain will block.

My rule: replicas ≥ 2, PDB with `maxUnavailable: 1`, plus topology spread so a single node drain never takes more than one pod.

**Likely follow-ups:**
- *`minAvailable` or `maxUnavailable`?* — `maxUnavailable` is usually better because it still works when you scale the Deployment up or down.
- *How do you handle a single-replica app during a drain?* — Ideally make it 2 replicas; otherwise accept a short outage and don't set a blocking PDB, or plan a maintenance window.

---

### Q22. PriorityClass and preemption.

**Short answer (say this first, ~20–30 sec):**
A PriorityClass gives pods a priority number. When a high-priority pod can't be scheduled because the cluster is full, the scheduler can **preempt** — evict lower-priority pods — to make room. I use it so critical services and system components always win over batch jobs or dev workloads. You can also set `preemptionPolicy: Never` so a pod gets priority in the queue but never evicts others.

**Detailed explanation (how to explain it to the interviewer):**
```yaml
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: business-critical
value: 100000
globalDefault: false
preemptionPolicy: PreemptLowerPriority
description: "Customer-facing payment services"
---
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: batch-low
value: 1000
preemptionPolicy: Never
```
Use it in a pod: `spec.priorityClassName: business-critical`.

How it works:
- Pending pods are ordered in the scheduling queue by priority — higher first.
- If no node fits, the scheduler looks for a node where evicting lower-priority pods would make enough room, picks victims, and sets `nominatedNodeName` on the pending pod.
- Victims get their normal graceful termination. Preemption **tries** to respect PDBs, but can violate them if there is no other option.
- Built-in classes: `system-cluster-critical` and `system-node-critical` (values around 2 billion) for CoreDNS, CNI, kube-proxy, etc. Don't use them for apps.
- Pods without a class get priority 0 (or the `globalDefault` class value).

Also important: priority affects **kubelet eviction** under node pressure — among pods using more than their requests, lower priority is evicted first.

Risks:
- If everyone marks their app "critical", priority means nothing. Control it with a ResourceQuota `scopeSelector` on `PriorityClass` so only some namespaces can use high classes.
- Preemption cascades — a big high-priority pod can evict many small pods.
- **Overprovisioning trick:** run "pause" pods with negative priority to reserve spare capacity. Real pods preempt them instantly, and the autoscaler adds nodes for the evicted pause pods — so scale-up feels instant.

```bash
kubectl get priorityclass
kubectl get pods -A -o custom-columns=NAME:.metadata.name,PRIO:.spec.priority
kubectl get events -A --field-selector reason=Preempted
```

**Likely follow-ups:**
- *Can preemption happen if a PDB exists?* — The scheduler prefers victims that don't violate PDBs, but if it has no other choice it can still preempt; PDB is best-effort here.
- *Does a higher priority get more CPU?* — No, priority only affects scheduling order, preemption and eviction order — not CPU shares.

---

### Q23. HPA — how it works, the formula, metrics sources, pitfalls.

**Short answer (say this first, ~20–30 sec):**
The Horizontal Pod Autoscaler changes the number of replicas based on metrics. Every 15 seconds it compares the current metric with the target and uses the formula: desired replicas = ceil(current replicas × current value ÷ target value). Metrics come from metrics-server for CPU and memory, or from Prometheus Adapter or KEDA for custom and external metrics like requests per second or queue length.

**Detailed explanation (how to explain it to the interviewer):**
Example: 4 pods, average CPU 90%, target 60% → ceil(4 × 90/60) = ceil(6) = **6 replicas**.
- CPU % is measured against **requests**, not limits. No CPU request = HPA can't calculate.
- There is a 10% tolerance — no change if the ratio is between 0.9 and 1.1.
- Not-ready and starting pods are treated conservatively so startup spikes don't cause over-scaling.
- With multiple metrics, HPA calculates each and takes the **highest** replica count.

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: web
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: web
  minReplicas: 3
  maxReplicas: 20
  metrics:
  - type: Resource
    resource:
      name: cpu
      target: { type: Utilization, averageUtilization: 60 }
  behavior:
    scaleUp:
      policies:
      - { type: Percent, value: 100, periodSeconds: 60 }
    scaleDown:
      stabilizationWindowSeconds: 300
      policies:
      - { type: Pods, value: 2, periodSeconds: 60 }
```
Metric types: `Resource` (CPU/memory), `Pods` (custom per-pod, e.g. RPS), `Object` (metric of another object, e.g. Ingress), `External` (SQS queue depth, Kafka lag). **KEDA** makes event-driven scaling easy and can scale to zero.

Pitfalls I mention:
1. **No resource requests** → `<unknown>` targets.
2. **metrics-server missing** → `FailedGetResourceMetric`.
3. **HPA fighting with something else** — if the Deployment YAML or Helm sets `replicas`, each deploy resets the count. Remove `replicas` from the manifest when HPA is on.
4. **Memory-based HPA** rarely works well — many apps (JVM) never release memory, so it only scales up.
5. **HPA + VPA on the same CPU/memory metric** — they fight. Use VPA in recommend mode or HPA on custom metrics.
6. **Slow startup** — HPA reacts, but new pods take minutes; combine with startup probes and Cluster Autoscaler/Karpenter headroom.
7. **Flapping** — tune `behavior` and stabilisation windows.
8. `maxReplicas` too low or quota limits → silently capped.

```bash
kubectl get hpa web -w
kubectl describe hpa web          # conditions: AbleToScale, ScalingActive, ScalingLimited
kubectl top pods -l app=web
kubectl autoscale deploy web --cpu-percent=60 --min=3 --max=20
```

**Likely follow-ups:**
- *HPA shows `<unknown>/60%`?* — metrics-server is not working or the pods have no CPU requests.
- *Can HPA scale to zero?* — Native HPA minimum is 1 (scale-to-zero is behind an alpha feature gate); KEDA supports scale to zero.

---

### Q24. VPA vs Cluster Autoscaler vs Karpenter.

**Short answer (say this first, ~20–30 sec):**
These scale different things. VPA scales pods **vertically** — it recommends or changes CPU and memory requests. Cluster Autoscaler scales **nodes** by changing the size of node groups (on AWS, Auto Scaling Groups) when pods are Pending or nodes are underused. Karpenter also scales nodes, but it skips node groups and launches the right EC2 instance directly based on what the pending pods need — faster, more flexible, and better at cost optimisation through consolidation.

**Detailed explanation (how to explain it to the interviewer):**
**VPA:**
- Components: recommender, updater, admission controller.
- Modes: `Off` (recommend only — what I use most), `Initial` (set on pod creation only), `Recreate`/`Auto` (evicts pods to apply new values), and newer `InPlaceOrRecreate` using in-place resize.
- Don't use with HPA on the same CPU/memory metric.
```bash
kubectl describe vpa web     # see Target / Lower / Upper bound recommendations
```

**Cluster Autoscaler:**
- Triggers scale-up when pods are **Pending** due to no capacity — not by CPU usage.
- Works with node groups; on EKS, each ASG has one instance type set; it simulates which group would fit the pod.
- Scale-down: nodes under ~50% requested for 10 minutes, if their pods can move elsewhere (respects PDBs, `safe-to-evict` annotation).
- Limits: slower (ASG + node group indirection), needs many node groups for many instance types/AZs, bin-packing is limited.

**Karpenter (v1, `karpenter.sh/v1`):**
- **NodePool** — constraints (instance families, capacity type spot/on-demand, AZs, architecture), limits, disruption settings.
- **EC2NodeClass** (`karpenter.k8s.aws/v1`) — AMI (`amiSelectorTerms`, e.g. `al2023@latest`), subnets, security groups, IAM role.
```yaml
apiVersion: karpenter.sh/v1
kind: NodePool
metadata:
  name: general
spec:
  template:
    spec:
      requirements:
      - { key: karpenter.sh/capacity-type, operator: In, values: [spot, on-demand] }
      - { key: kubernetes.io/arch, operator: In, values: [amd64, arm64] }
      nodeClassRef:
        group: karpenter.k8s.aws
        kind: EC2NodeClass
        name: default
      expireAfter: 720h
  limits:
    cpu: "1000"
  disruption:
    consolidationPolicy: WhenEmptyOrUnderutilized
    consolidateAfter: 1m
    budgets:
    - nodes: "10%"
```
- Picks from many instance types per launch, handles spot interruptions, **consolidation** replaces nodes with cheaper/smaller ones, **drift** replaces nodes when AMI or config changes, `expireAfter` rotates nodes regularly.
- Disruption **budgets** control how many nodes change at once; it respects PDBs.
- **EKS Auto Mode** runs Karpenter as a managed service, so AWS manages it for you.

When to choose:
- VPA → right-sizing, especially for things HPA can't scale (singletons).
- Cluster Autoscaler → non-AWS or on-prem/other clouds, or where node groups are required.
- Karpenter → EKS default choice today for speed and cost.

**Likely follow-ups:**
- *Pending pods but Karpenter doesn't add nodes?* — Check NodePool requirements vs pod constraints, NodePool `limits`, EC2NodeClass subnets/SG tags, IAM, and Karpenter controller logs.
- *Risk of consolidation?* — It moves pods often; without PDBs, preStop hooks and 2+ replicas you can get small outages.

---

### Q25. CRDs and Operators — what they are, examples.

**Short answer (say this first, ~20–30 sec):**
A CustomResourceDefinition lets you add your own object type to the Kubernetes API — like `Certificate` or `Rollout` — and use it with kubectl like any built-in object. A CRD alone only stores data. An Operator is a custom controller that watches those custom resources and runs a reconcile loop to make reality match them, encoding the knowledge of a human operator — install, upgrade, backup, failover. Examples: cert-manager, Prometheus Operator, Argo CD, Karpenter, Strimzi for Kafka.

**Detailed explanation (how to explain it to the interviewer):**
**CRD:**
```yaml
apiVersion: apiextensions.k8s.io/v1
kind: CustomResourceDefinition
metadata:
  name: backups.ops.example.com
spec:
  group: ops.example.com
  scope: Namespaced
  names: { plural: backups, singular: backup, kind: Backup }
  versions:
  - name: v1
    served: true
    storage: true
    schema:
      openAPIV3Schema:
        type: object
        properties:
          spec:
            type: object
            properties:
              schedule: { type: string }
              retentionDays: { type: integer, minimum: 1 }
    subresources:
      status: {}
```
- OpenAPI schema validation, plus CEL rules (`x-kubernetes-validations`).
- Multiple versions with a conversion webhook for upgrades.
- `status` subresource so the controller writes status separately from spec.

**Operator pattern:**
- Watch the custom resource (and the objects it owns).
- Reconcile: read desired state from `spec`, check actual state, create/update/delete StatefulSets, Services, Secrets, cloud resources, then update `status`.
- Uses `ownerReferences` for garbage collection and **finalizers** for cleanup before delete (e.g. delete an S3 bucket or take a final backup).
- Built with Kubebuilder / Operator SDK (Go, controller-runtime), or simpler with Helm/Ansible-based operators.

Real examples I can name:
- **cert-manager** — `Certificate`, `ClusterIssuer`; issues and renews TLS certs.
- **Prometheus Operator** — `ServiceMonitor`, `PrometheusRule`.
- **Argo CD** — `Application`; **Argo Rollouts** — `Rollout`.
- **Karpenter** — `NodePool`, `EC2NodeClass`.
- **External Secrets Operator** — `ExternalSecret` syncing from Vault/AWS Secrets Manager.
- **Strimzi** (Kafka), **CloudNativePG** (PostgreSQL), **Velero** (`Backup`, `Schedule`).

Operational points:
- Install CRDs **before** CRs; Helm doesn't upgrade CRDs in the `crds/` folder, so plan CRD upgrades separately.
- Deleting a CRD deletes **all** its custom resources.
- A dead operator + finalizers = resources (or whole namespaces) stuck in Terminating.
- Operators usually need broad RBAC — review it carefully.

```bash
kubectl get crd
kubectl api-resources --api-group=cert-manager.io
kubectl explain certificate.spec
kubectl get certificates -A
```

**Likely follow-ups:**
- *Operator vs Helm chart?* — Helm installs and upgrades once at deploy time; an operator keeps running and handles day-2 tasks like failover, backups and scaling continuously.
- *How do you safely remove a stuck finalizer?* — First fix or restore the controller; only as a last resort patch the finalizer away, knowing external cleanup may not happen.
