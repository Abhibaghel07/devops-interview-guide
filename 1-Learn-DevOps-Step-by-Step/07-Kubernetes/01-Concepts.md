# Kubernetes - Concepts

Read this file from top to bottom. Each concept has the same format:

- **In simple words** - a short explanation with an analogy
- **How it works** - the important details
- **Example** - YAML or `kubectl` you can run
- **Why it matters / how it connects** - where it fits in the bigger picture

Back to the module index: [README.md](README.md)

---

## Part 1 - Foundations

### Why container orchestration

**In simple words:** Running one container on one laptop is easy. Running 500 containers on 50 servers, keeping them alive, updating them without downtime and connecting them is hard. An orchestrator is like an airport control tower: it decides where every plane (container) goes and reacts when something goes wrong.

**How it works:**
- You describe the **desired state** ("I want 3 copies of my web app, version 2").
- The orchestrator constantly compares desired state with **actual state** and fixes any difference. This is called a **reconciliation loop**.
- It handles: placement on machines (scheduling), restarting failed containers (self-healing), scaling, service discovery, load balancing, rolling updates, configuration and secrets.
- Without it, you would write scripts for all of this yourself, and they would break at scale.

**Example:**
```bash
# Without orchestration: manual, one host, no self-healing
docker run -d --name web nginx:1.27

# With Kubernetes: declare 3 replicas, Kubernetes keeps them running anywhere in the cluster
kubectl create deployment web --image=nginx:1.27 --replicas=3
```

**Why it matters / how it connects:** Every other concept in this file is a piece of this "desired state + reconciliation" idea. If you remember only one thing, remember that Kubernetes is a set of control loops that make reality match what you declared.

---

### What Kubernetes is

**In simple words:** Kubernetes is an open-source system that runs and manages containers across a group of machines called a **cluster**. Think of it as an operating system for a data center.

**How it works:**
- A cluster has a **control plane** (the brain) and **worker nodes** (the muscles).
- You talk to the cluster through a single REST API, usually with the `kubectl` CLI.
- Everything is an **object** (Pod, Service, Deployment...) stored as YAML/JSON with `apiVersion`, `kind`, `metadata` and `spec`. Kubernetes fills in `status`.
- It is declarative: you say *what* you want, not *how* to do it.

**Example:**
```yaml
apiVersion: v1          # API group/version of the object
kind: Pod               # type of object
metadata:
  name: hello
  labels:
    app: hello
spec:                   # desired state (you write this)
  containers:
    - name: hello
      image: nginx:1.27
      ports:
        - containerPort: 80
# status:               # actual state (Kubernetes writes this)
```

**Why it matters / how it connects:** Every object you will meet follows this same four-part structure. Learning to read `spec` vs `status` is the base of all debugging.

---

### Cluster architecture overview

**In simple words:** The control plane is the management office; worker nodes are the factory floor. The office makes decisions, the floor runs the work.

**How it works:**
- **Control plane components:** `kube-apiserver`, `etcd`, `kube-scheduler`, `kube-controller-manager`, and optionally `cloud-controller-manager`.
- **Node components (on every worker):** `kubelet`, `kube-proxy` (or an eBPF replacement), and a **container runtime** (containerd or CRI-O).
- **Add-ons:** CoreDNS, a CNI network plugin, metrics-server, Ingress controller, CSI drivers.
- All components talk **only to the API server**. They never talk to etcd directly (except the API server itself).

**Example:**
```bash
kubectl get nodes -o wide
kubectl get pods -n kube-system         # see control plane and add-on pods
kubectl cluster-info
```

**Why it matters / how it connects:** In interviews you are often asked "what happens when..." questions. You answer them by walking through these components in order.

---

### kube-apiserver

**In simple words:** The API server is the front door and receptionist of the cluster. Every request - from you, from controllers, from nodes - goes through it.

**How it works:**
- Exposes the Kubernetes REST API over HTTPS (usually port 6443).
- For each request it runs: **authentication** (who are you?) -> **authorization** (are you allowed? usually RBAC) -> **admission control** (mutating then validating webhooks/plugins) -> **schema validation** -> write to etcd.
- It is stateless and can be scaled horizontally behind a load balancer.
- Supports **watch**: clients subscribe to changes instead of polling. This is how controllers react fast.

**Example:**
```bash
kubectl get --raw /healthz
kubectl get --raw /api/v1/namespaces/default/pods | head -c 300
kubectl api-resources | head
kubectl auth can-i create deployments --namespace default
```

**Why it matters / how it connects:** If the API server is down, you cannot change anything, but running Pods keep running because kubelets already have their instructions.

---

### etcd

**In simple words:** etcd is the cluster's memory - a small, very reliable key-value database that stores every object.

**How it works:**
- Distributed and strongly consistent using the **Raft** consensus algorithm.
- Needs a **quorum** (majority) to accept writes. Run an odd number of members: 3 tolerates 1 failure, 5 tolerates 2.
- Only the API server talks to etcd.
- Data is stored under keys like `/registry/pods/default/hello`.
- Losing etcd without a backup means losing the cluster state.

**Example:**
```bash
# Take a snapshot (run on a control plane node of a kubeadm cluster)
ETCDCTL_API=3 etcdctl snapshot save /backup/etcd-snap.db \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key
```

**Why it matters / how it connects:** Backup and restore of etcd is a core operational skill for self-managed clusters (covered later in "Upgrades and etcd backup").

---

### kube-scheduler

**In simple words:** The scheduler is the seating manager. When a new Pod has no node, it picks the best node for it.

**How it works:**
- Watches for Pods with an empty `spec.nodeName`.
- **Filtering:** removes nodes that cannot run the Pod (not enough CPU/memory requests left, taints not tolerated, nodeSelector/affinity not matched, volume zone mismatch, port conflicts).
- **Scoring:** ranks remaining nodes (spread, least allocated, affinity preferences, image locality).
- **Binding:** writes the chosen node name to the Pod via the API server.
- It does not start containers. It only decides.

**Example:**
```bash
kubectl get pod hello -o jsonpath='{.spec.nodeName}{"\n"}'
kubectl describe pod hello | grep -A5 Events   # "Scheduled" or "FailedScheduling"
```

**Why it matters / how it connects:** A Pod stuck in `Pending` is almost always a scheduler decision. The Events section tells you which filter failed.

---

### kube-controller-manager

**In simple words:** The controller manager is a team of robots. Each robot watches one kind of object and keeps fixing reality until it matches the spec.

**How it works:**
- One binary running many controllers: Deployment, ReplicaSet, StatefulSet, DaemonSet, Job, CronJob, Node, EndpointSlice, ServiceAccount, Namespace, garbage collector, and more.
- Each controller runs a loop: **watch -> compare desired vs actual -> act -> repeat**.
- Example: ReplicaSet controller sees 2 Pods but `replicas: 3`, so it creates 1 Pod.
- The Node controller marks nodes `NotReady` when heartbeats stop and later evicts Pods.
- `cloud-controller-manager` holds cloud-specific controllers (load balancers, node lifecycle, routes).

**Example:**
```bash
kubectl delete pod -l app=web --wait=false
kubectl get pods -l app=web -w     # watch the ReplicaSet controller recreate Pods
```

**Why it matters / how it connects:** Self-healing, scaling and rolling updates are all controllers. Operators (later) are just custom controllers you add.

---

### kubelet

**In simple words:** The kubelet is the node's supervisor. It receives the list of Pods for its node and makes sure those containers are running and healthy.

**How it works:**
- Runs on every node as a system service (not as a Pod).
- Watches the API server for Pods bound to its node.
- Talks to the container runtime through **CRI** to pull images and start containers.
- Runs **probes**, reports Pod status and node status (heartbeats via Lease objects).
- Mounts volumes (with CSI drivers) and sets up networking (with CNI).
- Can also run **static Pods** from files in `/etc/kubernetes/manifests` - this is how kubeadm runs the control plane.

**Example:**
```bash
# On a node
systemctl status kubelet
journalctl -u kubelet -n 50 --no-pager
```

**Why it matters / how it connects:** When a node is `NotReady`, the kubelet (or the runtime it depends on) is the first thing to check.

---

### kube-proxy

**In simple words:** kube-proxy is the traffic sign painter on every node. It writes rules so that traffic sent to a Service IP reaches one of the real Pods.

**How it works:**
- Watches Services and EndpointSlices.
- Programs **iptables** or **IPVS** rules (newer option: **nftables** mode, beta in 1.31) on each node.
- A packet to a ClusterIP is rewritten (DNAT) to a Pod IP selected from the endpoints.
- It does not sit in the data path as a process; the kernel does the forwarding.
- Some CNIs (for example Cilium) can replace kube-proxy using eBPF.

**Example:**
```bash
kubectl get endpointslices -l kubernetes.io/service-name=web
# On a node using iptables mode:
sudo iptables -t nat -L KUBE-SERVICES | head
```

**Why it matters / how it connects:** If a Service has no endpoints, kube-proxy has nothing to forward to. "Service unreachable" debugging starts here.

---

### Container runtime and CRI

**In simple words:** The container runtime is the engine that actually starts containers. CRI is the standard plug that lets the kubelet use any engine.

**How it works:**
- **CRI (Container Runtime Interface)** is a gRPC API between kubelet and runtime.
- Common runtimes: **containerd** and **CRI-O**. Under them, a low-level runtime like `runc` creates the Linux namespaces and cgroups.
- Docker Engine support via "dockershim" was removed in Kubernetes 1.24. Images built with Docker still work everywhere because they follow the OCI image standard.
- Debug tool on nodes: `crictl`.

**Example:**
```bash
# On a node
sudo crictl ps
sudo crictl images
sudo crictl logs <container-id>
```

**Why it matters / how it connects:** "Is Docker still used in Kubernetes?" is a common interview question. Answer: Docker-built images yes, Docker Engine as runtime no (unless using cri-dockerd).

---

### CNI - Container Network Interface

**In simple words:** CNI is the plug for networking. A CNI plugin gives every Pod an IP address and makes Pods on different nodes able to talk.

**How it works:**
- The Kubernetes network model says: every Pod gets its own IP; all Pods can reach all Pods without NAT; agents on a node can reach all Pods on that node.
- Kubernetes does not implement this itself. A CNI plugin does: Calico, Cilium, Flannel, Weave, AWS VPC CNI, Azure CNI.
- The kubelet (via the runtime) calls the CNI plugin when a Pod sandbox is created.
- **NetworkPolicy** is enforced by the CNI. Flannel alone does not enforce it; Calico and Cilium do.

**Example:**
```bash
kubectl get pods -n kube-system -o wide | grep -Ei 'calico|cilium|flannel|kindnet'
ls /etc/cni/net.d/      # on a node
```

**Why it matters / how it connects:** Without a CNI, nodes stay `NotReady` and Pods stay in `ContainerCreating`. NetworkPolicy only works if your CNI supports it.

---

### CSI - Container Storage Interface

**In simple words:** CSI is the plug for storage. A CSI driver lets Kubernetes create, attach and mount disks from any storage system.

**How it works:**
- Storage vendors ship a CSI driver (AWS EBS, Azure Disk, GCE PD, Ceph, NFS, local-path).
- The driver has a **controller part** (create/delete/attach volumes) and a **node part** (mount on the node).
- StorageClasses reference a CSI driver as their `provisioner`.
- Old "in-tree" cloud volume plugins have been migrated to CSI.

**Example:**
```bash
kubectl get csidrivers
kubectl get storageclass
```

**Why it matters / how it connects:** Dynamic provisioning of PersistentVolumes (Part 6) depends on a CSI driver being installed.

---

### What happens when you run kubectl apply

**In simple words:** `kubectl apply` sends your YAML to the API server, which stores it, and then a chain of controllers, the scheduler and the kubelet turn it into running containers.

**How it works (Deployment example):**
1. `kubectl` reads the YAML, uses your kubeconfig (server URL + credentials), and sends a request (client-side apply or server-side apply with `--server-side`).
2. **API server:** authenticates you, authorizes with RBAC, runs mutating admission (adds defaults), validates schema, runs validating admission (for example Pod Security), then stores the Deployment in **etcd**.
3. **Deployment controller** (in controller manager) sees a new Deployment and creates a **ReplicaSet**.
4. **ReplicaSet controller** sees it needs N Pods and creates N **Pod** objects (no node yet).
5. **Scheduler** sees unscheduled Pods, filters and scores nodes, and binds each Pod to a node.
6. **kubelet** on that node sees the Pod, calls the **runtime via CRI** to pull the image and start containers, calls **CNI** for an IP and **CSI** for volumes.
7. kubelet runs probes and reports status. When ready, the **EndpointSlice controller** adds the Pod IP to matching Services and **kube-proxy** updates rules.

**Example:**
```bash
kubectl apply -f deploy.yaml
kubectl get deploy,rs,pods -l app=web
kubectl get events --sort-by=.lastTimestamp | tail -20
kubectl apply -f deploy.yaml --server-side    # server-side apply with field ownership
kubectl diff -f deploy.yaml                   # preview changes before apply
```

**Why it matters / how it connects:** This is one of the most common interview questions. It also gives you a mental map for debugging: find which step failed.

---

### kubectl and kubeconfig

**In simple words:** `kubectl` is the remote control. The kubeconfig file tells it which cluster to talk to, as which user.

**How it works:**
- Default file: `~/.kube/config`. Override with `KUBECONFIG` env var or `--kubeconfig`.
- Has three lists: **clusters** (API URL + CA), **users** (certs, tokens, or exec plugins), **contexts** (cluster + user + default namespace).
- `apply` is declarative (merge desired state). `create`, `run`, `scale`, `edit` are imperative.

**Example:**
```bash
kubectl config get-contexts
kubectl config use-context kind-dev
kubectl config set-context --current --namespace=shop
kubectl explain deployment.spec.strategy
kubectl create deployment web --image=nginx:1.27 --dry-run=client -o yaml > web.yaml
```

**Why it matters / how it connects:** The `--dry-run=client -o yaml` trick generates correct YAML quickly. Very useful in exams like CKA/CKAD and in daily work.

---

## Part 2 - Workloads

### Pods

**In simple words:** A Pod is the smallest unit you can deploy. It is a small "apartment" where one or more containers live together and share the same network address and storage.

**How it works:**
- Containers in a Pod share the **network namespace** (same IP, talk over `localhost`) and can share **volumes**.
- Usually one main container per Pod. Extra containers are **sidecars** (log shipper, proxy) or **init containers** (run before the main one, to completion).
- Native sidecars (init container with `restartPolicy: Always`) are stable since 1.33 and enabled by default since 1.29.
- Pods are **ephemeral**: if a Pod dies, it is not repaired; a controller creates a new one with a new IP.
- Pod phases: `Pending`, `Running`, `Succeeded`, `Failed`, `Unknown`.
- `restartPolicy`: `Always` (default), `OnFailure`, `Never`.

**Example:**
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: web-with-init
  labels:
    app: web
spec:
  initContainers:
    - name: wait-for-db
      image: busybox:1.36
      command: ["sh", "-c", "until nslookup db; do echo waiting; sleep 2; done"]
  containers:
    - name: web
      image: nginx:1.27
      ports:
        - containerPort: 80
```
```bash
kubectl apply -f pod.yaml
kubectl get pod web-with-init -o wide
kubectl exec -it web-with-init -c web -- sh
```

**Why it matters / how it connects:** You almost never create bare Pods in production because nothing recreates them. You use controllers (ReplicaSet, Deployment...) that create Pods for you.

---

### ReplicaSets

**In simple words:** A ReplicaSet is a babysitter that makes sure an exact number of identical Pods is always running.

**How it works:**
- `spec.replicas`: how many Pods.
- `spec.selector`: which Pods it owns (by labels).
- `spec.template`: the Pod blueprint used to create new Pods.
- If a Pod dies, it creates one. If there are too many, it deletes some.
- You rarely create ReplicaSets directly. Deployments create and manage them.

**Example:**
```yaml
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: web-rs
spec:
  replicas: 3
  selector:
    matchLabels:
      app: web-rs
  template:
    metadata:
      labels:
        app: web-rs
    spec:
      containers:
        - name: nginx
          image: nginx:1.27
```

**Why it matters / how it connects:** A Deployment rolling update is just the Deployment controller scaling a new ReplicaSet up and the old one down.

---

### Deployments

**In simple words:** A Deployment is the manager for stateless apps. It owns ReplicaSets and handles updates and rollbacks for you.

**How it works:**
- Every change to the Pod template creates a **new ReplicaSet** (new revision).
- Update strategies: `RollingUpdate` (default) and `Recreate` (kill all, then start new - causes downtime).
- Rolling update knobs: `maxSurge` (extra Pods allowed above desired) and `maxUnavailable` (Pods allowed to be down). Default is 25% each.
- Old ReplicaSets are kept (scaled to 0) for rollback. `revisionHistoryLimit` defaults to 10.

**Example:**
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
  labels:
    app: web
spec:
  replicas: 3
  revisionHistoryLimit: 5
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
        - name: nginx
          image: nginx:1.27
          ports:
            - containerPort: 80
```
```bash
kubectl apply -f web.yaml
kubectl rollout status deployment/web
```

**Why it matters / how it connects:** Deployments are the default choice for web services and APIs. Most interview questions about releases are about Deployments.

---

### StatefulSets

**In simple words:** A StatefulSet is for apps that need a stable identity and their own disk, like databases. Each Pod is a named "pet" (db-0, db-1), not an anonymous "cattle".

**How it works:**
- Pods get **stable names** with an ordinal: `db-0`, `db-1`, `db-2`.
- Each Pod gets **its own PVC** from `volumeClaimTemplates`. The PVC stays when the Pod is rescheduled.
- Needs a **headless Service** (`clusterIP: None`) for stable DNS: `db-0.db.default.svc.cluster.local`.
- Default ordering: create 0 -> 1 -> 2, delete 2 -> 1 -> 0 (`podManagementPolicy: OrderedReady`). `Parallel` is also possible.
- Updates: `RollingUpdate` in reverse ordinal order; `partition` lets you do canary updates.
- Deleting a StatefulSet does not delete its PVCs by default (`persistentVolumeClaimRetentionPolicy` can change that).

**Example:**
```yaml
apiVersion: v1
kind: Service
metadata:
  name: db
spec:
  clusterIP: None
  selector:
    app: db
  ports:
    - port: 5432
---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: db
spec:
  serviceName: db
  replicas: 3
  selector:
    matchLabels:
      app: db
  template:
    metadata:
      labels:
        app: db
    spec:
      containers:
        - name: postgres
          image: postgres:16
          env:
            - name: POSTGRES_PASSWORD
              value: example-only
          ports:
            - containerPort: 5432
          volumeMounts:
            - name: data
              mountPath: /var/lib/postgresql/data
  volumeClaimTemplates:
    - metadata:
        name: data
      spec:
        accessModes: ["ReadWriteOnce"]
        resources:
          requests:
            storage: 1Gi
```

**Why it matters / how it connects:** Running databases on Kubernetes is possible but harder. Many teams use a managed database or an Operator instead of a raw StatefulSet.

---

### DaemonSets

**In simple words:** A DaemonSet runs exactly one copy of a Pod on every node (or on selected nodes). Like a security guard on every floor of a building.

**How it works:**
- When a node joins, the DaemonSet adds a Pod there. When a node leaves, the Pod is removed.
- Typical uses: log collectors (Fluent Bit), node monitoring (node-exporter), CNI agents, kube-proxy, storage agents.
- Use `nodeSelector` or affinity to target a subset of nodes. Use tolerations to run on control plane or tainted nodes.
- Supports `RollingUpdate` (default) and `OnDelete` update strategies.

**Example:**
```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: node-logger
  namespace: kube-system
spec:
  selector:
    matchLabels:
      app: node-logger
  template:
    metadata:
      labels:
        app: node-logger
    spec:
      tolerations:
        - key: node-role.kubernetes.io/control-plane
          operator: Exists
          effect: NoSchedule
      containers:
        - name: logger
          image: busybox:1.36
          command: ["sh", "-c", "tail -F /var/log/syslog 2>/dev/null || sleep infinity"]
          volumeMounts:
            - name: varlog
              mountPath: /var/log
              readOnly: true
      volumes:
        - name: varlog
          hostPath:
            path: /var/log
```

**Why it matters / how it connects:** Node-level agents for logging, monitoring and networking are almost always DaemonSets.

---

### Jobs

**In simple words:** A Job runs Pods until a task finishes successfully, then stops. Like a one-time cleaning crew.

**How it works:**
- `completions`: how many successful runs are needed. `parallelism`: how many run at once.
- `backoffLimit`: how many retries before the Job is marked failed (default 6).
- `activeDeadlineSeconds`: maximum total runtime.
- `ttlSecondsAfterFinished`: auto-delete the Job after it ends.
- Pod `restartPolicy` must be `OnFailure` or `Never`.

**Example:**
```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: db-migrate
spec:
  backoffLimit: 3
  activeDeadlineSeconds: 600
  ttlSecondsAfterFinished: 3600
  template:
    spec:
      restartPolicy: Never
      containers:
        - name: migrate
          image: busybox:1.36
          command: ["sh", "-c", "echo running migration; sleep 5; echo done"]
```
```bash
kubectl apply -f job.yaml
kubectl wait --for=condition=complete job/db-migrate --timeout=120s
kubectl logs job/db-migrate
```

**Why it matters / how it connects:** Database migrations, batch processing and reports run as Jobs. Helm hooks often create Jobs.

---

### CronJobs

**In simple words:** A CronJob creates a Job on a schedule, like the Linux `cron` service.

**How it works:**
- `schedule` uses cron syntax: `minute hour day-of-month month day-of-week`.
- `timeZone` field (stable since 1.27) sets the time zone, for example `Etc/UTC`.
- `concurrencyPolicy`: `Allow` (default), `Forbid` (skip if previous still running), `Replace`.
- `successfulJobsHistoryLimit` (default 3) and `failedJobsHistoryLimit` (default 1).
- `startingDeadlineSeconds`: how late a missed run may start.

**Example:**
```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: nightly-report
spec:
  schedule: "0 2 * * *"
  timeZone: "Etc/UTC"
  concurrencyPolicy: Forbid
  successfulJobsHistoryLimit: 3
  failedJobsHistoryLimit: 1
  jobTemplate:
    spec:
      template:
        spec:
          restartPolicy: OnFailure
          containers:
            - name: report
              image: busybox:1.36
              command: ["sh", "-c", "date; echo generating report"]
```
```bash
kubectl create job manual-run --from=cronjob/nightly-report   # trigger now
```

**Why it matters / how it connects:** Backups, cleanup tasks and scheduled reports. Use `Forbid` for tasks that must not overlap.

---

## Part 3 - Organizing and configuring

### Labels and selectors

**In simple words:** Labels are sticky notes (key=value) you put on objects. Selectors are filters that find objects by those notes. They are the glue of Kubernetes.

**How it works:**
- Labels live in `metadata.labels`. Example: `app=web`, `tier=frontend`, `env=prod`.
- **Equality selectors:** `app=web`, `env!=prod`. **Set selectors:** `env in (dev,qa)`, `!canary`.
- Services find Pods by labels. ReplicaSets/Deployments own Pods by labels. NetworkPolicies and affinity rules use labels.
- A Deployment's `spec.selector` is **immutable** after creation and must match the template labels.
- Recommended labels: `app.kubernetes.io/name`, `app.kubernetes.io/instance`, `app.kubernetes.io/version`, `app.kubernetes.io/part-of`.

**Example:**
```bash
kubectl label pod web-with-init tier=frontend
kubectl get pods -l app=web,tier=frontend
kubectl get pods -l 'env in (dev,qa)'
kubectl get pods --show-labels
kubectl label pod web-with-init tier-          # remove label
```

**Why it matters / how it connects:** Most "Service has no endpoints" bugs are a label typo between the Service selector and the Pod labels.

---

### Annotations

**In simple words:** Annotations are also key=value notes, but they are for tools and humans, not for selecting objects. Think of them as comments with meaning.

**How it works:**
- Live in `metadata.annotations`. Values can be long (JSON, URLs).
- Cannot be used in selectors.
- Used by tools: Ingress controllers (`nginx.ingress.kubernetes.io/rewrite-target`), Prometheus scrape hints, `kubectl.kubernetes.io/last-applied-configuration`, `kubernetes.io/change-cause` for rollout history.

**Example:**
```bash
kubectl annotate deployment web kubernetes.io/change-cause="upgrade nginx to 1.27"
kubectl rollout history deployment/web
```

**Why it matters / how it connects:** Labels = identify and select. Annotations = extra info and tool configuration. A classic interview question.

---

### Namespaces

**In simple words:** A namespace is a folder inside the cluster. It separates teams or environments so names do not clash and rules can be applied per folder.

**How it works:**
- Default namespaces: `default`, `kube-system`, `kube-public`, `kube-node-lease`.
- Names must be unique inside a namespace, not across the cluster.
- RBAC, ResourceQuota, LimitRange, NetworkPolicy and Pod Security labels are applied per namespace.
- Some objects are **cluster-scoped**: Nodes, PersistentVolumes, StorageClasses, ClusterRoles, Namespaces, CRDs.
- Namespaces are a soft boundary. They do not isolate network traffic unless you add NetworkPolicy.
- DNS name across namespaces: `<service>.<namespace>.svc.cluster.local`.

**Example:**
```bash
kubectl create namespace shop
kubectl get pods -n shop
kubectl get pods -A
kubectl api-resources --namespaced=false
```

**Why it matters / how it connects:** Multi-tenancy (many teams on one cluster) starts with namespaces, then adds RBAC, quotas and network policies.

---

### ConfigMaps

**In simple words:** A ConfigMap stores non-secret settings (key-value pairs or files) outside the image, so the same image can run in dev and prod with different config.

**How it works:**
- Create from literals, files or YAML.
- Consume as **environment variables** (`env`/`envFrom`) or as **files** in a volume.
- Env vars are read only at container start. Volume-mounted files are updated automatically (after a short delay), except when mounted with `subPath`.
- Max size is about 1 MiB.
- `immutable: true` prevents changes and reduces API server load.

**Example:**
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  LOG_LEVEL: "info"
  app.properties: |
    feature.x=true
    timeout=30
---
apiVersion: v1
kind: Pod
metadata:
  name: config-demo
spec:
  containers:
    - name: app
      image: busybox:1.36
      command: ["sh", "-c", "echo $LOG_LEVEL; cat /config/app.properties; sleep 3600"]
      env:
        - name: LOG_LEVEL
          valueFrom:
            configMapKeyRef:
              name: app-config
              key: LOG_LEVEL
      volumeMounts:
        - name: cfg
          mountPath: /config
  volumes:
    - name: cfg
      configMap:
        name: app-config
```
```bash
kubectl create configmap app-config --from-literal=LOG_LEVEL=info --from-file=app.properties
```

**Why it matters / how it connects:** Follows the 12-factor rule "store config in the environment". To make a Deployment pick up env changes, you must restart it: `kubectl rollout restart deployment/web`.

---

### Secrets

**In simple words:** A Secret is like a ConfigMap but for sensitive data such as passwords, tokens and TLS keys.

**How it works:**
- Values are **base64-encoded, not encrypted** by default. Anyone who can read the Secret can decode it.
- Protect them with: RBAC (limit `get/list` on secrets), **encryption at rest** in etcd (`EncryptionConfiguration` or cloud KMS), and avoiding secrets in Git.
- Types: `Opaque`, `kubernetes.io/tls`, `kubernetes.io/dockerconfigjson` (image pull), `kubernetes.io/service-account-token`, `kubernetes.io/basic-auth`.
- Use `stringData` to write plain text; Kubernetes encodes it.
- External options: External Secrets Operator, Secrets Store CSI Driver, HashiCorp Vault, Sealed Secrets, SOPS.

**Example:**
```yaml
apiVersion: v1
kind: Secret
metadata:
  name: db-credentials
type: Opaque
stringData:
  username: appuser
  password: change-me
```
```bash
kubectl create secret generic db-credentials --from-literal=username=appuser --from-literal=password=change-me
kubectl get secret db-credentials -o jsonpath='{.data.password}' | base64 -d
kubectl create secret docker-registry regcred --docker-server=registry.example.com \
  --docker-username=user --docker-password=pass
```
Use in a Pod:
```yaml
env:
  - name: DB_PASSWORD
    valueFrom:
      secretKeyRef:
        name: db-credentials
        key: password
```

**Why it matters / how it connects:** "Are Kubernetes Secrets secure?" is a frequent question. The honest answer is: only if you add encryption at rest, RBAC and an external secret manager.

---

## Part 4 - Networking

### Services (overview)

**In simple words:** Pods come and go and their IPs change. A Service gives a group of Pods one stable name and IP, and load-balances traffic across them. Like a company phone number that forwards to whoever is on duty.

**How it works:**
- A Service selects Pods by labels. Ready Pods matching the selector become **endpoints** (stored in **EndpointSlices**).
- `port`: the Service port. `targetPort`: the container port (number or name).
- Only Pods that pass their **readiness probe** receive traffic.
- Types: `ClusterIP` (default), `NodePort`, `LoadBalancer`, `ExternalName`, plus "headless" (ClusterIP `None`).
- `sessionAffinity: ClientIP` gives sticky sessions by client IP.

**Example:**
```bash
kubectl expose deployment web --port=80 --target-port=80
kubectl get svc web
kubectl get endpointslices -l kubernetes.io/service-name=web
```

**Why it matters / how it connects:** Services are how microservices find each other. Ingress and Gateway route outside traffic to Services.

---

### ClusterIP Service

**In simple words:** A ClusterIP Service gets a virtual IP that is reachable only inside the cluster. It is the internal phone extension.

**How it works:**
- Default type. Gets an IP from the service CIDR.
- Reachable by DNS name `web.default.svc.cluster.local` or just `web` from the same namespace.
- Used for internal service-to-service traffic.

**Example:**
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
    - name: http
      port: 80
      targetPort: 80
      protocol: TCP
```
```bash
kubectl run tmp --rm -it --image=busybox:1.36 --restart=Never -- wget -qO- http://web
```

**Why it matters / how it connects:** Most Services in a cluster are ClusterIP. External access is added on top with Ingress or Gateway.

---

### NodePort Service

**In simple words:** A NodePort opens the same port (30000-32767) on every node. Traffic to any node on that port reaches the Service.

**How it works:**
- Builds on ClusterIP (a NodePort Service also has a ClusterIP).
- `nodePort` can be set or auto-assigned from 30000-32767.
- Access with `<any-node-ip>:<nodePort>`.
- `externalTrafficPolicy: Local` keeps the client source IP and only uses Pods on the receiving node.

**Example:**
```yaml
apiVersion: v1
kind: Service
metadata:
  name: web-nodeport
spec:
  type: NodePort
  selector:
    app: web
  ports:
    - port: 80
      targetPort: 80
      nodePort: 30080
```

**Why it matters / how it connects:** Good for labs and simple setups. In production, LoadBalancer or Ingress is preferred because exposing node ports is hard to manage and secure.

---

### LoadBalancer Service

**In simple words:** A LoadBalancer Service asks the cloud to create a real external load balancer that sends traffic to your Service.

**How it works:**
- Builds on NodePort. The cloud-controller-manager (or a cloud LB controller) creates the LB.
- `status.loadBalancer.ingress` shows the external IP or hostname.
- On bare metal or local clusters you need something like **MetalLB**, `minikube tunnel` or `cloud-provider-kind`; otherwise `EXTERNAL-IP` stays `<pending>`.
- Annotations tune cloud behavior (internal LB, NLB vs ALB, etc.).
- Each LoadBalancer Service usually costs one cloud LB, so many teams use one Ingress/Gateway instead.

**Example:**
```yaml
apiVersion: v1
kind: Service
metadata:
  name: web-lb
spec:
  type: LoadBalancer
  selector:
    app: web
  ports:
    - port: 80
      targetPort: 80
```

**Why it matters / how it connects:** A common way to expose non-HTTP (TCP/UDP) services or an Ingress controller itself.

---

### Headless Service

**In simple words:** A headless Service has no virtual IP. DNS returns the Pod IPs directly, so the client can talk to each Pod individually.

**How it works:**
- Set `clusterIP: None`.
- DNS lookup of the Service returns A records for every ready Pod.
- With a StatefulSet, each Pod gets its own DNS name: `db-0.db.<ns>.svc.cluster.local`.
- No kube-proxy load balancing.

**Example:**
```yaml
apiVersion: v1
kind: Service
metadata:
  name: db
spec:
  clusterIP: None
  selector:
    app: db
  ports:
    - port: 5432
```
```bash
kubectl run dns --rm -it --image=busybox:1.36 --restart=Never -- nslookup db
```

**Why it matters / how it connects:** Required for StatefulSets and useful for clustered apps (Kafka, Cassandra, Elasticsearch) where members must find each other.

---

### ExternalName Service

**In simple words:** An ExternalName Service is a DNS alias. It maps a cluster name to an outside DNS name.

**How it works:**
- No selector, no endpoints, no proxying.
- CoreDNS returns a **CNAME** record to `spec.externalName`.
- Useful for pointing apps at an external database while keeping an internal name you can later switch.
- HTTP Host headers and TLS names still use the external name, which can cause certificate mismatch.

**Example:**
```yaml
apiVersion: v1
kind: Service
metadata:
  name: payments-db
spec:
  type: ExternalName
  externalName: db.payments.example.com
```

**Why it matters / how it connects:** Helps with migrations: apps call `payments-db`, and you change only the Service when the database moves.

---

### CoreDNS and service discovery

**In simple words:** CoreDNS is the cluster's phone book. It turns Service names into IPs.

**How it works:**
- Runs as a Deployment in `kube-system`, exposed by the `kube-dns` Service.
- kubelet writes `/etc/resolv.conf` in each Pod with the cluster DNS IP and search domains.
- Records: `<svc>.<ns>.svc.cluster.local` -> ClusterIP; headless -> Pod IPs; SRV records for named ports.
- `ndots:5` means short names are tried with search domains first, which can cause extra lookups; use FQDN with a trailing dot for external names if latency matters.
- Configured by the `coredns` ConfigMap (Corefile).

**Example:**
```bash
kubectl get svc -n kube-system kube-dns
kubectl -n kube-system get configmap coredns -o yaml
kubectl run dns --rm -it --image=busybox:1.36 --restart=Never -- nslookup web.default.svc.cluster.local
kubectl exec -it <pod> -- cat /etc/resolv.conf
```

**Why it matters / how it connects:** Many "service unreachable" issues are DNS issues. Always test name resolution separately from connectivity.

---

### Ingress

**In simple words:** Ingress is a smart front door for HTTP/HTTPS. One external entry point routes traffic by host name and URL path to different Services.

**How it works:**
- An **Ingress object** contains rules. An **Ingress controller** (ingress-nginx, Traefik, HAProxy, AWS Load Balancer Controller, etc.) reads them and configures a proxy.
- Without a controller, Ingress objects do nothing.
- `ingressClassName` selects which controller handles it.
- Supports TLS termination using a `kubernetes.io/tls` Secret.
- Advanced features (rewrites, rate limits) use controller-specific annotations, which are not portable.
- The Ingress API is stable but **frozen**; new features go into Gateway API. Note: the community ingress-nginx project was retired (best-effort maintenance ended in March 2026), so for new work prefer another maintained controller or Gateway API.

**Example:**
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: shop
spec:
  ingressClassName: nginx
  tls:
    - hosts:
        - shop.example.com
      secretName: shop-tls
  rules:
    - host: shop.example.com
      http:
        paths:
          - path: /api
            pathType: Prefix
            backend:
              service:
                name: api
                port:
                  number: 80
          - path: /
            pathType: Prefix
            backend:
              service:
                name: web
                port:
                  number: 80
```

**Why it matters / how it connects:** One load balancer for many apps saves money and centralizes TLS. Ingress -> Service -> Pods is the typical traffic path.

---

### Gateway API

**In simple words:** Gateway API is the newer, more powerful replacement for Ingress. It splits responsibilities: platform teams own the Gateway, app teams own their Routes.

**How it works:**
- Resources: **GatewayClass** (which implementation, set by infra provider), **Gateway** (listeners, ports, TLS; owned by platform team), **HTTPRoute**/GRPCRoute/TLSRoute/TCPRoute (routing rules; owned by app teams).
- Core resources are GA (`gateway.networking.k8s.io/v1`) since Gateway API v1.0.
- Installed as CRDs; not built into Kubernetes itself. Implementations: Envoy Gateway, Istio, Cilium, NGINX Gateway Fabric, cloud providers.
- Built-in support for header matching, traffic splitting (weights for canary), redirects, and cross-namespace routing with `ReferenceGrant`.

**Example:**
```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: public
  namespace: infra
spec:
  gatewayClassName: example-gateway-class
  listeners:
    - name: http
      protocol: HTTP
      port: 80
      allowedRoutes:
        namespaces:
          from: All
---
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: web
  namespace: default
spec:
  parentRefs:
    - name: public
      namespace: infra
  hostnames:
    - shop.example.com
  rules:
    - matches:
        - path:
            type: PathPrefix
            value: /
      backendRefs:
        - name: web
          port: 80
          weight: 90
        - name: web-canary
          port: 80
          weight: 10
```

**Why it matters / how it connects:** Portable features (no vendor annotations), role separation and built-in canary weights. Expect interview questions comparing it to Ingress.

---

## Part 5 - Resources, health and releases

### Requests and limits

**In simple words:** A request is the amount of CPU/memory a container is guaranteed (the reserved seat). A limit is the maximum it may use (the ceiling).

**How it works:**
- The **scheduler uses requests**, not real usage, to place Pods. A node is "full" when the sum of requests reaches allocatable capacity.
- **CPU** is compressible: going over the limit causes **throttling**, not death. Units: `1` = one core, `500m` = half a core.
- **Memory** is not compressible: going over the limit causes the kernel to kill the container -> **OOMKilled** (exit code 137). Units: `Mi`, `Gi`.
- No request set -> defaults to the limit if a limit is set; otherwise none.
- Many teams set memory request = limit, and set CPU requests but no CPU limits (to avoid throttling). Both styles exist; know the trade-off.
- In-place Pod resize (changing resources without restart) is beta and enabled by default since 1.33.

**Example:**
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: resources-demo
spec:
  containers:
    - name: app
      image: nginx:1.27
      resources:
        requests:
          cpu: "250m"
          memory: "128Mi"
        limits:
          cpu: "500m"
          memory: "256Mi"
```
```bash
kubectl describe node <node> | grep -A8 "Allocated resources"
kubectl top pod      # needs metrics-server
```

**Why it matters / how it connects:** Wrong requests cause Pending Pods (too big) or noisy neighbors and evictions (too small). HPA percentages are based on requests.

---

### QoS classes

**In simple words:** Kubernetes puts every Pod in a priority class for eviction based on its requests and limits. When a node runs out of memory, the lowest class is evicted first.

**How it works:**
- **Guaranteed:** every container has CPU and memory requests **equal** to limits. Evicted last.
- **Burstable:** at least one container has a request or limit, but not Guaranteed. Middle.
- **BestEffort:** no requests or limits at all. Evicted first.
- The kubelet evicts under node pressure (memory, disk, PIDs) using QoS plus usage above requests.
- Shown in `status.qosClass`.

**Example:**
```bash
kubectl get pod resources-demo -o jsonpath='{.status.qosClass}{"\n"}'   # Burstable
```

**Why it matters / how it connects:** Critical workloads (databases, control components) should be Guaranteed. PriorityClass is a separate mechanism that affects scheduling preemption.

---

### LimitRange

**In simple words:** A LimitRange sets default and min/max resource values for containers in a namespace. It is the house rules for each single Pod.

**How it works:**
- Applied at admission time to new Pods in the namespace.
- `default` (default limits), `defaultRequest` (default requests), `min`, `max`, `maxLimitRequestRatio`.
- Existing Pods are not changed.

**Example:**
```yaml
apiVersion: v1
kind: LimitRange
metadata:
  name: defaults
  namespace: shop
spec:
  limits:
    - type: Container
      defaultRequest:
        cpu: 100m
        memory: 128Mi
      default:
        cpu: 500m
        memory: 256Mi
      max:
        cpu: "2"
        memory: 1Gi
```

**Why it matters / how it connects:** Prevents BestEffort Pods and stops one Pod from asking for a whole node. Works together with ResourceQuota.

---

### ResourceQuota

**In simple words:** A ResourceQuota is a budget for a whole namespace: total CPU, memory, number of Pods, Services, PVCs, etc.

**How it works:**
- Admission rejects new objects that would exceed the quota.
- If a quota covers `requests.cpu` or `limits.memory`, every new Pod **must** set those values (or get them from a LimitRange), otherwise it is rejected.
- Can limit counts of objects: `pods`, `services.loadbalancers`, `persistentvolumeclaims`, `count/deployments.apps`.

**Example:**
```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: shop-quota
  namespace: shop
spec:
  hard:
    requests.cpu: "4"
    requests.memory: 8Gi
    limits.cpu: "8"
    limits.memory: 16Gi
    pods: "50"
    services.loadbalancers: "1"
    persistentvolumeclaims: "10"
```
```bash
kubectl describe resourcequota shop-quota -n shop
```

**Why it matters / how it connects:** Essential for fair sharing in multi-team clusters. Error message to recognize: `exceeded quota` or `must specify limits.memory`.

---

### Probes: liveness, readiness, startup

**In simple words:** Probes are health checks the kubelet runs. Liveness asks "are you alive?", readiness asks "can you take traffic?", startup asks "have you finished booting?".

**How it works:**
- **Liveness** fails -> kubelet **restarts** the container.
- **Readiness** fails -> Pod is **removed from Service endpoints** (no restart).
- **Startup** -> while it is running, liveness and readiness are disabled. Use for slow-starting apps.
- Methods: `httpGet`, `tcpSocket`, `exec`, `grpc`.
- Settings: `initialDelaySeconds`, `periodSeconds` (10), `timeoutSeconds` (1), `failureThreshold` (3), `successThreshold` (1).
- Do not make liveness depend on external systems (database). If the DB is down, every Pod restarts and makes things worse.

**Example:**
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: probes-demo
  labels:
    app: probes-demo
spec:
  containers:
    - name: web
      image: nginx:1.27
      ports:
        - containerPort: 80
      startupProbe:
        httpGet:
          path: /
          port: 80
        failureThreshold: 30
        periodSeconds: 2
      readinessProbe:
        httpGet:
          path: /
          port: 80
        periodSeconds: 5
      livenessProbe:
        tcpSocket:
          port: 80
        periodSeconds: 10
        failureThreshold: 3
```

**Why it matters / how it connects:** Readiness is the key to zero-downtime deploys. Bad liveness probes are a top cause of CrashLoopBackOff and restart storms.

---

### Rolling updates and rollback

**In simple words:** A rolling update replaces old Pods with new ones a few at a time, so the app stays up. Rollback goes back to a previous version if something breaks.

**How it works:**
- Triggered by any change to `spec.template` (image, env, resources...). Scaling does not create a new revision.
- New ReplicaSet scales up, old scales down, limited by `maxSurge` and `maxUnavailable`.
- The rollout waits for new Pods to be **Ready** (and `minReadySeconds`) before continuing.
- `progressDeadlineSeconds` (default 600) marks the rollout as failed (`ProgressDeadlineExceeded`) if stuck. It does **not** auto-rollback.
- Rollback = scale the old ReplicaSet back up (`kubectl rollout undo`).

**Example:**
```bash
kubectl set image deployment/web nginx=nginx:1.27-alpine
kubectl annotate deployment/web kubernetes.io/change-cause="switch to alpine image" --overwrite
kubectl rollout status deployment/web
kubectl rollout history deployment/web
kubectl rollout undo deployment/web                    # previous revision
kubectl rollout undo deployment/web --to-revision=2
kubectl rollout pause deployment/web                   # batch several changes
kubectl rollout resume deployment/web
kubectl rollout restart deployment/web                 # restart Pods with same spec
```

**Why it matters / how it connects:** Fast, safe releases. In GitOps (Argo CD, Flux) you roll back by reverting Git instead of using `rollout undo`.

---

### Zero-downtime deployments

**In simple words:** Zero downtime means users never see errors during a release. Kubernetes gives you the tools, but you must configure them correctly.

**How it works (checklist):**
- At least **2 replicas**, spread across nodes/zones.
- `maxUnavailable: 0` and `maxSurge: 1` (or 25%) so capacity never drops.
- A correct **readinessProbe** so traffic goes only to ready Pods.
- **Graceful shutdown:** on delete, the Pod gets SIGTERM and is removed from endpoints at the same time. Endpoint removal takes a moment to reach all nodes, so add a `preStop` sleep (5-10 s) and make the app finish in-flight requests. `terminationGracePeriodSeconds` (default 30) must be longer than preStop + shutdown time.
- **PodDisruptionBudget** to protect against node drains.
- Backward-compatible DB schema changes (expand, then contract).
- For extra safety: canary or blue-green (Argo Rollouts, Flagger, Gateway API weights, service mesh).

**Example:**
```yaml
spec:
  replicas: 3
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  minReadySeconds: 5
  template:
    spec:
      terminationGracePeriodSeconds: 45
      containers:
        - name: web
          image: nginx:1.27
          readinessProbe:
            httpGet:
              path: /
              port: 80
          lifecycle:
            preStop:
              sleep:
                seconds: 10
```
The `sleep` preStop action is built in since 1.30 (beta, on by default). For older clusters use `exec: { command: ["sh", "-c", "sleep 10"] }`.

**Why it matters / how it connects:** A very common senior interview question. Mention readiness + preStop + PDB + replicas + compatible DB changes.

---

## Part 6 - Scaling

### Horizontal Pod Autoscaler (HPA)

**In simple words:** HPA adds or removes Pod replicas based on load, like opening more checkout counters when the queue grows.

**How it works:**
- Uses `autoscaling/v2`. Reads metrics from **metrics-server** (CPU/memory), or custom/external metrics (Prometheus Adapter, KEDA).
- Formula: `desiredReplicas = ceil(currentReplicas * currentMetric / targetMetric)`.
- CPU utilization % is **relative to requests**. No requests -> HPA cannot compute utilization.
- Checks every 15 seconds by default. Scale-down has a 5-minute stabilization window by default. `behavior` tunes speed.
- Do not set `replicas` in Git for HPA-managed Deployments, or each apply fights the HPA.

**Example:**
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
  minReplicas: 2
  maxReplicas: 10
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 60
  behavior:
    scaleDown:
      stabilizationWindowSeconds: 300
```
```bash
kubectl autoscale deployment web --cpu-percent=60 --min=2 --max=10
kubectl get hpa -w
```

**Why it matters / how it connects:** HPA adds Pods; if nodes are full, new Pods are Pending and the Cluster Autoscaler adds nodes. They work as a pair.

---

### Vertical Pod Autoscaler (VPA)

**In simple words:** VPA right-sizes Pods. Instead of adding more Pods, it changes how much CPU and memory each Pod requests.

**How it works:**
- Not built in; installed as an add-on (CRD `autoscaling.k8s.io/v1` `VerticalPodAutoscaler`).
- Components: Recommender (watches usage), Updater (evicts Pods that need new sizes), Admission controller (sets new requests on Pod creation).
- `updateMode`: `Off` (only recommend - safest start), `Initial`, `Recreate`, `Auto` (newer versions can use in-place resize).
- Do not use VPA and HPA on the **same metric** (CPU/memory) for the same workload.

**Example:**
```yaml
apiVersion: autoscaling.k8s.io/v1
kind: VerticalPodAutoscaler
metadata:
  name: web-vpa
spec:
  targetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: web
  updatePolicy:
    updateMode: "Off"
```
```bash
kubectl describe vpa web-vpa     # read recommendations
```

**Why it matters / how it connects:** Good for finding correct requests, which improves scheduling, cost and HPA accuracy.

---

### Cluster Autoscaler and Karpenter

**In simple words:** The Cluster Autoscaler adds nodes when Pods cannot be scheduled and removes nodes that are mostly empty.

**How it works:**
- Triggers on **Pending Pods** with `FailedScheduling` due to resources - not on CPU usage.
- Works with cloud node groups (AWS Auto Scaling Groups, Azure VMSS, GCP MIGs).
- Scale-down: removes underused nodes if their Pods can move elsewhere; respects PDBs and `cluster-autoscaler.kubernetes.io/safe-to-evict` annotation.
- **Karpenter** (common on AWS, also Azure) is an alternative that provisions right-sized nodes directly, without fixed node groups.
- GKE Autopilot and EKS Auto Mode manage nodes for you.

**Example:**
```bash
kubectl get pods --field-selector=status.phase=Pending
kubectl describe pod <pending-pod> | grep -A3 Events
kubectl -n kube-system logs deploy/cluster-autoscaler | tail
```

**Why it matters / how it connects:** Full elastic scaling = HPA (pods) + Cluster Autoscaler/Karpenter (nodes). Accurate requests make both work well.

---

## Part 7 - Scheduling

### nodeSelector

**In simple words:** nodeSelector is the simplest way to say "run this Pod only on nodes with this label".

**How it works:**
- Label nodes, then put matching labels in `spec.nodeSelector`.
- Hard rule: if no node matches, the Pod stays Pending.
- Well-known labels: `kubernetes.io/os`, `kubernetes.io/arch`, `topology.kubernetes.io/zone`, `node.kubernetes.io/instance-type`.

**Example:**
```bash
kubectl label node worker-1 disktype=ssd
```
```yaml
spec:
  nodeSelector:
    disktype: ssd
```

**Why it matters / how it connects:** Good for simple cases. For "preferred" rules or OR logic, use node affinity.

---

### Node affinity and Pod affinity / anti-affinity

**In simple words:** Affinity is a more flexible nodeSelector. Node affinity attracts Pods to nodes. Pod affinity puts Pods near other Pods; anti-affinity keeps them apart.

**How it works:**
- `requiredDuringSchedulingIgnoredDuringExecution` = hard rule. `preferredDuringSchedulingIgnoredDuringExecution` = soft rule with a `weight`.
- "IgnoredDuringExecution" means running Pods are not moved if labels change later.
- Operators: `In`, `NotIn`, `Exists`, `DoesNotExist`, `Gt`, `Lt`.
- Pod (anti-)affinity uses a `topologyKey` (for example `kubernetes.io/hostname` = per node, `topology.kubernetes.io/zone` = per zone).

**Example:**
```yaml
spec:
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
          - matchExpressions:
              - key: kubernetes.io/arch
                operator: In
                values: ["amd64", "arm64"]
    podAntiAffinity:
      preferredDuringSchedulingIgnoredDuringExecution:
        - weight: 100
          podAffinityTerm:
            topologyKey: kubernetes.io/hostname
            labelSelector:
              matchLabels:
                app: web
```

**Why it matters / how it connects:** Anti-affinity spreads replicas for high availability. Pod affinity co-locates chatty services (for example app + cache) to cut latency.

---

### Taints and tolerations

**In simple words:** A taint is a "keep out" sign on a node. A toleration is a pass that lets a specific Pod ignore that sign. Taints repel; they do not attract.

**How it works:**
- Taint format: `key=value:effect`. Effects:
  - `NoSchedule` - new Pods without a toleration are not scheduled.
  - `PreferNoSchedule` - try to avoid.
  - `NoExecute` - also evicts running Pods without a toleration (optionally after `tolerationSeconds`).
- Control plane nodes have `node-role.kubernetes.io/control-plane:NoSchedule`.
- Kubernetes adds taints automatically: `node.kubernetes.io/not-ready`, `node.kubernetes.io/unreachable`, `node.kubernetes.io/memory-pressure`, etc.
- To **dedicate** nodes (for example GPU nodes) use taint + toleration **and** nodeSelector/affinity.

**Example:**
```bash
kubectl taint nodes worker-2 gpu=true:NoSchedule
kubectl taint nodes worker-2 gpu=true:NoSchedule-      # remove
```
```yaml
spec:
  tolerations:
    - key: gpu
      operator: Equal
      value: "true"
      effect: NoSchedule
  nodeSelector:
    gpu: "true"
```

**Why it matters / how it connects:** Common Pending cause: "0/3 nodes are available: 3 node(s) had untolerated taint". Classic interview topic.

---

### Topology spread constraints

**In simple words:** Topology spread tells the scheduler to spread Pods evenly across zones or nodes, so one failure does not take down all replicas.

**How it works:**
- `topologyKey`: the domain (zone, hostname).
- `maxSkew`: the allowed difference in Pod count between domains.
- `whenUnsatisfiable`: `DoNotSchedule` (hard) or `ScheduleAnyway` (soft).
- `labelSelector`: which Pods are counted.
- Simpler and more precise than anti-affinity for even spreading.

**Example:**
```yaml
spec:
  topologySpreadConstraints:
    - maxSkew: 1
      topologyKey: topology.kubernetes.io/zone
      whenUnsatisfiable: DoNotSchedule
      labelSelector:
        matchLabels:
          app: web
    - maxSkew: 1
      topologyKey: kubernetes.io/hostname
      whenUnsatisfiable: ScheduleAnyway
      labelSelector:
        matchLabels:
          app: web
```

**Why it matters / how it connects:** Multi-zone high availability. Combine with PDB to survive both failures and maintenance.

---

### PriorityClass and preemption

**In simple words:** PriorityClass marks some Pods as more important. If the cluster is full, the scheduler can evict lower-priority Pods to make room.

**How it works:**
- `PriorityClass` (`scheduling.k8s.io/v1`) has an integer `value`. Higher wins.
- Built-in: `system-cluster-critical`, `system-node-critical`.
- `preemptionPolicy: Never` gives priority in the queue without evicting others.

**Example:**
```yaml
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: business-critical
value: 100000
globalDefault: false
description: "Customer-facing services"
```
```yaml
spec:
  priorityClassName: business-critical
```

**Why it matters / how it connects:** Protects important services when capacity is tight. Different from QoS, which is about eviction under node pressure.

---

### PodDisruptionBudget (PDB)

**In simple words:** A PDB says "during planned maintenance, never take down more than X of my Pods at once". It protects availability during node drains and upgrades.

**How it works:**
- Set `minAvailable` or `maxUnavailable` (number or %).
- Applies only to **voluntary disruptions** that use the Eviction API: `kubectl drain`, cluster upgrades, Cluster Autoscaler scale-down.
- Does **not** protect against node crashes or `kubectl delete pod`.
- Too strict PDB (for example `minAvailable` = replicas) blocks drains forever.
- `unhealthyPodEvictionPolicy: AlwaysAllow` lets drains evict Pods that are not healthy anyway.

**Example:**
```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: web-pdb
spec:
  minAvailable: 2
  selector:
    matchLabels:
      app: web
```
```bash
kubectl get pdb
kubectl drain worker-1 --ignore-daemonsets --delete-emptydir-data
kubectl uncordon worker-1
```

**Why it matters / how it connects:** Needed for safe cluster upgrades. A common reason a node drain "hangs" is a PDB that allows zero disruptions.

---

## Part 8 - Storage

### Volumes (ephemeral)

**In simple words:** A volume is a folder that containers in a Pod can share. Ephemeral volumes live and die with the Pod.

**How it works:**
- `emptyDir`: empty folder created with the Pod, deleted with the Pod. Can be in memory (`medium: Memory`).
- `configMap`, `secret`, `downwardAPI`, `projected`: inject data as files.
- `hostPath`: mounts a node folder. Risky; avoid in apps (security and portability).
- Container filesystem itself is lost on container restart; `emptyDir` survives container restarts but not Pod deletion.

**Example:**
```yaml
spec:
  containers:
    - name: app
      image: busybox:1.36
      command: ["sh", "-c", "date > /cache/start.txt; sleep 3600"]
      volumeMounts:
        - name: cache
          mountPath: /cache
  volumes:
    - name: cache
      emptyDir:
        sizeLimit: 500Mi
```

**Why it matters / how it connects:** For data that must survive Pod deletion, use PersistentVolumes.

---

### PersistentVolume (PV) and PersistentVolumeClaim (PVC)

**In simple words:** A PV is a real piece of storage in the cluster (a disk). A PVC is a request for storage by an app ("I need 10Gi, read-write"). Kubernetes matches them, like a parking ticket matched to a parking spot.

**How it works:**
- **PV**: cluster-scoped; created by an admin (static) or automatically by a StorageClass (dynamic).
- **PVC**: namespaced; the Pod references the PVC, not the PV.
- Binding is one-to-one. PVC status: `Pending` -> `Bound`.
- **Access modes:** `ReadWriteOnce` (RWO, one node), `ReadOnlyMany` (ROX), `ReadWriteMany` (RWX, many nodes - needs NFS/EFS/Azure Files/CephFS), `ReadWriteOncePod` (RWOP, one Pod).
- **Reclaim policy:** `Delete` (default for dynamic) or `Retain` (keep data after PVC deletion).
- Volume expansion: edit PVC size if the StorageClass has `allowVolumeExpansion: true`.

**Example:**
```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: data
spec:
  accessModes: ["ReadWriteOnce"]
  storageClassName: standard
  resources:
    requests:
      storage: 1Gi
---
apiVersion: v1
kind: Pod
metadata:
  name: pvc-demo
spec:
  containers:
    - name: app
      image: busybox:1.36
      command: ["sh", "-c", "echo hello >> /data/log.txt; sleep 3600"]
      volumeMounts:
        - name: data
          mountPath: /data
  volumes:
    - name: data
      persistentVolumeClaim:
        claimName: data
```
```bash
kubectl get pvc,pv
```

**Why it matters / how it connects:** Stateful apps need PVCs. PVC stuck in Pending usually means no default StorageClass, wrong class name, or `WaitForFirstConsumer` waiting for a Pod.

---

### StorageClass and dynamic provisioning

**In simple words:** A StorageClass is a menu of storage types ("fast SSD", "cheap HDD"). When a PVC orders from the menu, the CSI driver creates the disk automatically.

**How it works:**
- `provisioner`: the CSI driver name (for example `ebs.csi.aws.com`, `disk.csi.azure.com`, `pd.csi.storage.gke.io`, `rancher.io/local-path`).
- `parameters`: driver-specific (disk type, IOPS).
- `volumeBindingMode: WaitForFirstConsumer` delays disk creation until a Pod is scheduled, so the disk is created in the right zone. `Immediate` creates at once.
- One StorageClass can be the default (annotation `storageclass.kubernetes.io/is-default-class: "true"`).
- **VolumeSnapshot** (`snapshot.storage.k8s.io/v1`) allows CSI snapshots for backups.

**Example:**
```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: fast
provisioner: ebs.csi.aws.com
parameters:
  type: gp3
reclaimPolicy: Delete
allowVolumeExpansion: true
volumeBindingMode: WaitForFirstConsumer
```

**Why it matters / how it connects:** Dynamic provisioning removes manual disk work. Zone-aware binding avoids Pods stuck because their disk is in another zone.

---

## Part 9 - Security

### Authentication, authorization and admission

**In simple words:** Every API request passes three gates: who are you (authentication), are you allowed (authorization), and is this request acceptable (admission).

**How it works:**
- **Authentication:** client certificates, bearer tokens, OIDC (common with managed clusters and SSO), ServiceAccount tokens. Kubernetes has no "User" object; users come from outside.
- **Authorization:** usually **RBAC**; also Node authorizer and webhooks.
- **Admission controllers:** built-in (NamespaceLifecycle, LimitRanger, ResourceQuota, PodSecurity) plus webhooks (OPA Gatekeeper, Kyverno). **ValidatingAdmissionPolicy** (CEL-based, GA in 1.30) lets you write rules without a webhook.

**Example:**
```bash
kubectl auth can-i delete pods -n shop
kubectl auth can-i list secrets --as=system:serviceaccount:shop:app -n shop
kubectl auth whoami
```

**Why it matters / how it connects:** All security controls hang on these three gates.

---

### RBAC: Role, ClusterRole, RoleBinding, ClusterRoleBinding

**In simple words:** RBAC is a list of permissions (a Role) given to someone (a subject) by a binding. Like a job description plus an employment contract.

**How it works:**
- **Role** - permissions inside one namespace. **ClusterRole** - cluster-wide or reusable across namespaces.
- **RoleBinding** - grants a Role or ClusterRole inside one namespace. **ClusterRoleBinding** - grants a ClusterRole across the whole cluster.
- Rules = `apiGroups` + `resources` + `verbs` (`get`, `list`, `watch`, `create`, `update`, `patch`, `delete`).
- Subjects: `User`, `Group`, `ServiceAccount`.
- Only allow rules exist (no deny). Default is deny.
- Built-in ClusterRoles: `cluster-admin`, `admin`, `edit`, `view`.

**Example:**
```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: pod-reader
  namespace: shop
rules:
  - apiGroups: [""]
    resources: ["pods", "pods/log"]
    verbs: ["get", "list", "watch"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: read-pods
  namespace: shop
subjects:
  - kind: User
    name: dev-user
    apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: Role
  name: pod-reader
  apiGroup: rbac.authorization.k8s.io
```
```bash
kubectl auth can-i list pods -n shop --as dev-user      # yes
kubectl auth can-i delete pods -n shop --as dev-user    # no
```

**Why it matters / how it connects:** Least privilege for humans and apps. Watch out: `get/list` on secrets, `create pods`, `escalate`, `bind` and `impersonate` are powerful.

---

### ServiceAccounts

**In simple words:** A ServiceAccount is an identity for a Pod, so the app can talk to the Kubernetes API (or a cloud API) with limited rights.

**How it works:**
- Each namespace has a `default` ServiceAccount. Pods use it unless `serviceAccountName` is set.
- Tokens are **short-lived, audience-bound projected tokens** mounted at `/var/run/secrets/kubernetes.io/serviceaccount/token` and rotated automatically. Long-lived token Secrets are no longer auto-created (since 1.24).
- Give permissions via RBAC bindings to the ServiceAccount.
- Set `automountServiceAccountToken: false` when the app does not need the API.
- Cloud identity: EKS Pod Identity / IRSA, AKS Workload Identity, GKE Workload Identity map a ServiceAccount to a cloud role (no static cloud keys).

**Example:**
```bash
kubectl create serviceaccount app -n shop
kubectl create rolebinding app-view --clusterrole=view --serviceaccount=shop:app -n shop
kubectl create token app -n shop --duration=1h
```
```yaml
spec:
  serviceAccountName: app
  automountServiceAccountToken: false
```

**Why it matters / how it connects:** Apps should never use admin credentials. ServiceAccount + RBAC + workload identity is the correct pattern.

---

### NetworkPolicy

**In simple words:** NetworkPolicy is a firewall for Pods. By default every Pod can talk to every Pod. NetworkPolicy lets you allow only the traffic you need.

**How it works:**
- Enforced by the **CNI** (Calico, Cilium, etc.). With a CNI that does not support it, policies are silently ignored.
- `podSelector` chooses the Pods the policy applies to. Once a Pod is selected for a direction (Ingress/Egress), all traffic in that direction is denied **except** what is allowed.
- Policies are additive (allow-only). There is no explicit deny rule in the core API.
- Sources/destinations: `podSelector`, `namespaceSelector`, `ipBlock`.
- If you deny all egress, remember to allow DNS (UDP/TCP 53 to CoreDNS).

**Example:**
```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-all
  namespace: shop
spec:
  podSelector: {}
  policyTypes: ["Ingress", "Egress"]
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-frontend-to-api
  namespace: shop
spec:
  podSelector:
    matchLabels:
      app: api
  policyTypes: ["Ingress"]
  ingress:
    - from:
        - podSelector:
            matchLabels:
              app: frontend
      ports:
        - protocol: TCP
          port: 8080
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-dns
  namespace: shop
spec:
  podSelector: {}
  policyTypes: ["Egress"]
  egress:
    - to:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: kube-system
          podSelector:
            matchLabels:
              k8s-app: kube-dns
      ports:
        - protocol: UDP
          port: 53
        - protocol: TCP
          port: 53
```

**Why it matters / how it connects:** Zero-trust networking and limiting blast radius. Pattern: default deny, then allow specific flows.

---

### Pod security: securityContext and Pod Security Standards

**In simple words:** securityContext sets how a container runs (user, privileges). Pod Security Standards are cluster rules that reject unsafe Pods per namespace.

**How it works:**
- **securityContext** fields: `runAsNonRoot`, `runAsUser`, `readOnlyRootFilesystem`, `allowPrivilegeEscalation: false`, `capabilities.drop: ["ALL"]`, `seccompProfile: RuntimeDefault`, `privileged`.
- **Pod Security Standards** levels: `privileged` (no limits), `baseline` (blocks known escalations like privileged, hostNetwork), `restricted` (hardened best practice).
- Enforced by the built-in **Pod Security Admission** using namespace labels with modes `enforce`, `audit`, `warn`.
- PodSecurityPolicy (PSP) was removed in 1.25. For custom rules use Kyverno, OPA Gatekeeper or ValidatingAdmissionPolicy.

**Example:**
```bash
kubectl label namespace shop \
  pod-security.kubernetes.io/enforce=restricted \
  pod-security.kubernetes.io/warn=restricted
```
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: secure-pod
  namespace: shop
spec:
  securityContext:
    runAsNonRoot: true
    runAsUser: 10001
    seccompProfile:
      type: RuntimeDefault
  containers:
    - name: app
      image: busybox:1.36
      command: ["sh", "-c", "id; sleep 3600"]
      securityContext:
        allowPrivilegeEscalation: false
        readOnlyRootFilesystem: true
        capabilities:
          drop: ["ALL"]
```

**Why it matters / how it connects:** Containers share the node kernel. Running as root with extra capabilities makes container escape much easier.

---

## Part 10 - Ecosystem

### Helm

**In simple words:** Helm is the package manager for Kubernetes, like `apt` or `npm`. A **chart** is a package of templated YAML; a **release** is one installed copy of a chart.

**How it works:**
- Chart structure: `Chart.yaml` (metadata, version), `values.yaml` (default settings), `templates/` (Go-templated manifests), optional `charts/` (dependencies).
- `helm install` renders templates with values and applies them. State of each release revision is stored as a Secret in the release namespace.
- `helm upgrade` creates a new revision; `helm rollback` returns to an older one.
- Override values with `-f my-values.yaml` or `--set key=value`.
- Charts can be stored in HTTP repositories or OCI registries.
- Helm 3 has no server component (Tiller was removed). Helm 4 was released in late 2025; core commands stay the same.

**Example:**
```bash
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo update
helm install my-redis bitnami/redis -n cache --create-namespace --set architecture=standalone
helm list -A
helm get values my-redis -n cache
helm upgrade my-redis bitnami/redis -n cache --reuse-values --set replica.replicaCount=2
helm history my-redis -n cache
helm rollback my-redis 1 -n cache
helm template ./mychart -f values-prod.yaml      # render locally, no install
helm upgrade --install web ./mychart --atomic --wait   # CI friendly
```

**Why it matters / how it connects:** Most third-party software (ingress controllers, monitoring stacks, databases) is installed with Helm. Alternatives: Kustomize (overlays, built into kubectl with `kubectl apply -k`).

---

### Custom Resource Definitions (CRDs)

**In simple words:** A CRD teaches Kubernetes a new word. After adding it, you can create objects of a new kind, like `Certificate` or `Database`, with kubectl.

**How it works:**
- A CRD (`apiextensions.k8s.io/v1`) defines group, version, kind, scope and an OpenAPI schema.
- The API server stores custom objects in etcd like built-in ones.
- A CRD alone only stores data; a **controller** must act on it.

**Example:**
```yaml
apiVersion: apiextensions.k8s.io/v1
kind: CustomResourceDefinition
metadata:
  name: backups.example.com
spec:
  group: example.com
  scope: Namespaced
  names:
    kind: Backup
    plural: backups
    singular: backup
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
                schedule:
                  type: string
                target:
                  type: string
```
```bash
kubectl get crds
kubectl explain backup.spec
```

**Why it matters / how it connects:** Gateway API, cert-manager, Prometheus Operator, Argo CD and VPA are all built on CRDs.

---

### Operators

**In simple words:** An Operator is a CRD plus a custom controller that contains human operational knowledge. It is a robot administrator for a specific app, for example a database.

**How it works:**
- You create a custom resource like `kind: PostgresCluster`.
- The operator's controller watches it and creates StatefulSets, Services, Secrets, and handles backup, failover and upgrades.
- Built with frameworks like Kubebuilder, Operator SDK, or kopf (Python).
- Examples: Prometheus Operator, cert-manager, CloudNativePG, Strimzi (Kafka), Argo CD.

**Example:**
```yaml
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: shop-tls
spec:
  secretName: shop-tls
  dnsNames:
    - shop.example.com
  issuerRef:
    name: letsencrypt
    kind: ClusterIssuer
```

**Why it matters / how it connects:** Operators extend the reconciliation idea from Part 1 to any software. They are the recommended way to run complex stateful systems on Kubernetes.

---

## Part 11 - Operations

### Managed Kubernetes (EKS, AKS, GKE) vs self-managed (kubeadm)

**In simple words:** With managed Kubernetes, the cloud provider runs the control plane for you. With self-managed, you run everything yourself, like owning a car vs. using a taxi service.

**How it works:**

| Topic | Managed (EKS / AKS / GKE) | Self-managed (kubeadm, on-prem) |
|---|---|---|
| Control plane | Run, patched, backed up by provider | You install, patch, back up |
| etcd | Hidden, managed | You back up and restore |
| Upgrades | One click/CLI, you still upgrade nodes and add-ons | Manual with `kubeadm upgrade` |
| Cost | Control plane fee (EKS/GKE standard) + nodes | Hardware + people time |
| Integrations | Native IAM, LB, storage, identity | You choose and wire everything |
| Control | Less (no control plane flags) | Full |

- Node options: managed node groups / node pools, serverless (EKS Fargate, GKE Autopilot, EKS Auto Mode, AKS Automatic/virtual nodes).
- kubeadm bootstraps clusters: `kubeadm init` on the first control plane, `kubeadm join` for others. You still pick a CNI and add-ons.
- Other options: k3s, RKE2, OpenShift, Talos.

**Example:**
```bash
# Managed examples
eksctl create cluster --name demo --region us-east-1 --nodes 2
az aks create -g rg-demo -n demo --node-count 2 --generate-ssh-keys
gcloud container clusters create-auto demo --region us-central1

# Self-managed (kubeadm)
sudo kubeadm init --pod-network-cidr=10.244.0.0/16
sudo kubeadm join <cp-endpoint>:6443 --token <token> --discovery-token-ca-cert-hash sha256:<hash>
```

**Why it matters / how it connects:** Most companies use managed Kubernetes. Knowing kubeadm still matters for certifications, on-prem work and understanding the internals.

---

### Cluster upgrades

**In simple words:** Upgrading Kubernetes means moving the control plane and then the nodes to a newer version, one minor version at a time, without breaking apps.

**How it works:**
- Kubernetes releases about 3 minor versions per year; each is supported about 14 months upstream.
- **Skip no minor versions** on the control plane: 1.30 -> 1.31 -> 1.32.
- **Version skew:** kubelet may be up to 3 minor versions older than the API server, never newer. kubectl is supported within one minor version of the API server.
- Order: read release notes and check **deprecated APIs** (tools: `kubent`, `pluto`) -> back up etcd -> upgrade control plane -> upgrade add-ons (CNI, CoreDNS, CSI) -> upgrade nodes one by one (cordon, drain, upgrade, uncordon) or replace node pools (blue/green nodes).
- PDBs and multiple replicas keep apps available during drains.

**Example (kubeadm, read-only overview):**
```bash
# Control plane node
sudo apt-get install -y kubeadm='1.31.x-*'
sudo kubeadm upgrade plan
sudo kubeadm upgrade apply v1.31.x
sudo apt-get install -y kubelet='1.31.x-*' kubectl='1.31.x-*'
sudo systemctl daemon-reload && sudo systemctl restart kubelet

# Each worker node
kubectl drain worker-1 --ignore-daemonsets --delete-emptydir-data
# on worker-1:
sudo apt-get install -y kubeadm='1.31.x-*' && sudo kubeadm upgrade node
sudo apt-get install -y kubelet='1.31.x-*' && sudo systemctl daemon-reload && sudo systemctl restart kubelet
kubectl uncordon worker-1
```

**Why it matters / how it connects:** Upgrades are routine operations. Interviewers want to hear: backup, deprecated APIs, one minor at a time, control plane first, drain nodes with PDBs, test in staging first.

---

### etcd backup and restore

**In simple words:** An etcd snapshot is a full backup of the cluster's state. If etcd is lost or corrupted, you restore the snapshot to bring the cluster definition back.

**How it works:**
- Use `etcdctl snapshot save` with the etcd certificates (see the etcd concept above).
- Verify with `etcdutl snapshot status` (newer tool; `etcdctl snapshot status` is deprecated).
- Restore with `etcdutl snapshot restore` into a **new data directory**, then point the etcd static Pod (`/etc/kubernetes/manifests/etcd.yaml`) at it.
- Snapshot stores Kubernetes objects, **not** PV data. Back up volumes separately (CSI snapshots, Velero).
- Store snapshots off the node, encrypted, and test restores regularly.
- Managed clusters: provider handles etcd; use Velero or GitOps for your app-level backup.

**Example:**
```bash
etcdutl snapshot status /backup/etcd-snap.db -w table
sudo etcdutl snapshot restore /backup/etcd-snap.db --data-dir /var/lib/etcd-restore
# Then edit /etc/kubernetes/manifests/etcd.yaml: hostPath for etcd-data -> /var/lib/etcd-restore
```

**Why it matters / how it connects:** Disaster recovery for self-managed clusters. Also a CKA exam favorite.

---

### Observability basics

**In simple words:** To run Kubernetes well you need to see what is happening: metrics, logs, events and traces.

**How it works:**
- **metrics-server:** short-term CPU/memory for `kubectl top` and HPA. Not a monitoring system.
- **Prometheus + Grafana** (often via kube-prometheus-stack Helm chart): long-term metrics, alerts. kube-state-metrics exposes object states.
- **Logs:** containers write to stdout/stderr; a DaemonSet (Fluent Bit, Vector) ships them to Loki, Elasticsearch or a cloud service.
- **Events:** short-lived (about 1 hour by default) records of what happened.
- **Traces:** OpenTelemetry.

**Example:**
```bash
kubectl top nodes
kubectl top pods -A --sort-by=memory
kubectl get events -A --sort-by=.lastTimestamp
kubectl logs deploy/web --since=10m
```

**Why it matters / how it connects:** Troubleshooting (next part) depends on these signals. See also the Monitoring and SRE module.

---

## Part 12 - Troubleshooting

### General debugging flow

**In simple words:** Debug from the outside in: look at the object, read its events, read the logs, check the network path, then check the node.

**How it works:**
1. `kubectl get` - status, restarts, age, node.
2. `kubectl describe` - **Events** at the bottom tell you most problems.
3. `kubectl logs` (and `--previous` for the crashed container).
4. `kubectl get endpointslices` / `kubectl get svc` - is traffic reaching Pods?
5. `kubectl describe node` / `kubectl get nodes` - node conditions, pressure, capacity.
6. Go deeper: `kubectl exec`, `kubectl debug`, `kubectl port-forward`, node `journalctl -u kubelet`, `crictl`.

**Example:**
```bash
kubectl get pods -o wide
kubectl describe pod <pod>
kubectl logs <pod> -c <container> --previous
kubectl get endpointslices -l kubernetes.io/service-name=<svc>
kubectl describe node <node>
kubectl debug -it <pod> --image=busybox:1.36 --target=<container>   # ephemeral debug container
kubectl debug node/<node> -it --image=busybox:1.36                   # shell on node (host fs at /host)
```

**Why it matters / how it connects:** A clear, repeatable method is what interviewers look for in scenario questions.

---

### CrashLoopBackOff

**In simple words:** The container starts, crashes, and Kubernetes keeps restarting it with a growing wait time (10s, 20s, 40s... up to 5 minutes).

**How it works (common causes):**
- App error at startup: bad config, missing env var or Secret, cannot connect to a dependency.
- Wrong `command`/`args`, or the main process exits immediately (container has nothing to keep it running).
- Failing **liveness probe** (wrong path/port, too short `initialDelaySeconds`) - look for "Liveness probe failed" in events.
- OOMKilled at startup (exit code 137).
- Permission problems (read-only filesystem, non-root user cannot bind port 80).

**Example:**
```bash
kubectl get pod <pod>                              # RESTARTS increasing
kubectl logs <pod> --previous                      # logs of the crashed run
kubectl describe pod <pod>                         # Last State, Exit Code, Reason, Events
kubectl get pod <pod> -o jsonpath='{.status.containerStatuses[0].lastState.terminated}'
```

**Why it matters / how it connects:** The exit code points to the cause: 1 = app error, 137 = killed (OOM or SIGKILL), 139 = segfault, 143 = SIGTERM, 126/127 = command not executable / not found.

---

### Pending Pods

**In simple words:** Pending means the Pod was accepted but cannot start yet - usually the scheduler cannot find a node, or a volume is not ready.

**How it works (common causes):**
- `Insufficient cpu` / `Insufficient memory`: requests too big or cluster full (scale nodes or lower requests).
- Untolerated taints, unmatched nodeSelector/affinity.
- PVC not bound (no StorageClass, wrong zone).
- ResourceQuota exceeded (then the Pod is not even created - check ReplicaSet events).
- Topology spread `DoNotSchedule` cannot be satisfied.

**Example:**
```bash
kubectl describe pod <pod> | sed -n '/Events/,$p'
# Example: 0/3 nodes are available: 1 node(s) had untolerated taint {node-role.kubernetes.io/control-plane: },
#          2 Insufficient memory.
kubectl describe nodes | grep -A8 "Allocated resources"
kubectl get pvc
kubectl describe rs <replicaset>      # quota errors appear here
```

**Why it matters / how it connects:** Ties together scheduling, requests, taints, storage and quotas.

---

### ImagePullBackOff / ErrImagePull

**In simple words:** The kubelet cannot download the container image, so it keeps retrying with a delay.

**How it works (common causes):**
- Typo in image name or tag; tag does not exist.
- Private registry without `imagePullSecrets` or wrong credentials.
- Registry rate limit (for example Docker Hub anonymous limits).
- Network/DNS/proxy issue from the node to the registry.
- Architecture mismatch (arm64 image on amd64 node - usually gives `exec format error` at run time instead).

**Example:**
```bash
kubectl describe pod <pod> | grep -A10 Events
# Failed to pull image "nginx:1.277": ... not found
kubectl create secret docker-registry regcred --docker-server=<registry> \
  --docker-username=<user> --docker-password=<password>
kubectl patch serviceaccount default -p '{"imagePullSecrets":[{"name":"regcred"}]}'
```

**Why it matters / how it connects:** Very common after CI/CD changes. Use immutable tags or digests and a pull-through cache/mirror in production.

---

### OOMKilled

**In simple words:** The container used more memory than its limit, so the Linux kernel killed it.

**How it works:**
- Shown as `Reason: OOMKilled`, `Exit Code: 137` in `lastState`.
- Causes: limit too low, memory leak, JVM/Node.js heap not aligned with container limit, big file loads.
- Different from **eviction**: eviction is the kubelet removing Pods when the **node** is under memory pressure (Pod status `Evicted`).
- Fix: find real usage (`kubectl top`, Prometheus), raise limit/request, fix leak, set runtime heap flags (for example `-XX:MaxRAMPercentage=75`).

**Example:**
```bash
kubectl describe pod <pod> | grep -A5 "Last State"
kubectl top pod <pod> --containers
kubectl get events --field-selector reason=OOMKilling -A    # node-level OOM events, if reported
```

**Why it matters / how it connects:** Connects memory limits, QoS and right-sizing (VPA).

---

### Service unreachable

**In simple words:** The app runs but you cannot reach it through the Service. Check each hop from client to Pod.

**How it works (check in order):**
1. **Endpoints:** does the Service have endpoints? Empty -> selector does not match Pod labels, or Pods are not Ready.
2. **Ports:** `targetPort` matches the port the container really listens on? App listens on `0.0.0.0`, not only `127.0.0.1`?
3. **DNS:** does the name resolve from a client Pod?
4. **Direct Pod test:** curl the Pod IP. Works? Then it is a Service/kube-proxy problem.
5. **NetworkPolicy:** a deny policy blocking traffic?
6. **External path:** Ingress rules/class, LoadBalancer status, cloud security groups, NodePort firewall.

**Example:**
```bash
kubectl get svc web -o wide
kubectl get endpointslices -l kubernetes.io/service-name=web
kubectl get pods -l app=web --show-labels
kubectl run tmp --rm -it --image=nicolaka/netshoot --restart=Never -- bash
#   nslookup web ; curl -sv http://web:80 ; curl -sv http://<pod-ip>:80
kubectl get networkpolicy -A
kubectl port-forward svc/web 8080:80
```

**Why it matters / how it connects:** Uses Services, labels, readiness, DNS, NetworkPolicy and Ingress together. A top interview scenario.

---

### Node NotReady

**In simple words:** The control plane stopped getting healthy heartbeats from a node, so it marks the node NotReady and, after a while, moves its Pods elsewhere.

**How it works (common causes):**
- kubelet stopped or crashing (bad config, expired certificates).
- Container runtime (containerd) down.
- CNI plugin not running or misconfigured ("network plugin not ready").
- Resource pressure: disk full, memory pressure, PID pressure.
- Network problem between node and API server; VM stopped.
- Pods on an unreachable node get the `unreachable:NoExecute` taint and are evicted after 300 seconds by default.

**Example:**
```bash
kubectl get nodes
kubectl describe node <node>          # Conditions: Ready, MemoryPressure, DiskPressure, PIDPressure
# On the node:
systemctl status kubelet containerd
journalctl -u kubelet -n 100 --no-pager
df -h ; free -m
sudo crictl ps -a
```

**Why it matters / how it connects:** Requires knowing node components (kubelet, runtime, CNI). In the cloud, a quick fix is often to cordon, drain and replace the node, then find the root cause.

---

## What to read next

- Practice everything in [02-Labs-and-Practice.md](02-Labs-and-Practice.md)
- Quick revision: [03-Cheat-Sheet.md](03-Cheat-Sheet.md)
- Interview practice: [04-Interview-QA.md](04-Interview-QA.md)
