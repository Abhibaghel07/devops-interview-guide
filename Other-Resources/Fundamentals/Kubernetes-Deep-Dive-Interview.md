# Kubernetes Deep Dive for Interviews

**What a "good K8s experience" interviewer checks:**
1. Do you know **what happens internally** (not just commands)?
2. Can you **debug** systematically (CrashLoop, Pending, 502, DNS, NotReady)?
3. Can you **write/read production YAML** (probes, resources, affinity, PDB, HPA)?
4. Do you know **production concerns**: scaling, security (RBAC, IRSA, NetworkPolicy), upgrades, zero-downtime deploys?
5. **EKS-specific** knowledge (VPC CNI, IRSA, node groups, upgrades, LB controller).

**Reading order if short on time:** Part 1 (your K8s pitch) → Part 3 (troubleshooting) → Part 2 Q1, Q6, Q8, Q11 → Part 5 (YAML) → Part 6 (EKS).

---

## Part 1 — Your Kubernetes pitch (say this when asked "What's your K8s experience?")

> ⚠️ Only keep lines that are true. Replace `[ ]` with real numbers.

"Kubernetes has been the core of my work for the last [4+] years.

I deploy and operate around **[N] microservices** across [dev/QA/prod] using **Helm charts** deployed through Jenkins. Day to day I handle:
- **Deployments and releases:** Helm chart design (values per environment), rolling updates, rollbacks with `helm rollback`.
- **Reliability:** setting **resource requests/limits**, **liveness/readiness/startup probes**, PodDisruptionBudgets, and HPA, so releases are zero-downtime.
- **Networking:** Services, **Ingress** routing [NGINX ingress / AWS Load Balancer Controller / HAProxy], TLS certificates.
- **Troubleshooting** in production: CrashLoopBackOff, OOMKilled, Pending pods, 502s during deploys, DNS issues. I'm on the on-call rotation.
- **Security:** RBAC per namespace/team, secrets from [Vault / Secrets Manager], IRSA for pod-level AWS access.


One example I'm proud of: [we had 502 errors on every deployment → I fixed it with proper readiness probes plus a preStop hook → zero-error deployments]."

**Why it works:** concrete scope, production responsibilities, tools, and a story. It invites the follow-up questions you've prepared for.

---

## Part 2 — Core Concepts (the "how does it work internally" questions)

### Q1. Explain Kubernetes architecture.
"**Control plane:**
- **kube-apiserver:** the front door. Every component and `kubectl` talks only to it. It handles authentication, authorization (RBAC), and **admission controllers**, then persists to etcd.
- **etcd:** a distributed key-value store holding the whole cluster state. It's the source of truth, so it must be backed up (on EKS, AWS manages it).
- **kube-scheduler:** assigns unscheduled pods to nodes. It **filters** nodes (resources, taints, affinity), then **scores** them.
- **kube-controller-manager:** runs control loops (Deployment, ReplicaSet, Node, Job, EndpointSlice controllers…) that keep **desired state = actual state**.
- **cloud-controller-manager:** integrates with the cloud (load balancers, node lifecycle).

**Worker node:**
- **kubelet:** the agent that ensures the containers for pods assigned to its node are running and healthy, and runs the probes.
- **container runtime:** containerd (Docker shim removed in 1.24).
- **kube-proxy:** programs iptables/IPVS rules so Service IPs route to pod IPs.
- **CNI plugin:** gives pods IPs and networking (AWS VPC CNI, Calico, Cilium).

On **EKS**, AWS runs the control plane across 3 AZs; we manage the worker nodes (managed node groups, Karpenter, or Fargate)."

### Q2. What happens when you run `kubectl apply -f deployment.yaml`? *(very common deep question)*
1. `kubectl` sends the object to the **API server** → **authentication** → **RBAC authorization** → **mutating admission** (e.g., inject defaults or sidecars) → **validating admission** → saved to **etcd**.
2. The **Deployment controller** sees the new Deployment and creates a **ReplicaSet**.
3. The **ReplicaSet controller** creates the **Pod** objects (no node assigned yet → `Pending`).
4. The **scheduler** picks a node (filter → score) and **binds** the pod to it.
5. The **kubelet** on that node sees the pod: **CNI** assigns an IP, **CSI** mounts volumes, the **container runtime** pulls the image and starts the containers (init containers first).
6. The kubelet runs the **startup/readiness/liveness probes**. When the pod is **Ready**, the **EndpointSlice controller** adds its IP to the Service.
7. **kube-proxy** on every node updates iptables/IPVS → traffic starts flowing to the pod.

### Q3. Pod vs ReplicaSet vs Deployment vs StatefulSet vs DaemonSet vs Job/CronJob
- **Pod:** the smallest unit; one or more containers sharing network (same IP, localhost) and volumes. Pods are ephemeral; you never run bare pods in production.
- **ReplicaSet:** keeps N identical pods running. You don't manage it directly.
- **Deployment:** manages ReplicaSets for **stateless** apps; provides rolling updates, rollback, and revision history.
- **StatefulSet:** for **stateful** apps (Kafka, DBs, ZooKeeper). Each pod gets a **stable name** (`app-0`, `app-1`), **stable DNS** through a **headless Service**, its **own PVC** (`volumeClaimTemplates`), and ordered start/stop.
- **DaemonSet:** one pod **per node**: log shippers (Fluent Bit), monitoring agents (node-exporter), CNI.
- **Job:** runs to completion (e.g., DB migration). **CronJob:** runs a Job on a schedule (backups, reports).

### Q4. Service types and how a Service works
"A Service gives a **stable virtual IP and DNS name** (`svc.namespace.svc.cluster.local`) in front of pods selected by **labels**. Behind it, the **EndpointSlices** list the IPs of the *ready* pods, and kube-proxy load-balances across them.
- **ClusterIP** (default): internal only.
- **NodePort:** opens a port (30000–32767) on every node.
- **LoadBalancer:** provisions a cloud load balancer. On EKS, the AWS Load Balancer Controller creates an **NLB**.
- **Headless** (`clusterIP: None`): no VIP; DNS returns the pod IPs directly. Used by StatefulSets.
- **ExternalName:** a DNS CNAME to an external host."

### Q5. Ingress vs LoadBalancer Service. What's an Ingress controller?
"A LoadBalancer Service gives **one load balancer per service**, which is expensive and L4 only. An **Ingress** is an **L7 routing rule** (host/path-based, TLS) so many services share **one entry point**. The Ingress resource is just config. An **Ingress controller** actually implements it: **NGINX ingress**, **AWS Load Balancer Controller** (creates an **ALB**; with `group.name` many Ingresses can share one ALB), HAProxy, Traefik. You choose via `ingressClassName`. Newer clusters can also use the **Gateway API**, the successor to Ingress with richer routing."

### Q6. Requests vs limits, and QoS classes *(very common)*
"**Requests** are what the scheduler **reserves**; a pod is placed only on a node with that much unreserved capacity. **Limits** are the **maximum** the container can use.
- Exceeds the **CPU limit** → **throttled** (slower, not killed).
- Exceeds the **memory limit** → **OOMKilled** (exit code **137**).

**QoS classes** decide eviction order under node pressure:
- **Guaranteed:** requests = limits for CPU and memory on every container → evicted last.
- **Burstable:** requests set, lower than limits.
- **BestEffort:** nothing set → **evicted first**.

In production I always set requests (HPA and the scheduler need them). I set memory limit = request for critical apps to avoid OOM surprises. Many teams avoid CPU limits on latency-sensitive services because throttling causes latency spikes. I use **LimitRange** and **ResourceQuota** per namespace so no team starves the cluster."

### Q7. Liveness vs readiness vs startup probes
- **Readiness:** "Can this pod serve traffic?" Failing → **removed from Service endpoints** (not restarted). Use it for warm-up and dependency checks.
- **Liveness:** "Is the process stuck?" Failing → **container restarted**. Keep it simple (e.g., `/healthz` of the process itself).
- **Startup:** for slow-starting apps (Java). Liveness and readiness are disabled until it succeeds, so the container isn't killed while still booting.
- **Classic mistake:** a liveness probe that checks the **database**. A DB blip then restarts every pod → full outage. Dependencies belong in readiness, if anywhere.

### Q8. How do you achieve zero-downtime deployments? *(very common)*
"Five things together:
1. **RollingUpdate strategy:** `maxUnavailable: 0`, `maxSurge: 25%` (or 1), so new pods come up before old ones go.
2. **Readiness probe:** traffic only goes to a new pod once it's actually ready.
3. **Graceful shutdown:** on termination, K8s sends **SIGTERM** and removes the pod from endpoints **at the same time**. The LB/kube-proxy may still send traffic for a few seconds. So I add a **`preStop` hook with `sleep 10–15`** and make sure the app handles SIGTERM (finishes in-flight requests) within `terminationGracePeriodSeconds` (default 30s).
4. **PodDisruptionBudget:** keeps a minimum number of pods available during node drains and upgrades.
5. **Multiple replicas spread across AZs/nodes** (`topologySpreadConstraints` / pod anti-affinity).
For risky releases: **canary or blue-green** with Argo Rollouts or weighted ingress, and `kubectl rollout undo` / `helm rollback` if errors rise."

### Q9. Scheduling controls: nodeSelector, affinity, taints/tolerations, topology spread
- **nodeSelector:** simple "only nodes with label X".
- **Node affinity:** expressive rules, **required** (hard) or **preferred** (soft), e.g., only `m5` instances, or prefer spot.
- **Pod affinity / anti-affinity:** place pods near or away from other pods, e.g., **spread replicas across nodes** so one node failure doesn't take down all of them.
- **Taints (on nodes) + tolerations (on pods):** taints **repel** pods. Only pods that tolerate the taint can land there. Used for dedicated nodes (GPU, system, prod-only). Effects: `NoSchedule`, `PreferNoSchedule`, `NoExecute` (also evicts running pods).
- **topologySpreadConstraints:** evenly spread pods across **zones** (`topology.kubernetes.io/zone`) and nodes. This is the modern way to get AZ high availability.
- **Key point:** a toleration *allows* scheduling on a tainted node but doesn't *force* it. To dedicate nodes, combine a **taint + toleration + node affinity**.

### Q10. ConfigMaps and Secrets — how do you manage secrets securely?
"A ConfigMap is non-sensitive config; a Secret is only **base64-encoded, not encrypted**. To secure it:
- **Encryption at rest** for etcd with **KMS envelope encryption** (default on newer EKS versions).
- **RBAC:** restrict `get/list` on secrets; `list` effectively reveals all of them.
- Don't store secrets in Git. Use the **External Secrets Operator** or the **Secrets Store CSI Driver** to sync from **AWS Secrets Manager / Vault**, or **Sealed Secrets** if they must be in Git.
- Mount as **files** rather than env vars where possible (env vars leak into logs and crash dumps).
- Note: changing a ConfigMap/Secret doesn't restart pods. Env vars need a rollout; mounted files update after a delay. I use a checksum annotation in Helm to trigger a rollout on config change."

### Q11. How does autoscaling work? HPA vs VPA vs Cluster Autoscaler vs Karpenter
- **HPA:** scales **pod replicas** on CPU/memory (from **metrics-server**) or custom metrics (Prometheus adapter, KEDA for queue length). Formula: `desired = ceil(current × currentMetric / target)`. **Requests must be set**, because CPU % is calculated against the request.
- **VPA:** adjusts **requests/limits** of pods (right-sizing). Don't combine with HPA on the same CPU/memory metric.
- **Cluster Autoscaler:** adds nodes when pods are **Pending due to insufficient resources** and removes underused nodes. Works on node groups/ASGs.
- **Karpenter** (EKS): provisions **right-sized nodes directly** (no fixed node groups), faster, chooses instance types and spot capacity, and consolidates nodes to cut cost.
- **Flow:** load ↑ → HPA adds pods → pods Pending → CA/Karpenter adds a node → pods scheduled.

### Q12. Persistent storage: PV, PVC, StorageClass
"A **PVC** is the pod's request ('10Gi, ReadWriteOnce'); a **PV** is the actual volume; a **StorageClass** enables **dynamic provisioning** via a CSI driver (on EKS: **EBS CSI** for block storage, **EFS CSI** for shared ReadWriteMany).
**EBS gotcha:** an EBS volume lives in **one AZ**. If the pod moves to a node in another AZ, it can't attach. Fix: StorageClass with `volumeBindingMode: WaitForFirstConsumer` (the volume is created in the AZ where the pod is scheduled). For StatefulSets, use one replica per AZ. Use **EFS** if pods in multiple AZs need shared data.
Reclaim policy: **Retain** for production data, **Delete** for scratch."

### Q13. RBAC — how do you give teams access?
"RBAC uses four objects: **Role** (namespace permissions) / **ClusterRole** (cluster-wide or reusable), bound with **RoleBinding** / **ClusterRoleBinding** to users, groups, or **ServiceAccounts**.
Pattern: one **namespace per team/app** with a RoleBinding to that team's group (edit access in dev, view-only in prod). CI/CD uses its own ServiceAccount, limited to its namespaces. I verify with `kubectl auth can-i create deployments -n payments --as=<user>`.
On **EKS**, IAM identities map to K8s groups through **EKS Access Entries** (the newer API) or the older **`aws-auth` ConfigMap**."

### Q14. NetworkPolicy — how do you isolate pods?
"By default **all pods can talk to all pods**. NetworkPolicies restrict that, but they need a CNI that enforces them (Calico, Cilium, or **VPC CNI with network policy enabled**). Pattern: a **default-deny ingress** policy per namespace, then explicit allows (e.g., only `frontend` pods can reach `backend` on 8080, only `backend` can reach the DB). Remember to allow **DNS egress to CoreDNS (UDP/TCP 53)** if you also default-deny egress, or everything breaks."

### Q15. Pod security
"- Run as **non-root**, `readOnlyRootFilesystem: true`, `allowPrivilegeEscalation: false`, drop all capabilities.
- **Pod Security Admission** (PodSecurityPolicy was removed in 1.25): label namespaces `pod-security.kubernetes.io/enforce=restricted|baseline`.
- Policy engines (**Kyverno / OPA Gatekeeper**) for rules like 'images only from our ECR', 'limits required', 'no `latest` tag'.
- Image scanning (Trivy/ECR) in CI, and minimal base images.
- **OpenShift** enforces this by default through **SCCs**. That's why images that run as root on EKS fail on OpenShift; I hit this during the migration."

---

## Part 3 — Troubleshooting (this is where K8s experience is proven)

**Say your method first:** "I start with `kubectl get` to see status, then `describe` for **events**, then `logs` (and `--previous`), then check the node, the Service/endpoints, and networking — top-down from the symptom."

```bash
kubectl get pods -n <ns> -o wide                # status, restarts, node, IP
kubectl describe pod <pod> -n <ns>              # Events at the bottom = the answer 80% of the time
kubectl logs <pod> -n <ns> [-c container] --previous   # logs of the crashed container
kubectl get events -n <ns> --sort-by=.lastTimestamp
kubectl top pods / kubectl top nodes            # needs metrics-server
kubectl exec -it <pod> -- sh                    # or: kubectl debug -it <pod> --image=busybox --target=<container>
kubectl get endpoints <svc> -n <ns>             # are pods behind the service?
kubectl rollout status|history|undo deploy/<name>
```

### T1. Pod in CrashLoopBackOff
"The container starts and keeps exiting, and K8s restarts it with increasing backoff (up to 5 minutes).
1. `kubectl describe pod`: check **Last State → Reason / Exit Code**.
2. `kubectl logs --previous` for the app's error.
3. Decode the exit code:
   - **1:** app error. Usually a **missing env var / ConfigMap / Secret**, wrong DB URL, or a failed dependency at startup.
   - **137:** **OOMKilled** (memory limit) or killed by a failing liveness probe.
   - **143:** SIGTERM (graceful stop), often the liveness probe.
   - **126/127:** command not executable / not found → wrong `command`/entrypoint.
   - **0 with restarts:** the process finished. A Deployment expects a long-running process; use a Job instead.
4. If **liveness** kills it during a slow start → add a **startupProbe** or increase `initialDelaySeconds`/`failureThreshold`.
5. Fix, then roll out; or `kubectl rollout undo` if a new release caused it."

### T2. OOMKilled
"`describe` shows `Reason: OOMKilled`, exit code 137. Either the limit is too low for real usage, or there's a memory leak.
Check usage over time (`kubectl top`, Prometheus/Container Insights).
**Java-specific:** older JVMs ignore container limits. Use `-XX:MaxRAMPercentage=75` so the heap fits inside the limit with room for non-heap memory.
Fix: raise the limit/request to the measured peak plus headroom, fix the leak, and alert on memory approaching the limit.
Also distinguish **node-level OOM / eviction** (node memory pressure) from a **container limit OOM**."

### T3. Pod stuck in Pending
"The pod isn't scheduled. `describe` → Events tell you why:
- `0/5 nodes are available: insufficient cpu/memory` → requests are too high, or the cluster is full → check the Cluster Autoscaler/Karpenter logs, max node group size, and **EC2 quota**.
- `node(s) had untolerated taint` → missing toleration.
- `didn't match node affinity/selector` → wrong labels.
- `pod has unbound immediate PersistentVolumeClaims` → PVC problem (no StorageClass, EBS CSI driver missing/no IAM permission, **AZ mismatch**).
- `Too many pods` → node pod limit. On EKS this is the **VPC CNI IP/ENI limit** (see E3).
- **ResourceQuota** exceeded in the namespace → the ReplicaSet shows the error, not the pod (`kubectl describe rs`)."

### T4. ImagePullBackOff / ErrImagePull
"`describe` shows the exact pull error:
- **Wrong image name/tag** (typo, tag not pushed).
- **Auth:** private registry without `imagePullSecrets`; on EKS, the **node IAM role lacks ECR pull permission** (`AmazonEC2ContainerRegistryReadOnly`), or a cross-account ECR repo policy is missing.
- **Network:** nodes in private subnets can't reach ECR → need a NAT, or **VPC endpoints** (`ecr.api`, `ecr.dkr`, **and S3 gateway**, since image layers come from S3).
- Docker Hub **rate limiting** → use a pull-through cache / mirror in ECR."

### T5. Service not reachable (pod works, Service doesn't)
"1. `kubectl get endpoints <svc>`: **empty?** → the Service **selector doesn't match the pod labels**, or the pods aren't **Ready** (readiness failing). This is the most common cause.
2. `port` vs **`targetPort`** mismatch (targetPort must be the container's listening port).
3. App listening on `127.0.0.1` instead of `0.0.0.0` inside the container.
4. Test from inside the cluster: `kubectl run tmp --rm -it --image=busybox -- wget -qO- http://<svc>.<ns>:<port>`.
5. **NetworkPolicy** blocking.
6. **DNS:** `nslookup <svc>.<ns>.svc.cluster.local`. If DNS fails → check **CoreDNS** pods/logs."

### T6. 502/503/504 from the Ingress / ALB
- **503:** no healthy backends → endpoints empty / readiness failing / wrong service name or port in the Ingress.
- **502:** the backend closed the connection or returned garbage. **Typical during deployments**: pods are killed while still receiving traffic → fix with a **preStop sleep + graceful SIGTERM handling** (Q8). Also keep-alive timeout mismatch (the app's idle timeout must be **longer** than the LB's).
- **504:** backend too slow → app/DB latency, or a timeout annotation that's too low.
- On EKS with the AWS LB Controller: check **target group health** in the ALB, and the **health check path** annotation (`alb.ingress.kubernetes.io/healthcheck-path`); `target-type: ip` registers pod IPs directly.

### T7. Node NotReady
"`kubectl describe node` → Conditions: `MemoryPressure`, `DiskPressure`, `PIDPressure`, `Ready=False/Unknown`.
Causes: **kubelet stopped/crashed** (`systemctl status kubelet`, `journalctl -u kubelet`), **disk full** (images/logs → image garbage collection, log rotation), container runtime down, **CNI** not ready (aws-node pod crashing), the node lost network to the API server, an expired certificate.
Mitigation: `kubectl cordon` + `kubectl drain --ignore-daemonsets --delete-emptydir-data`, then replace the node. In ASGs / managed node groups, replacing is better than repairing."

### T8. Pods Evicted
"The kubelet evicted them because of **node pressure**, usually **disk (ephemeral storage)** or memory. BestEffort/Burstable pods go first. Fix: set **ephemeral-storage requests/limits**, write logs to stdout instead of the container filesystem, clean up images, and size requests realistically. Clean up the leftover evicted pods: `kubectl delete pod --field-selector=status.phase=Failed -n <ns>`."

### T9. Pod stuck in Terminating
"Usually a **finalizer** that isn't being removed, a node that's unreachable (the kubelet can't confirm deletion), or a volume that won't detach. Check `kubectl get pod -o yaml | grep finalizers` and the node status. Last resort: `kubectl delete pod <p> --grace-period=0 --force`, used carefully, especially for StatefulSets, since it can create two pods with the same identity. Same pattern for a **namespace stuck Terminating**: find the resources with finalizers."

### T10. DNS issues inside the cluster
"Symptoms: `UnknownHost`, intermittent timeouts.
Check: CoreDNS pods healthy and scaled; `kubectl logs -n kube-system -l k8s-app=kube-dns`; test with `nslookup kubernetes.default`. Check NetworkPolicies allow port 53.
Performance: `ndots:5` causes multiple lookups for external names → use FQDNs with a trailing dot, or tune `dnsConfig`. Use **NodeLocal DNSCache** at scale. On EKS, the VPC DNS resolver also has per-ENI packet limits."

### T11. Deployment rollout stuck
"`kubectl rollout status` hangs → the new pods never become Ready (readiness probe failing, CrashLoop, image pull) and with `maxUnavailable: 0` the old pods stay up (which is good: no outage). After `progressDeadlineSeconds` the rollout is marked failed. Debug the new pods, then fix forward or `kubectl rollout undo deployment/<name>` / `helm rollback <release> <revision>`."

### T12. High latency / CPU throttling
"Pod CPU looks fine on average but latency is high → check **CPU throttling** (`container_cpu_cfs_throttled_periods_total` in Prometheus). The CPU limit is too low for bursts. Fix: raise or remove the CPU limit, raise requests, and scale horizontally with HPA."

---

## Part 4 — Helm & Deployments

### H1. What is Helm and how do you use it?
"Helm is the **package manager** for Kubernetes. A **chart** is templated manifests plus `values.yaml`; a **release** is an installed instance of a chart. Helm 3 has no Tiller; release history is stored as Secrets in the namespace.
My usage: **one chart per service** (or a shared **library chart** for common templates), and **values files per environment** (`values-dev.yaml`, `values-prod.yaml`) for replicas, resources, ingress host, and image tag.
Pipeline: `helm lint` → `helm template` / **`helm diff upgrade`** (review the changes) → **`helm upgrade --install <rel> ./chart -f values-prod.yaml --set image.tag=$GIT_SHA --atomic --wait --timeout 5m`**.
`--atomic` automatically rolls back if the release fails. Manual rollback: `helm history <rel>` → `helm rollback <rel> <rev>`."

### H2. Helm vs Kustomize? GitOps?
"Helm: templating plus packaging/versioning, good for reusable charts. Kustomize: template-free **overlays** patching base YAML, built into kubectl. Many teams use both.
**GitOps (Argo CD / Flux):** Git is the source of truth; the in-cluster controller **pulls** and syncs, detects **drift**, and rollback = git revert. More secure than CI pushing with cluster-admin credentials. [If you used Jenkins push-based deploys: 'We deploy via Jenkins + Helm today; I've looked at Argo CD for drift detection and easier rollback.']"

### H3. Rolling update vs Recreate vs Blue-Green vs Canary in K8s
- **RollingUpdate** (default; maxSurge/maxUnavailable): gradual, no extra environment.
- **Recreate:** kill all, then start new → downtime; only when two versions can't run together (e.g., schema conflict).
- **Blue-Green:** two Deployments; switch the **Service selector** (or ingress) from blue to green; instant rollback.
- **Canary:** a small % of traffic to the new version (Argo Rollouts, NGINX canary annotations, ALB weighted target groups, service mesh), with automated analysis on error rate/latency.

---

## Part 5 — Production YAML (they may ask you to write or review one)

**Explain while writing:** "Replicas spread across AZs, requests/limits, all 3 probes, graceful shutdown, non-root security context, PDB, and HPA."

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: payments-api
  namespace: payments
  labels: { app: payments-api }
spec:
  replicas: 3
  revisionHistoryLimit: 5
  strategy:
    type: RollingUpdate
    rollingUpdate: { maxSurge: 1, maxUnavailable: 0 }   # never drop below desired
  selector:
    matchLabels: { app: payments-api }
  template:
    metadata:
      labels: { app: payments-api }
    spec:
      serviceAccountName: payments-api                 # mapped to an IAM role via IRSA / Pod Identity
      terminationGracePeriodSeconds: 45
      securityContext:
        runAsNonRoot: true
        runAsUser: 10001
      topologySpreadConstraints:                       # spread across AZs
        - maxSkew: 1
          topologyKey: topology.kubernetes.io/zone
          whenUnsatisfiable: ScheduleAnyway
          labelSelector: { matchLabels: { app: payments-api } }
      containers:
        - name: app
          image: 123456789012.dkr.ecr.ap-south-1.amazonaws.com/payments-api:3f9c2ab   # immutable tag, never :latest
          ports: [{ containerPort: 8080 }]
          env:
            - name: JAVA_TOOL_OPTIONS
              value: "-XX:MaxRAMPercentage=75"
            - name: DB_PASSWORD
              valueFrom: { secretKeyRef: { name: payments-db, key: password } }
          envFrom:
            - configMapRef: { name: payments-config }
          resources:
            requests: { cpu: "250m", memory: "512Mi" }
            limits:   { memory: "512Mi" }               # memory limit = request; no CPU limit to avoid throttling
          startupProbe:
            httpGet: { path: /actuator/health, port: 8080 }
            periodSeconds: 5
            failureThreshold: 30                        # up to 150s to boot
          readinessProbe:
            httpGet: { path: /actuator/health/readiness, port: 8080 }
            periodSeconds: 5
          livenessProbe:
            httpGet: { path: /actuator/health/liveness, port: 8080 }
            periodSeconds: 10
            failureThreshold: 3
          lifecycle:
            preStop:
              exec: { command: ["sh", "-c", "sleep 15"] }   # let LB/endpoints deregister before SIGTERM
          securityContext:
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            capabilities: { drop: ["ALL"] }
          volumeMounts:
            - { name: tmp, mountPath: /tmp }
      volumes:
        - { name: tmp, emptyDir: {} }                   # writable /tmp with a read-only root filesystem
---
apiVersion: v1
kind: Service
metadata: { name: payments-api, namespace: payments }
spec:
  selector: { app: payments-api }                      # must match pod labels, or endpoints stay empty
  ports: [{ port: 80, targetPort: 8080 }]
---
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata: { name: payments-api, namespace: payments }
spec:
  minAvailable: 2                                       # node drains/upgrades keep 2 running
  selector: { matchLabels: { app: payments-api } }
---
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata: { name: payments-api, namespace: payments }
spec:
  scaleTargetRef: { apiVersion: apps/v1, kind: Deployment, name: payments-api }
  minReplicas: 3
  maxReplicas: 15
  metrics:
    - type: Resource
      resource: { name: cpu, target: { type: Utilization, averageUtilization: 70 } }
```

**Ingress on EKS (AWS Load Balancer Controller → ALB):**
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: payments-api
  namespace: payments
  annotations:
    alb.ingress.kubernetes.io/scheme: internet-facing
    alb.ingress.kubernetes.io/target-type: ip              # route straight to pod IPs
    alb.ingress.kubernetes.io/group.name: shared-public    # share one ALB across ingresses
    alb.ingress.kubernetes.io/listen-ports: '[{"HTTPS":443}]'
    alb.ingress.kubernetes.io/certificate-arn: arn:aws:acm:ap-south-1:123456789012:certificate/xxxx
    alb.ingress.kubernetes.io/healthcheck-path: /actuator/health/readiness
spec:
  ingressClassName: alb
  rules:
    - host: api.example.com
      http:
        paths:
          - path: /payments
            pathType: Prefix
            backend: { service: { name: payments-api, port: { number: 80 } } }
```

**Default-deny + allow NetworkPolicy:**
```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata: { name: default-deny-ingress, namespace: payments }
spec:
  podSelector: {}
  policyTypes: [Ingress]
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata: { name: allow-frontend-to-api, namespace: payments }
spec:
  podSelector: { matchLabels: { app: payments-api } }
  ingress:
    - from: [{ podSelector: { matchLabels: { app: frontend } } }]
      ports: [{ port: 8080, protocol: TCP }]
```

---

## Part 6 — EKS-Specific (AWS + K8s roles always ask these)

### E1. EKS architecture — what does AWS manage vs you?
"AWS manages the **control plane** (API server and etcd across 3 AZs, patched, scaled, highly available). We manage the **data plane**:
- **Managed node groups** (ASG-backed, AWS handles node updates/draining)
- **Self-managed nodes**
- **Karpenter**
- **Fargate** (serverless pods, no node management, but no DaemonSets or EBS)

We also manage the **add-ons**: VPC CNI, CoreDNS, kube-proxy, EBS CSI, AWS LB Controller, metrics-server. The cluster endpoint can be **public, private, or both**; for banking I'd use a **private endpoint**."

### E2. How do pods get AWS permissions? (IRSA vs Pod Identity)
"Never use node role permissions for apps, because then every pod on the node gets them.
- **IRSA (IAM Roles for Service Accounts):** the cluster has an **OIDC provider**; an IAM role trusts that OIDC provider for a specific `namespace:serviceaccount`; the ServiceAccount is annotated with `eks.amazonaws.com/role-arn`. The pod gets temporary credentials via a projected token.
- **EKS Pod Identity** (newer, simpler): install the Pod Identity Agent add-on and create a **pod identity association** (cluster + namespace + SA → role). No OIDC setup per cluster, and roles are easier to reuse across clusters.
Both give **least privilege per pod**."

### E3. AWS VPC CNI — how does pod networking work on EKS? IP exhaustion?
"With the VPC CNI, **every pod gets a real VPC IP** from the subnet (attached to the node through secondary IPs on ENIs). Benefits: no overlay, pods are directly routable, security groups can apply to pods.
**Gotchas:**
1. **Max pods per node** is limited by **ENIs × IPs per ENI** for the instance type (e.g., an `m5.large` supports 29 pods by default).
2. **Subnet IP exhaustion:** big clusters eat VPC IPs quickly.
Fixes: **prefix delegation** (assigns /28 prefixes per ENI slot → many more pods per node), **custom networking** with a **secondary CIDR** (e.g., `100.64.0.0/16`) just for pods, and larger subnets planned upfront."

### E4. How do you upgrade an EKS cluster?
"EKS releases a K8s version roughly every 4 months, and each version has a limited standard support window, so upgrades are routine.
1. **Read the release notes**; find **deprecated/removed APIs** in manifests and Helm charts (`kubent` / `pluto`, EKS **upgrade insights**).
2. Upgrade in **lower environments first**.
3. **Control plane**: one minor version at a time (1.29 → 1.30). No skipping.
4. **Add-ons**: VPC CNI, CoreDNS, kube-proxy, EBS CSI to compatible versions.
5. **Data plane**: managed node groups rolling update, or **blue-green node groups** (create new → cordon/drain old → delete). **PDBs** keep apps available during drains.
6. Validate: smoke tests, monitoring.
Everything is in Terraform (`cluster_version` variable), so it's reviewed and repeatable."

### E5. How do EKS logs and monitoring work?
"- **Control plane logs** (api, audit, authenticator, scheduler, controllerManager) → enable to **CloudWatch Logs**. Audit logs show who did what.
- **Container logs**: Fluent Bit DaemonSet → CloudWatch Logs / OpenSearch / ELK.
- **Metrics**: **CloudWatch Container Insights**, or **Prometheus + Grafana** (kube-prometheus-stack / Amazon Managed Prometheus). Key alerts: pod restarts, OOMKilled, Pending pods, node NotReady, CPU throttling, HPA at max, 5xx rate, p95 latency, PVC usage."

### E6. How do users/CI authenticate to EKS?
"`aws eks update-kubeconfig` → kubectl gets a token from IAM (`aws eks get-token`). The IAM principal maps to K8s RBAC via **EKS Access Entries** (newer: managed through the EKS API, with access policies such as `AmazonEKSClusterAdminPolicy` or namespace-scoped `AmazonEKSEditPolicy`) or the legacy **`aws-auth` ConfigMap** (fragile: a bad edit can lock everyone out). Jenkins assumes a role that maps to a **namespace-scoped** group, not cluster-admin."

---

## Part 7 — Design Question: "Design a production-ready EKS platform"

"**Clarify first:** how many services, traffic, compliance (banking?), multi-region needs.

1. **Network:** VPC across **3 AZs**, private subnets for nodes (large CIDR or secondary CIDR for pods), public subnets only for the ALB/NAT, VPC endpoints (ECR, S3, STS, CloudWatch), private API endpoint.
2. **Cluster:** EKS via **Terraform**; managed node groups for system add-ons, **Karpenter** for workloads (on-demand for critical, spot for stateless/batch); taints to separate system and app nodes.
3. **Add-ons:** VPC CNI (prefix delegation, network policy), CoreDNS, EBS CSI, **AWS LB Controller**, metrics-server, ExternalDNS, cert-manager, External Secrets.
4. **Security:** Access Entries + RBAC per namespace, **IRSA/Pod Identity**, Pod Security Admission `restricted`, NetworkPolicies default-deny, KMS secret encryption, image scanning + Kyverno (only signed images from our ECR), audit logs enabled.
5. **Deployments:** Helm charts + **Argo CD (GitOps)** or Jenkins; rolling/canary; PDBs, probes, topology spread, HPA.
6. **Observability:** Prometheus/Grafana or Container Insights, Fluent Bit → CloudWatch/OpenSearch, alerts → PagerDuty; SLO dashboards.
7. **Resilience/DR:** multi-AZ by default; **Velero** for backups of cluster resources and volumes; everything reproducible from Terraform + Git so a cluster can be rebuilt in another region.
8. **Cost:** Karpenter consolidation, spot, right-sized requests (VPA recommendations), Kubecost.
9. **Operations:** quarterly upgrade cadence, runbooks, on-call."

---

## Part 8 — Your K8s STAR stories (prepare 2 that are TRUE)

> Interviewers testing "real experience" will ask **"Tell me about a difficult K8s issue you fixed."** Pick from these patterns and fill in your real details.

**Story A — 502s during every deployment (very relatable):**
"**S:** Every time we deployed [service] on [EKS/on-prem K8s], users saw a burst of 502 errors for about 10–20 seconds. **T:** I had to make deployments zero-downtime. **A:** I found that pods were being sent SIGTERM while the load balancer/ingress was still routing traffic to them, and the readiness probe pointed at a path that returned 200 even before the app was ready. I added a proper readiness endpoint, a **preStop `sleep 15`**, increased `terminationGracePeriodSeconds`, set `maxUnavailable: 0`, and added a PDB. **R:** 502s during deployments went to **zero**, and we applied the same settings to all services through our **shared Helm chart**."

**Story B — Java pods OOMKilled after containerisation:**
"**S:** During the migration, a Java service kept restarting in CrashLoopBackOff on EKS. **T:** Find out why before the cutover. **A:** `describe` showed **OOMKilled, exit 137**. The JVM heap was sized for the old VM, not the container's 1Gi limit. I set `-XX:MaxRAMPercentage=75`, measured real usage with `kubectl top` and Prometheus, and set request = limit = the measured peak plus headroom. **R:** No more restarts; we added memory alerts at 85% of the limit and made the JVM flag a standard in the base image."

**Story C — Pods Pending / IP exhaustion on EKS:**
"**S:** During a peak scale-out, new pods stayed Pending. **T:** Restore scaling quickly. **A:** Events showed nodes couldn't get pod IPs, because the **subnets had run out of IPs** with the VPC CNI. Short term, I added nodes in subnets with free IPs; long term, we enabled **prefix delegation** and added a **secondary CIDR** for pods. **R:** Scaling worked again, and we added an alarm on available subnet IPs."

---

## Part 9 — Rapid-fire (one-line answers)

| Question | Answer |
|---|---|
| What is a namespace? | Logical isolation for names, RBAC, quotas, and network policies; not a security boundary on its own. |
| Init container? | Runs to completion **before** app containers (wait for a DB, run a migration, fetch config). |
| Sidecar? | A helper container in the same pod (log shipper, proxy, Vault agent); shares network and volumes. |
| Labels vs annotations? | Labels are for **selection** (services, selectors); annotations hold **metadata** for tools (ALB config, checksums). |
| What is etcd? | Consistent key-value store (Raft) holding all cluster state; back it up. |
| kube-proxy modes? | iptables (default), IPVS (better at very large service counts); some CNIs (Cilium) replace it with eBPF. |
| What does `kubectl drain` do? | Cordons the node and evicts pods, respecting PDBs; used before maintenance/upgrades. |
| Cordon vs drain? | Cordon = no new pods; drain = cordon + evict existing pods. |
| Static pod? | Managed directly by the kubelet from a manifest file (control-plane pods in kubeadm clusters). |
| CRD / Operator? | A CRD adds a new resource type; an operator is a controller that manages that resource (e.g., Prometheus Operator, cert-manager). |
| Headless service use? | StatefulSets: direct pod DNS like `kafka-0.kafka.ns.svc.cluster.local`. |
| `kubectl apply` vs `create`? | `apply` is declarative (create or update, tracks last-applied config); `create` fails if the object already exists. |
| Default deployment strategy values? | RollingUpdate with maxSurge 25%, maxUnavailable 25%. |
| How to roll back? | `kubectl rollout undo deploy/x [--to-revision=N]` or `helm rollback rel N`. |
| How to restart all pods? | `kubectl rollout restart deploy/x` (a rolling restart, no downtime). |
| Can pods in different namespaces talk? | Yes by default, via `svc.namespace`; restrict with NetworkPolicy. |
| What is a ServiceAccount? | An identity for pods to call the K8s API (and AWS via IRSA). |
| Why not use `:latest`? | Not reproducible, rollback is unclear, and the cache may serve an old image; use immutable tags or digests. |
| Taint effects? | NoSchedule, PreferNoSchedule, NoExecute. |
| K8s on-prem vs EKS difference? | On-prem: you run the control plane, etcd backups, upgrades, LB (MetalLB/HAProxy), storage. EKS: AWS runs the control plane; you get AWS-native integrations (IAM, ALB, EBS). |
| OpenShift vs K8s? | OpenShift = K8s + Routes, built-in registry/CI, stricter security by default (SCCs, non-root), `oc` CLI, opinionated enterprise platform. |

---

## Part 10 — If you get stuck
- Think aloud from **first principles**: "The scheduler places pods based on requests, so if it's Pending, I'd look at…"
- Always fall back to the **debug method**: `get → describe (events) → logs --previous → endpoints → node`.
- Honest bridge: *"I haven't run Karpenter in production; we used Cluster Autoscaler with managed node groups. My understanding is Karpenter provisions nodes directly based on pending pods, which is faster and more cost-efficient…"*. This shows depth without faking it.
- Mention **production concerns** unprompted: PDBs, probes, requests, multi-AZ spread, RBAC, monitoring. This is what separates "used K8s" from "ran K8s in production".

**You've got this. 🚀**

