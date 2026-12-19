# Kubernetes - Labs and Practice

All labs run on a free local cluster. We use **kind** (Kubernetes in Docker) because it supports multi-node clusters and starts fast. Notes for **minikube** are given where commands differ.

Back to the module index: [README.md](README.md)

---

## Before you start

### Install the tools

| Tool | Check command | Install docs |
|---|---|---|
| Docker (or Podman) | `docker version` | https://docs.docker.com/get-docker/ |
| kubectl | `kubectl version --client` | https://kubernetes.io/docs/tasks/tools/ |
| kind (v0.24 or newer) | `kind version` | https://kind.sigs.k8s.io/docs/user/quick-start/ |
| helm (v3 or newer) | `helm version` | https://helm.sh/docs/intro/install/ |
| minikube (optional) | `minikube version` | https://minikube.sigs.k8s.io/docs/start/ |

Give Docker at least 4 CPUs and 6 GB of memory.

### Rules for every lab

- Work in a fresh folder, for example `~/k8s-labs`. Save every YAML into a file before applying it.
- Read the **Expected result** before you run the commands, so you know what "good" looks like.
- Always do **Break it & fix it**. Write down the error message you saw. You will meet it again at work.
- Clean up at the end of each lab unless the next lab says to keep things.

### Lab list

| # | Lab | Main concepts |
|---|---|---|
| 1 | Create a multi-node cluster | kind, nodes, kube-system |
| 2 | Deploy nginx | Pod, Deployment, ReplicaSet, self-healing |
| 3 | Expose with Services | ClusterIP, NodePort, DNS, endpoints |
| 4 | Scale, rolling update and rollback | rollout, revisions |
| 5 | ConfigMap and Secret | env vars, volumes |
| 6 | Readiness and liveness probes | break readiness, fix it |
| 7 | OOMKilled | memory limits, exit code 137 |
| 8 | Pending Pods | requests, taints, scheduling |
| 9 | HPA with metrics-server | autoscaling |
| 10 | Persistent storage | PVC, StorageClass, StatefulSet |
| 11 | Ingress | Ingress controller, host/path routing |
| 12 | RBAC read-only user | Role, RoleBinding, ServiceAccount |
| 13 | NetworkPolicy default deny | zero-trust networking |
| 14 | Helm | chart create, install, upgrade, rollback |
| 15 | Upgrade and etcd backup overview | kubeadm (read-only) |

---

## Lab 1 - Create a multi-node cluster

**Goal:** Create a local cluster with 1 control plane and 2 workers, and look at its components.

**Steps:**

1. Create a cluster config file `kind-config.yaml`:
```yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
name: lab
nodes:
  - role: control-plane
    kubeadmConfigPatches:
      - |
        kind: InitConfiguration
        nodeRegistration:
          kubeletExtraArgs:
            node-labels: "ingress-ready=true"
    extraPortMappings:
      - containerPort: 80
        hostPort: 80
        protocol: TCP
      - containerPort: 443
        hostPort: 443
        protocol: TCP
      - containerPort: 30080
        hostPort: 30080
        protocol: TCP
  - role: worker
  - role: worker
```
The port mappings are used later for NodePort (Lab 3) and Ingress (Lab 11).

2. Create the cluster and check it:
```bash
kind create cluster --config kind-config.yaml
kubectl cluster-info --context kind-lab
kubectl get nodes -o wide
kubectl get pods -n kube-system -o wide
kubectl api-resources | head -20
```

3. Look inside a node (it is a Docker container):
```bash
docker ps --filter name=lab
docker exec -it lab-control-plane bash
#   ls /etc/kubernetes/manifests       -> static Pod files for the control plane
#   crictl ps                          -> containers on this node
#   systemctl status kubelet --no-pager
#   exit
```

minikube alternative: `minikube start --nodes 3 --cpus 2 --memory 4g -p lab`.

**Expected result:**
- 3 nodes in `Ready` state: `lab-control-plane`, `lab-worker`, `lab-worker2`.
- In `kube-system` you see `etcd-lab-control-plane`, `kube-apiserver-...`, `kube-controller-manager-...`, `kube-scheduler-...`, `coredns-...` (2), `kube-proxy-...` (one per node), `kindnet-...` (CNI, one per node).
- `/etc/kubernetes/manifests` contains `etcd.yaml`, `kube-apiserver.yaml`, `kube-controller-manager.yaml`, `kube-scheduler.yaml`.

**Break it & fix it:**
- Break: move the scheduler manifest out of the static Pod folder, then create a Pod.
```bash
docker exec lab-control-plane mv /etc/kubernetes/manifests/kube-scheduler.yaml /root/
kubectl run test --image=nginx:1.27
kubectl get pod test        # stays Pending, NODE is <none>
kubectl describe pod test   # no "Scheduled" event at all
```
- Fix: put it back. The kubelet restarts the scheduler, and the Pod gets scheduled.
```bash
docker exec lab-control-plane mv /root/kube-scheduler.yaml /etc/kubernetes/manifests/
kubectl get pod test -w
kubectl delete pod test
```
- Lesson: Pending with **no events** often means the scheduler itself is not running.

---

## Lab 2 - Deploy nginx

**Goal:** Run a bare Pod and a Deployment, and see self-healing.

**Steps:**

1. Run a bare Pod and delete it:
```bash
kubectl run solo --image=nginx:1.27
kubectl get pod solo -o wide
kubectl delete pod solo
kubectl get pods                 # gone forever - nothing recreates it
```

2. Generate Deployment YAML and save it as `web.yaml`:
```bash
kubectl create deployment web --image=nginx:1.27 --replicas=3 --dry-run=client -o yaml > web.yaml
```
Edit it to look like this:
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
  labels:
    app: web
spec:
  replicas: 3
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
          resources:
            requests:
              cpu: 50m
              memory: 64Mi
            limits:
              memory: 128Mi
```

3. Apply and inspect the hierarchy:
```bash
kubectl apply -f web.yaml
kubectl get deploy,rs,pods -l app=web -o wide
kubectl describe deployment web
```

4. Test self-healing:
```bash
kubectl delete pod -l app=web --wait=false
kubectl get pods -l app=web -w      # new Pods appear; press Ctrl+C
```

5. Look inside a Pod:
```bash
POD=$(kubectl get pod -l app=web -o jsonpath='{.items[0].metadata.name}')
kubectl logs $POD
kubectl exec -it $POD -- sh -c 'nginx -v; hostname -i'
kubectl get pod $POD -o yaml | less    # compare spec and status
```

**Expected result:**
- The bare Pod is not recreated.
- The Deployment owns one ReplicaSet (name `web-<hash>`), which owns 3 Pods (`web-<hash>-<random>`), spread across workers.
- Deleted Pods are replaced in seconds with new names and new IPs.

**Break it & fix it:**
- Break: change a Pod's label so it no longer matches the selector.
```bash
kubectl label pod $POD app=debug --overwrite
kubectl get pods --show-labels
```
- What happens: the ReplicaSet sees only 2 matching Pods and creates a new one. The relabeled Pod is now an orphan and keeps running (useful for debugging a live Pod without traffic).
- Fix: delete the orphan Pod: `kubectl delete pod $POD`.

Keep the `web` Deployment for Lab 3.

---

## Lab 3 - Expose with Services

**Goal:** Reach the Deployment through ClusterIP and NodePort Services and use DNS.

**Steps:**

1. Create a ClusterIP Service `web-svc.yaml`:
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
```
```bash
kubectl apply -f web-svc.yaml
kubectl get svc web
kubectl get endpointslices -l kubernetes.io/service-name=web
```

2. Test from inside the cluster with DNS:
```bash
kubectl run client --rm -it --image=busybox:1.36 --restart=Never -- sh
#   nslookup web
#   wget -qO- http://web | head -5
#   wget -qO- http://web.default.svc.cluster.local | head -5
#   cat /etc/resolv.conf
#   exit
```

3. Create a NodePort Service `web-nodeport.yaml`:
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
```bash
kubectl apply -f web-nodeport.yaml
curl -s http://localhost:30080 | head -5
```
minikube alternative: `minikube service web-nodeport -p lab --url`.

4. Use port-forward (works for any Service type):
```bash
kubectl port-forward svc/web 8080:80
# in another terminal: curl -s http://localhost:8080 | head -5
```

**Expected result:**
- The Service has a ClusterIP from the service CIDR, and the EndpointSlice lists 3 Pod IPs.
- `nslookup web` returns the ClusterIP. `wget` returns the nginx welcome page.
- `curl localhost:30080` returns the nginx welcome page.

**Break it & fix it:**
- Break: introduce a selector typo.
```bash
kubectl patch svc web -p '{"spec":{"selector":{"app":"wbe"}}}'
kubectl get endpointslices -l kubernetes.io/service-name=web     # no endpoints
kubectl run client --rm -it --image=busybox:1.36 --restart=Never -- wget -qO- -T 3 http://web
#   -> times out / connection refused
```
- Fix:
```bash
kubectl patch svc web -p '{"spec":{"selector":{"app":"web"}}}'
kubectl get endpointslices -l kubernetes.io/service-name=web     # 3 endpoints back
```
- Second break: set `targetPort: 8080` (nginx listens on 80). Endpoints exist, but connections are refused. Lesson: endpoints existing does not prove the port is right.

Keep `web` and the `web` Service for Lab 4.

---

## Lab 4 - Scale, rolling update and rollback

**Goal:** Scale a Deployment, roll out a new version, watch the rollout, and roll back a bad version.

**Steps:**

1. Scale:
```bash
kubectl scale deployment web --replicas=5
kubectl get pods -l app=web
kubectl scale deployment web --replicas=3
```

2. Make the rollout safe and visible:
```bash
kubectl patch deployment web -p '{"spec":{"strategy":{"rollingUpdate":{"maxSurge":1,"maxUnavailable":0}},"minReadySeconds":5}}'
```

3. Roll out a new version and watch:
```bash
kubectl set image deployment/web nginx=nginx:1.27-alpine
kubectl annotate deployment/web kubernetes.io/change-cause="nginx 1.27-alpine" --overwrite
kubectl rollout status deployment/web
kubectl get rs -l app=web           # old RS at 0, new RS at 3
kubectl rollout history deployment/web
```

4. Roll out a bad version:
```bash
kubectl set image deployment/web nginx=nginx:does-not-exist
kubectl annotate deployment/web kubernetes.io/change-cause="bad tag" --overwrite
kubectl rollout status deployment/web --timeout=60s     # does not finish
kubectl get pods -l app=web                              # 1 new Pod in ImagePullBackOff, 3 old still Running
```

5. Roll back:
```bash
kubectl rollout undo deployment/web
kubectl rollout status deployment/web
kubectl rollout history deployment/web
kubectl get deployment web -o jsonpath='{.spec.template.spec.containers[0].image}{"\n"}'
```

6. Roll back to a specific revision:
```bash
kubectl rollout history deployment/web --revision=1
kubectl rollout undo deployment/web --to-revision=1
```

**Expected result:**
- Scaling does not create new revisions; image changes do.
- With `maxUnavailable: 0`, the bad rollout leaves all 3 old Pods serving traffic. Users are not affected.
- After undo, the image is `nginx:1.27-alpine` again.

**Break it & fix it:**
- Break: set `maxUnavailable: 3` and `maxSurge: 0`, then deploy the bad tag again.
```bash
kubectl patch deployment web -p '{"spec":{"strategy":{"rollingUpdate":{"maxSurge":0,"maxUnavailable":3}}}}'
kubectl set image deployment/web nginx=nginx:does-not-exist
kubectl get pods -l app=web       # all old Pods gone, no Pod is serving
```
- Fix: `kubectl rollout undo deployment/web`, then restore `maxSurge: 1, maxUnavailable: 0`.
- Lesson: rollout settings decide whether a bad release is an outage or a non-event.

Clean up: `kubectl delete deployment web; kubectl delete svc web web-nodeport`.

---

## Lab 5 - ConfigMap and Secret

**Goal:** Inject configuration as environment variables and files, and see how updates behave.

**Steps:**

1. Create a ConfigMap and a Secret:
```bash
kubectl create configmap app-config --from-literal=LOG_LEVEL=info --from-literal=GREETING=hello
kubectl create secret generic app-secret --from-literal=DB_PASSWORD='S3cr3t!'
kubectl get secret app-secret -o yaml
kubectl get secret app-secret -o jsonpath='{.data.DB_PASSWORD}' | base64 -d; echo
```

2. Create `config-pod.yaml`:
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: config-demo
spec:
  containers:
    - name: app
      image: busybox:1.36
      command: ["sh", "-c", "while true; do echo \"env=$GREETING file=$(cat /etc/app/GREETING)\"; sleep 5; done"]
      envFrom:
        - configMapRef:
            name: app-config
      env:
        - name: DB_PASSWORD
          valueFrom:
            secretKeyRef:
              name: app-secret
              key: DB_PASSWORD
      volumeMounts:
        - name: cfg
          mountPath: /etc/app
          readOnly: true
        - name: sec
          mountPath: /etc/secret
          readOnly: true
  volumes:
    - name: cfg
      configMap:
        name: app-config
    - name: sec
      secret:
        secretName: app-secret
        defaultMode: 0400
```
```bash
kubectl apply -f config-pod.yaml
kubectl logs config-demo --tail=2
kubectl exec config-demo -- sh -c 'echo $DB_PASSWORD; ls -l /etc/secret'
```

3. Update the ConfigMap and watch:
```bash
kubectl create configmap app-config --from-literal=LOG_LEVEL=debug --from-literal=GREETING=bonjour \
  --dry-run=client -o yaml | kubectl apply -f -
kubectl logs config-demo -f       # wait up to about 60-90 seconds
```

**Expected result:**
- The Secret value is only base64-encoded and easy to decode.
- After the update, the **file** shows `bonjour`, but the **env var** still shows `hello`.
- Env vars change only when the container restarts (for Deployments: `kubectl rollout restart`).

**Break it & fix it:**
- Break: reference a key that does not exist.
```bash
kubectl run broken --image=busybox:1.36 --restart=Never \
  --overrides='{"spec":{"containers":[{"name":"broken","image":"busybox:1.36","command":["sleep","3600"],"env":[{"name":"X","valueFrom":{"configMapKeyRef":{"name":"app-config","key":"MISSING"}}}]}]}}'
kubectl get pod broken             # CreateContainerConfigError
kubectl describe pod broken | tail -5
```
- Fix: add the key to the ConfigMap (or mark the reference `optional: true`). The kubelet retries and the Pod starts.
```bash
kubectl patch configmap app-config -p '{"data":{"MISSING":"now-present"}}'
kubectl get pod broken -w
```

Clean up: `kubectl delete pod config-demo broken; kubectl delete cm app-config; kubectl delete secret app-secret`.

---

## Lab 6 - Readiness and liveness probes

**Goal:** See how readiness controls traffic and liveness controls restarts. Break readiness and fix it.

**Steps:**

1. Create `probe-app.yaml`:
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: probe-app
spec:
  replicas: 2
  selector:
    matchLabels:
      app: probe-app
  template:
    metadata:
      labels:
        app: probe-app
    spec:
      containers:
        - name: nginx
          image: nginx:1.27
          ports:
            - containerPort: 80
          readinessProbe:
            httpGet:
              path: /ready.html
              port: 80
            periodSeconds: 5
            failureThreshold: 2
          livenessProbe:
            httpGet:
              path: /
              port: 80
            periodSeconds: 10
            failureThreshold: 3
---
apiVersion: v1
kind: Service
metadata:
  name: probe-app
spec:
  selector:
    app: probe-app
  ports:
    - port: 80
      targetPort: 80
```
```bash
kubectl apply -f probe-app.yaml
kubectl get pods -l app=probe-app      # READY 0/1
kubectl get endpointslices -l kubernetes.io/service-name=probe-app
kubectl describe pod -l app=probe-app | grep -i readiness
```

2. Fix readiness by creating the file in each Pod:
```bash
for p in $(kubectl get pod -l app=probe-app -o name); do
  kubectl exec $p -- sh -c 'echo ok > /usr/share/nginx/html/ready.html'
done
kubectl get pods -l app=probe-app      # READY 1/1
kubectl get endpointslices -l kubernetes.io/service-name=probe-app
```

3. Break readiness on one Pod only (simulate a Pod that is temporarily overloaded):
```bash
P1=$(kubectl get pod -l app=probe-app -o jsonpath='{.items[0].metadata.name}')
kubectl exec $P1 -- rm /usr/share/nginx/html/ready.html
sleep 15
kubectl get pods -l app=probe-app      # P1 is 0/1 but RESTARTS stays 0
kubectl get endpointslices -l kubernetes.io/service-name=probe-app -o yaml | grep -B2 -A2 ready
```

4. Break liveness:
```bash
kubectl exec $P1 -- rm /usr/share/nginx/html/index.html
kubectl get pods -l app=probe-app -w   # after about 30s RESTARTS increases
kubectl describe pod $P1 | grep -A2 -i "liveness probe failed"
```

**Expected result:**
- Readiness failing: Pod stays running, is marked not ready and is removed from endpoints. No restart.
- Liveness failing: container restarts. After the restart, the container filesystem is fresh, so `index.html` is back but `ready.html` is gone again (still not ready).

**Break it & fix it (the real fix):**
- The manual `exec` fix is lost on every restart. The correct fix is to change the probe to a path the app really serves:
```bash
kubectl patch deployment probe-app --type=json \
  -p='[{"op":"replace","path":"/spec/template/spec/containers/0/readinessProbe/httpGet/path","value":"/"}]'
kubectl rollout status deployment/probe-app
kubectl get pods -l app=probe-app      # all 1/1, new Pods
```
- Lesson: probes must match the real app. In real apps, expose `/healthz` (liveness) and `/ready` (readiness) endpoints.

Clean up: `kubectl delete -f probe-app.yaml`.

---

## Lab 7 - OOMKilled with a low memory limit

**Goal:** Trigger an OOMKill, read the evidence and fix it.

**Steps:**

1. Create `oom.yaml`. The `stress` tool tries to allocate 150 MiB, but the limit is 100 MiB:
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: memory-hog
spec:
  containers:
    - name: stress
      image: polinux/stress
      command: ["stress"]
      args: ["--vm", "1", "--vm-bytes", "150M", "--vm-hang", "1"]
      resources:
        requests:
          memory: "50Mi"
        limits:
          memory: "100Mi"
```
```bash
kubectl apply -f oom.yaml
kubectl get pod memory-hog -w            # OOMKilled -> CrashLoopBackOff
```

2. Read the evidence:
```bash
kubectl describe pod memory-hog | grep -A6 "Last State"
kubectl get pod memory-hog -o jsonpath='{.status.containerStatuses[0].lastState.terminated.reason}{" "}{.status.containerStatuses[0].lastState.terminated.exitCode}{"\n"}'
kubectl get pod memory-hog -o jsonpath='{.status.qosClass}{"\n"}'
```

**Expected result:**
- STATUS cycles `OOMKilled` -> `CrashLoopBackOff`, RESTARTS keeps growing.
- Output shows `OOMKilled 137`. QoS class is `Burstable`.

**Break it & fix it:**
- Fix: container resources cannot be changed by simple edit on old clusters, so recreate the Pod with a higher limit (on 1.33+ you may also try in-place resize with `kubectl patch ... --subresource resize`).
```bash
kubectl delete pod memory-hog
sed -i 's/memory: "100Mi"/memory: "250Mi"/' oom.yaml      # on macOS use: sed -i '' ...
kubectl apply -f oom.yaml
kubectl get pod memory-hog                               # Running, 0 restarts
```
- Extra: set requests equal to limits for both CPU and memory and check that QoS becomes `Guaranteed`.
- Lesson: exit code 137 + reason OOMKilled = memory limit too low or a memory leak. Measure real usage before choosing limits.

Clean up: `kubectl delete pod memory-hog`.

---

## Lab 8 - Pending Pods (too big request and taints)

**Goal:** Create Pods the scheduler cannot place, read the reasons and fix them.

**Steps:**

1. Request more CPU than any node has:
```bash
kubectl run big --image=nginx:1.27 --overrides='{"spec":{"containers":[{"name":"big","image":"nginx:1.27","resources":{"requests":{"cpu":"100","memory":"64Mi"}}}]}}'
kubectl get pod big
kubectl describe pod big | sed -n '/Events/,$p'
kubectl describe nodes | grep -A6 "Allocatable"
```

2. Fix by lowering the request (requests cannot be edited in a running/pending Pod; recreate it):
```bash
kubectl delete pod big
kubectl run big --image=nginx:1.27 --overrides='{"spec":{"containers":[{"name":"big","image":"nginx:1.27","resources":{"requests":{"cpu":"100m","memory":"64Mi"}}}]}}'
kubectl get pod big -o wide
kubectl delete pod big
```

3. Taint both workers and try again:
```bash
kubectl taint nodes lab-worker lab-worker2 maintenance=true:NoSchedule
kubectl run tainted --image=nginx:1.27
kubectl describe pod tainted | sed -n '/Events/,$p'
```

4. Fix with a toleration (or remove the taint):
```bash
kubectl delete pod tainted
cat <<'EOF' | kubectl apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: tolerant
spec:
  tolerations:
    - key: maintenance
      operator: Equal
      value: "true"
      effect: NoSchedule
  containers:
    - name: nginx
      image: nginx:1.27
EOF
kubectl get pod tolerant -o wide
kubectl taint nodes lab-worker lab-worker2 maintenance=true:NoSchedule-
kubectl delete pod tolerant
```

**Expected result:**
- Step 1 event: `0/3 nodes are available: 1 node(s) had untolerated taint {node-role.kubernetes.io/control-plane: }, 2 Insufficient cpu.` (wording may vary slightly by version).
- Step 3 event: `0/3 nodes are available: ... 2 node(s) had untolerated taint {maintenance: true}`.
- The `tolerant` Pod is scheduled on a worker.

**Break it & fix it:**
- Break: `kubectl run sel --image=nginx:1.27 --overrides='{"spec":{"nodeSelector":{"disktype":"ssd"}}}'` -> Pending with `didn't match Pod's node affinity/selector`.
- Fix: `kubectl label node lab-worker disktype=ssd`. The Pod is scheduled within seconds without recreating it.
- Clean up: `kubectl delete pod sel; kubectl label node lab-worker disktype-`.

---

## Lab 9 - HPA with metrics-server

**Goal:** Install metrics-server, create an HPA and watch it scale under load.

**Steps:**

1. Install metrics-server. On kind, kubelet certificates are self-signed, so add `--kubelet-insecure-tls` (lab only, never in production):
```bash
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
kubectl -n kube-system patch deployment metrics-server --type=json \
  -p='[{"op":"add","path":"/spec/template/spec/containers/0/args/-","value":"--kubelet-insecure-tls"}]'
kubectl -n kube-system rollout status deployment metrics-server
sleep 60; kubectl top nodes
```
minikube alternative: `minikube addons enable metrics-server -p lab`.

2. Deploy a CPU-heavy demo app `php-apache.yaml`:
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: php-apache
spec:
  replicas: 1
  selector:
    matchLabels:
      app: php-apache
  template:
    metadata:
      labels:
        app: php-apache
    spec:
      containers:
        - name: php-apache
          image: registry.k8s.io/hpa-example
          ports:
            - containerPort: 80
          resources:
            requests:
              cpu: 200m
            limits:
              cpu: 500m
---
apiVersion: v1
kind: Service
metadata:
  name: php-apache
spec:
  selector:
    app: php-apache
  ports:
    - port: 80
---
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: php-apache
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: php-apache
  minReplicas: 1
  maxReplicas: 8
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 50
  behavior:
    scaleDown:
      stabilizationWindowSeconds: 60
```
```bash
kubectl apply -f php-apache.yaml
kubectl get hpa php-apache
```

3. Generate load in a second terminal:
```bash
kubectl run load --rm -it --image=busybox:1.36 --restart=Never -- \
  sh -c "while true; do wget -q -O- http://php-apache > /dev/null; done"
```

4. Watch in the first terminal:
```bash
kubectl get hpa php-apache -w
kubectl get deploy php-apache -w
```
Stop the load with Ctrl+C and wait 1-2 minutes.

**Expected result:**
- Before load: `TARGETS cpu: 0%/50%`, 1 replica.
- Under load: CPU goes well above 50%, replicas grow (for example to 4-7).
- After load stops and the 60-second window passes, replicas go back down to 1.

**Break it & fix it:**
- Break: remove the CPU request and re-apply.
```bash
kubectl patch deployment php-apache --type=json -p='[{"op":"remove","path":"/spec/template/spec/containers/0/resources/requests"}]'
```
Because a limit is still set, Kubernetes defaults the request to the limit, so it still works. Now also remove the limit:
```bash
kubectl patch deployment php-apache --type=json -p='[{"op":"remove","path":"/spec/template/spec/containers/0/resources/limits"}]'
kubectl describe hpa php-apache | tail -5     # "missing request for cpu", TARGETS <unknown>
```
- Fix: `kubectl apply -f php-apache.yaml` again.
- Lesson: HPA utilization is a percentage of the **request**. No request = no autoscaling.

Clean up: `kubectl delete -f php-apache.yaml`. Keep metrics-server installed.

---

## Lab 10 - Persistent storage with PVC and StatefulSet

**Goal:** Use dynamic provisioning, prove data survives Pod deletion, and see per-Pod volumes in a StatefulSet.

**Steps:**

1. Check the StorageClass (kind ships `standard` using the local-path provisioner):
```bash
kubectl get storageclass
kubectl describe storageclass standard | grep -E "Provisioner|VolumeBindingMode|ReclaimPolicy"
```

2. Create `pvc.yaml`:
```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: notes
spec:
  accessModes: ["ReadWriteOnce"]
  storageClassName: standard
  resources:
    requests:
      storage: 100Mi
---
apiVersion: v1
kind: Pod
metadata:
  name: writer
spec:
  containers:
    - name: app
      image: busybox:1.36
      command: ["sh", "-c", "date >> /data/notes.txt; cat /data/notes.txt; sleep 3600"]
      volumeMounts:
        - name: data
          mountPath: /data
  volumes:
    - name: data
      persistentVolumeClaim:
        claimName: notes
```
```bash
kubectl apply -f pvc.yaml
kubectl get pvc notes      # Pending until the Pod is scheduled (WaitForFirstConsumer), then Bound
kubectl get pv
kubectl logs writer
```

3. Delete and recreate the Pod:
```bash
kubectl delete pod writer
kubectl apply -f pvc.yaml
kubectl logs writer        # two dates now - data survived
```

4. Create a StatefulSet `sts.yaml`:
```yaml
apiVersion: v1
kind: Service
metadata:
  name: store
spec:
  clusterIP: None
  selector:
    app: store
  ports:
    - port: 80
---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: store
spec:
  serviceName: store
  replicas: 3
  selector:
    matchLabels:
      app: store
  template:
    metadata:
      labels:
        app: store
    spec:
      containers:
        - name: app
          image: busybox:1.36
          command: ["sh", "-c", "echo $(hostname) >> /data/id.txt; sleep 3600"]
          volumeMounts:
            - name: data
              mountPath: /data
  volumeClaimTemplates:
    - metadata:
        name: data
      spec:
        accessModes: ["ReadWriteOnce"]
        storageClassName: standard
        resources:
          requests:
            storage: 50Mi
```
```bash
kubectl apply -f sts.yaml
kubectl get pods -l app=store -w           # store-0, then store-1, then store-2
kubectl get pvc                            # data-store-0, data-store-1, data-store-2
kubectl delete pod store-1
kubectl get pods -l app=store              # store-1 comes back with the same name
kubectl exec store-1 -- cat /data/id.txt   # "store-1" written twice - same volume
kubectl run dns --rm -it --image=busybox:1.36 --restart=Never -- nslookup store-0.store
```

**Expected result:**
- PVC moves from `Pending` to `Bound` when the first Pod uses it.
- Data survives Pod deletion.
- StatefulSet Pods are created in order with stable names, each with its own PVC, and each has a DNS name.

**Break it & fix it:**
- Break: create a PVC with `storageClassName: fast-ssd` (does not exist). It stays `Pending` forever. `kubectl describe pvc` shows `storageclass.storage.k8s.io "fast-ssd" not found`.
- Fix: delete and recreate the PVC with `storageClassName: standard` (the class of a PVC is immutable).
- Extra: `kubectl delete statefulset store` and check `kubectl get pvc` - the PVCs remain by default. Delete them manually.

Clean up: `kubectl delete -f sts.yaml -f pvc.yaml; kubectl delete pvc -l app=store; kubectl delete pvc data-store-0 data-store-1 data-store-2 --ignore-not-found`.

---

## Lab 11 - Ingress

**Goal:** Install an Ingress controller and route two host/path rules to two Services.

**Steps:**

1. Install the ingress-nginx controller for kind (the cluster from Lab 1 has the `ingress-ready=true` label and ports 80/443 mapped). This controller is used here only for learning; it is no longer maintained upstream, so for real clusters pick a maintained controller or Gateway API.
```bash
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/kind/deploy.yaml
kubectl wait -n ingress-nginx --for=condition=ready pod -l app.kubernetes.io/component=controller --timeout=180s
kubectl get ingressclass
```
minikube alternative: `minikube addons enable ingress -p lab` and use `$(minikube ip -p lab)` instead of `localhost`.

2. Create two apps `echo-apps.yaml`:
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: blue
spec:
  replicas: 1
  selector:
    matchLabels:
      app: blue
  template:
    metadata:
      labels:
        app: blue
    spec:
      containers:
        - name: echo
          image: hashicorp/http-echo:1.0
          args: ["-text=blue", "-listen=:5678"]
          ports:
            - containerPort: 5678
---
apiVersion: v1
kind: Service
metadata:
  name: blue
spec:
  selector:
    app: blue
  ports:
    - port: 80
      targetPort: 5678
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: green
spec:
  replicas: 1
  selector:
    matchLabels:
      app: green
  template:
    metadata:
      labels:
        app: green
    spec:
      containers:
        - name: echo
          image: hashicorp/http-echo:1.0
          args: ["-text=green", "-listen=:5678"]
          ports:
            - containerPort: 5678
---
apiVersion: v1
kind: Service
metadata:
  name: green
spec:
  selector:
    app: green
  ports:
    - port: 80
      targetPort: 5678
```

3. Create `ingress.yaml`:
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: colors
spec:
  ingressClassName: nginx
  rules:
    - host: colors.localtest.me
      http:
        paths:
          - path: /blue
            pathType: Prefix
            backend:
              service:
                name: blue
                port:
                  number: 80
          - path: /green
            pathType: Prefix
            backend:
              service:
                name: green
                port:
                  number: 80
```
```bash
kubectl apply -f echo-apps.yaml -f ingress.yaml
kubectl get ingress colors
curl -s -H "Host: colors.localtest.me" http://localhost/blue
curl -s -H "Host: colors.localtest.me" http://localhost/green
curl -s -o /dev/null -w "%{http_code}\n" -H "Host: colors.localtest.me" http://localhost/red
```

**Expected result:**
- `/blue` returns `blue`, `/green` returns `green`, `/red` returns `404` from the controller.

**Break it & fix it:**
- Break: change `ingressClassName` to `nginx-typo` and re-apply. All requests now return 404 because no controller owns this Ingress. `kubectl describe ingress colors` shows no address and no sync events.
- Fix: set `ingressClassName: nginx` again.
- Second break: scale `blue` to 0 replicas. `/blue` returns `503 Service Temporarily Unavailable` (no endpoints). Fix: scale back to 1.

Clean up: `kubectl delete -f ingress.yaml -f echo-apps.yaml`. You may keep the controller.

---

## Lab 12 - RBAC read-only user

**Goal:** Create an identity that can only read Pods and logs in one namespace, and prove it.

**Steps:**

1. Create a namespace, a ServiceAccount and test workloads:
```bash
kubectl create namespace dev
kubectl create serviceaccount viewer -n dev
kubectl create deployment demo --image=nginx:1.27 -n dev
```

2. Create `rbac.yaml`:
```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: read-only
  namespace: dev
rules:
  - apiGroups: [""]
    resources: ["pods", "pods/log", "services", "configmaps"]
    verbs: ["get", "list", "watch"]
  - apiGroups: ["apps"]
    resources: ["deployments", "replicasets"]
    verbs: ["get", "list", "watch"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: viewer-read-only
  namespace: dev
subjects:
  - kind: ServiceAccount
    name: viewer
    namespace: dev
roleRef:
  kind: Role
  name: read-only
  apiGroup: rbac.authorization.k8s.io
```
```bash
kubectl apply -f rbac.yaml
```

3. Test with impersonation:
```bash
SA=system:serviceaccount:dev:viewer
kubectl auth can-i list pods -n dev --as=$SA            # yes
kubectl auth can-i get pods/log -n dev --as=$SA         # yes
kubectl auth can-i delete pods -n dev --as=$SA          # no
kubectl auth can-i list secrets -n dev --as=$SA         # no
kubectl auth can-i list pods -n default --as=$SA        # no
kubectl auth can-i --list -n dev --as=$SA
```

4. Build a real kubeconfig context with a short-lived token:
```bash
TOKEN=$(kubectl create token viewer -n dev --duration=1h)
kubectl config set-credentials viewer --token="$TOKEN"
kubectl config set-context viewer@lab --cluster=kind-lab --user=viewer --namespace=dev
kubectl --context viewer@lab get pods
kubectl --context viewer@lab logs deploy/demo --tail=3
kubectl --context viewer@lab delete deploy demo          # Forbidden
kubectl --context viewer@lab get secrets                 # Forbidden
```

**Expected result:**
- Reads work in `dev`. Deletes, secrets and other namespaces return `Error from server (Forbidden): ... cannot ... in the namespace ...`.

**Break it & fix it:**
- Break: change the RoleBinding to `namespace: default` (delete and re-create it there). Now the viewer cannot read `dev`.
- Fix: a RoleBinding grants rights only in its own namespace. Put it back in `dev`.
- Extra: to give read-only access to all namespaces, bind the built-in `view` ClusterRole with a ClusterRoleBinding: `kubectl create clusterrolebinding viewer-view --clusterrole=view --serviceaccount=dev:viewer`. Note that `view` does not include Secrets.

Clean up: `kubectl config delete-context viewer@lab; kubectl config delete-user viewer; kubectl delete namespace dev; kubectl delete clusterrolebinding viewer-view --ignore-not-found`.

---

## Lab 13 - NetworkPolicy default deny

**Goal:** Lock down a namespace with default deny, then allow only the required traffic.

kind v0.24 and newer enforce NetworkPolicy with the default kindnet CNI. On older kind or on minikube, use Calico (`minikube start --cni=calico`).

**Steps:**

1. Set up:
```bash
kubectl create namespace netpol
kubectl -n netpol create deployment api --image=nginx:1.27
kubectl -n netpol expose deployment api --port=80
kubectl -n netpol run frontend --image=busybox:1.36 --labels=app=frontend -- sleep 3600
kubectl -n netpol run intruder --image=busybox:1.36 --labels=app=intruder -- sleep 3600
kubectl -n netpol wait --for=condition=ready pod --all --timeout=90s
kubectl -n netpol exec frontend -- wget -qO- -T 3 http://api | head -3     # works
kubectl -n netpol exec intruder -- wget -qO- -T 3 http://api | head -3     # works
```

2. Apply default deny for ingress `deny.yaml`:
```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-ingress
  namespace: netpol
spec:
  podSelector: {}
  policyTypes: ["Ingress"]
```
```bash
kubectl apply -f deny.yaml
kubectl -n netpol exec frontend -- wget -qO- -T 3 http://api      # timeout
kubectl -n netpol exec intruder -- wget -qO- -T 3 http://api      # timeout
```

3. Allow only frontend -> api on port 80 `allow.yaml`:
```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-frontend-to-api
  namespace: netpol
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
          port: 80
```
```bash
kubectl apply -f allow.yaml
kubectl -n netpol exec frontend -- wget -qO- -T 3 http://api | head -3    # works
kubectl -n netpol exec intruder -- wget -qO- -T 3 http://api              # timeout
```

**Expected result:**
- Before policies: everyone can connect.
- After default deny: nobody can connect.
- After the allow policy: only `frontend` can connect.

**Break it & fix it:**
- Break: add an egress default deny.
```bash
cat <<'EOF' | kubectl apply -f -
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-egress
  namespace: netpol
spec:
  podSelector: {}
  policyTypes: ["Egress"]
EOF
kubectl -n netpol exec frontend -- nslookup api     # DNS fails - egress to CoreDNS is blocked
```
- Fix: allow DNS egress to CoreDNS and egress from frontend to api.
```bash
cat <<'EOF' | kubectl apply -f -
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-dns-and-api-egress
  namespace: netpol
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
    - to:
        - podSelector:
            matchLabels:
              app: api
      ports:
        - protocol: TCP
          port: 80
EOF
kubectl -n netpol exec frontend -- wget -qO- -T 3 http://api | head -3    # works again
```
- Lesson: when you deny egress, always allow DNS first.

Clean up: `kubectl delete namespace netpol`.

---

## Lab 14 - Helm: install, upgrade, rollback

**Goal:** Create a chart, install it, upgrade it, break it and roll back.

**Steps:**

1. Create and inspect a chart:
```bash
helm create webchart
tree webchart 2>/dev/null || find webchart -type f
helm lint webchart
helm template demo webchart --set image.tag=1.27 | head -60
```

2. Install a release:
```bash
helm install demo webchart -n helm-lab --create-namespace --set image.tag=1.27
helm list -n helm-lab
kubectl get all -n helm-lab
helm get values demo -n helm-lab
```

3. Upgrade (more replicas, alpine tag):
```bash
helm upgrade demo webchart -n helm-lab --set image.tag=1.27-alpine --set replicaCount=3
helm history demo -n helm-lab
kubectl get pods -n helm-lab
```

4. Upgrade with a broken tag, then roll back:
```bash
helm upgrade demo webchart -n helm-lab --set image.tag=no-such-tag --set replicaCount=3
kubectl get pods -n helm-lab                # ImagePullBackOff
helm history demo -n helm-lab               # revision 3 "deployed" even though it is broken
helm rollback demo 2 -n helm-lab
helm history demo -n helm-lab               # revision 4 = copy of revision 2
kubectl get pods -n helm-lab
```

5. Use `--atomic` so a failed upgrade rolls back automatically:
```bash
helm upgrade demo webchart -n helm-lab --set image.tag=no-such-tag --atomic --timeout 90s
helm history demo -n helm-lab               # failed revision, then automatic rollback
```

6. See where Helm stores release state:
```bash
kubectl get secrets -n helm-lab -l owner=helm
```

**Expected result:**
- Each install/upgrade/rollback creates a new revision.
- Without `--atomic` or `--wait`, Helm marks a broken release as `deployed` because it only checks that the manifests were accepted.
- With `--atomic`, Helm waits, detects failure and rolls back by itself.

**Break it & fix it:**
- Break: in `webchart/values.yaml` change `service.port: 80` to `service.port: "eighty"`. Run `helm lint webchart` and `helm upgrade ...` - the API server rejects the invalid port.
- Fix: restore the number, run `helm lint`, then upgrade again.
- Lesson: in CI/CD use `helm lint`, `helm template` + validation (for example `kubeconform`), and `helm upgrade --install --atomic --wait`.

Clean up: `helm uninstall demo -n helm-lab; kubectl delete namespace helm-lab; rm -rf webchart`.

---

## Lab 15 - Cluster upgrade and etcd backup overview (read-only)

**Goal:** Understand the kubeadm upgrade flow and take a real etcd snapshot on the kind cluster. You will **not** perform a full upgrade here.

**Steps:**

1. Check versions and skew:
```bash
kubectl version
kubectl get nodes -o custom-columns=NAME:.metadata.name,KUBELET:.status.nodeInfo.kubeletVersion,RUNTIME:.status.nodeInfo.containerRuntimeVersion
docker exec lab-control-plane kubeadm version -o short
```

2. Look at the upgrade plan (read-only; may print a warning if the node cannot reach the internet):
```bash
docker exec lab-control-plane kubeadm upgrade plan
```

3. Take an etcd snapshot using the tools inside the etcd Pod:
```bash
kubectl -n kube-system exec etcd-lab-control-plane -- etcdctl \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key \
  snapshot save /var/lib/etcd/lab-snap.db

kubectl -n kube-system exec etcd-lab-control-plane -- etcdutl snapshot status /var/lib/etcd/lab-snap.db -w table
docker cp lab-control-plane:/var/lib/etcd/lab-snap.db ./lab-snap.db
ls -lh lab-snap.db
```

4. Read the real upgrade procedure and write it in your own words (do not run on kind):
```text
Control plane (first node):
  1. Back up etcd (step 3) and check deprecated APIs (kubent / pluto).
  2. Upgrade the kubeadm package to the target patch of the NEXT minor version.
  3. kubeadm upgrade plan ; kubeadm upgrade apply v1.X.Y
  4. kubectl drain <cp-node> --ignore-daemonsets
  5. Upgrade kubelet and kubectl packages; systemctl daemon-reload; systemctl restart kubelet
  6. kubectl uncordon <cp-node>
Other control plane nodes: kubeadm upgrade node, then kubelet as above.
Each worker (one at a time):
  1. kubectl drain <node> --ignore-daemonsets --delete-emptydir-data
  2. Upgrade kubeadm; kubeadm upgrade node
  3. Upgrade kubelet; restart kubelet
  4. kubectl uncordon <node>
After: upgrade CNI, CoreDNS (kubeadm does this), CSI drivers, ingress controller, check all apps.
```

5. Restore overview (read-only):
```text
etcdutl snapshot restore lab-snap.db --data-dir /var/lib/etcd-restore
Edit /etc/kubernetes/manifests/etcd.yaml -> etcd-data hostPath path: /var/lib/etcd-restore
The kubelet restarts etcd from the restored data; the API server then serves the old state.
```

**Expected result:**
- You see the server version, kubelet versions and runtime versions.
- A snapshot file of a few MB exists on your machine and `snapshot status` shows its hash, revision and key count.

**Break it & fix it (thought exercise):**
- Break: "We upgraded the control plane from 1.30 to 1.32 directly." Why is that wrong? Answer: kubeadm only supports one minor version per upgrade, and skipping versions skips storage migrations and API removals checks.
- Break: "We restored etcd, but PV data is old/missing." Why? Answer: etcd snapshots only contain objects, not volume data; use CSI snapshots or Velero for volumes.

Clean up: `rm lab-snap.db`. When you are finished with all labs: `kind delete cluster --name lab`.

---

## Practice tasks

Try each task yourself first. Open the solution only after you try. Use a fresh namespace: `kubectl create ns practice; kubectl config set-context --current --namespace=practice`.

### Task 1 - Generate YAML without typing it
Create a Deployment YAML file for `redis:7` with 2 replicas, without writing YAML by hand.
<details><summary>Solution</summary>

```bash
kubectl create deployment cache --image=redis:7 --replicas=2 --dry-run=client -o yaml > cache.yaml
kubectl apply -f cache.yaml
```
</details>

### Task 2 - Find the node of every Pod
List all Pods in all namespaces with the node they run on.
<details><summary>Solution</summary>

```bash
kubectl get pods -A -o wide
# or only names and nodes:
kubectl get pods -A -o custom-columns=NS:.metadata.namespace,POD:.metadata.name,NODE:.spec.nodeName
```
</details>

### Task 3 - Multi-container Pod
Create a Pod with an nginx container and a busybox sidecar that reads nginx's access log from a shared `emptyDir`.
<details><summary>Solution</summary>

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: web-sidecar
spec:
  containers:
    - name: nginx
      image: nginx:1.27
      volumeMounts:
        - name: logs
          mountPath: /var/log/nginx
    - name: tailer
      image: busybox:1.36
      command: ["sh", "-c", "touch /logs/access.log; tail -F /logs/access.log"]
      volumeMounts:
        - name: logs
          mountPath: /logs
  volumes:
    - name: logs
      emptyDir: {}
```
```bash
kubectl apply -f web-sidecar.yaml
kubectl exec web-sidecar -c tailer -- wget -qO- http://localhost >/dev/null
kubectl logs web-sidecar -c tailer
```
Note: the official nginx image links logs to stdout. Mounting `emptyDir` over `/var/log/nginx` replaces those links, so real files are written.
</details>

### Task 4 - Init container
Make a Pod whose main container starts only after a Service called `backend` exists in DNS.
<details><summary>Solution</summary>

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: waiter
spec:
  initContainers:
    - name: wait-backend
      image: busybox:1.36
      command: ["sh", "-c", "until nslookup backend; do echo waiting; sleep 2; done"]
  containers:
    - name: app
      image: nginx:1.27
```
```bash
kubectl apply -f waiter.yaml
kubectl get pod waiter              # Init:0/1
kubectl create service clusterip backend --tcp=80:80
kubectl get pod waiter -w           # Running
```
</details>

### Task 5 - Labels and selectors
Label two Pods `env=dev` and one `env=prod`, then list only non-prod Pods.
<details><summary>Solution</summary>

```bash
kubectl run p1 --image=nginx:1.27 -l env=dev
kubectl run p2 --image=nginx:1.27 -l env=dev
kubectl run p3 --image=nginx:1.27 -l env=prod
kubectl get pods -l 'env!=prod'
kubectl get pods -l 'env in (dev)' --show-labels
```
</details>

### Task 6 - Job with parallelism
Create a Job that needs 6 successful completions, running 2 at a time.
<details><summary>Solution</summary>

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: batch
spec:
  completions: 6
  parallelism: 2
  backoffLimit: 2
  template:
    spec:
      restartPolicy: Never
      containers:
        - name: work
          image: busybox:1.36
          command: ["sh", "-c", "echo processing on $(hostname); sleep 3"]
```
```bash
kubectl apply -f batch.yaml
kubectl get pods -l job-name=batch -w
```
</details>

### Task 7 - CronJob every minute
Create a CronJob that prints the date every minute, never overlapping, and trigger it manually once.
<details><summary>Solution</summary>

```bash
kubectl create cronjob ticker --image=busybox:1.36 --schedule="*/1 * * * *" -- sh -c date
kubectl patch cronjob ticker -p '{"spec":{"concurrencyPolicy":"Forbid"}}'
kubectl create job ticker-manual --from=cronjob/ticker
kubectl logs job/ticker-manual
```
</details>

### Task 8 - DaemonSet on every node including control plane
Run one busybox Pod per node, including the control plane node.
<details><summary>Solution</summary>

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: everywhere
spec:
  selector:
    matchLabels:
      app: everywhere
  template:
    metadata:
      labels:
        app: everywhere
    spec:
      tolerations:
        - key: node-role.kubernetes.io/control-plane
          operator: Exists
          effect: NoSchedule
      containers:
        - name: sleeper
          image: busybox:1.36
          command: ["sleep", "infinity"]
```
```bash
kubectl apply -f everywhere.yaml
kubectl get pods -l app=everywhere -o wide     # 3 Pods, one per node
```
</details>

### Task 9 - Guaranteed QoS
Create a Pod with QoS class `Guaranteed` and verify it.
<details><summary>Solution</summary>

```bash
kubectl run gold --image=nginx:1.27 --overrides='{"spec":{"containers":[{"name":"gold","image":"nginx:1.27","resources":{"requests":{"cpu":"100m","memory":"64Mi"},"limits":{"cpu":"100m","memory":"64Mi"}}}]}}'
kubectl get pod gold -o jsonpath='{.status.qosClass}{"\n"}'
```
</details>

### Task 10 - LimitRange defaults
In namespace `practice`, make every new container get default request `100m/64Mi` and limit `200m/128Mi`. Prove it with a Pod that has no resources.
<details><summary>Solution</summary>

```yaml
apiVersion: v1
kind: LimitRange
metadata:
  name: defaults
  namespace: practice
spec:
  limits:
    - type: Container
      defaultRequest:
        cpu: 100m
        memory: 64Mi
      default:
        cpu: 200m
        memory: 128Mi
```
```bash
kubectl apply -f limitrange.yaml
kubectl run plain --image=nginx:1.27 -n practice
kubectl get pod plain -n practice -o jsonpath='{.spec.containers[0].resources}{"\n"}'
```
</details>

### Task 11 - ResourceQuota
Limit namespace `practice` to 5 Pods and test what happens when a Deployment wants 8.
<details><summary>Solution</summary>

```bash
kubectl create quota small --hard=pods=5 -n practice
kubectl create deployment many --image=nginx:1.27 --replicas=8 -n practice
kubectl get pods -n practice -l app=many            # at most 5 total Pods in the namespace
kubectl describe rs -n practice -l app=many | grep -i quota   # "exceeded quota: small"
```
</details>

### Task 12 - Pod anti-affinity
Run 2 replicas of a Deployment that must never share a node.
<details><summary>Solution</summary>

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: spread
spec:
  replicas: 2
  selector:
    matchLabels:
      app: spread
  template:
    metadata:
      labels:
        app: spread
    spec:
      affinity:
        podAntiAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
            - topologyKey: kubernetes.io/hostname
              labelSelector:
                matchLabels:
                  app: spread
      containers:
        - name: nginx
          image: nginx:1.27
```
```bash
kubectl apply -f spread.yaml
kubectl get pods -l app=spread -o wide
kubectl scale deploy spread --replicas=3     # third Pod stays Pending on a 2-worker cluster
```
</details>

### Task 13 - PodDisruptionBudget and drain
Create a 3-replica Deployment with a PDB `minAvailable: 2`, then drain a worker and observe.
<details><summary>Solution</summary>

```bash
kubectl create deployment safe --image=nginx:1.27 --replicas=3
kubectl create pdb safe-pdb --selector=app=safe --min-available=2
kubectl get pdb safe-pdb                     # ALLOWED DISRUPTIONS 1
kubectl drain lab-worker --ignore-daemonsets --delete-emptydir-data
kubectl get pods -l app=safe -o wide
kubectl uncordon lab-worker
```
Drain evicts Pods one at a time and waits when evicting another would break the budget.
</details>

### Task 14 - Debug a distroless-like Pod
Attach a debug container to a running Pod that has no shell.
<details><summary>Solution</summary>

```bash
kubectl run pause --image=registry.k8s.io/pause:3.10
kubectl exec -it pause -- sh                  # fails: no shell in the image
kubectl debug -it pause --image=busybox:1.36 --target=pause -- sh
#   ps aux   -> you can see the target container's processes
```
</details>

### Task 15 - JSONPath and sorting
Print every Pod with its restart count, sorted by restarts.
<details><summary>Solution</summary>

```bash
kubectl get pods -A --sort-by='.status.containerStatuses[0].restartCount' \
  -o custom-columns=NS:.metadata.namespace,POD:.metadata.name,RESTARTS:.status.containerStatuses[0].restartCount
```
</details>

### Task 16 - Secret for a private registry
Create an image pull Secret and attach it to the `default` ServiceAccount.
<details><summary>Solution</summary>

```bash
kubectl create secret docker-registry regcred \
  --docker-server=registry.example.com --docker-username=user --docker-password=pass
kubectl patch serviceaccount default -p '{"imagePullSecrets":[{"name":"regcred"}]}'
kubectl get sa default -o yaml
```
</details>

### Task 17 - Find what is using the most memory
Show the top 5 Pods by memory in the cluster.
<details><summary>Solution</summary>

```bash
kubectl top pods -A --sort-by=memory | head -6
```
Requires metrics-server (Lab 9).
</details>

### Task 18 - Restart all Pods of a Deployment without changing the image
<details><summary>Solution</summary>

```bash
kubectl rollout restart deployment/cache
kubectl rollout status deployment/cache
```
This adds a `kubectl.kubernetes.io/restartedAt` annotation to the Pod template, which triggers a normal rolling update.
</details>

Clean up all tasks: `kubectl delete namespace practice; kubectl config set-context --current --namespace=default`, and delete anything created in `default`.

---

## Challenges

Each challenge combines several concepts. Time box: 30-45 minutes each.

### Challenge 1 - Production-ready Deployment

Write one YAML file for an app called `shop` (image `nginx:1.27`) that has: 3 replicas, zero-downtime rolling update, readiness and liveness probes, requests and limits, non-root security context that passes the `restricted` Pod Security Standard, a preStop hook, a ClusterIP Service, a PDB and spread across nodes. Apply it to a namespace with `restricted` enforcement.

<details><summary>Solution</summary>

The standard `nginx` image runs as root and binds port 80, so use the unprivileged variant that listens on 8080.

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: shop
  labels:
    pod-security.kubernetes.io/enforce: restricted
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: shop
  namespace: shop
spec:
  replicas: 3
  revisionHistoryLimit: 5
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  minReadySeconds: 5
  selector:
    matchLabels:
      app: shop
  template:
    metadata:
      labels:
        app: shop
    spec:
      automountServiceAccountToken: false
      terminationGracePeriodSeconds: 30
      securityContext:
        runAsNonRoot: true
        runAsUser: 101
        seccompProfile:
          type: RuntimeDefault
      topologySpreadConstraints:
        - maxSkew: 1
          topologyKey: kubernetes.io/hostname
          whenUnsatisfiable: ScheduleAnyway
          labelSelector:
            matchLabels:
              app: shop
      containers:
        - name: web
          image: nginxinc/nginx-unprivileged:1.27
          ports:
            - name: http
              containerPort: 8080
          resources:
            requests:
              cpu: 50m
              memory: 64Mi
            limits:
              memory: 128Mi
          securityContext:
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            capabilities:
              drop: ["ALL"]
          volumeMounts:
            - name: tmp
              mountPath: /tmp
          readinessProbe:
            httpGet:
              path: /
              port: http
            periodSeconds: 5
          livenessProbe:
            httpGet:
              path: /
              port: http
            periodSeconds: 10
            failureThreshold: 3
          lifecycle:
            preStop:
              sleep:
                seconds: 5
      volumes:
        - name: tmp
          emptyDir: {}
---
apiVersion: v1
kind: Service
metadata:
  name: shop
  namespace: shop
spec:
  selector:
    app: shop
  ports:
    - name: http
      port: 80
      targetPort: http
---
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: shop
  namespace: shop
spec:
  minAvailable: 2
  selector:
    matchLabels:
      app: shop
```
```bash
kubectl apply -f shop.yaml
kubectl -n shop rollout status deploy/shop
kubectl -n shop get pods -o wide
kubectl -n shop run t --rm -it --image=busybox:1.36 --restart=Never \
  --overrides='{"spec":{"securityContext":{"runAsNonRoot":true,"runAsUser":1000,"seccompProfile":{"type":"RuntimeDefault"}},"containers":[{"name":"t","image":"busybox:1.36","command":["wget","-qO-","http://shop"],"securityContext":{"allowPrivilegeEscalation":false,"capabilities":{"drop":["ALL"]}}}]}}'
```
The test Pod must also be restricted-compliant, otherwise admission rejects it. If the Pod fails with a read-only filesystem error, check which paths the image writes to and add `emptyDir` mounts for them.
</details>

### Challenge 2 - Fix the broken app

Apply this YAML. It has 4 bugs. Make `curl http://broken` work from a client Pod.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: broken
spec:
  replicas: 2
  selector:
    matchLabels:
      app: broken
  template:
    metadata:
      labels:
        app: broken
    spec:
      containers:
        - name: web
          image: nginx:1.27-alpne
          ports:
            - containerPort: 80
          resources:
            requests:
              memory: 64Gi
          readinessProbe:
            httpGet:
              path: /
              port: 8080
---
apiVersion: v1
kind: Service
metadata:
  name: broken
spec:
  selector:
    app: brokn
  ports:
    - port: 80
      targetPort: 80
```

<details><summary>Solution</summary>

1. `kubectl get pods` -> Pending. `describe` says `Insufficient memory`. Fix request to `64Mi`.
2. Next: `ImagePullBackOff`. The tag `1.27-alpne` is a typo. Fix to `1.27-alpine`.
3. Next: Running but `0/1` READY. `describe` shows readiness probe connection refused on 8080. Fix probe port to `80`.
4. Next: Pods ready, but `kubectl get endpointslices -l kubernetes.io/service-name=broken` shows no endpoints. Service selector `brokn` is wrong. Fix to `broken`.

```bash
kubectl set resources deploy/broken -c web --requests=memory=64Mi
kubectl set image deploy/broken web=nginx:1.27-alpine
kubectl patch deploy broken --type=json -p='[{"op":"replace","path":"/spec/template/spec/containers/0/readinessProbe/httpGet/port","value":80}]'
kubectl patch svc broken -p '{"spec":{"selector":{"app":"broken"}}}'
kubectl run c --rm -it --image=busybox:1.36 --restart=Never -- wget -qO- http://broken | head -3
```
Lesson: follow the flow get -> describe -> logs -> endpoints, fixing one layer at a time.
</details>

### Challenge 3 - Canary release with two Deployments

Run `v1` (text "v1") with 3 replicas and `v2` (text "v2") with 1 replica behind one Service, so about 25% of requests go to v2. Then promote v2 to 100%.

<details><summary>Solution</summary>

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: app-v1
spec:
  replicas: 3
  selector:
    matchLabels:
      app: app
      version: v1
  template:
    metadata:
      labels:
        app: app
        version: v1
    spec:
      containers:
        - name: echo
          image: hashicorp/http-echo:1.0
          args: ["-text=v1", "-listen=:5678"]
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: app-v2
spec:
  replicas: 1
  selector:
    matchLabels:
      app: app
      version: v2
  template:
    metadata:
      labels:
        app: app
        version: v2
    spec:
      containers:
        - name: echo
          image: hashicorp/http-echo:1.0
          args: ["-text=v2", "-listen=:5678"]
---
apiVersion: v1
kind: Service
metadata:
  name: app
spec:
  selector:
    app: app
  ports:
    - port: 80
      targetPort: 5678
```
```bash
kubectl apply -f canary.yaml
kubectl run c --rm -it --image=busybox:1.36 --restart=Never -- \
  sh -c 'for i in $(seq 1 40); do wget -qO- http://app; done | sort | uniq -c'
# about 30 v1, 10 v2
# promote:
kubectl scale deploy app-v2 --replicas=3
kubectl scale deploy app-v1 --replicas=0
```
The Service selects only `app: app`, so both versions receive traffic in proportion to Pod count. For exact percentages independent of replica count, use Gateway API `HTTPRoute` weights, a service mesh, or Argo Rollouts.
</details>

### Challenge 4 - Namespace for a new team

Create namespace `team-a` with: Pod Security `baseline` enforced, a quota (4 CPU requests, 8Gi memory requests, 20 Pods), default container resources, default-deny ingress NetworkPolicy, and a ServiceAccount `deployer` that can manage Deployments, Services and ConfigMaps only in `team-a`.

<details><summary>Solution</summary>

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: team-a
  labels:
    pod-security.kubernetes.io/enforce: baseline
    pod-security.kubernetes.io/warn: restricted
---
apiVersion: v1
kind: ResourceQuota
metadata:
  name: team-a-quota
  namespace: team-a
spec:
  hard:
    requests.cpu: "4"
    requests.memory: 8Gi
    pods: "20"
---
apiVersion: v1
kind: LimitRange
metadata:
  name: team-a-defaults
  namespace: team-a
spec:
  limits:
    - type: Container
      defaultRequest:
        cpu: 100m
        memory: 128Mi
      default:
        memory: 256Mi
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-ingress
  namespace: team-a
spec:
  podSelector: {}
  policyTypes: ["Ingress"]
---
apiVersion: v1
kind: ServiceAccount
metadata:
  name: deployer
  namespace: team-a
---
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: deployer
  namespace: team-a
rules:
  - apiGroups: ["apps"]
    resources: ["deployments"]
    verbs: ["get", "list", "watch", "create", "update", "patch", "delete"]
  - apiGroups: [""]
    resources: ["services", "configmaps"]
    verbs: ["get", "list", "watch", "create", "update", "patch", "delete"]
  - apiGroups: [""]
    resources: ["pods", "pods/log"]
    verbs: ["get", "list", "watch"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: deployer
  namespace: team-a
subjects:
  - kind: ServiceAccount
    name: deployer
    namespace: team-a
roleRef:
  kind: Role
  name: deployer
  apiGroup: rbac.authorization.k8s.io
```
```bash
kubectl apply -f team-a.yaml
SA=system:serviceaccount:team-a:deployer
kubectl auth can-i create deployments -n team-a --as=$SA    # yes
kubectl auth can-i create secrets -n team-a --as=$SA        # no
kubectl auth can-i create deployments -n default --as=$SA   # no
kubectl run priv --image=nginx:1.27 -n team-a --overrides='{"spec":{"hostNetwork":true}}'   # rejected by baseline
```
</details>

### Challenge 5 - Node failure drill

Simulate a worker node failure and explain what happens to the Pods, how long it takes, and how to recover.

<details><summary>Solution</summary>

```bash
kubectl create deployment drill --image=nginx:1.27 --replicas=4
kubectl get pods -l app=drill -o wide
docker stop lab-worker2                      # simulate node crash
kubectl get nodes -w                         # lab-worker2 -> NotReady after about 40-50 seconds
kubectl describe node lab-worker2 | grep -A4 Taints
#   node.kubernetes.io/unreachable:NoExecute
kubectl get pods -l app=drill -o wide -w     # after about 5 minutes old Pods -> Terminating, new Pods on lab-worker
docker start lab-worker2
kubectl get nodes                            # Ready again
kubectl delete deployment drill
```
Explanation:
- The kubelet stops renewing its Lease. After the node monitor grace period (about 40-50 seconds) the node controller marks it `NotReady`/`Unknown` and adds the `unreachable:NoExecute` taint.
- Pods have a default toleration for that taint of `tolerationSeconds: 300`, so they are evicted after about 5 minutes and the ReplicaSet creates replacements elsewhere.
- StatefulSet Pods are **not** replaced automatically while the node is unreachable, because two Pods with the same identity could run at once. You must confirm the node is really dead and delete the node object (or force-delete the Pod), or use the non-graceful node shutdown taint `node.kubernetes.io/out-of-service`.
- To recover faster for critical apps, reduce `tolerationSeconds` on their Pods and keep replicas spread across nodes.
</details>

---

Next: revise with [03-Cheat-Sheet.md](03-Cheat-Sheet.md), then practice answers in [04-Interview-QA.md](04-Interview-QA.md).
