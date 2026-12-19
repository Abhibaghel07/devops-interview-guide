# Kubernetes - Interview Questions and Answers

How to use this file:

- Questions go from **easy** to **hard**. The last section is **troubleshooting scenarios**.
- Cover the answer, say your own answer out loud, then compare.
- "Answer (say this)" is written in first person so you can practice speaking it. Do not memorize word for word; keep the structure.

Back to [README.md](README.md). Quick revision: [03-Cheat-Sheet.md](03-Cheat-Sheet.md).

---

## Part A - Basics

### Q1. What is Kubernetes and why do we need it?

**Answer (say this):** Kubernetes is an open-source container orchestration platform. Docker lets me run a container on one machine, but in production I have many containers on many machines, and I need them restarted when they fail, scaled with load, updated without downtime and connected to each other. Kubernetes does all of this. I describe the desired state in YAML, for example "three replicas of version two", and controllers keep comparing the actual state with that desired state and fix any difference. That reconciliation loop gives me self-healing, scaling, service discovery, load balancing, rolling updates and a standard API that works the same on any cloud or on-premises.

**Key points:**
- Declarative desired state + reconciliation loops
- Self-healing, scaling, rollouts, service discovery, config/secrets
- Portable API across clouds: `kubectl apply -f app.yaml`

**Follow-up:** When would you not use Kubernetes? For a small app with one or two services, a PaaS or a simple container service is cheaper and easier; Kubernetes adds operational complexity that must be justified by scale or platform needs.

---

### Q2. What is a Pod and how is it different from a container?

**Answer (say this):** A Pod is the smallest deployable unit in Kubernetes. It wraps one or more containers that always run together on the same node. Containers in a Pod share the same network namespace, so they share one IP and can talk over localhost, and they can share volumes. Usually I run one main container per Pod, plus optional sidecars like a log shipper or a proxy, and init containers that run before the main one. Pods are ephemeral: if a Pod dies it is not repaired, a controller creates a new one with a new IP. That is why I almost never create bare Pods; I use Deployments or other controllers.

**Key points:**
- Shared network (one IP, localhost) and shared volumes
- Init containers and sidecars
- `kubectl get pod <pod> -o wide`, `kubectl exec -it <pod> -c <container> -- sh`

**Follow-up:** Why not put the app and the database in one Pod? They would scale together and be scheduled together, which is wrong; they have different lifecycles and scaling needs, so they belong in separate workloads.

---

### Q3. What are the control plane components?

**Answer (say this):** The control plane has four main parts. The kube-apiserver is the front door: every request goes through it, and it handles authentication, authorization, admission and validation. etcd is the key-value database that stores all cluster state, and only the API server talks to it. The kube-scheduler picks a node for each new Pod based on requests, taints, affinity and other rules. The kube-controller-manager runs many controllers, like the Deployment, ReplicaSet, Node and Job controllers, that reconcile desired and actual state. In cloud clusters there is also a cloud-controller-manager for load balancers and node lifecycle.

**Key points:**
- API server (stateless, scalable), etcd (Raft, quorum), scheduler (filter + score), controller manager
- `kubectl get pods -n kube-system`
- `kubectl get --raw /readyz?verbose`

**Follow-up:** What happens to running apps if the control plane goes down? Running Pods keep running because kubelets already have their instructions, but nothing new can be scheduled, scaled or healed until it is back.

---

### Q4. What runs on a worker node?

**Answer (say this):** Every worker node runs three things. The kubelet is the node agent: it watches the API server for Pods assigned to its node, asks the container runtime to start them, runs probes and reports status. The container runtime, usually containerd or CRI-O, pulls images and runs containers through the Container Runtime Interface. kube-proxy programs iptables, IPVS or nftables rules so that traffic to a Service IP is forwarded to a healthy Pod. On top of that, a CNI plugin gives Pods their IPs, and CSI drivers handle storage mounts. Some CNIs, like Cilium, can replace kube-proxy with eBPF.

**Key points:**
- kubelet (systemd service, not a Pod), runtime via CRI, kube-proxy
- CNI for networking, CSI for storage
- Node checks: `systemctl status kubelet`, `crictl ps`

**Follow-up:** Is the kubelet a Pod? No, it runs as a system service on the host. It can itself run static Pods from `/etc/kubernetes/manifests`, which is how kubeadm runs the control plane.

---

### Q5. What is the difference between a Pod, a ReplicaSet and a Deployment?

**Answer (say this):** A Pod runs containers. A ReplicaSet makes sure a fixed number of identical Pods is always running, using a label selector and a Pod template. A Deployment manages ReplicaSets and adds release features: rolling updates, rollback, pause and resume, and revision history. When I change the Pod template in a Deployment, for example the image, it creates a new ReplicaSet and gradually scales it up while scaling the old one down. Old ReplicaSets are kept at zero replicas, which is what makes rollback fast. In practice I always create Deployments and almost never touch ReplicaSets directly.

**Key points:**
- Deployment -> ReplicaSet -> Pods (ownerReferences)
- New ReplicaSet per template change; `revisionHistoryLimit` default 10
- `kubectl get deploy,rs,pods -l app=web`

**Follow-up:** Does scaling a Deployment create a new revision? No, only changes to `spec.template` create a new ReplicaSet; scaling just changes the replica count.

---

### Q6. What is a Service and what types exist?

**Answer (say this):** Pods are temporary and their IPs change, so a Service gives a group of Pods a stable virtual IP and DNS name and load-balances across them. It selects Pods by labels, and only ready Pods become endpoints. ClusterIP is the default and is reachable only inside the cluster. NodePort opens a port between 30000 and 32767 on every node. LoadBalancer asks the cloud provider for an external load balancer. A headless Service, with clusterIP None, has no virtual IP and DNS returns the Pod IPs directly, which StatefulSets use. ExternalName is just a DNS CNAME to an outside name.

**Key points:**
- Selector -> EndpointSlices -> kube-proxy rules
- `port` vs `targetPort` vs `nodePort`
- `kubectl expose deploy web --port=80 --target-port=8080`, `kubectl get endpointslices -l kubernetes.io/service-name=web`

**Follow-up:** How does a NodePort relate to LoadBalancer? A LoadBalancer Service builds on NodePort, which builds on ClusterIP; the cloud LB sends traffic to node ports, which forward to Pods.

---

### Q7. What is the difference between a ConfigMap and a Secret?

**Answer (say this):** Both store configuration outside the image so the same image can run in every environment. A ConfigMap is for non-sensitive data like log levels, URLs or config files. A Secret is for sensitive data like passwords, tokens and TLS keys. I can inject both as environment variables or mount them as files. The important detail is that Secrets are only base64-encoded by default, not encrypted, so I protect them with RBAC, enable encryption at rest in etcd, and often use an external manager like Vault or a cloud secret store through the External Secrets Operator or the Secrets Store CSI driver.

**Key points:**
- Both max about 1 MiB; env vars do not update live, mounted files do
- Secret types: Opaque, tls, dockerconfigjson
- `kubectl create secret generic db --from-literal=password=x`, `kubectl rollout restart deploy/web` after changes

**Follow-up:** Why does my app not see the new ConfigMap value? Environment variables are read only at container start, so I restart the Deployment; mounted files update after a short delay unless mounted with subPath.

---

### Q8. What is the difference between labels and annotations?

**Answer (say this):** Both are key-value metadata, but they have different jobs. Labels are for identifying and selecting objects. Services, ReplicaSets, NetworkPolicies, affinity rules and kubectl queries all use label selectors, so labels must be short and meaningful, like app=web or env=prod. Annotations are for extra information that is not used for selection, such as build info, a change cause, or tool configuration like Ingress controller settings or Prometheus scrape hints. Annotation values can be long. A simple rule: if something needs to find the object, use a label; if something needs to read extra info about it, use an annotation.

**Key points:**
- Selectors work only on labels
- Recommended labels: `app.kubernetes.io/name`, `app.kubernetes.io/version`
- `kubectl get pods -l 'env in (dev,qa)'`, `kubectl annotate deploy web kubernetes.io/change-cause="v2"`

**Follow-up:** Can you change a Deployment's selector? No, `spec.selector` is immutable in `apps/v1`; you must create a new Deployment.

---

### Q9. What are namespaces and when do you use them?

**Answer (say this):** Namespaces divide one cluster into virtual sections. Object names must be unique only inside a namespace, and many policies are applied per namespace: RBAC, ResourceQuota, LimitRange, NetworkPolicy and Pod Security labels. I typically use namespaces per team, per application or per environment in non-production clusters. They are a soft boundary: by default Pods in different namespaces can still talk to each other, so for real isolation I add NetworkPolicies, and for strong isolation between untrusted tenants I prefer separate clusters. Some resources are cluster-scoped, like Nodes, PersistentVolumes, StorageClasses and ClusterRoles.

**Key points:**
- Built-in: `default`, `kube-system`, `kube-public`, `kube-node-lease`
- Cross-namespace DNS: `svc.ns.svc.cluster.local`
- `kubectl api-resources --namespaced=false`, `kubectl get pods -A`

**Follow-up:** Should prod and dev share a cluster with separate namespaces? It is possible, but most teams separate prod into its own cluster to reduce blast radius and allow safe upgrades testing.

---

### Q10. What is the difference between kubectl apply and kubectl create?

**Answer (say this):** kubectl create is imperative: it creates an object and fails if it already exists. kubectl apply is declarative: it creates the object if missing, or updates it to match the file, and it keeps track of what I applied so it can also remove fields I deleted from the file. Client-side apply stores the last applied config in an annotation; server-side apply, with --server-side, tracks field ownership on the server and handles conflicts between tools better. For Git-based workflows and CI/CD I always use apply, often with kubectl diff first. I use create with --dry-run=client -o yaml to quickly generate YAML.

**Key points:**
- `kubectl apply -f dir/`, `kubectl diff -f dir/`
- `kubectl apply --server-side --field-manager=ci`
- `kubectl create deploy web --image=nginx:1.27 --dry-run=client -o yaml`

**Follow-up:** What is the difference between replace and apply? replace overwrites the whole object with the file and fails if it does not exist; apply merges changes.

---

### Q11. What is etcd and why is it important?

**Answer (say this):** etcd is a distributed, strongly consistent key-value store that holds the entire cluster state: every Deployment, Pod, Secret and ConfigMap. It uses the Raft consensus algorithm and needs a majority, a quorum, to accept writes, so I run an odd number of members, three or five. Three members tolerate one failure, five tolerate two. Only the API server talks to etcd. If etcd is lost without a backup, the cluster definition is gone, so on self-managed clusters I take regular snapshots, store them off the node, encrypt them, and test restores. Managed services handle etcd for me.

**Key points:**
- Raft, quorum = (n/2)+1
- `etcdctl snapshot save`, `etcdutl snapshot restore`
- Sensitive: contains Secrets; enable encryption at rest

**Follow-up:** Why not run 4 etcd members? Four still tolerates only one failure, like three, but adds more write overhead, so even numbers give no benefit.

---

### Q12. What does kube-proxy do?

**Answer (say this):** kube-proxy runs on every node and makes Service virtual IPs work. It watches Services and EndpointSlices through the API server and programs rules in the kernel, using iptables, IPVS or the newer nftables mode. When a Pod sends a packet to a ClusterIP, those rules rewrite the destination to one of the ready Pod IPs. kube-proxy is not in the data path as a process; the kernel forwards the traffic. In clusters with Cilium, kube-proxy is often replaced by eBPF programs that do the same job more efficiently.

**Key points:**
- Modes: iptables (default), ipvs, nftables
- No endpoints = nothing to forward to
- `kubectl -n kube-system get ds kube-proxy`, `iptables -t nat -L KUBE-SERVICES`

**Follow-up:** Why might you choose IPVS or nftables over iptables? With thousands of Services, iptables rule lists become long and slow to update, while IPVS and nftables scale better.

---

### Q13. What is a DaemonSet and when do you use it?

**Answer (say this):** A DaemonSet ensures that one copy of a Pod runs on every node, or on a selected group of nodes. When a new node joins, the DaemonSet automatically adds the Pod there; when a node is removed, its Pod goes away. I use DaemonSets for node-level agents: log collectors like Fluent Bit, monitoring agents like node-exporter, CNI plugins, kube-proxy and storage drivers. If the agent must also run on control plane or tainted nodes, I add tolerations. I can limit it to some nodes with a nodeSelector or node affinity.

**Key points:**
- One Pod per matching node; supports RollingUpdate and OnDelete
- Tolerations for control plane taint
- `kubectl get ds -A`, `kubectl rollout status ds/<name> -n <ns>`

**Follow-up:** How is a DaemonSet different from a Deployment with anti-affinity? A DaemonSet automatically follows node count and placement; a Deployment needs a manual replica count and may leave nodes without a copy.

---

### Q14. What are Jobs and CronJobs?

**Answer (say this):** A Job runs one or more Pods until a task completes successfully, then stops. It is used for batch work like database migrations or data processing. I can set completions, parallelism, a backoffLimit for retries and an activeDeadlineSeconds timeout, and ttlSecondsAfterFinished to clean up. The Pod restartPolicy must be OnFailure or Never. A CronJob creates Jobs on a cron schedule, for example nightly backups. Important settings are concurrencyPolicy, where Forbid stops overlapping runs, the timeZone field, history limits and startingDeadlineSeconds for missed runs.

**Key points:**
- `batch/v1` for both
- `kubectl create job manual --from=cronjob/backup`
- `kubectl logs job/<name>`, `kubectl get jobs -w`

**Follow-up:** What happens if a CronJob controller misses many schedules? If more than 100 schedules are missed and no startingDeadlineSeconds is set, the CronJob stops scheduling and logs an error, so setting a starting deadline is good practice.

---

## Part B - Intermediate

### Q15. Walk me through what happens when you run kubectl apply for a Deployment.

**Answer (say this):** First kubectl reads my kubeconfig and sends the manifest to the API server over HTTPS. The API server authenticates me, authorizes the request with RBAC, runs mutating admission to add defaults, validates the schema, runs validating admission like Pod Security, and stores the Deployment in etcd. The Deployment controller sees the new object and creates a ReplicaSet. The ReplicaSet controller creates the Pod objects. The scheduler sees Pods without a node, filters and scores nodes, and binds each Pod. The kubelet on that node sees its Pod, calls the runtime through CRI to pull the image and start containers, CNI to assign an IP and CSI to mount volumes. When readiness passes, the Pod is added to Service endpoints and kube-proxy updates rules.

**Key points:**
- authn -> authz -> admission -> validation -> etcd
- Deployment controller -> ReplicaSet controller -> scheduler -> kubelet -> CRI/CNI/CSI
- `kubectl get events --sort-by=.lastTimestamp`

**Follow-up:** Which component actually starts the container? The kubelet asks the container runtime (containerd or CRI-O) through CRI; the runtime uses runc to create the container.

---

### Q16. When would you use a StatefulSet instead of a Deployment?

**Answer (say this):** I use a StatefulSet when each replica needs its own identity and its own storage, like databases, Kafka or ZooKeeper. A StatefulSet gives Pods stable names with ordinals, like db-0 and db-1, stable DNS names through a headless Service, and a dedicated PersistentVolumeClaim per Pod from volumeClaimTemplates. If db-1 is rescheduled, it comes back with the same name and the same volume. It also creates and deletes Pods in order by default. A Deployment treats Pods as interchangeable and all replicas share the same template, which is right for stateless web services and APIs.

**Key points:**
- Stable name, stable DNS, per-Pod PVC, ordered rollout
- Needs a headless Service (`serviceName`)
- PVCs are kept after the StatefulSet is deleted by default

**Follow-up:** Does a StatefulSet make a database highly available by itself? No, it only provides identity and storage; replication and failover must come from the database itself or an Operator.

---

### Q17. What is a headless Service and why would you use one?

**Answer (say this):** A headless Service is a Service with clusterIP set to None. Kubernetes does not allocate a virtual IP and kube-proxy does not load-balance it. Instead, a DNS lookup returns the IPs of all ready Pods directly. Combined with a StatefulSet, each Pod also gets its own DNS record, like db-0.db.namespace.svc.cluster.local. I use it when clients need to reach specific Pods, for example database replicas that must find the primary, or clustered systems like Cassandra and Elasticsearch that do their own peer discovery, or when the client does its own load balancing, like some gRPC clients.

**Key points:**
- `clusterIP: None`, DNS A records per Pod
- Required by StatefulSet `serviceName`
- `kubectl run t --rm -it --image=busybox:1.36 --restart=Never -- nslookup db`

**Follow-up:** Does a headless Service work without a selector? Yes, but then you manage the EndpointSlices yourself, which is used to point at external IPs.

---

### Q18. What is the difference between Ingress, a LoadBalancer Service and Gateway API?

**Answer (say this):** A LoadBalancer Service exposes one Service at layer 4, usually with one cloud load balancer per Service, which gets expensive. Ingress is a layer 7 HTTP and HTTPS router: one entry point, often one load balancer, routes by host name and path to many Services and terminates TLS. It needs an Ingress controller to work, and advanced features depend on vendor-specific annotations. Gateway API is the newer, GA successor to Ingress. It splits roles: the platform team owns GatewayClass and Gateway, app teams own HTTPRoutes. It supports header matching, traffic weights for canaries, and TCP, TLS and gRPC routes in a portable way.

**Key points:**
- Ingress API is frozen; new features go to Gateway API (`gateway.networking.k8s.io/v1`)
- Ingress needs a controller and `ingressClassName`
- `kubectl get ingress,ingressclass`, `kubectl get gateway,httproute -A`

**Follow-up:** Why might an Ingress return 404 for every request? Often the `ingressClassName` does not match any running controller, or the Host header does not match the rule host.

---

### Q19. Explain resource requests and limits.

**Answer (say this):** A request is the amount of CPU and memory a container is guaranteed, and the scheduler uses requests to decide which node has room. A limit is the maximum the container may use. CPU is compressible, so going over the CPU limit only causes throttling. Memory is not compressible, so going over the memory limit makes the kernel kill the container with OOMKilled, exit code 137. Requests also drive HPA percentages and QoS classes. In practice I set requests based on real usage, I usually set memory limits, and I am careful with CPU limits because they can cause throttling and latency even when the node has spare CPU.

**Key points:**
- CPU in cores/millicores (`500m`), memory in `Mi`/`Gi`
- Scheduling uses requests, not usage
- `kubectl top pod --containers`, `kubectl describe node <n> | grep -A8 Allocated`

**Follow-up:** What happens if I set only a limit? Kubernetes sets the request equal to the limit automatically.

---

### Q20. What are QoS classes?

**Answer (say this):** Kubernetes assigns each Pod a Quality of Service class based on its requests and limits, and uses it to decide eviction order when a node runs out of memory or disk. Guaranteed means every container has CPU and memory requests equal to limits; these Pods are evicted last. Burstable means at least one request or limit is set but it is not Guaranteed. BestEffort means no requests or limits at all; these are evicted first. For critical workloads like databases I use Guaranteed. I also use LimitRange defaults so that no Pod ends up BestEffort by accident.

**Key points:**
- Guaranteed > Burstable > BestEffort (eviction protection)
- `kubectl get pod p -o jsonpath='{.status.qosClass}'`
- QoS is different from PriorityClass (scheduling preemption)

**Follow-up:** Is OOMKilled the same as eviction? No, OOMKilled is the kernel killing one container that exceeded its own limit; eviction is the kubelet removing whole Pods because the node is under pressure.

---

### Q21. What is the difference between liveness, readiness and startup probes?

**Answer (say this):** All three are health checks run by the kubelet, but they cause different actions. A readiness probe answers "can this Pod receive traffic now?" If it fails, the Pod is removed from Service endpoints but is not restarted. A liveness probe answers "is this container stuck?" If it fails, the kubelet restarts the container. A startup probe protects slow-starting apps: until it succeeds, liveness and readiness are not run, so the app is not killed while booting. I keep liveness simple and local, never checking a database, because if the database goes down I do not want every Pod restarting at once.

**Key points:**
- Methods: httpGet, tcpSocket, exec, grpc
- Defaults: period 10s, timeout 1s, failureThreshold 3
- `kubectl describe pod <p> | grep -i probe`

**Follow-up:** Should readiness check dependencies? It can check critical dependencies carefully, but if all Pods become unready together the Service has zero endpoints, so many teams keep readiness focused on the Pod's own ability to serve.

---

### Q22. How do rolling updates and rollbacks work in a Deployment?

**Answer (say this):** When I change the Pod template, the Deployment creates a new ReplicaSet and shifts Pods gradually. maxSurge controls how many extra Pods can exist above the desired count, and maxUnavailable controls how many can be missing; both default to 25 percent. The rollout only continues as new Pods become ready, so a good readiness probe is essential. If the rollout makes no progress within progressDeadlineSeconds, it is marked failed, but it does not roll back automatically. To roll back I run kubectl rollout undo, which scales the previous ReplicaSet back up. In GitOps setups I roll back by reverting the commit instead.

**Key points:**
- `kubectl set image deploy/web app=app:2.0`, `kubectl rollout status deploy/web`
- `kubectl rollout history deploy/web`, `kubectl rollout undo deploy/web --to-revision=3`
- `Recreate` strategy = downtime but no version mixing

**Follow-up:** How do you make a rollback show a meaningful reason in history? Set the `kubernetes.io/change-cause` annotation on the Deployment for each release.

---

### Q23. How does the Horizontal Pod Autoscaler work?

**Answer (say this):** The HPA is a controller that changes the replica count of a Deployment or StatefulSet based on metrics. Every fifteen seconds by default it reads metrics, usually CPU or memory from metrics-server, or custom metrics through an adapter like Prometheus Adapter or KEDA. It computes desired replicas as current replicas times current metric divided by target metric, rounded up, within min and max. CPU utilization is a percentage of the request, so Pods must have requests. Scale-down is slowed by a five-minute stabilization window by default, and I can tune scale-up and scale-down speed with the behavior field.

**Key points:**
- `autoscaling/v2`, needs metrics-server
- `kubectl autoscale deploy web --cpu-percent=60 --min=2 --max=10`
- `kubectl describe hpa web` shows conditions and events

**Follow-up:** What if I also set replicas in my Git manifest? Each apply resets the replica count and fights the HPA, so I remove `replicas` from the manifest when HPA manages it.

---

### Q24. What is the difference between HPA, VPA and Cluster Autoscaler?

**Answer (say this):** They scale different things. HPA scales horizontally: it changes the number of Pod replicas based on load. VPA scales vertically: it recommends or applies new CPU and memory requests for each Pod, which usually means recreating Pods, although newer versions can resize in place. Cluster Autoscaler scales the infrastructure: it adds nodes when Pods are Pending because no node has enough requested capacity, and removes nodes that are underused. Karpenter is a popular alternative on AWS. Together, HPA adds Pods under load, and Cluster Autoscaler or Karpenter adds nodes for those Pods. I avoid using HPA and VPA on the same CPU or memory metric.

**Key points:**
- HPA = more Pods, VPA = bigger Pods, CA = more nodes
- CA triggers on Pending Pods, not on CPU usage
- VPA `updateMode: "Off"` for safe recommendations

**Follow-up:** Why might Cluster Autoscaler not remove an empty-looking node? Pods with local storage, PDBs that block eviction, kube-system Pods without PDBs, or the `safe-to-evict: "false"` annotation can block scale-down.

---

### Q25. What is the difference between taints and tolerations and node affinity?

**Answer (say this):** They work in opposite directions. A taint is set on a node and repels Pods; only Pods with a matching toleration can be scheduled there. A toleration does not attract a Pod to that node, it only allows it. Node affinity is set on the Pod and attracts it to nodes with certain labels, as a hard or soft rule. To dedicate nodes to a workload, for example GPU nodes, I use both: a taint on the GPU nodes so other Pods stay away, and a toleration plus node affinity on the GPU Pods so they go only there. Taint effects are NoSchedule, PreferNoSchedule and NoExecute, which also evicts running Pods.

**Key points:**
- `kubectl taint nodes n1 gpu=true:NoSchedule`
- Toleration = permission; affinity = preference/requirement
- Built-in taints: `node.kubernetes.io/not-ready`, `unreachable`, `memory-pressure`

**Follow-up:** Why do Pods not run on control plane nodes? kubeadm adds the `node-role.kubernetes.io/control-plane:NoSchedule` taint to them.

---

### Q26. What is a PodDisruptionBudget?

**Answer (say this):** A PodDisruptionBudget limits how many Pods of an application can be taken down at the same time by voluntary disruptions. I set minAvailable or maxUnavailable with a label selector. Voluntary disruptions are actions that use the eviction API, like kubectl drain during node upgrades or Cluster Autoscaler scale-down. The eviction is refused if it would break the budget, so drains wait. A PDB does not protect against involuntary disruptions like a node crash, and it does not block kubectl delete pod. I avoid PDBs that allow zero disruptions, such as minAvailable equal to replicas, because they block node drains forever.

**Key points:**
- `policy/v1`, `kubectl create pdb web --selector=app=web --min-available=2`
- `kubectl get pdb` -> ALLOWED DISRUPTIONS
- Needed for safe cluster upgrades

**Follow-up:** A drain is stuck; how do you check if a PDB is the cause? Run `kubectl get pdb -A` and look for `ALLOWED DISRUPTIONS 0`; the drain output also says "Cannot evict pod as it would violate the pod's disruption budget".

---

### Q27. Explain PersistentVolumes, PersistentVolumeClaims and StorageClasses.

**Answer (say this):** A PersistentVolume is a piece of real storage in the cluster, like a cloud disk or an NFS share, and it is cluster-scoped. A PersistentVolumeClaim is a namespaced request from an application, for example ten gigabytes with ReadWriteOnce access. Kubernetes binds a claim to a matching volume one to one, and Pods reference the claim, not the volume. A StorageClass enables dynamic provisioning: when a claim names a class, the CSI driver creates the disk automatically. Important settings are the reclaim policy, Delete or Retain, allowVolumeExpansion, and volumeBindingMode WaitForFirstConsumer, which creates the disk only after the Pod is scheduled so it lands in the right zone.

**Key points:**
- Access modes: RWO, ROX, RWX, RWOP
- `kubectl get pvc,pv,storageclass`
- `kubectl describe pvc <name>` for provisioning errors

**Follow-up:** How do you resize a volume? If the StorageClass allows expansion, edit the PVC's `spec.resources.requests.storage` to a larger value; shrinking is not supported.

---

### Q28. How does RBAC work in Kubernetes?

**Answer (say this):** RBAC controls who can do what on which resources. A Role lists allowed verbs, like get, list or create, on resources in API groups inside one namespace. A ClusterRole does the same cluster-wide, or as a reusable template. A RoleBinding grants a Role or ClusterRole to subjects, which are users, groups or ServiceAccounts, inside one namespace; a ClusterRoleBinding grants it across the whole cluster. RBAC is allow-only and the default is deny. I follow least privilege, I prefer binding groups from the identity provider rather than single users, and I test with kubectl auth can-i. I am careful with powerful rights like reading secrets, creating Pods, escalate, bind and impersonate.

**Key points:**
- Role/RoleBinding namespaced; ClusterRole/ClusterRoleBinding cluster-wide
- Built-in ClusterRoles: `view`, `edit`, `admin`, `cluster-admin`
- `kubectl auth can-i list secrets -n prod --as=jane`, `kubectl auth can-i --list`

**Follow-up:** Why is "create pods" dangerous? A user who can create Pods can mount any Secret or ServiceAccount in that namespace and run privileged code if Pod Security allows it.

---

### Q29. What is a ServiceAccount and how do Pods authenticate?

**Answer (say this):** A ServiceAccount is an identity for processes running in Pods, while user accounts are for humans. Every namespace has a default ServiceAccount, and Pods use it unless I set serviceAccountName. Since Kubernetes 1.24, Pods get short-lived, audience-bound projected tokens that the kubelet rotates automatically, instead of long-lived Secret tokens. I give permissions with RoleBindings to the ServiceAccount, and I set automountServiceAccountToken to false when the app never calls the API. For cloud access I use workload identity, like EKS Pod Identity or IRSA, AKS Workload Identity or GKE Workload Identity, so no static cloud keys live in the cluster.

**Key points:**
- Token path: `/var/run/secrets/kubernetes.io/serviceaccount/token`
- `kubectl create token <sa> -n <ns>`
- `kubectl create rolebinding x --clusterrole=view --serviceaccount=ns:sa -n ns`

**Follow-up:** How does a CI/CD pipeline deploy to a cluster securely? Use a dedicated ServiceAccount with a namespaced Role, short-lived tokens or OIDC federation, and never a cluster-admin kubeconfig.

---

### Q30. What is a NetworkPolicy and how do you implement default deny?

**Answer (say this):** By default every Pod can talk to every other Pod in the cluster. A NetworkPolicy is a Pod-level firewall that selects Pods with a podSelector and allows specific ingress or egress traffic from other Pods, namespaces or IP blocks. Once a Pod is selected by any policy for a direction, everything not explicitly allowed in that direction is denied. Policies are additive, allow-only. For default deny, I create a policy with an empty podSelector and policyTypes Ingress and Egress, then add allow rules for each real flow. With egress deny I must always allow DNS to CoreDNS. The CNI enforces policies, so I need Calico, Cilium or another supporting plugin.

**Key points:**
- `podSelector: {}` = all Pods in namespace
- Allow DNS: UDP/TCP 53 to `k8s-app: kube-dns` in `kube-system`
- `kubectl get networkpolicy -A`, `kubectl describe networkpolicy <name>`

**Follow-up:** What happens if the CNI does not support NetworkPolicy? The objects are accepted by the API server but silently ignored, so traffic is not restricted.

---

### Q31. Are Kubernetes Secrets secure? How do you manage secrets?

**Answer (say this):** Not by default. Secret values are only base64-encoded, and they are stored in etcd, so anyone with read access to Secrets or to etcd can see them. To make them safer I enable encryption at rest, ideally with a cloud KMS provider, I restrict get, list and watch on Secrets with RBAC, and I never commit plain secrets to Git. For the source of truth I use an external secret manager like Vault, AWS Secrets Manager or Azure Key Vault, and sync them with the External Secrets Operator or mount them with the Secrets Store CSI driver. For GitOps I can use Sealed Secrets or SOPS to store only encrypted values in Git.

**Key points:**
- base64 is encoding, not encryption
- EncryptionConfiguration / KMS for etcd
- `kubectl get secret s -o jsonpath='{.data.password}' | base64 -d` shows how easy decoding is

**Follow-up:** Env var or mounted file for secrets? Mounted files are slightly safer and can be rotated without restart; env vars can leak through crash dumps, child processes and logs.

---

### Q32. What is Helm and why use it?

**Answer (say this):** Helm is the package manager for Kubernetes. A chart is a package of templated manifests with a values.yaml file for defaults, and a release is one installed instance of a chart. Instead of copying YAML for each environment, I keep one chart and pass different values files for dev, staging and prod. Helm tracks release revisions, stored as Secrets in the namespace, so I can upgrade and roll back with one command. Most third-party software, like ingress controllers, monitoring stacks and databases, ships as Helm charts. In CI/CD I use helm upgrade --install with --atomic and --wait, after helm lint and helm template validation.

**Key points:**
- `helm install`, `helm upgrade --install --atomic --wait`, `helm rollback r 2`, `helm history r`
- Charts can be stored in OCI registries
- Alternative: Kustomize (`kubectl apply -k`)

**Follow-up:** Helm or Kustomize? Helm is better for distributing reusable, parameterized packages; Kustomize is simpler for patching plain YAML per environment, and many teams combine them.

---

### Q33. How does service discovery and DNS work in Kubernetes?

**Answer (say this):** CoreDNS runs in kube-system behind the kube-dns Service. The kubelet writes each Pod's resolv.conf with the CoreDNS IP and search domains for its namespace. So a Pod can reach a Service in the same namespace by short name, like web, or in another namespace with web.other-namespace, and the full name is web.namespace.svc.cluster.local. For a normal Service DNS returns the ClusterIP; for a headless Service it returns Pod IPs. Because of the default ndots 5 setting, short external names go through several search domains first, which can add latency, so for hot external calls I use fully qualified names with a trailing dot.

**Key points:**
- `kubectl -n kube-system get pods -l k8s-app=kube-dns`
- `kubectl run t --rm -it --image=busybox:1.36 --restart=Never -- nslookup web.default.svc.cluster.local`
- CoreDNS config: `kubectl -n kube-system get cm coredns -o yaml`

**Follow-up:** How would you add a custom DNS forward for a corporate domain? Edit the CoreDNS Corefile ConfigMap to add a server block that forwards that domain to the internal DNS servers.

---

### Q34. What are CRI, CNI and CSI? Is Docker still used?

**Answer (say this):** They are plug-in interfaces that keep Kubernetes vendor-neutral. CRI, the Container Runtime Interface, is how the kubelet talks to the runtime, usually containerd or CRI-O. CNI, the Container Network Interface, is how Pods get IPs and connectivity, with plugins like Calico, Cilium or the AWS VPC CNI. CSI, the Container Storage Interface, is how storage vendors provide drivers to create, attach and mount volumes. About Docker: the dockershim was removed in Kubernetes 1.24, so Docker Engine is no longer a built-in runtime. But images built with Docker are standard OCI images and run fine on containerd.

**Key points:**
- Runtime debug on nodes: `crictl ps`, `crictl logs`
- CNI config: `/etc/cni/net.d/`
- `kubectl get csidrivers`

**Follow-up:** Can I still use Docker Engine as a runtime? Only through the external cri-dockerd adapter; most clusters use containerd directly.

---

### Q35. What is the difference between LimitRange and ResourceQuota?

**Answer (say this):** Both are namespace-level controls, but at different levels. A LimitRange works per container or per Pod: it sets default requests and limits for containers that do not specify them, and enforces minimum and maximum values. A ResourceQuota works for the whole namespace: it caps the total requests and limits of CPU and memory, and the number of objects like Pods, Services, LoadBalancers or PVCs. When a quota covers CPU or memory, every new Pod must specify those values, which is why I pair the quota with a LimitRange that provides defaults. Together they give fair sharing in multi-team clusters.

**Key points:**
- LimitRange = per-object rules and defaults; ResourceQuota = namespace totals
- Error to recognize: `exceeded quota` or `must specify limits.memory`
- `kubectl describe quota -n <ns>`, `kubectl describe limitrange -n <ns>`

**Follow-up:** Where do you see quota errors for a Deployment? On the ReplicaSet events, because the ReplicaSet controller fails to create the Pods: `kubectl describe rs <name>`.

---

## Part C - Advanced

### Q36. How do you achieve zero-downtime deployments in Kubernetes?

**Answer (say this):** I combine several things. First, at least two replicas spread across nodes and zones. Second, a rolling update with maxUnavailable zero and maxSurge one, so capacity never drops. Third, an accurate readiness probe, so new Pods get traffic only when ready. Fourth, graceful shutdown: when a Pod is deleted, it receives SIGTERM at the same time as it is removed from endpoints, and the removal takes a moment to reach every node, so I add a preStop sleep of a few seconds, make the app finish in-flight requests, and set terminationGracePeriodSeconds long enough. Fifth, a PodDisruptionBudget for node maintenance. Finally, database changes must be backward compatible, and for risky changes I use canary releases.

**Key points:**
- `maxUnavailable: 0`, readinessProbe, `preStop` sleep, `terminationGracePeriodSeconds`
- PDB + topology spread
- Expand/contract DB migrations; canary with Argo Rollouts or Gateway API weights

**Follow-up:** Why do some requests fail even with readiness probes during a rollout? Because of the race between SIGTERM and endpoint removal; without a preStop delay the old Pod stops accepting connections before all kube-proxies and load balancers stop sending to it.

---

### Q37. What are CRDs and Operators?

**Answer (say this):** A Custom Resource Definition extends the Kubernetes API with a new resource type, like Certificate or PostgresCluster, with its own schema, so I can manage it with kubectl like built-in objects. A CRD alone just stores data. An Operator is a CRD plus a custom controller that encodes human operational knowledge: it watches the custom resources and reconciles real systems, for example creating StatefulSets, configuring replication, taking backups and handling failover and upgrades for a database. Examples are cert-manager, Prometheus Operator, CloudNativePG and Strimzi for Kafka. Operators are built with tools like Kubebuilder or Operator SDK. They are the standard way to run complex stateful software on Kubernetes.

**Key points:**
- `apiextensions.k8s.io/v1` CustomResourceDefinition
- Controller = watch -> compare -> act loop
- `kubectl get crds`, `kubectl explain <kind>.spec`

**Follow-up:** What is a risk of deleting a CRD? Deleting a CRD deletes all custom resources of that type in the cluster, which can trigger the operator to remove real infrastructure.

---

### Q38. Managed Kubernetes (EKS, AKS, GKE) or self-managed with kubeadm: how do you choose?

**Answer (say this):** With managed Kubernetes, the provider runs, patches, scales and backs up the control plane and etcd, and integrates with cloud IAM, load balancers and storage. I still own node upgrades, add-ons, workloads and security configuration. Self-managed with kubeadm gives full control over control plane flags and versions and works on-premises or in air-gapped environments, but my team must handle high availability, etcd backups, certificate rotation and upgrades. For most companies in the cloud I recommend managed, because control plane operations are not a business advantage. Self-managed makes sense for on-prem data centers, strict compliance, edge, or special requirements, often with distributions like RKE2, k3s or OpenShift.

**Key points:**
- Managed: less control, less toil, provider SLA
- Self-managed: full control, more responsibility (etcd, certs, upgrades)
- `kubeadm init`, `kubeadm join`, `kubeadm certs check-expiration`

**Follow-up:** What are serverless node options? EKS Fargate and Auto Mode, GKE Autopilot and AKS virtual nodes or Automatic remove most node management, with some limits on DaemonSets and privileged workloads.

---

### Q39. How do you upgrade a Kubernetes cluster safely?

**Answer (say this):** I upgrade one minor version at a time, and always test in a non-production cluster first. Before starting, I read the release notes, scan manifests and Helm charts for deprecated or removed APIs with tools like pluto or kubent, check add-on compatibility, and back up etcd or the app state. Then I upgrade the control plane first, because kubelets must not be newer than the API server. Next I upgrade add-ons like the CNI, CoreDNS and CSI drivers. Then I upgrade nodes in batches: cordon, drain with PDBs in place, upgrade or replace, uncordon. On managed clusters I often create a new node pool and migrate workloads. Finally I verify apps and monitoring.

**Key points:**
- Control plane first, no skipping minor versions; kubelet may lag up to 3 minors
- `kubeadm upgrade plan`, `kubeadm upgrade apply v1.31.x`, `kubeadm upgrade node`
- `kubectl drain <node> --ignore-daemonsets --delete-emptydir-data`, `kubectl uncordon <node>`

**Follow-up:** How often should you upgrade? At least once or twice a year, because each minor version gets only about 14 months of upstream patches and managed providers force upgrades at end of support.

---

### Q40. How do you back up and restore etcd?

**Answer (say this):** On a self-managed cluster I use etcdctl snapshot save against the local etcd endpoint with the etcd CA, certificate and key, usually from a scheduled job, and copy the snapshot off the node to encrypted storage. I verify it with etcdutl snapshot status. To restore, I stop the API server, run etcdutl snapshot restore into a new data directory, point the etcd static Pod manifest to that directory, and let the kubelet restart etcd; for multi-member clusters every member is restored with the same snapshot and new cluster settings. A snapshot only contains Kubernetes objects, not volume data, so I also back up PVs with CSI snapshots or Velero, and I test restores regularly.

**Key points:**
- `ETCDCTL_API=3 etcdctl snapshot save snap.db --endpoints=https://127.0.0.1:2379 --cacert=... --cert=... --key=...`
- `etcdutl snapshot restore snap.db --data-dir /var/lib/etcd-restore`
- Managed clusters: no etcd access; use Velero/GitOps for app state

**Follow-up:** What is Velero? A tool that backs up Kubernetes objects through the API plus volume snapshots, and can restore them into the same or another cluster, useful for migrations and disaster recovery.

---

### Q41. How do you secure Pods and workloads in a cluster?

**Answer (say this):** I work in layers. At the Pod level I use a securityContext: run as non-root, drop all capabilities, block privilege escalation, use a read-only root filesystem and the RuntimeDefault seccomp profile. At the namespace level I enforce Pod Security Standards with Pod Security Admission labels, usually baseline or restricted. For custom rules, like allowed registries or required labels, I use Kyverno, OPA Gatekeeper or ValidatingAdmissionPolicy. I add NetworkPolicies with default deny, least-privilege RBAC and ServiceAccounts, disabled token automount where not needed, image scanning and signing in CI, and encryption for Secrets. For runtime detection, a tool like Falco helps.

**Key points:**
- `kubectl label ns prod pod-security.kubernetes.io/enforce=restricted`
- PodSecurityPolicy was removed in 1.25
- `runAsNonRoot`, `allowPrivilegeEscalation: false`, `capabilities.drop: ["ALL"]`

**Follow-up:** What does privileged: true allow? The container gets almost all host capabilities and device access, which makes escaping to the node easy, so it is only for trusted system components.

---

## Part D - Troubleshooting scenarios

### Q42. A Pod is in CrashLoopBackOff. How do you troubleshoot it?

**Answer (say this):** CrashLoopBackOff means the container keeps starting and exiting, and the kubelet waits longer between each restart. First I run kubectl describe pod to see the last state, the exit code, the reason and the events. Then I check kubectl logs with --previous, because the current container may have no logs yet. The exit code guides me: 1 usually means an application error like bad config or a missing environment variable; 137 means OOMKilled or a SIGKILL; 127 means the command was not found. I also check whether a liveness probe is killing it, whether a ConfigMap or Secret is wrong, and whether a dependency is unreachable. If I need to inspect the image, I override the command with sleep or use kubectl debug.

**Key points:**
- `kubectl describe pod <p>` -> Last State, Exit Code, Events
- `kubectl logs <p> -c <c> --previous`
- `kubectl debug <p> -it --copy-to=dbg --container=<c> -- sh` to start a copy with a shell

**Follow-up:** The logs are empty and the exit code is 0. What does that mean? The main process finished normally, for example a script with nothing to keep it running, so the container needs a long-running foreground process or should be a Job.

---

### Q43. A Pod is stuck in Pending. What do you check?

**Answer (say this):** Pending means the Pod is accepted but not running yet, usually because the scheduler cannot place it. I run kubectl describe pod and read the FailedScheduling event, which lists why each node was rejected. Common reasons are insufficient CPU or memory compared to the requests, untolerated taints, a nodeSelector or affinity that no node matches, topology spread rules, or an unbound PersistentVolumeClaim. I compare requests with node allocatable capacity using kubectl describe node. Fixes are lowering requests, adding nodes or letting Cluster Autoscaler add them, fixing labels or tolerations, or fixing the storage class. If there are no events at all, I check whether the scheduler is running.

**Key points:**
- `kubectl describe pod <p> | sed -n '/Events/,$p'`
- `kubectl describe nodes | grep -A8 "Allocated resources"`
- `kubectl get pvc`, `kubectl get pods -n kube-system | grep scheduler`

**Follow-up:** Pending Pods but the Cluster Autoscaler is not adding nodes. Why? The Pod may not fit even a new node (request larger than the instance type), the node group may be at max size, or the constraint is not resource-related, like a taint or a zone-bound volume.

---

### Q44. A Pod shows ImagePullBackOff. What do you do?

**Answer (say this):** ImagePullBackOff means the kubelet failed to pull the image and is retrying with a delay. I run kubectl describe pod and read the exact error in the events. "Not found" or "manifest unknown" means a wrong image name or tag, so I check the tag really exists in the registry. "Unauthorized" or "access denied" means a private registry without imagePullSecrets, or expired credentials; I create a docker-registry Secret and reference it from the Pod or ServiceAccount, or on the cloud I check the node role permissions for the registry. "Too many requests" means a rate limit, so I use a mirror or authenticated pulls. Timeouts point to DNS, proxy or firewall issues from the node.

**Key points:**
- `kubectl describe pod <p> | grep -A10 Events`
- `kubectl create secret docker-registry regcred --docker-server=... --docker-username=... --docker-password=...`
- On the node: `crictl pull <image>` to test directly

**Follow-up:** How do you prevent this in CI/CD? Use immutable tags or digests produced by the pipeline, verify the image was pushed before deploying, and use a registry mirror or pull-through cache.

---

### Q45. A container keeps getting OOMKilled. How do you fix it?

**Answer (say this):** OOMKilled with exit code 137 means the container used more memory than its limit and the kernel killed it. First I confirm it in kubectl describe pod under Last State. Then I look at real memory usage over time in kubectl top or Prometheus, to tell the difference between a limit that is simply too low and a memory leak that grows until death. If the limit is too low, I raise the limit and the request to match real usage plus headroom, and VPA recommendations help here. For runtimes like Java or Node.js I make sure the heap size follows the container limit, for example with MaxRAMPercentage. If usage keeps growing, it is a leak and the developers need a heap profile.

**Key points:**
- `kubectl get pod <p> -o jsonpath='{.status.containerStatuses[0].lastState.terminated.reason}'`
- `kubectl top pod <p> --containers`
- Node-level pressure shows `Evicted`, not `OOMKilled`

**Follow-up:** The Pod is OOMKilled but usage graphs show it well below the limit. Why? Graphs sample every 15-60 seconds and miss short spikes; also page cache and other containers in the Pod count, so I check `container_memory_working_set_bytes` and the kernel log.

---

### Q46. A Service is not reachable from other Pods. How do you debug it?

**Answer (say this):** I check each hop. First kubectl get endpointslices for the Service: if there are no endpoints, either the selector does not match the Pod labels or the Pods are not ready, so I compare kubectl get pods --show-labels with the Service selector and check readiness. If endpoints exist, I check that targetPort matches the port the container really listens on, and that the app listens on all interfaces, not only localhost. Then I test DNS with nslookup from a test Pod, and I curl the Pod IP directly. If the Pod IP works but the Service IP does not, I look at kube-proxy. Finally I check NetworkPolicies that might block the traffic.

**Key points:**
- `kubectl get svc web -o wide`, `kubectl get endpointslices -l kubernetes.io/service-name=web`
- `kubectl run t --rm -it --image=nicolaka/netshoot --restart=Never -- curl -sv http://web`
- `kubectl get networkpolicy -n <ns>`, `kubectl -n kube-system logs ds/kube-proxy`

**Follow-up:** It works inside the cluster but not from outside. What next? Check the Ingress rules, ingressClassName and controller logs, the LoadBalancer external IP status, and cloud firewall or security groups for the node ports or load balancer.

---

### Q47. A node shows NotReady. What do you do?

**Answer (say this):** NotReady means the control plane is not receiving healthy status from the kubelet. I start with kubectl describe node to read the conditions and the last heartbeat time, and check for memory, disk or PID pressure. Then I log into the node, or use kubectl debug node, and check systemctl status for kubelet and containerd and read journalctl for the kubelet. Common causes are the kubelet or runtime stopped, a full disk, expired kubelet certificates, the CNI plugin not running, or network problems to the API server. Meanwhile, Pods on that node will be evicted after about five minutes. In the cloud, if the cause is not quick to fix, I cordon, drain and replace the node, then investigate.

**Key points:**
- `kubectl get nodes`, `kubectl describe node <n>` (Conditions, Taints)
- On node: `systemctl status kubelet containerd`, `journalctl -u kubelet -n 100`, `df -h`
- Taint `node.kubernetes.io/unreachable:NoExecute`, default eviction after 300s

**Follow-up:** What happens to StatefulSet Pods on a NotReady node? They are not recreated elsewhere automatically, to avoid two Pods with the same identity; you confirm the node is down and then delete the Pod or node, or apply the out-of-service taint.

---

### Q48. A deployment rollout is stuck. How do you investigate and recover?

**Answer (say this):** I run kubectl rollout status and kubectl describe deployment to see the conditions; ProgressDeadlineExceeded means no progress in the deadline. Then I look at the new ReplicaSet's Pods, because they are usually the problem: ImagePullBackOff from a wrong tag, CrashLoopBackOff from a bad config, readiness probe failures, or Pending because the extra surge Pods do not fit. I also check quota errors on the new ReplicaSet. With maxUnavailable zero, users are still served by the old Pods, so there is no urgent outage. To recover quickly I run kubectl rollout undo, or revert the Git commit in GitOps, and then fix the root cause before re-deploying.

**Key points:**
- `kubectl rollout status deploy/web --timeout=2m`
- `kubectl get rs -l app=web`, `kubectl describe rs <new-rs>`
- `kubectl rollout undo deploy/web`

**Follow-up:** Does Kubernetes roll back automatically? No, the Deployment only reports failure; automatic rollback comes from Helm `--atomic`, Argo Rollouts analysis or your pipeline.

---

### Q49. Users see 502 or 503 errors for a few seconds during every deployment. Why, and how do you fix it?

**Answer (say this):** This is almost always a graceful shutdown or readiness problem. When an old Pod is deleted, Kubernetes sends SIGTERM and removes the Pod from endpoints at the same time, but kube-proxy, the Ingress controller and cloud load balancers take a few seconds to stop sending traffic. If the app exits immediately, those requests fail. I fix it with a preStop sleep of five to fifteen seconds, make the app handle SIGTERM by finishing in-flight requests, and set terminationGracePeriodSeconds longer than both. I also check that the readiness probe really reflects readiness, so new Pods do not get traffic too early, and that maxUnavailable is zero. With cloud load balancers I check deregistration delay and health-check settings too.

**Key points:**
- `lifecycle.preStop.sleep.seconds: 10` (or `exec` sleep on older versions)
- Proper SIGTERM handling; `terminationGracePeriodSeconds`
- `kubectl describe pod` for readiness timing; Ingress controller logs for upstream errors

**Follow-up:** Why can a shell-form CMD in the Dockerfile cause this? With `sh -c` as PID 1, SIGTERM may not be forwarded to the app, so it is killed abruptly after the grace period; use exec form or an init like tini.

---

### Q50. The HPA is not scaling the Deployment. What do you check?

**Answer (say this):** I start with kubectl describe hpa and look at the conditions and events. If TARGETS shows unknown, the HPA cannot read metrics: either metrics-server is not installed or not healthy, or the Pods have no CPU request, because utilization is a percentage of the request. I check kubectl top pods to confirm metrics work. If metrics are fine, I check that the target is right, that maxReplicas is not already reached, and that the behavior settings or the stabilization window are not slowing it. I also make sure nothing else, like a CI pipeline applying a fixed replicas value, is overriding the HPA. If new replicas are Pending, the issue is node capacity, not the HPA.

**Key points:**
- `kubectl describe hpa <name>` -> `AbleToScale`, `ScalingActive`, `ScalingLimited`
- `kubectl top pods`, `kubectl -n kube-system get deploy metrics-server`
- Requests must be set: `kubectl get deploy web -o jsonpath='{..resources}'`

**Follow-up:** CPU is fine but the app is slow due to queue length. How do you scale? Use custom or external metrics, for example KEDA with a queue scaler or Prometheus Adapter with requests per second.

---

### Q51. A Pod is stuck in ContainerCreating with a volume error, or a PVC stays Pending. What do you do?

**Answer (say this):** For a Pending PVC, I run kubectl describe pvc. Common causes are no default StorageClass, a wrong storageClassName, the CSI driver not installed or failing, or WaitForFirstConsumer mode, where Pending is normal until a Pod uses the claim. For a Pod stuck in ContainerCreating, kubectl describe pod usually shows FailedAttachVolume or FailedMount. A classic case is Multi-Attach error: a ReadWriteOnce disk is still attached to the old node after a reschedule, so the new Pod cannot attach it. Another case is a zone mismatch, where the disk is in one zone and the Pod lands in another. I check the CSI controller logs and VolumeAttachment objects, and in rare cases detach the volume manually.

**Key points:**
- `kubectl describe pvc <name>`, `kubectl get storageclass`
- `kubectl get volumeattachments`, CSI controller logs in `kube-system`
- Use `volumeBindingMode: WaitForFirstConsumer` to avoid zone mismatch

**Follow-up:** Why would a Deployment with an RWO PVC fail during rolling update? The new Pod may land on another node while the old Pod still holds the disk; use the `Recreate` strategy or a StatefulSet for single-writer volumes.

---

### Q52. A namespace or Pod is stuck in Terminating. How do you handle it?

**Answer (say this):** Objects stuck in Terminating usually wait for finalizers. For a namespace, I check its status conditions, which list remaining resources and finalizers. Often a custom resource still exists whose operator or CRD was already deleted, so nothing can clear its finalizer, or an APIService like metrics is unavailable and blocks discovery. I fix the root cause, for example by restoring the controller or the API service, and only as a last resort remove the finalizer with kubectl patch. For a Pod, it may be on an unreachable node, or the app ignores SIGTERM. Force delete with grace period zero removes the object, but I must be sure the container really stopped, especially for StatefulSets.

**Key points:**
- `kubectl get ns <ns> -o yaml` -> `status.conditions`
- `kubectl api-resources --verbs=list --namespaced -o name | xargs -n1 kubectl get -n <ns> --ignore-not-found`
- Last resort: `kubectl patch <kind> <name> -p '{"metadata":{"finalizers":null}}' --type=merge`, `kubectl delete pod <p> --grace-period=0 --force`

**Follow-up:** Why is removing finalizers risky? Finalizers exist to clean up external resources, like cloud load balancers or disks; removing them can leave orphaned, billed resources behind.

---

### Q53. Applications in the cluster have intermittent DNS failures or slow lookups. How do you investigate?

**Answer (say this):** I first test from a debug Pod with nslookup or dig for both internal and external names, to see whether it fails always, sometimes, or only for external names. Then I check CoreDNS: are its Pods running and ready, are there errors or restarts in the logs, and is it CPU-throttled or overloaded compared to cluster size. Intermittent timeouts are often caused by the default ndots 5 setting multiplying lookups for external names, by conntrack race issues with UDP, or by too few CoreDNS replicas. Fixes include scaling CoreDNS or using a proportional autoscaler, deploying NodeLocal DNSCache, lowering ndots in the Pod dnsConfig, using fully qualified names, and checking NetworkPolicies that may block port 53.

**Key points:**
- `kubectl -n kube-system get pods -l k8s-app=kube-dns`, `kubectl -n kube-system logs -l k8s-app=kube-dns`
- `kubectl run t --rm -it --image=nicolaka/netshoot --restart=Never -- dig web.default.svc.cluster.local`
- Pod `dnsConfig.options: [{name: ndots, value: "2"}]`; NodeLocal DNSCache

**Follow-up:** How do you see the DNS settings a Pod actually uses? Run `kubectl exec <pod> -- cat /etc/resolv.conf` to see the nameserver, search domains and ndots.

---

### Q54. A node drain during an upgrade hangs. What could cause it and what do you do?

**Answer (say this):** kubectl drain cordons the node and then evicts Pods through the eviction API, so the most common blocker is a PodDisruptionBudget with zero allowed disruptions, for example minAvailable equal to replicas, or a PDB on an app whose Pods are already unhealthy. The drain output names the Pod and the budget. Other causes are Pods with local emptyDir data, which need the delete-emptydir-data flag, bare Pods not managed by a controller, which need force, DaemonSet Pods, which need ignore-daemonsets, and Pods with a long termination grace period. I fix the PDB or scale the app up so the budget allows one disruption, and I talk with the app owner rather than bypassing the PDB silently.

**Key points:**
- `kubectl drain <n> --ignore-daemonsets --delete-emptydir-data --timeout=10m`
- `kubectl get pdb -A` -> `ALLOWED DISRUPTIONS 0`
- `unhealthyPodEvictionPolicy: AlwaysAllow` lets unhealthy Pods be evicted

**Follow-up:** Can you bypass the PDB? `kubectl drain --disable-eviction` deletes Pods directly and ignores PDBs, but it can cause an outage, so it is only for emergencies with agreement from the app owner.

---

## Final tips for the interview

- Start answers with a one-sentence definition, then explain how it works, then give a real example.
- For troubleshooting questions, always describe your **method**: get -> describe -> logs -> endpoints -> node. Interviewers care more about the method than the single answer.
- Mention trade-offs (for example CPU limits and throttling, Helm vs Kustomize, managed vs self-managed). It shows real experience.
- If you do not know something, say how you would find out: `kubectl explain`, the official docs, events and logs.

Back to [README.md](README.md).
