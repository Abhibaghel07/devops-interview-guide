# Kubernetes - Cheat Sheet

One-page revision. For details see [01-Concepts.md](01-Concepts.md). Back to [README.md](README.md).

---

## kubectl commands

| Task | Command |
|---|---|
| Current context / switch | `kubectl config get-contexts` / `kubectl config use-context <ctx>` |
| Set default namespace | `kubectl config set-context --current --namespace=<ns>` |
| Explain a field | `kubectl explain deploy.spec.strategy --recursive` |
| List everything in a namespace | `kubectl get all -n <ns>` |
| Wide output / all namespaces | `kubectl get pods -o wide -A` |
| Filter by label | `kubectl get pods -l app=web,env!=prod` |
| Watch | `kubectl get pods -w` |
| Full YAML of live object | `kubectl get deploy web -o yaml` |
| JSONPath | `kubectl get pod p -o jsonpath='{.status.podIP}'` |
| Sort | `kubectl get events --sort-by=.lastTimestamp` |
| Generate YAML | `kubectl create deploy web --image=nginx:1.27 --dry-run=client -o yaml` |
| Apply / preview / delete | `kubectl apply -f f.yaml` / `kubectl diff -f f.yaml` / `kubectl delete -f f.yaml` |
| Apply a folder / Kustomize | `kubectl apply -f dir/` / `kubectl apply -k overlay/` |
| Describe (events) | `kubectl describe pod <pod>` |
| Logs | `kubectl logs <pod> -c <ctr> --previous --since=10m -f` |
| Logs of all Pods by label | `kubectl logs -l app=web --all-containers --prefix` |
| Shell into container | `kubectl exec -it <pod> -- sh` |
| Debug container | `kubectl debug -it <pod> --image=busybox:1.36 --target=<ctr>` |
| Debug node | `kubectl debug node/<node> -it --image=busybox:1.36` |
| Port forward | `kubectl port-forward svc/web 8080:80` |
| Copy file | `kubectl cp <pod>:/path ./local` |
| Scale | `kubectl scale deploy web --replicas=5` |
| Update image | `kubectl set image deploy/web nginx=nginx:1.27-alpine` |
| Rollout status / history | `kubectl rollout status deploy/web` / `kubectl rollout history deploy/web` |
| Rollback | `kubectl rollout undo deploy/web --to-revision=2` |
| Restart Pods | `kubectl rollout restart deploy/web` |
| Expose | `kubectl expose deploy web --port=80 --target-port=8080` |
| Endpoints | `kubectl get endpointslices -l kubernetes.io/service-name=web` |
| Autoscale | `kubectl autoscale deploy web --cpu-percent=60 --min=2 --max=10` |
| Resource usage | `kubectl top nodes` / `kubectl top pods -A --sort-by=memory` |
| Cordon / drain / uncordon | `kubectl cordon n1` / `kubectl drain n1 --ignore-daemonsets --delete-emptydir-data` / `kubectl uncordon n1` |
| Taint / untaint | `kubectl taint node n1 k=v:NoSchedule` / `kubectl taint node n1 k=v:NoSchedule-` |
| Label / annotate | `kubectl label pod p tier=fe` / `kubectl annotate deploy web note=x` |
| RBAC check | `kubectl auth can-i delete pods -n ns --as=system:serviceaccount:ns:sa` |
| Who am I | `kubectl auth whoami` |
| SA token | `kubectl create token <sa> -n <ns> --duration=1h` |
| Secret decode | `kubectl get secret s -o jsonpath='{.data.key}' \| base64 -d` |
| Run a test Pod | `kubectl run t --rm -it --image=busybox:1.36 --restart=Never -- sh` |
| Trigger CronJob now | `kubectl create job manual --from=cronjob/<name>` |
| Wait for condition | `kubectl wait --for=condition=ready pod -l app=web --timeout=60s` |
| Force delete stuck Pod | `kubectl delete pod p --grace-period=0 --force` (last resort) |
| API resources | `kubectl api-resources --namespaced=true` |

Helm: `helm install r chart -f values.yaml`, `helm upgrade --install r chart --atomic --wait`, `helm history r`, `helm rollback r 2`, `helm template`, `helm get values r`, `helm uninstall r`.

---

## Debugging flow

```text
1. kubectl get <obj> -o wide        -> STATUS, READY, RESTARTS, NODE, AGE
2. kubectl describe <obj>           -> Events at the bottom (the answer is usually here)
3. kubectl logs <pod> [--previous]  -> app errors, crashed run
4. kubectl get svc,endpointslices   -> does the Service have ready endpoints? ports right?
5. kubectl describe node <node>     -> Conditions, taints, Allocated resources, pressure
6. deeper: exec / debug / port-forward / events -A / kubelet logs / crictl
```

| Symptom | First command | Usual causes |
|---|---|---|
| `Pending` | `describe pod` -> Events | Insufficient CPU/memory, taints, nodeSelector/affinity, PVC unbound, scheduler down |
| `ContainerCreating` (long) | `describe pod` | Image pulling, volume mount/attach error, CNI not ready, Secret/ConfigMap missing |
| `ImagePullBackOff` / `ErrImagePull` | `describe pod` | Wrong name/tag, private registry without pull secret, rate limit, network |
| `CrashLoopBackOff` | `logs --previous`, `describe` | App error, bad config, wrong command, liveness probe, OOM |
| `CreateContainerConfigError` | `describe pod` | Missing ConfigMap/Secret or key |
| `OOMKilled` | `describe` -> Last State | Memory limit too low, leak, heap size |
| `Running` but `0/1` | `describe` -> readiness | Readiness probe failing |
| `Evicted` | `describe pod`, `describe node` | Node memory/disk pressure |
| `Terminating` forever | `get -o yaml` -> finalizers | Finalizers, node unreachable, stuck volume |
| Service not reachable | `get endpointslices` | Selector mismatch, not ready, wrong targetPort, NetworkPolicy, DNS |
| Node `NotReady` | `describe node`, `journalctl -u kubelet` | kubelet/runtime down, CNI, disk full, network, certificates |

---

## Container exit codes

| Exit code | Meaning | Typical cause |
|---|---|---|
| 0 | Success | Process finished (bad for a long-running app: it exited) |
| 1 | General app error | Exception, bad config |
| 2 | Misuse of shell builtin / bad args | Wrong command arguments |
| 126 | Command cannot execute | Permission denied, not executable |
| 127 | Command not found | Wrong `command`, missing binary in image |
| 128+N | Killed by signal N | See below |
| 130 | SIGINT (2) | Ctrl+C |
| 134 | SIGABRT (6) | App aborted |
| 137 | SIGKILL (9) | **OOMKilled** or killed after grace period |
| 139 | SIGSEGV (11) | Segmentation fault |
| 143 | SIGTERM (15) | Normal graceful stop request |

---

## Service types

| Type | Reachable from | How | Use case |
|---|---|---|---|
| ClusterIP (default) | Inside cluster | Virtual IP + DNS name | Service-to-service |
| NodePort | Outside, via `<nodeIP>:30000-32767` | Opens port on every node (+ ClusterIP) | Labs, simple on-prem |
| LoadBalancer | Outside, via cloud LB | Cloud LB -> NodePort -> Pods | Expose TCP/UDP apps, ingress controller |
| Headless (`clusterIP: None`) | Inside cluster | DNS returns Pod IPs, no proxy | StatefulSets, clustered DBs |
| ExternalName | Inside cluster | DNS CNAME to external name | Alias to external service |

Ingress / Gateway API = HTTP(S) L7 routing (host, path, TLS) in front of Services.

---

## Probes

| Probe | Question | On failure | Use for |
|---|---|---|---|
| startupProbe | Has the app finished starting? | Restart after `failureThreshold x periodSeconds`; blocks other probes until success | Slow-starting apps |
| readinessProbe | Can it take traffic now? | Removed from Service endpoints, **no restart** | Warm-up, dependency down, overload |
| livenessProbe | Is it stuck / dead? | Container **restarted** | Deadlocks, hung process |

Mechanisms: `httpGet` (200-399 = success), `tcpSocket`, `exec` (exit 0 = success), `grpc`.
Defaults: `periodSeconds: 10`, `timeoutSeconds: 1`, `failureThreshold: 3`, `successThreshold: 1`.
Rule: liveness checks only the process itself, never external dependencies.

---

## QoS classes

| Class | Rule | Eviction order |
|---|---|---|
| Guaranteed | Every container: CPU and memory requests = limits | Last |
| Burstable | At least one request or limit set, not Guaranteed | Middle |
| BestEffort | No requests or limits at all | First |

CPU over limit = throttled. Memory over limit = OOMKilled (137). Scheduler uses **requests**.

---

## Workload picker

| Need | Use |
|---|---|
| Stateless web/API | Deployment |
| Stable name + own disk per replica | StatefulSet + headless Service |
| One Pod per node | DaemonSet |
| Run to completion | Job |
| Run on schedule | CronJob |
| Scale on load | HPA (Pods) + Cluster Autoscaler / Karpenter (nodes) |
| Right-size requests | VPA (recommend mode) |
| Protect during drains | PodDisruptionBudget |

## Scheduling quick map

| Tool | Effect |
|---|---|
| nodeSelector | Hard: only nodes with label |
| nodeAffinity | Hard or soft, expressions |
| podAffinity / podAntiAffinity | Near / away from other Pods per topologyKey |
| taints + tolerations | Node repels Pods without toleration |
| topologySpreadConstraints | Even spread across zones/nodes (maxSkew) |
| PriorityClass | Preempt lower priority Pods |

## Stable apiVersions (1.30+)

`v1` (Pod, Service, ConfigMap, Secret, PVC, PV, Namespace, ServiceAccount), `apps/v1` (Deployment, StatefulSet, DaemonSet, ReplicaSet), `batch/v1` (Job, CronJob), `networking.k8s.io/v1` (Ingress, NetworkPolicy, IngressClass), `autoscaling/v2` (HPA), `policy/v1` (PDB), `rbac.authorization.k8s.io/v1`, `storage.k8s.io/v1` (StorageClass), `scheduling.k8s.io/v1` (PriorityClass), `apiextensions.k8s.io/v1` (CRD), `gateway.networking.k8s.io/v1` (Gateway, HTTPRoute - installed as CRDs).

---

## 10 things to remember before an interview

1. Kubernetes is **declarative**: controllers run reconciliation loops to make actual state match desired state stored in etcd via the API server.
2. Know the **kubectl apply flow**: kubectl -> API server (authn, authz, admission, validation) -> etcd -> Deployment controller -> ReplicaSet -> Pods -> scheduler -> kubelet -> CRI/CNI/CSI -> probes -> endpoints.
3. **Only the API server talks to etcd**. Back up etcd on self-managed clusters; etcd needs a quorum (3 or 5 members).
4. The **scheduler uses requests**, not usage. Memory over limit = OOMKilled 137; CPU over limit = throttling.
5. **Readiness** controls traffic, **liveness** controls restarts, **startup** protects slow starts. Never point liveness at external dependencies.
6. **Zero downtime** = replicas >= 2, `maxUnavailable: 0`, readiness probe, preStop sleep + graceful shutdown, PDB, backward-compatible DB changes.
7. **Service with no endpoints** = label selector mismatch or Pods not ready. Check `kubectl get endpointslices` first.
8. **Secrets are base64, not encrypted** by default. Add encryption at rest, RBAC, and an external secret manager.
9. **RBAC** is allow-only: Role/RoleBinding are namespaced, ClusterRole/ClusterRoleBinding are cluster-wide. **NetworkPolicy** needs a CNI that enforces it; default deny plus allow DNS.
10. **Upgrades**: one minor version at a time, control plane first, check deprecated APIs, back up etcd, drain nodes with PDBs in place, upgrade add-ons.
