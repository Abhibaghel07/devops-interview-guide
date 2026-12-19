# Part 2 — Kubernetes Troubleshooting & Administration (Q26–Q50)

> **How to use this part:** Say the short answer first (20–30 seconds), then pause and let the interviewer pull you into the detail.
> The interviewer is a CKA, so always name the exact command and the file you would check. Speak in "first I check X, then Y" order.
> The commands are for Kubernetes 1.30+ with containerd, kubeadm (pkgs.k8s.io repos), and EKS as of 2025–2026.
> Text in [brackets] is a detail you fill in yourself.

---

### Q26. What is your systematic approach to debugging a failing pod?

**Short answer (say this first, ~20–30 sec):** I go from the outside in. First `kubectl get pod -o wide` to see the status and the node, then `kubectl describe pod` to read the events at the bottom, then the logs, including `--previous` if the container restarted. The status tells me which layer is broken: scheduling, image pull, container start, or the application itself.

**Detailed explanation (how to explain it to the interviewer):**

I follow the same steps every time, so I don't miss anything under pressure:

1. **Status and node:** `kubectl get pod <pod> -n <ns> -o wide`. Status, restart count, IP and node give me the first clue.
2. **Events:** `kubectl describe pod <pod> -n <ns>` and look at the `Events` section and `Last State` (reason and exit code). I also run `kubectl events -n <ns> --for pod/<pod>`.
3. **Logs:** `kubectl logs <pod> -c <container>` and `kubectl logs <pod> --previous` for the crashed instance. For init containers: `kubectl logs <pod> -c <init-container>`.
4. **Spec check:** `kubectl get pod <pod> -o yaml`. I look at image, command/args, env, volumes, probes, resources and securityContext.
5. **Inside the pod:** `kubectl exec -it <pod> -- sh`. If the image has no shell, I use `kubectl debug -it <pod> --image=busybox --target=<container>`.
6. **Node level:** if events point to the node, I SSH in and run `journalctl -u kubelet`, `crictl ps -a` and `crictl logs <id>`.

How the status maps to the layer:

| Status | Layer | Where I look |
|---|---|---|
| Pending | Scheduler | describe events (FailedScheduling) |
| ImagePullBackOff | Registry / auth | describe events, `crictl pull` on the node |
| ContainerCreating (stuck) | Volume / CNI | describe events (FailedMount, CNI errors) |
| CrashLoopBackOff | Application / config | `logs --previous`, exit code |
| Running but 0/1 Ready | Readiness probe | describe (Readiness probe failed) |

I also check what changed recently: `kubectl rollout history deploy/<name>` or `helm history <release>`. Most incidents come from a recent change.

**Likely follow-ups:**
- *The container has no shell. How do you debug?* Use `kubectl debug -it <pod> --image=busybox --target=<container>`. This adds an ephemeral container that shares the process namespace of the target container.
- *Events are gone. Why?* Events are kept for only 1 hour by default (the API server flag `--event-ttl`). For history I use the logging or monitoring stack.

---

### Q27. Pod in CrashLoopBackOff — causes and how to read exit codes (1, 126, 127, 137, 139, 143).

**Short answer (say this first, ~20–30 sec):** CrashLoopBackOff means the container starts, exits, and the kubelet keeps restarting it with an increasing back-off delay, up to 5 minutes. I read the exit code from `kubectl describe pod` under `Last State`, and the logs with `kubectl logs --previous`. The exit code tells me if it is an app error, a wrong command, a kill signal, or a memory problem.

**Detailed explanation (how to explain it to the interviewer):**

First I get the exit code and reason:

```bash
kubectl describe pod <pod> | grep -A5 "Last State"
kubectl get pod <pod> -o jsonpath='{.status.containerStatuses[0].lastState.terminated}'
kubectl logs <pod> --previous
```

Exit codes above 128 mean "killed by a signal". The signal number is the exit code minus 128.

| Exit code | Meaning | Typical cause |
|---|---|---|
| 1 | General application error | Bad config, missing env var, cannot connect to the DB, an exception at startup |
| 126 | Command found but cannot execute | No execute permission, wrong file type, `noexec` mount |
| 127 | Command not found | Typo in `command`, binary not in the image, wrong PATH, wrong base image |
| 137 | 128+9 = SIGKILL | OOMKilled (reason shows `OOMKilled`), or killed after the grace period, for example liveness probe failure |
| 139 | 128+11 = SIGSEGV | Segmentation fault: native library bug, wrong CPU architecture lib |
| 143 | 128+15 = SIGTERM | Graceful stop requested: liveness restart, rollout, node drain |
| 0 | Clean exit | The main process finished. Common when a Deployment runs a one-time script, or a process runs in the background and PID 1 exits |

Other common causes:
- **Liveness probe too aggressive:** the app is slow to start, the probe kills it, and it loops. Fix: add a `startupProbe` or increase `initialDelaySeconds` / `failureThreshold`.
- **Missing ConfigMap key or Secret:** this usually shows as `CreateContainerConfigError`, which is a different status, but a wrong value gives exit 1.
- **Permissions:** `runAsNonRoot` with a file owned by root, or a read-only root filesystem the app tries to write to.

If the container crashes too fast to exec into, I override the command in a copy of the pod:

```bash
kubectl debug <pod> -it --copy-to=<pod>-debug --container=<container> -- sh
```

**Likely follow-ups:**
- *What is the back-off timing?* 10s, 20s, 40s and so on, capped at 5 minutes. It resets after the container runs fine for 10 minutes.
- *Exit 137 but reason is not OOMKilled?* Then something else sent SIGKILL. Usually the grace period expired after SIGTERM, for example a liveness probe restart or a slow shutdown.

---

### Q28. Pod OOMKilled — how do you diagnose and fix it (including Java/JVM in containers)?

**Short answer (say this first, ~20–30 sec):** OOMKilled means the container used more memory than its memory limit, so the kernel OOM killer killed it with exit code 137. I confirm it in `kubectl describe pod`, compare real usage against the limit with metrics, and then either fix the app or raise the limit. For Java, I make sure the heap is sized as a percentage of the container limit, leaving room for non-heap memory.

**Detailed explanation (how to explain it to the interviewer):**

**1. Confirm it:**
```bash
kubectl describe pod <pod> | grep -A5 "Last State"   # Reason: OOMKilled, Exit Code: 137
kubectl get pod <pod> -o jsonpath='{.spec.containers[*].resources}'
kubectl top pod <pod> --containers
```

**2. Container limit OOM vs node OOM:** These are two different things.
- Container hit its own limit: reason `OOMKilled` on that container.
- The node ran out of memory: the kubelet evicts pods (status `Evicted`), or the kernel kills processes. On the node I check `journalctl -k | grep -i oom` or `dmesg -T | grep -i oom`.

**3. Look at the trend:** In Prometheus I graph `container_memory_working_set_bytes{pod="<pod>"}` against the limit. A slow climb means a memory leak. A sudden spike means a big request, a batch job or a cache load.

**4. Fixes:**
- Set the memory request equal to the limit for important workloads. Memory is not compressible, so it cannot be throttled like CPU.
- Raise the limit based on real peak usage plus about 20–30% headroom.
- Fix the leak in the app (heap dump, profiling).

**Java / JVM specifics** (this is where most OOMKills come from):
- Modern JVMs (JDK 11+, and 8u191+) are container-aware by default (`UseContainerSupport`). Very old JDK 8 builds read the **node** memory and size the heap too big. cgroup v2 support needs JDK 11.0.16+, 17+, or 8u372+.
- Do not hard-code `-Xmx` equal to the limit. The JVM also uses metaspace, thread stacks, code cache, GC and direct buffers.
- Use `-XX:MaxRAMPercentage=75.0` (sometimes 60–70 for apps with many threads or Netty direct buffers). Set it in `JAVA_TOOL_OPTIONS` so it applies everywhere.
- To check what the JVM sees: `kubectl exec <pod> -- java -XX:+PrintFlagsFinal -version | grep -i maxheapsize`.
- Java `OutOfMemoryError` in the logs is different: that is the heap being full inside the JVM, not the kernel killing the container. Add `-XX:+HeapDumpOnOutOfMemoryError -XX:HeapDumpPath=/dumps` to a volume.

**Likely follow-ups:**
- *Which metric does the kubelet use for memory?* The working set (`container_memory_working_set_bytes`), not RSS or cache. Page cache that can be reclaimed is not counted.
- *Can VPA help?* Yes. I run VPA in recommendation mode (`updateMode: "Off"`) to get suggested requests from real usage.

---

### Q29. Pod stuck in Pending — how do you find the reason?

**Short answer (say this first, ~20–30 sec):** Pending means the scheduler could not place the pod on any node, or a volume is not ready. I run `kubectl describe pod` and read the `FailedScheduling` event. It tells me exactly why each node was rejected, for example insufficient CPU, a taint, node affinity, or an unbound PVC.

**Detailed explanation (how to explain it to the interviewer):**

```bash
kubectl describe pod <pod> | sed -n '/Events/,$p'
# Example: 0/5 nodes are available: 2 Insufficient cpu, 3 node(s) had untolerated taint {dedicated: db}.
```

Common causes and fixes:

| Event message | Cause | Fix |
|---|---|---|
| `Insufficient cpu` / `Insufficient memory` | Requests too big for free **allocatable** capacity | Lower requests, add nodes, check the autoscaler |
| `untolerated taint` | Node is tainted (control plane, dedicated pool) | Add a toleration or use the right node pool |
| `didn't match Pod's node affinity/selector` | Wrong `nodeSelector` or affinity labels | `kubectl get nodes --show-labels` |
| `pod has unbound immediate PersistentVolumeClaims` | PVC is not bound | `kubectl describe pvc`, check StorageClass and CSI driver |
| `volume node affinity conflict` | EBS volume is in a different AZ than the nodes | Use `volumeBindingMode: WaitForFirstConsumer`, nodes in that AZ |
| `Too many pods` | Node reached `maxPods` | More nodes; on EKS, prefix delegation |
| `didn't match pod anti-affinity rules` / topology spread | Hard rules cannot be satisfied | Relax to `preferred...` or `whenUnsatisfiable: ScheduleAnyway` |

Useful commands:
```bash
kubectl describe node <node> | grep -A8 "Allocated resources"
kubectl get nodes -o custom-columns=NAME:.metadata.name,TAINTS:.spec.taints
kubectl get pvc -n <ns>
kubectl -n kube-system get pods -l component=kube-scheduler   # kubeadm: is the scheduler running?
```

Special cases I mention:
- **No events at all:** the scheduler may be down. On kubeadm I check the static pod `/etc/kubernetes/manifests/kube-scheduler.yaml`. Also check if the pod uses a custom `schedulerName`.
- **ResourceQuota:** if the quota is exceeded, the pod is not created at all, so I don't see a Pending pod. I see the error in the ReplicaSet events: `kubectl describe rs <rs>`.
- **Autoscaling:** with Cluster Autoscaler or Karpenter, Pending is the trigger to add a node. If no node comes, I check the autoscaler logs, for example `kubectl logs -n kube-system deploy/karpenter` (namespace depends on install), and NodePool limits.
- **Priority:** a pod with a higher PriorityClass can preempt lower-priority pods to get scheduled.

**Likely follow-ups:**
- *Does the scheduler use requests or actual usage?* Only requests compared to node allocatable. Actual usage does not matter for scheduling.
- *What is allocatable?* Node capacity minus `kube-reserved`, `system-reserved` and the eviction threshold. You can see it in `kubectl describe node`.

---

### Q30. ImagePullBackOff / ErrImagePull — causes and fixes (including ECR/private registries).

**Short answer (say this first, ~20–30 sec):** ErrImagePull is the first failure, and ImagePullBackOff means the kubelet is now retrying with a back-off delay. The causes are almost always one of four: wrong image name or tag, missing registry credentials, network access to the registry, or rate limits. `kubectl describe pod` shows the exact registry error, and I can reproduce it on the node with `crictl pull`.

**Detailed explanation (how to explain it to the interviewer):**

```bash
kubectl describe pod <pod> | grep -iA3 "Failed"
# On the node, to reproduce exactly what the kubelet does:
sudo crictl pull <registry>/<repo>:<tag>
```

| Error text | Cause | Fix |
|---|---|---|
| `not found` / `manifest unknown` | Wrong repo or tag, tag deleted | Check the image in the registry, use immutable tags or digests |
| `unauthorized` / `401` / `403` | No or wrong credentials | `imagePullSecrets`, node IAM role for ECR |
| `i/o timeout` / `dial tcp` | No network path to the registry | NAT gateway, VPC endpoints, proxy, firewall |
| `x509: certificate signed by unknown authority` | Private registry with an internal CA | Trust the CA in containerd |
| `429 Too Many Requests` | Docker Hub rate limit | Use a pull-through cache or mirror (Nexus, Harbor, ECR) |
| `no matching manifest for linux/arm64` | Image not built for the node architecture | Build multi-arch images, or schedule on amd64 nodes |

**Private registry (Harbor, Nexus):**
```bash
kubectl create secret docker-registry regcred -n <ns> \
  --docker-server=harbor.example.com --docker-username=<user> --docker-password=<token>
```
Then reference it with `imagePullSecrets` in the pod spec, or patch the namespace's ServiceAccount so all pods get it. The secret must be in the **same namespace** as the pod. For an internal CA, I add it in containerd using `/etc/containerd/certs.d/<registry>/hosts.toml` (with `config_path` set in `/etc/containerd/config.toml`), then restart containerd.

**ECR specifics:**
- The **node IAM role** needs `AmazonEC2ContainerRegistryReadOnly` (or the newer `AmazonEC2ContainerRegistryPullOnly`). The kubelet uses an ECR credential provider, so no imagePullSecret is needed.
- **Cross-account ECR:** the repository policy in the source account must allow the node role of the other account.
- **Private subnets without NAT:** you need VPC endpoints for `com.amazonaws.<region>.ecr.api`, `com.amazonaws.<region>.ecr.dkr`, and the **S3 gateway endpoint**, because image layers are stored in S3.
- **KMS-encrypted repos:** the role also needs `kms:Decrypt` on the key.

**Production practice:** pin images by version tag or digest (never `latest`), set `imagePullPolicy: IfNotPresent`, and mirror public images through an internal registry to avoid rate limits and outages.

**Likely follow-ups:**
- *How do you test credentials quickly?* `kubectl get secret regcred -o jsonpath='{.data.\.dockerconfigjson}' | base64 -d` to check the server and auth, then `crictl pull --creds user:pass <image>` on a node.
- *Why ImagePullBackOff only on some nodes?* Those nodes may be in a subnet without a route to the registry, or have a different architecture or a missing CA.

---

### Q31. Service not reachable / endpoints empty — how do you debug?

**Short answer (say this first, ~20–30 sec):** I follow the traffic path: Service, then endpoints, then pods. First I check if the Service has endpoints. If they are empty, either the selector does not match the pod labels or the pods are not Ready. If endpoints exist, I test the pod IP and port directly, then the ClusterIP, then DNS, and finally NetworkPolicy and kube-proxy.

**Detailed explanation (how to explain it to the interviewer):**

**Step 1: Does the Service have endpoints?**
```bash
kubectl get svc <svc> -n <ns> -o wide                      # shows the selector
kubectl get endpointslices -n <ns> -l kubernetes.io/service-name=<svc>
kubectl get pods -n <ns> -l <key>=<value> --show-labels    # same selector as the Service
```
(The old `Endpoints` API is deprecated since 1.33. I use EndpointSlices.)

**Step 2: Endpoints are empty — why?**

| Cause | How to check |
|---|---|
| Selector does not match pod labels (typo, `app` vs `app.kubernetes.io/name`) | Compare `kubectl get svc -o yaml` selector with `--show-labels` |
| Pods are not Ready (readiness probe failing) | `kubectl get pods` shows `0/1`; describe shows `Readiness probe failed` |
| Pods are in another namespace | A Service only selects pods in its own namespace |
| Service has no selector (manual endpoints) | Expected; check the manual EndpointSlice |

**Step 3: Endpoints exist but traffic fails.** I test from a debug pod:
```bash
kubectl run tmp --rm -it --image=nicolaka/netshoot -n <ns> -- bash
curl -v http://<pod-ip>:<containerPort>/health      # pod direct
curl -v http://<svc>.<ns>.svc.cluster.local:<port>  # via Service + DNS
```
- Pod IP fails: the app listens on `127.0.0.1` instead of `0.0.0.0`, or on another port.
- Pod IP works, Service fails: wrong `targetPort` (it must match the container port), or a kube-proxy problem.
- IP works, name fails: DNS (see Q42).

**Step 4: NetworkPolicy and kube-proxy:**
```bash
kubectl get networkpolicy -n <ns>
kubectl -n kube-system logs ds/kube-proxy
sudo iptables-save | grep <svc>          # iptables mode
sudo ipvsadm -Ln                          # IPVS mode
```
A default-deny NetworkPolicy without an allow rule for the client namespace is a very common cause.

For `NodePort` / `LoadBalancer`, I also check the security groups or firewall, and `externalTrafficPolicy: Local`, which only sends traffic to nodes that have a local pod.

**Likely follow-ups:**
- *Can you ping a ClusterIP?* Usually no. A ClusterIP is a virtual IP handled by iptables/IPVS rules for the defined ports only, so test with `curl` on the port.
- *What is a headless Service?* `clusterIP: None`. DNS returns the pod IPs directly. It is used with StatefulSets.

---

### Q32. Users see 502/503/504 from the Ingress/ALB, especially during deployments — why and how to fix?

**Short answer (say this first, ~20–30 sec):** During a rolling update, the old pod gets SIGTERM and stops, but the load balancer still sends traffic to it for a few seconds, because removing the target is asynchronous. That gives 502s. The fix is graceful shutdown: a `preStop` sleep, a correct `terminationGracePeriodSeconds`, good readiness probes, and on AWS the pod readiness gate with matching deregistration delay.

**Detailed explanation (how to explain it to the interviewer):**

What each code usually means:

| Code | Meaning | Typical cause |
|---|---|---|
| 502 Bad Gateway | Target closed the connection or sent a bad response | Pod killed while serving, app keep-alive timeout shorter than the LB idle timeout |
| 503 Service Unavailable | No healthy targets | All pods unready, empty endpoints, target group empty |
| 504 Gateway Timeout | Target did not answer in time | Slow app, ALB idle timeout (default 60s), security group blocking |

**Why it happens during deployments:** When a pod is deleted, two things happen in parallel: the kubelet sends SIGTERM, and the endpoint is removed, then the ALB controller or ingress controller deregisters it. If the app exits first, in-flight and new requests fail.

**Fixes:**
1. **preStop sleep** so the pod keeps serving while it is removed from the load balancer:
   ```yaml
   lifecycle:
     preStop:
       sleep:
         seconds: 15      # native sleep action, on by default since 1.30; or exec: ["sleep","15"]
   terminationGracePeriodSeconds: 45   # must be bigger than preStop + app shutdown time
   ```
2. **App handles SIGTERM:** stop accepting new connections, finish in-flight requests, then exit.
3. **Readiness probe** so new pods get traffic only when they are really ready. Use `maxUnavailable: 0` and `maxSurge: 1` or more.
4. **AWS Load Balancer Controller:** with `target-type: ip`, enable the **pod readiness gate** by labelling the namespace `elbv2.k8s.aws/pod-readiness-gate-inject=enabled`. The rollout then waits until the new pod is healthy in the target group. Set `deregistration_delay.timeout_seconds` (default 300s) to a value that fits your preStop and grace period, for example 30s.
5. **Keep-alive:** the app's idle or keep-alive timeout must be **longer** than the ALB idle timeout (60s). Otherwise the app closes a connection that the ALB still uses, which gives random 502s even without deployments.
6. **PodDisruptionBudget** to keep enough replicas during node drains.

How I debug: ALB access logs (`elb_status_code` vs `target_status_code`; if the target code is `-`, the target never answered), target group health in the console or with `aws elbv2 describe-target-health`, ingress controller logs, and `kubectl get events` during the rollout.

**Likely follow-ups:**
- *Why not just increase terminationGracePeriodSeconds?* It does not help if the app exits right after SIGTERM. The preStop delay is what keeps it serving while it is deregistered.
- *ALB 502 but no deployment running?* Usually the keep-alive mismatch, or the app crashing or OOMKilled under load.

---

### Q33. Node is NotReady — what do you check?

**Short answer (say this first, ~20–30 sec):** NotReady means the control plane is not getting healthy status from the kubelet on that node. I check the node conditions with `kubectl describe node`, then SSH in and check the kubelet and the container runtime with `systemctl` and `journalctl`. The usual causes are the kubelet stopped, containerd down, CNI not ready, disk or memory pressure, expired certificates, or a network problem to the API server.

**Detailed explanation (how to explain it to the interviewer):**

**From kubectl:**
```bash
kubectl get nodes -o wide
kubectl describe node <node>     # Conditions: Ready, MemoryPressure, DiskPressure, PIDPressure
kubectl get lease <node> -n kube-node-lease -o yaml   # last heartbeat (renewTime)
```
If the Ready condition says `Unknown` with "Kubelet stopped posting node status", the kubelet is down or cannot reach the API server. If it says `False` with a message, the kubelet is up and reports a problem, for example `container runtime network not ready: cni plugin not initialized`.

**On the node:**
```bash
systemctl status kubelet
journalctl -u kubelet -n 100 --no-pager
systemctl status containerd
sudo crictl ps -a          # are kube-proxy and CNI pods running?
df -h ; df -i              # disk and inodes, mostly /var/lib/containerd and /var/lib/kubelet
free -m
```

| Symptom | Cause | Fix |
|---|---|---|
| kubelet `inactive` / failed | Bad config, swap on, crashed | Check `/var/lib/kubelet/config.yaml`, `swapoff -a`, `systemctl restart kubelet` |
| `cni plugin not initialized` | CNI pods down, `/etc/cni/net.d` empty | Check the CNI DaemonSet (Calico, Cilium, aws-node) |
| `container runtime is down` | containerd stopped | `systemctl restart containerd` |
| `x509: certificate has expired` | kubelet client cert expired | Check `/var/lib/kubelet/pki/kubelet-client-current.pem`, rotation |
| `connection refused` / timeout to 6443 | Network, security group, API LB | `curl -k https://<api>:6443/healthz` from the node |
| DiskPressure | Disk full of images or logs | `crictl rmi --prune`, clean logs |

Files I check: `/var/lib/kubelet/config.yaml` (kubelet config), `/etc/kubernetes/kubelet.conf` (kubeconfig to the API server), `/etc/containerd/config.toml` (look for `SystemdCgroup = true`, which must match the kubelet cgroup driver).

**What happens to pods:** after about 5 minutes (the default `tolerationSeconds: 300` for the `node.kubernetes.io/unreachable` and `not-ready` taints), pods from Deployments are evicted and recreated on other nodes. StatefulSet pods are not recreated automatically while the node is unreachable.

**On EKS:** I also check the EC2 instance status checks, the `aws-node` (VPC CNI) pod, and whether IPs in the subnet are exhausted. EKS node monitoring agent and node auto repair can replace unhealthy nodes in managed node groups. Often the fastest fix there is to cordon, drain and replace the node, then do the RCA from the logs.

**Likely follow-ups:**
- *Why does swap matter?* By default the kubelet does not start if swap is on (unless `failSwapOn: false` with NodeSwap support). On kubeadm nodes we disable swap.
- *How often does the kubelet send heartbeats?* It renews its Lease every 10 seconds. The node controller marks the node `Unknown` after `node-monitor-grace-period` (40s, raised to 50s in recent versions) with no update.

---

### Q34. The API server is down (`kubectl` connection refused) — how do you debug on a kubeadm cluster (crictl, static pod manifests, kubelet logs)?

**Short answer (say this first, ~20–30 sec):** On kubeadm, the API server is a static pod run by the kubelet, so when `kubectl` fails I can't use `kubectl` to debug. I SSH to the control plane node and use `crictl` to see if the kube-apiserver container is running or crashing, read its logs, and check the kubelet logs. Then I check the manifest in `/etc/kubernetes/manifests`, etcd health, and certificate expiry.

**Detailed explanation (how to explain it to the interviewer):**

**0. Is it really the API server?** `kubectl` errors can also come from a wrong kubeconfig or context.
```bash
kubectl config current-context
kubectl cluster-info
curl -k https://<api-endpoint>:6443/livez      # also try the node IP directly to skip the load balancer
```

**1. On the control plane node: is the container running?**
```bash
sudo crictl ps -a | grep -E "kube-apiserver|etcd"
sudo crictl logs <apiserver-container-id>        # use the last exited one if it keeps crashing
sudo ls /var/log/pods/ | grep kube-apiserver      # log files survive container restarts
```
(If `crictl` complains about the endpoint, set `runtime-endpoint: unix:///run/containerd/containerd.sock` in `/etc/crictl.yaml`.)

**2. Is the kubelet OK?** The kubelet starts the static pods, so if it is down, nothing comes back.
```bash
systemctl status kubelet
journalctl -u kubelet -f | grep -i apiserver
```
If the manifest has a YAML error, the kubelet logs show a parse error and no container is created at all.

**3. Check the manifest:** `/etc/kubernetes/manifests/kube-apiserver.yaml`. After a manual edit, common mistakes are: a wrong flag name, a wrong file path for a cert, a wrong `--etcd-servers` URL, or bad indentation. I always back up the file **outside** the manifests directory before editing, because the kubelet tries to run every file in that folder.

**4. Common root causes:**

| Log message | Cause | Fix |
|---|---|---|
| `connection refused` to `127.0.0.1:2379` | etcd down | `crictl ps -a | grep etcd`, check etcd logs and disk |
| `x509: certificate has expired` | Certs expired (1 year) | `kubeadm certs check-expiration`, `kubeadm certs renew all`, restart static pods |
| `open /etc/kubernetes/pki/...: no such file` | Wrong path in a flag | Fix the manifest |
| Port 6443 already in use | Old process | `ss -tlnp | grep 6443` |
| Disk full | etcd or logs filled `/var` | `df -h`, clean up |

**5. etcd health:**
```bash
sudo crictl exec -it <etcd-id> etcdctl --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key endpoint health
```

**6. Restart a static pod:** move the manifest out and back in: `mv /etc/kubernetes/manifests/kube-apiserver.yaml /root/` then wait about 20 seconds and move it back.

In HA setups I also check the load balancer (HAProxy/keepalived or a cloud LB) in front of port 6443, because one bad backend or a down LB looks the same as a down API server.

**Likely follow-ups:**
- *Why not `systemctl restart kube-apiserver`?* On kubeadm it is not a systemd service. It is a static pod, so you restart it through the manifest or by restarting the kubelet.
- *How do you check what the kubelet runs?* `grep staticPodPath /var/lib/kubelet/config.yaml`. The default is `/etc/kubernetes/manifests`.

---

### Q35. What are static pods and how are they managed?

**Short answer (say this first, ~20–30 sec):** Static pods are pods that the kubelet manages directly from manifest files on the node, not through the API server or a controller. The kubelet watches a folder, by default `/etc/kubernetes/manifests`, and runs every pod file in it. kubeadm uses static pods to run the control plane: kube-apiserver, etcd, controller-manager and scheduler.

**Detailed explanation (how to explain it to the interviewer):**

**How they work:**
- The kubelet setting `staticPodPath` in `/var/lib/kubelet/config.yaml` defines the folder.
- The kubelet creates a **mirror pod** in the API server so you can see it with `kubectl get pods`. The name has the node name as a suffix, for example `kube-apiserver-cp1`.
- The mirror pod is read-only. If you run `kubectl delete pod kube-apiserver-cp1`, the kubelet just recreates the mirror pod. The real container is not managed through the API.

**How to manage them:**
```bash
grep staticPodPath /var/lib/kubelet/config.yaml      # find the folder
ls /etc/kubernetes/manifests
# Create: put a pod YAML in the folder
kubectl run web --image=nginx --dry-run=client -o yaml | sudo tee /etc/kubernetes/manifests/web.yaml
# Change: edit the file; the kubelet notices and recreates the pod
# Delete: remove the file
sudo mv /etc/kubernetes/manifests/web.yaml /root/
```
To find the node of a static pod, check the name suffix or `kubectl get pod <name> -o wide`. Then SSH to that node to change it.

**Limits (good to mention to a CKA):**
- They cannot reference API objects like ConfigMaps, Secrets or ServiceAccounts. That is why kubeadm control plane pods use `hostPath` volumes for certs and kubeconfig files.
- Ephemeral containers (`kubectl debug`) do not work on static pods.
- No rolling updates, no ReplicaSet, no scheduling. They run only on that node.
- Do not keep backup files inside the manifests folder. The kubelet will try to run them too.

**Static pod vs DaemonSet:**

| | Static pod | DaemonSet |
|---|---|---|
| Managed by | kubelet on one node | Controller via the API server |
| Works without API server | Yes | No |
| Updates | Edit the file on each node | Rolling update |
| Use case | Control plane bootstrap | Node agents (logging, CNI, monitoring) |

The main reason static pods exist is bootstrapping: the API server cannot schedule itself, so the kubelet starts it from a file.

**Likely follow-ups:**
- *How do you change an API server flag on kubeadm?* Edit `/etc/kubernetes/manifests/kube-apiserver.yaml`. The kubelet restarts the pod automatically. For permanent changes, also update the kubeadm ClusterConfiguration (`kubectl -n kube-system edit cm kubeadm-config`), so upgrades keep the flag.
- *Can a static pod run on a worker node?* Yes. Any kubelet with a `staticPodPath` will run them.

---

### Q36. Walk me through etcd backup and restore on a kubeadm cluster.

**Short answer (say this first, ~20–30 sec):** etcd holds the whole cluster state, so I take regular snapshots with `etcdctl snapshot save` using the etcd certs from `/etc/kubernetes/pki/etcd`. To restore, I stop the API server, restore the snapshot into a new data directory with `etcdutl snapshot restore`, point the etcd static pod manifest to that directory, and let the kubelet restart etcd and the API server.

**Detailed explanation (how to explain it to the interviewer):**

**1. Find the connection details** from the etcd manifest:
```bash
sudo grep -E "listen-client-urls|cert-file|key-file|trusted-ca-file|data-dir" /etc/kubernetes/manifests/etcd.yaml
```

**2. Backup:**
```bash
sudo ETCDCTL_API=3 etcdctl --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key \
  snapshot save /backup/etcd-$(date +%F-%H%M).db

sudo etcdutl --write-out=table snapshot status /backup/etcd-<date>.db   # verify hash, revision, size
```
(`ETCDCTL_API=3` is already the default in etcd 3.4+, but adding it does no harm.)

**3. Restore (single control plane):**
```bash
# a) Stop the API server and etcd by moving the manifests out
sudo mv /etc/kubernetes/manifests/kube-apiserver.yaml /etc/kubernetes/manifests/etcd.yaml /root/
# b) Restore into a NEW directory
sudo etcdutl snapshot restore /backup/etcd-<date>.db --data-dir /var/lib/etcd-restore
# c) In /root/etcd.yaml change the hostPath of the etcd-data volume to /var/lib/etcd-restore
#    (and --data-dir if you change the mount path too)
# d) Move the manifests back
sudo mv /root/etcd.yaml /root/kube-apiserver.yaml /etc/kubernetes/manifests/
# e) Verify
sudo crictl ps | grep -E "etcd|apiserver"
kubectl get nodes; kubectl get pods -A
```
Also restart the kubelet, controller-manager and scheduler if they keep old cached state.

**Important points:**
- In etcd 3.5, `etcdctl snapshot restore` is deprecated, and it is removed in 3.6. **Use `etcdutl`** for restore and status. `etcdctl snapshot save` is still the right tool for backup because it talks to the live server.
- **Multi-member etcd:** restore the same snapshot on every member with the right `--name`, `--initial-cluster`, `--initial-advertise-peer-urls` and a new `--initial-cluster-token`. Never mix old and restored members.
- Also back up `/etc/kubernetes/pki`. Without the CA and service account keys, a restored etcd does not help much.
- The restore takes the cluster back in time. Anything created after the snapshot is lost, and pods running on nodes may not match the restored state.

**Production practice:** a CronJob or systemd timer that takes snapshots every few hours, copies them off the node (S3 or NFS), encrypts them, and keeps a retention period. Most important: **test the restore** regularly in a non-prod cluster. On EKS you cannot access etcd, so I use Velero for resource and volume backups, and GitOps or Helm for rebuilding.

**Likely follow-ups:**
- *Why restore into a new data directory?* So the old data is not mixed with the restored data, and you can go back if the restore fails.
- *How do you check etcd size and health?* `etcdctl endpoint status -w table` shows DB size, leader and raft index. The default space quota is 2 GB. If it is exceeded, etcd raises a `NOSPACE` alarm and you need to compact and defrag.

---

### Q37. How do you upgrade a kubeadm cluster (control plane and workers)?

**Short answer (say this first, ~20–30 sec):** I upgrade one minor version at a time, control plane first, then workers. On the first control plane node I upgrade the kubeadm package, run `kubeadm upgrade plan` and `kubeadm upgrade apply`, then drain the node, upgrade kubelet and kubectl, restart the kubelet and uncordon. Other control plane nodes and the workers use `kubeadm upgrade node`. Before I start, I take an etcd backup and check for deprecated APIs.

**Detailed explanation (how to explain it to the interviewer):**

**Before:** read the release notes, back up etcd and `/etc/kubernetes/pki`, check removed APIs (for example with `kubent` or `pluto`), check CNI and add-on compatibility, and confirm PDBs allow drains.

**1. Point the package repo to the new minor version.** With pkgs.k8s.io, each minor version has its own repo:
```bash
sudo sed -i 's|/v1.31/|/v1.32/|' /etc/apt/sources.list.d/kubernetes.list
sudo apt-get update
sudo apt-cache madison kubeadm          # find the exact patch version
```

**2. First control plane node:**
```bash
sudo apt-mark unhold kubeadm && sudo apt-get install -y kubeadm='1.32.x-*' && sudo apt-mark hold kubeadm
kubeadm version
sudo kubeadm upgrade plan
sudo kubeadm upgrade apply v1.32.x
```
This upgrades the static pod manifests, renews certificates, and updates CoreDNS and kube-proxy.

**3. Other control plane nodes:** upgrade the kubeadm package, then `sudo kubeadm upgrade node`.

**4. kubelet and kubectl on each control plane node:**
```bash
kubectl drain <cp-node> --ignore-daemonsets
sudo apt-mark unhold kubelet kubectl && sudo apt-get install -y kubelet='1.32.x-*' kubectl='1.32.x-*' && sudo apt-mark hold kubelet kubectl
sudo systemctl daemon-reload && sudo systemctl restart kubelet
kubectl uncordon <cp-node>
```

**5. Workers, one at a time (or in small batches):**
```bash
# on the worker: change the repo, upgrade kubeadm package
sudo kubeadm upgrade node
# from the admin machine:
kubectl drain <worker> --ignore-daemonsets --delete-emptydir-data
# on the worker: upgrade kubelet and kubectl, daemon-reload, restart kubelet
kubectl uncordon <worker>
```

**6. Verify:** `kubectl get nodes` (all show the new version and Ready), `kubectl get pods -A`, and smoke tests of the apps.

**Rules to mention:**
- You cannot skip minor versions (1.30 to 1.32 means 1.30, then 1.31, then 1.32).
- Version skew: the kubelet can be up to 3 minor versions older than the API server, but never newer.
- `apt-mark hold` stops an accidental upgrade during normal OS patching.
- Upgrade the CNI plugin separately, following its own docs.

**Likely follow-ups:**
- *What if `kubeadm upgrade apply` fails halfway?* It rolls back the static pod manifests automatically and keeps backups under `/etc/kubernetes/tmp`. You can fix the cause and run it again.
- *Can you roll back a version?* Not officially. Downgrades are not supported, so the real rollback is the etcd snapshot plus the old packages, which is why the backup is mandatory.

---

### Q38. How do you upgrade an EKS cluster safely?

**Short answer (say this first, ~20–30 sec):** EKS upgrades go one minor version at a time and cannot be rolled back, so preparation is the key. I check EKS upgrade insights and deprecated APIs first, upgrade the control plane, then update the add-ons (VPC CNI, CoreDNS, kube-proxy, EBS CSI), and finally roll the data plane: managed node groups with a rolling update, or Karpenter replacing nodes through drift. PDBs and enough replicas keep the apps up during the node roll.

**Detailed explanation (how to explain it to the interviewer):**

**1. Pre-checks:**
```bash
aws eks list-insights --cluster-name <cluster> --region <region>
aws eks describe-insight --cluster-name <cluster> --id <insight-id>
```
Upgrade insights scan audit logs for deprecated API calls and check add-on and kubelet version skew. I also run `pluto` or `kubent` on our Helm charts and manifests, read the EKS and Kubernetes release notes, and check that every Helm chart and controller (AWS Load Balancer Controller, Karpenter, cert-manager, Istio) supports the target version. I also make sure the cluster subnets have free IPs, because the control plane upgrade creates new ENIs.

**2. Upgrade the control plane (usually through Terraform):**
```bash
aws eks update-cluster-version --name <cluster> --kubernetes-version 1.33
aws eks describe-update --name <cluster> --update-id <id>
```
In Terraform I change `version` on the cluster resource, run plan and apply. AWS upgrades the API servers and etcd with no API downtime, but long-lived watches reconnect. If insights find blocking issues, the upgrade can be refused; there is a `--force` option, but I fix the issue instead.

**3. Update the add-ons** to the versions for the new Kubernetes version:
```bash
aws eks describe-addon-versions --addon-name vpc-cni --kubernetes-version 1.33
aws eks update-addon --cluster-name <cluster> --addon-name coredns --addon-version <ver> --resolve-conflicts PRESERVE
```

**4. Upgrade the data plane:**
- **Managed node groups:** `aws eks update-nodegroup-version --cluster-name <c> --nodegroup-name <ng>`. EKS creates new nodes with the new AMI, cordons and drains old ones respecting PDBs, then deletes them. I control speed with `maxUnavailable` in the update config.
- **Karpenter:** if the `EC2NodeClass` uses an AMI alias such as `al2023@latest`, Karpenter detects **drift** and replaces nodes. I limit the speed with NodePool disruption budgets.
- **Blue/green node groups:** create a new node group, move workloads, delete the old one. This is safest for big jumps.
- **EKS Auto Mode:** AWS updates nodes automatically after the control plane upgrade.

**5. Verify:** `kubectl get nodes` (versions), `kubectl get pods -A | grep -v Running`, app smoke tests, dashboards and error rates.

**Things to know for 2025–2026:**
- Standard support is about 14 months per version, then extended support for about 12 more months at a much higher hourly price. The cluster **upgrade policy** (`STANDARD` or `EXTENDED`) controls what happens at end of standard support.
- Amazon Linux 2 AMIs are not released for Kubernetes 1.33 and later. Nodes must move to AL2023 or Bottlerocket. AL2023 uses `nodeadm` instead of `bootstrap.sh`, so custom user data must change.
- Access is now managed with **Access Entries** instead of the `aws-auth` ConfigMap. This is good to finish before or during upgrade work.
- For high-risk upgrades, some teams do a full **blue/green cluster** with traffic shifted by DNS or ALB weights.

**Likely follow-ups:**
- *Can you skip versions?* No. The control plane goes one minor version at a time. Nodes can lag up to 3 minor versions behind, but I keep them close.
- *Why do PDBs matter here?* The node group update drains nodes with the Eviction API. Without PDBs, all replicas could be evicted at once; with a too-strict PDB the drain stalls and the update fails after a timeout.

---

### Q39. cordon vs drain vs delete — how do you do node maintenance safely?

**Short answer (say this first, ~20–30 sec):** `cordon` only marks the node unschedulable, so running pods stay. `drain` cordons the node and then evicts the pods using the Eviction API, which respects PodDisruptionBudgets. `delete node` removes the Node object from the API. For maintenance I drain, do the work, and uncordon. I delete the node only when it is being removed permanently.

**Detailed explanation (how to explain it to the interviewer):**

| Command | What it does | Running pods | When to use |
|---|---|---|---|
| `kubectl cordon <node>` | Sets `spec.unschedulable: true` | Keep running | Stop new pods, for example while investigating |
| `kubectl drain <node>` | Cordon + evict pods | Evicted, recreated elsewhere by controllers | Patching, reboot, upgrade |
| `kubectl uncordon <node>` | Allows scheduling again | — | After maintenance |
| `kubectl delete node <node>` | Removes the Node object | Pods on it are garbage collected | Decommissioning |

**Safe maintenance steps:**
```bash
kubectl get pods -A -o wide --field-selector spec.nodeName=<node>   # what is running there
kubectl get pdb -A                                                    # will any PDB block the drain?
kubectl drain <node> --ignore-daemonsets --delete-emptydir-data --timeout=10m
# patch / reboot / upgrade
kubectl uncordon <node>
```

**Drain flags I explain:**
- `--ignore-daemonsets`: DaemonSet pods cannot be moved, so drain skips them. Without this flag, drain refuses to continue.
- `--delete-emptydir-data`: allows evicting pods with `emptyDir`. That data is lost.
- `--force`: needed for "naked" pods with no controller. They will not come back, so I check them first.
- `--grace-period`, `--timeout`, `--pod-selector`: control the speed and scope.
- `--disable-eviction`: deletes pods directly and bypasses PDBs. I avoid it in production.

**Why drain can hang:** a PDB with `minAvailable` equal to the replica count, or `maxUnavailable: 0`, or a single-replica app with a PDB. The eviction gets a 429 error and drain keeps retrying. I fix the app (more replicas) or agree with the app owner, instead of forcing.

**Production practice:**
- Every important app has at least 2 replicas, a PDB, and topology spread across nodes and AZs.
- Drain one node at a time and watch the pods come back Ready before the next node.
- For stateful apps (databases, Kafka), check the app's own health (for example replication status) between nodes.
- If I delete a node that is still running, the kubelet registers it again on restart, so I stop the kubelet or terminate the instance first.

**Likely follow-ups:**
- *Does cordon affect DaemonSets?* No. The DaemonSet controller tolerates the `unschedulable` taint, so DaemonSet pods can still run on cordoned nodes.
- *What is the difference between eviction and delete?* Eviction goes through the Eviction API and checks PDBs. A direct delete does not.

---

### Q40. Pods are getting Evicted — node pressure, ephemeral storage, eviction order.

**Short answer (say this first, ~20–30 sec):** The kubelet evicts pods when the node runs low on memory, disk or inodes, or PIDs, to protect the node itself. It ranks pods by whether they use more than their requests, then by priority, then by how much over the request they are. Pods can also be evicted for using more ephemeral storage than their limit. I find the reason in `kubectl describe pod`, fix the resource or disk problem, and set proper requests.

**Detailed explanation (how to explain it to the interviewer):**

**1. Find the reason:**
```bash
kubectl get pods -A --field-selector=status.phase=Failed | grep Evicted
kubectl describe pod <pod> | grep -A3 -i "reason\|message"
# Example: The node was low on resource: memory. Container app was using 1.2Gi, request is 256Mi.
kubectl describe node <node> | grep -A6 Conditions      # MemoryPressure / DiskPressure / PIDPressure
```

**2. Eviction thresholds** are in the kubelet config `/var/lib/kubelet/config.yaml` (`evictionHard`, `evictionSoft`). Linux defaults for hard eviction:
- `memory.available < 100Mi`
- `nodefs.available < 10%`, `nodefs.inodesFree < 5%`
- `imagefs.available < 15%`

Hard eviction kills right away with no grace period. Soft eviction waits for a grace period first.

**3. Eviction order (memory):**
1. Pods whose usage is **above their requests** go first. BestEffort pods have no request, so they are always above it.
2. Then by **PriorityClass**: lower priority first.
3. Then by **how far usage is above the request**.

So Guaranteed pods, and Burstable pods using less than their request, are the last to go. Setting correct requests is the best protection.

**4. Disk and ephemeral storage:**
- Before evicting for disk pressure, the kubelet first tries to free space by deleting unused images and dead containers.
- A container that goes over its `resources.limits.ephemeral-storage`, or an `emptyDir` over its `sizeLimit`, gets its pod evicted, even if the node itself is fine.
- Common disk fillers: apps writing logs to files inside the container (not stdout), big temp files, too many images. Check with `du -sh /var/lib/containerd /var/lib/kubelet /var/log/pods` on the node.

**5. Fixes:**
- Set memory requests close to real usage (request equals limit for critical apps).
- Add `ephemeral-storage` requests and limits.
- Logs go to stdout; the kubelet rotates them.
- Reserve resources for the system: `kubeReserved` and `systemReserved` in the kubelet config.
- Clean up old evicted pods: `kubectl delete pods -A --field-selector=status.phase=Failed`.

**Not the same thing:** taint-based eviction (pods removed 5 minutes after a node is NotReady), preemption (the scheduler removes lower-priority pods to place a higher-priority one), and API-initiated eviction (drain).

**Likely follow-ups:**
- *Do evicted pods come back?* If they belong to a Deployment or StatefulSet, the controller creates a new pod. The evicted pod object stays in Failed status until it is deleted or garbage collected.
- *Why was my pod evicted when the node had free memory?* Check whether it was ephemeral storage, or whether the threshold was hit for a short time during a spike.

---

### Q41. Pod or namespace stuck in Terminating — finalizers and safe force deletion.

**Short answer (say this first, ~20–30 sec):** An object stays in Terminating when something still has to happen before it is removed: a finalizer that a controller has not cleared, a node that cannot confirm the container stopped, or a long grace period. First I find the reason. Only after that, and when I understand the risk, I remove the finalizer or force delete.

**Detailed explanation (how to explain it to the interviewer):**

**Pod stuck in Terminating:**
```bash
kubectl get pod <pod> -o jsonpath='{.metadata.finalizers}{"\n"}{.metadata.deletionTimestamp}{"\n"}{.spec.nodeName}'
kubectl get node <node>                 # is the node NotReady?
```

| Cause | Fix |
|---|---|
| Node is down, kubelet cannot confirm the stop | Fix or remove the node; force delete if the node is really gone |
| A finalizer is set (by a controller or operator) | Fix the controller; as last resort remove the finalizer |
| App ignores SIGTERM with a long grace period | Wait, or fix the shutdown handling |
| Volume unmount stuck on the node | Kubelet logs, CSI driver logs |

Force delete and finalizer removal:
```bash
kubectl delete pod <pod> --grace-period=0 --force
kubectl patch pod <pod> --type=merge -p '{"metadata":{"finalizers":null}}'
```
**Risk:** force delete only removes the object from the API. If the node is actually still running the container, it keeps running. For **StatefulSets** this is dangerous: a new pod with the same identity can start while the old one still writes to the same volume, which can corrupt data. So for StatefulSets I first confirm the node is really powered off.

**Namespace stuck in Terminating:**
```bash
kubectl get ns <ns> -o json | jq '.status.conditions'
# Shows messages like "Some resources are remaining" or "Discovery failed for some groups"

kubectl api-resources --verbs=list --namespaced -o name \
  | xargs -n 1 kubectl get --show-kind --ignore-not-found -n <ns>

kubectl get apiservice | grep False
```
The two usual causes:
1. **Resources with finalizers** still in the namespace, often custom resources whose operator was already deleted. Fix: reinstall the operator so it can clean up, or remove the finalizers from those resources.
2. **An unavailable APIService**, for example a broken `metrics-server` (`v1beta1.metrics.k8s.io`). The namespace controller cannot list all resource types, so it waits. Fix the APIService or delete it if it is no longer used.

Last resort only, after cleaning up what you can:
```bash
kubectl get ns <ns> -o json | jq '.spec.finalizers = []' \
  | kubectl replace --raw "/api/v1/namespaces/<ns>/finalize" -f -
```
This can leave orphaned objects in etcd or cloud resources (like load balancers or EBS volumes) that are never cleaned up.

**Production practice:** delete in the right order: app resources first, then the operator or CRDs, then the namespace. Many "stuck" cases come from deleting the operator before its custom resources.

**Likely follow-ups:**
- *What is a finalizer?* A key in `metadata.finalizers`. The API server sets `deletionTimestamp` but does not delete the object until every finalizer is removed by its controller. Example: `kubernetes.io/pvc-protection` keeps a PVC while a pod uses it.
- *Why is a PVC stuck in Terminating?* A pod still uses it (pvc-protection). Delete or scale down that pod first.

---

### Q42. DNS issues inside the cluster — CoreDNS debugging, ndots:5, NodeLocal DNSCache.

**Short answer (say this first, ~20–30 sec):** I start from a test pod: check `/etc/resolv.conf`, then `nslookup kubernetes.default` and an external name. If internal names fail, I check the CoreDNS pods, the kube-dns Service endpoints, the Corefile and NetworkPolicies. For slow or flaky DNS, the usual causes are `ndots:5` creating many extra queries, conntrack races on UDP, and CoreDNS not scaled for the load. NodeLocal DNSCache fixes most of the latency problems.

**Detailed explanation (how to explain it to the interviewer):**

**1. Test from inside the cluster:**
```bash
kubectl run dnsutils --rm -it --image=registry.k8s.io/e2e-test-images/jessie-dnsutils:1.3 -- bash
cat /etc/resolv.conf              # nameserver = kube-dns ClusterIP, search list, options ndots:5
nslookup kubernetes.default
nslookup <svc>.<ns>.svc.cluster.local
nslookup example.com
```

**2. Check CoreDNS:**
```bash
kubectl -n kube-system get pods -l k8s-app=kube-dns -o wide
kubectl -n kube-system logs -l k8s-app=kube-dns --tail=50
kubectl -n kube-system get svc kube-dns
kubectl -n kube-system get endpointslices -l kubernetes.io/service-name=kube-dns
kubectl -n kube-system get configmap coredns -o yaml     # the Corefile
```
To see every query, I add the `log` plugin to the Corefile for a short time. Common findings: CoreDNS pods crashing (`loop` plugin detects a forwarding loop, often because the node's `/etc/resolv.conf` points to `127.0.0.53`), a wrong `forward` upstream, or a NetworkPolicy that blocks UDP/TCP 53 to kube-system.

**3. ndots:5 explained:**
The pod's resolv.conf has `options ndots:5`. Any name with **fewer than 5 dots** is treated as relative, so the resolver tries the search domains first. For `api.example.com` (2 dots), the pod first queries:
`api.example.com.<ns>.svc.cluster.local`, `api.example.com.svc.cluster.local`, `api.example.com.cluster.local` (and on EKS, `<region>.compute.internal`), and only then `api.example.com`. Each try is done for both A and AAAA records. So one lookup can become 8–10 queries, which adds latency and load.

Fixes:
- Use a trailing dot for external names: `api.example.com.`
- Lower ndots for apps that call many external names:
  ```yaml
  dnsConfig:
    options:
      - name: ndots
        value: "2"
  ```
- Use full internal names: `<svc>.<ns>.svc.cluster.local`.

**4. Intermittent 5-second timeouts:** a known Linux conntrack race when A and AAAA queries go out in parallel over UDP. One packet is dropped and the client waits 5 seconds to retry.

**5. NodeLocal DNSCache:** a DaemonSet that runs a DNS cache on every node at a link-local IP (usually `169.254.20.10`). Pods query the local cache, so there is no conntrack entry for the UDP query, cache hits are very fast, and cache misses go to CoreDNS over TCP. It also lowers CoreDNS load.

**6. Scale CoreDNS:** at least 2 replicas spread across nodes and AZs, plus autoscaling (cluster-proportional-autoscaler, or the autoscaling setting in the EKS CoreDNS add-on). On EKS, also remember the VPC DNS resolver limit of 1024 packets per second per ENI; heavy DNS traffic from one CoreDNS pod can hit it.

**Likely follow-ups:**
- *Pod DNS works but the node cannot resolve services?* Normal. Nodes use the host resolver, not CoreDNS, so `svc.cluster.local` names do not resolve on the node by default.
- *What are the pod dnsPolicy options?* `ClusterFirst` (default), `Default` (use the node's resolver), `ClusterFirstWithHostNet` (for hostNetwork pods), and `None` (only use `dnsConfig`).

---

### Q43. Deployment rollout is stuck — how do you investigate and roll back?

**Short answer (say this first, ~20–30 sec):** A rollout is stuck when the new ReplicaSet's pods never become Ready, so the old pods are not scaled down. I check `kubectl rollout status`, then the Deployment conditions and the new ReplicaSet's pods, which usually show the real problem: image pull, crash, failing readiness, or no capacity. If production is affected, I roll back first with `kubectl rollout undo` or `helm rollback`, then find the root cause.

**Detailed explanation (how to explain it to the interviewer):**

**1. See the state:**
```bash
kubectl rollout status deploy/<name> -n <ns> --timeout=60s
kubectl describe deploy <name> -n <ns>        # Conditions and events
kubectl get rs -n <ns> -l app=<name>          # old vs new ReplicaSet, desired / ready
kubectl get pods -n <ns> -l app=<name>        # new pods: Pending? CrashLoop? 0/1 Ready?
```
After `progressDeadlineSeconds` (default 600), the `Progressing` condition becomes `False` with reason `ProgressDeadlineExceeded`. Kubernetes does **not** roll back by itself; it only reports it. CI/CD tools or `helm --atomic` act on that.

**2. Common causes:**

| What I see | Cause |
|---|---|
| New pods `ImagePullBackOff` | Wrong tag, registry auth |
| New pods `CrashLoopBackOff` | Bad config, missing secret, app bug |
| New pods `Running 0/1` | Readiness probe fails (wrong path or port, dependency down) |
| New pods `Pending` | No capacity for the surge pod, quota, affinity |
| No new pods at all | ResourceQuota or admission webhook rejects them: `kubectl describe rs <new-rs>` |
| Rollout paused | `kubectl rollout resume deploy/<name>` |

**3. Roll back:**
```bash
kubectl rollout history deploy/<name>
kubectl rollout history deploy/<name> --revision=3      # see what that revision had
kubectl rollout undo deploy/<name>                      # to previous revision
kubectl rollout undo deploy/<name> --to-revision=3
```
With Helm, I roll back the release instead, so Helm's state stays correct:
```bash
helm history <release> -n <ns>
helm rollback <release> <revision> -n <ns> --wait
```
If you use `kubectl rollout undo` on a Helm-managed Deployment, the next `helm upgrade` may bring the bad version back, so in Helm environments I use `helm rollback`. In GitOps (Argo CD), the real rollback is a git revert.

**4. Prevent it:**
- `helm upgrade --install --wait --timeout 10m --atomic` (Helm 4 renames `--atomic` to `--rollback-on-failure`) so a failed release is rolled back automatically.
- Good readiness probes, `maxUnavailable: 0`, and `minReadySeconds` so a pod must stay Ready for some time.
- `revisionHistoryLimit` large enough to roll back (default 10).
- Canary or blue/green for risky changes (Argo Rollouts).

**Likely follow-ups:**
- *Does `kubectl rollout undo` roll back ConfigMaps?* No. It only changes the pod template. If the bad change was in a ConfigMap, you must roll that back too. That is one reason to use Helm, which versions the whole release.
- *How do you restart pods without a change?* `kubectl rollout restart deploy/<name>`. It adds an annotation to the pod template and does a normal rolling update.

---

### Q44. CPU throttling causing latency — how do you detect and fix it?

**Short answer (say this first, ~20–30 sec):** A CPU limit is enforced by the Linux CFS quota in 100-millisecond periods. If a container uses its quota early in the period, it is paused until the next period, even if the node has idle CPU. Average CPU looks low, but p99 latency goes up. I detect it with the cAdvisor throttling metrics or `cpu.stat`, and fix it by raising or removing CPU limits while keeping correct CPU requests.

**Detailed explanation (how to explain it to the interviewer):**

**How it works:** a limit of `500m` means 50 ms of CPU time per 100 ms period, summed over **all threads**. A Java app with 10 threads can burn 50 ms in 5 ms of wall time and then wait 95 ms. That is why multi-threaded apps (JVM, Go, Node with worker pools) suffer most, especially during GC or startup.

**Detect it:**

PromQL, percent of periods throttled:
```promql
sum by (namespace, pod, container) (rate(container_cpu_cfs_throttled_periods_total{container!=""}[5m]))
/
sum by (namespace, pod, container) (rate(container_cpu_cfs_periods_total{container!=""}[5m]))
```
kube-prometheus-stack ships the `CPUThrottlingHigh` alert (above 25% by default).

Inside the container (cgroup v2):
```bash
kubectl exec <pod> -- cat /sys/fs/cgroup/cpu.stat     # nr_periods, nr_throttled, throttled_usec
kubectl exec <pod> -- cat /sys/fs/cgroup/cpu.max      # e.g. "50000 100000" = 0.5 CPU
```
If `nr_throttled` keeps growing, the container is throttled. I compare it with latency graphs to prove the link.

**Fix:**
1. **Raise or remove the CPU limit** for latency-sensitive services. Many teams set only CPU requests and no CPU limit: requests guarantee the fair share, and extra CPU can be used when free. I keep **memory limits** always.
2. **Set requests from real usage** (p90–p95), so scheduling is correct and nodes are not overcommitted.
3. **Make the runtime limit-aware:**
   - JVM: it reads the CPU limit to size GC and thread pools. If needed, set `-XX:ActiveProcessorCount`.
   - Go: since Go 1.25 the runtime sets `GOMAXPROCS` from the CPU limit. On older versions, use `automaxprocs`.
4. **Guaranteed QoS with whole CPUs** plus the kubelet **static CPU manager policy** gives dedicated cores for very latency-sensitive apps.
5. **Scale out with HPA** when the CPU need is real load, not bursts.

| Setting | Effect |
|---|---|
| Request only | Fair share guaranteed, can burst, no throttling (risk: noisy neighbour) |
| Request = limit | Predictable, Guaranteed QoS, but throttles on bursts |
| Limit much higher than request | Bursty, overcommit risk on the node |

**Likely follow-ups:**
- *Is CPU throttling the same as OOMKill?* No. CPU is compressible, so the container is slowed down, not killed. Memory is not compressible, so going over the limit kills the container.
- *Why remove CPU limits but keep requests?* Requests control scheduling and CPU share under contention. Limits only cap usage, and that cap causes throttling even when CPU is free.

---

### Q45. Certificates in Kubernetes — checking expiry, renewing (kubeadm certs), kubeconfig, CSR approval.

**Short answer (say this first, ~20–30 sec):** On kubeadm, the CA is valid for 10 years and the component certificates for 1 year. I check them with `kubeadm certs check-expiration`, renew with `kubeadm certs renew all`, then restart the control plane static pods and update my kubeconfig from `admin.conf`. Kubelet client certificates rotate automatically. For users, I create a CertificateSigningRequest object and approve it with `kubectl certificate approve`.

**Detailed explanation (how to explain it to the interviewer):**

**1. Check expiry:**
```bash
sudo kubeadm certs check-expiration
sudo openssl x509 -in /etc/kubernetes/pki/apiserver.crt -noout -enddate -subject
# Certificate inside a kubeconfig:
kubectl config view --raw -o jsonpath='{.users[0].user.client-certificate-data}' | base64 -d | openssl x509 -noout -enddate
```
Files: `/etc/kubernetes/pki/` (CA, apiserver, front-proxy, `etcd/`), and the kubeconfigs `/etc/kubernetes/admin.conf`, `super-admin.conf` (1.29+), `controller-manager.conf`, `scheduler.conf`, `kubelet.conf`.

**2. Renew (on every control plane node):**
```bash
sudo kubeadm certs renew all
# Restart static pods so they load the new certs:
sudo mkdir -p /root/manifests-bak && sudo mv /etc/kubernetes/manifests/*.yaml /root/manifests-bak/
sleep 20 && sudo mv /root/manifests-bak/*.yaml /etc/kubernetes/manifests/
sudo cp /etc/kubernetes/admin.conf ~/.kube/config
```
`kubeadm upgrade apply` also renews certificates, so clusters that are upgraded at least once a year rarely expire. I still add a monitoring alert for expiry.

**3. Kubelet certificates:**
- Client cert: `rotateCertificates: true` in `/var/lib/kubelet/config.yaml`. The kubelet renews it automatically. The current one is `/var/lib/kubelet/pki/kubelet-client-current.pem`.
- Serving cert: if `serverTLSBootstrap: true` is set, the kubelet requests it through a CSR with signer `kubernetes.io/kubelet-serving`. These are **not auto-approved**, so I approve them:
```bash
kubectl get csr
kubectl certificate approve <csr-name>
```

**4. Create a user with a client certificate:**
```bash
openssl genrsa -out jane.key 2048
openssl req -new -key jane.key -out jane.csr -subj "/CN=jane/O=dev-team"   # CN = user, O = group
```
Then create a `CertificateSigningRequest` with `signerName: kubernetes.io/kube-apiserver-client`, `usages: ["client auth"]`, `request: <base64 of jane.csr>`, and optionally `expirationSeconds`.
```bash
kubectl certificate approve jane
kubectl get csr jane -o jsonpath='{.status.certificate}' | base64 -d > jane.crt
kubectl config set-credentials jane --client-key=jane.key --client-certificate=jane.crt --embed-certs=true
kubectl config set-context jane@kubernetes --cluster=kubernetes --user=jane
```
Then add a Role or ClusterRole binding for `jane` or the group `dev-team`.

**kubeconfig structure:** `clusters` (API URL + CA), `users` (credentials), `contexts` (cluster + user + namespace), and `current-context`.

**Important point:** client certificates cannot be revoked in Kubernetes. That is why, for people, I prefer OIDC (Keycloak, Entra ID) or IAM on EKS, and keep certificates for components and short-lived break-glass access.

**Likely follow-ups:**
- *What happens when the apiserver cert expires?* kubectl fails with `x509: certificate has expired`, and components cannot talk to each other. Renew the certs and restart the static pods.
- *Does `kubeadm certs renew` renew the CA?* No. The CA (10 years) must be rotated manually, which is a much bigger operation.

---

### Q46. Debugging tools — kubectl debug, ephemeral containers, events, logs --previous, port-forward, exec.

**Short answer (say this first, ~20–30 sec):** My main tools are `describe` and events for what Kubernetes did, `logs` (with `--previous`) for what the app said, `exec` to look inside a running container, and `port-forward` to test a pod or Service from my laptop. For minimal or distroless images I use `kubectl debug`, which adds an ephemeral container with tools, and `kubectl debug node/...` to get a shell on a node without SSH.

**Detailed explanation (how to explain it to the interviewer):**

**Events:**
```bash
kubectl events -n <ns> --for pod/<pod>
kubectl get events -n <ns> --sort-by=.lastTimestamp
kubectl get events -A --field-selector type=Warning
```

**Logs:**
```bash
kubectl logs <pod> -c <container>              # a specific container
kubectl logs <pod> --previous                  # the last crashed instance
kubectl logs <pod> -f --since=15m --tail=200
kubectl logs -l app=web --all-containers --prefix --max-log-requests=10
kubectl logs deploy/web                        # picks one pod of the Deployment
```

**exec:**
```bash
kubectl exec -it <pod> -c <container> -- sh
kubectl exec <pod> -- env ; kubectl exec <pod> -- cat /etc/resolv.conf
```

**kubectl debug — three modes:**
1. **Ephemeral container in a running pod** (stable since 1.25). Useful for distroless images:
   ```bash
   kubectl debug -it <pod> --image=nicolaka/netshoot --target=<container>
   ```
   `--target` shares the process namespace, so I can see the app's processes with `ps` and its files through `/proc/<pid>/root`. Ephemeral containers cannot be removed after they are added; they stay in the pod spec until the pod is deleted.
2. **Copy of the pod** with changes. Good for CrashLoopBackOff because I can change the command:
   ```bash
   kubectl debug <pod> -it --copy-to=<pod>-dbg --container=<container> -- sh
   kubectl debug <pod> -it --copy-to=<pod>-dbg --set-image=*=busybox --share-processes
   ```
3. **Node debugging** without SSH:
   ```bash
   kubectl debug node/<node> -it --image=ubuntu --profile=sysadmin
   chroot /host                 # the node's root filesystem is mounted at /host
   journalctl -u kubelet ; crictl ps
   ```
   Remember to delete the debug pod afterwards.

`--profile` options include `general`, `baseline`, `restricted`, `netadmin` (adds NET_ADMIN for tcpdump), and `sysadmin` (privileged).

**port-forward:**
```bash
kubectl port-forward svc/<svc> 8080:80 -n <ns>
kubectl port-forward pod/<pod> 5005:5005        # e.g. a Java remote debugger
```
It tunnels through the API server and the kubelet, so it skips Ingress, Service load balancing and most NetworkPolicies. If port-forward works but the Ingress does not, the problem is in front of the pod.

**Other useful ones:** `kubectl get pod -o yaml` to see the full spec and status, `kubectl top pod --containers`, and `kubectl cp <pod>:/path ./local` to copy out a heap dump (needs `tar` in the image).

**Security note:** `exec`, `debug` and `port-forward` are powerful. In RBAC, `pods/exec`, `pods/ephemeralcontainers` and `pods/portforward` are separate subresources, and in production I give them only to the on-call or platform role.

**Likely follow-ups:**
- *Ephemeral container vs sidecar?* A sidecar is defined at creation and restarts with the pod. An ephemeral container is added to a running pod only for debugging, has no ports or probes, and is never restarted.
- *Why does `kubectl logs` fail on a node that is NotReady?* Logs are read from the kubelet on that node. If the kubelet is down, you must read the files in `/var/log/pods` on the node.

---

### Q47. kubectl productivity — JSONPath, custom-columns, --dry-run=client -o yaml, explain, sort-by, auth can-i.

**Short answer (say this first, ~20–30 sec):** I generate YAML instead of writing it by hand, with `--dry-run=client -o yaml`. I use `kubectl explain` to check field names, and JSONPath, custom-columns and sort-by to get exactly the data I need. For RBAC, `kubectl auth can-i` with `--as` tells me quickly whether a user or service account has a permission.

**Detailed explanation (how to explain it to the interviewer):**

**Generate YAML (fast and no indentation mistakes):**
```bash
kubectl create deploy web --image=nginx:1.27 --replicas=3 --dry-run=client -o yaml > web.yaml
kubectl expose deploy web --port=80 --target-port=8080 --dry-run=client -o yaml > svc.yaml
kubectl create cm app-cfg --from-file=app.properties --dry-run=client -o yaml
kubectl create secret generic db --from-literal=pass=x --dry-run=client -o yaml
kubectl create job manual-run --from=cronjob/nightly-report     # run a CronJob now
```
`--dry-run=server` sends the request to the API server, so admission webhooks and validation run, but nothing is saved. `kubectl diff -f file.yaml` shows what would change.

**explain:**
```bash
kubectl explain pod.spec.containers.livenessProbe
kubectl explain deploy.spec.strategy --recursive
```

**JSONPath:**
```bash
kubectl get pods -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.spec.nodeName}{"\n"}{end}'
kubectl get nodes -o jsonpath='{.items[*].status.addresses[?(@.type=="InternalIP")].address}'
kubectl get secret db -o jsonpath='{.data.pass}' | base64 -d
kubectl get pods -o jsonpath='{.items[*].spec.containers[*].image}' | tr ' ' '\n' | sort -u
```

**custom-columns:**
```bash
kubectl get pods -o custom-columns=NAME:.metadata.name,NODE:.spec.nodeName,RESTARTS:.status.containerStatuses[0].restartCount,IMAGE:.spec.containers[0].image
```

**sort-by and selectors:**
```bash
kubectl get pods -A --sort-by=.status.containerStatuses[0].restartCount
kubectl get events -A --sort-by=.lastTimestamp
kubectl top pods -A --sort-by=memory
kubectl get pods -A --field-selector=status.phase!=Running
kubectl get pods -l 'app in (web,api),tier!=db'
```

**RBAC checks:**
```bash
kubectl auth can-i create deployments -n dev
kubectl auth can-i get secrets -n prod --as=system:serviceaccount:prod:app-sa
kubectl auth can-i --list --as=jane -n dev
kubectl auth whoami
```

**Daily speed-ups:** `alias k=kubectl` with shell completion, `kubectl config set-context --current --namespace=<ns>` (or kubens/kubectx), `kubectl wait --for=condition=Ready pod -l app=web --timeout=120s`, `kubectl get all,ing,cm,secret -n <ns>`, and `-w` to watch changes.

**Likely follow-ups:**
- *`kubectl apply` vs `kubectl create`?* `create` is imperative and fails if the object exists. `apply` is declarative: it creates or updates, and tracks the last applied config (or field ownership with `--server-side`).
- *How do you see all resources of a CRD?* `kubectl api-resources` to find the name and group, then `kubectl get <resource> -A`.

---

### Q48. How do you monitor a Kubernetes cluster — key metrics and alerts (kube-state-metrics, node-exporter, Prometheus)?

**Short answer (say this first, ~20–30 sec):** I monitor in layers: nodes with node-exporter, object state with kube-state-metrics, container usage with cAdvisor from the kubelet, the control plane (API server, etcd, scheduler), and the applications with RED metrics. Usually this is kube-prometheus-stack: Prometheus, Alertmanager and Grafana. I alert on user symptoms and SLO burn rates first, and on causes like disk filling or crash loops second.

**Detailed explanation (how to explain it to the interviewer):**

**Where the metrics come from:**

| Source | What it tells me | Examples |
|---|---|---|
| node-exporter (DaemonSet) | Node OS: CPU, memory, disk, network | `node_filesystem_avail_bytes`, `node_memory_MemAvailable_bytes` |
| kube-state-metrics | Desired vs actual state of objects | `kube_pod_container_status_restarts_total`, `kube_deployment_status_replicas_available` |
| cAdvisor (kubelet) | Container usage | `container_memory_working_set_bytes`, `container_cpu_usage_seconds_total` |
| Control plane | API server, etcd, scheduler health | `apiserver_request_total`, `etcd_server_has_leader` |
| Applications | Rate, errors, duration (RED) | `http_requests_total`, latency histograms |

metrics-server is different: it gives only current CPU and memory for `kubectl top` and HPA. It is not a monitoring system.

**Alerts I always have:**
```promql
# Pod crash looping
increase(kube_pod_container_status_restarts_total[15m]) > 3
# Node not ready
kube_node_status_condition{condition="Ready",status="true"} == 0
# Deployment missing replicas
kube_deployment_status_replicas_available < kube_deployment_spec_replicas
# Disk will fill in 24h
predict_linear(node_filesystem_avail_bytes{fstype!~"tmpfs"}[6h], 24*3600) < 0
# PVC almost full
kubelet_volume_stats_available_bytes / kubelet_volume_stats_capacity_bytes < 0.10
# OOMKilled containers
kube_pod_container_status_last_terminated_reason{reason="OOMKilled"} == 1
# etcd has no leader
etcd_server_has_leader == 0
```
Plus: API server 5xx rate and latency, etcd fsync latency and DB size, CPU throttling, certificate expiry, Pending pods for a long time, and job failures.

**SRE practice (good for this interviewer):**
- Define **SLIs and SLOs** for user-facing services, for example 99.9% of requests succeed in under 300 ms.
- Use **multi-window burn-rate alerts** (for example a fast burn over 1 hour and 5 minutes, and a slow burn over 6 hours and 30 minutes) instead of fixed thresholds. They page only when the error budget is really at risk.
- **Page** only on user impact. Cause-based alerts (disk at 80%) go to a ticket or chat channel.
- Every alert has a runbook link and an owner.

**Operations:** Prometheus has limited retention, so for long term and HA I use Thanos, Mimir, or Amazon Managed Service for Prometheus. I watch label cardinality, because high-cardinality labels (user IDs, request IDs) can crash Prometheus. On EKS, CloudWatch Container Insights is another option, and EKS can expose control plane metrics.

**Likely follow-ups:**
- *Why both kube-state-metrics and cAdvisor?* kube-state-metrics reports what Kubernetes thinks (desired replicas, pod phase). cAdvisor reports what containers actually use. You need both to compare.
- *How do you monitor the monitoring?* A "Watchdog" alert that always fires, sent to an external dead-man's-switch service. If it stops arriving, the alerting pipeline is broken.

---

### Q49. Logging architecture in Kubernetes (stdout, Fluent Bit DaemonSet, EFK/CloudWatch, log rotation).

**Short answer (say this first, ~20–30 sec):** Apps write logs to stdout and stderr. The container runtime saves them as files on the node under `/var/log/pods`, and the kubelet rotates them. A Fluent Bit DaemonSet on every node tails those files, adds Kubernetes metadata like namespace, pod and labels, and ships them to a central backend such as Elasticsearch/OpenSearch with Kibana, CloudWatch Logs, or Loki. Logs must leave the node, because pod logs are lost when a pod is deleted or a node is replaced.

**Detailed explanation (how to explain it to the interviewer):**

**1. On the node:**
- The runtime (containerd) writes each container's stdout/stderr to `/var/log/pods/<namespace>_<pod>_<uid>/<container>/0.log`. `/var/log/containers/*.log` has symlinks to these files with easy names.
- `kubectl logs` reads these files through the kubelet.
- **Rotation** is done by the kubelet, set in `/var/lib/kubelet/config.yaml`: `containerLogMaxSize` (default `10Mi`) and `containerLogMaxFiles` (default `5`). `kubectl logs` shows only the latest file, so older lines are only in the central system.
- Node components (kubelet, containerd) log to journald: `journalctl -u kubelet`.

**2. Collection, node-level agent pattern:**
```
App (stdout) -> /var/log/pods -> Fluent Bit DaemonSet -> filter (k8s metadata, parse JSON) -> backend
```
- Fluent Bit mounts `/var/log` with `hostPath`, uses the `tail` input on `/var/log/containers/*.log`, and the `kubernetes` filter calls the API server to add pod labels and annotations.
- Outputs: `es`/`opensearch`, `cloudwatch_logs`, `loki`, `kafka`, `s3`.
- Fluent Bit is light (C). Fluentd is heavier but has more plugins. Some setups use Fluent Bit on nodes and Fluentd or Kafka as an aggregator.

**3. Settings that matter in production:**
- **Multiline parsing** for Java stack traces, otherwise each line becomes a separate log event.
- **Buffering:** `storage.type filesystem` and `Mem_Buf_Limit` so a backend outage does not lose logs or eat node memory.
- **Structured JSON logs** from apps, with a trace ID or correlation ID, so searching across services is easy.
- Resource requests and limits on the DaemonSet, and a toleration so it runs on all nodes.
- **Retention and cost:** index lifecycle policies in OpenSearch, log group retention in CloudWatch. Drop noisy debug logs at the agent.
- Mask secrets and personal data. This matters a lot in banking.

**4. Other patterns:**
- **Sidecar:** for legacy apps that only write to files. A sidecar tails the file to its own stdout, or ships it directly.
- **App sends directly to the backend:** simple, but couples the app to the logging system. I avoid it.

**5. EKS specifics:**
- Control plane logs (`api`, `audit`, `authenticator`, `controllerManager`, `scheduler`) are enabled in the cluster logging config and go to CloudWatch Logs:
  ```bash
  aws eks update-cluster-config --name <cluster> \
    --logging '{"clusterLogging":[{"types":["api","audit","authenticator"],"enabled":true}]}'
  ```
- For containers, the CloudWatch Observability add-on (Container Insights with Fluent Bit) or the aws-for-fluent-bit chart.
- On kubeadm clusters, the audit log is configured with `--audit-policy-file` and `--audit-log-path` in the API server manifest.

**Likely follow-ups:**
- *Why not write logs to a file in the container?* The file is lost on restart, it fills ephemeral storage (leading to eviction), and `kubectl logs` and node agents cannot see it.
- *Fluent Bit is using too much memory. What do you do?* Set `Mem_Buf_Limit`, switch to filesystem buffering, check whether the backend is slow (backpressure), and set limits on the DaemonSet.

---

### Q50. How do you do capacity planning and right-sizing for a cluster?

**Short answer (say this first, ~20–30 sec):** I compare what pods request with what they really use, because scheduling is based on requests but cost and risk are based on usage. I right-size requests from real p90–p95 usage, using Prometheus data or VPA recommendations, then size the node pools with headroom for one node or one AZ failure. Autoscaling with HPA for pods and Karpenter or Cluster Autoscaler for nodes handles the daily changes, and I review it regularly.

**Detailed explanation (how to explain it to the interviewer):**

**1. Measure the gap between requests and usage:**
```bash
kubectl top nodes ; kubectl top pods -A --sort-by=cpu
kubectl describe node <node> | grep -A8 "Allocated resources"
```
```promql
# CPU requested vs used, per namespace
sum by (namespace) (kube_pod_container_resource_requests{resource="cpu"})
sum by (namespace) (rate(container_cpu_usage_seconds_total{container!=""}[5m]))
# p95 memory usage of a container over 7 days
quantile_over_time(0.95, container_memory_working_set_bytes{container="app"}[7d])
```
If requests are much higher than usage, we pay for idle nodes. If usage is higher than requests, we get noisy neighbours, throttling and evictions.

**2. Right-size workloads:**
- **CPU request** close to p90–p95 usage. CPU limit is often not set for latency-sensitive services (see Q44).
- **Memory request** close to peak, and **memory limit** with about 20–30% headroom, or equal to the request for critical services.
- **VPA in recommendation mode** (`updateMode: "Off"`) or Goldilocks to get suggestions without restarting pods. Since 1.33, in-place pod resize (beta) can change resources without recreating the pod.
- Do not use VPA and HPA on the same CPU or memory metric.

**3. Size the cluster:**
- Work with **allocatable**, not raw capacity (kube-reserved, system-reserved and the eviction threshold are already removed).
- **Headroom for failure:** the cluster must survive losing one node (N+1) and, for multi-AZ, losing one AZ. With 3 AZs, each AZ should run at most about 66% of what the cluster can hold.
- **Other limits:** max pods per node and, on EKS, IP addresses per node and per subnet (VPC CNI). Prefix delegation helps with this.
- **Node shape:** bigger nodes waste less to DaemonSets and system reserve, but a single node failure hurts more.

**4. Autoscaling and cost:**
- **HPA** on CPU or custom metrics (requests per second, queue length).
- **Karpenter** picks instance types to fit pending pods, and **consolidation** removes or replaces under-used nodes. Spot for stateless, fault-tolerant workloads. NodePool limits and disruption budgets keep it safe.
- **ResourceQuotas and LimitRanges** per namespace, so one team cannot take the whole cluster and pods without requests get defaults.
- **Cost visibility:** Kubecost or OpenCost to show cost per namespace or team.

**5. Planning for growth:** I look at trends over weeks (growth in requests, nodes and pods), planned launches, and peak events like month-end batch jobs in banking. I also check control plane limits like etcd size, and on-prem, physical hardware lead times, because on-prem nodes cannot be added in minutes like on AWS.

**Likely follow-ups:**
- *What happens if pods have no requests?* They are BestEffort: the scheduler places them anywhere, they are evicted first under pressure, and capacity planning becomes guesswork. A LimitRange with default requests prevents this.
- *How does Karpenter consolidation decide to remove a node?* If the pods on that node can fit on other nodes, or on a cheaper replacement, it cordons, drains (respecting PDBs and disruption budgets) and removes the node.
