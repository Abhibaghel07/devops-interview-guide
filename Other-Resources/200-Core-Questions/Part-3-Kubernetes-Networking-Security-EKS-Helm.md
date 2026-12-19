# Part 3 — Kubernetes Networking, Security, Storage, EKS & Helm (Q51–Q75)

> **How to use this part:** Say the short answer out loud first. Stop there and let the interviewer pick the direction.
> Use the detailed part only when they ask "how" or "show me". The interviewer is a CKA and an SRE person, so be ready to type commands.
> Mention your own experience only where it is true. Change anything in [brackets] to your real details, or leave it out.
> If you do not know something, say so honestly, and then explain how you would find out (docs, `kubectl explain`, testing in a lab).

---

### Q51. Explain the Kubernetes networking model and what a CNI plugin does (Calico, Cilium, VPC CNI, Flannel).

**Short answer (say this first, ~20–30 sec):** Kubernetes uses a flat network. Every pod gets its own IP, and any pod can talk to any other pod on any node without NAT. Kubernetes does not build this network itself. It calls a CNI plugin. The plugin gives the pod an IP, creates the network interface, and sets up routes. Calico, Cilium, AWS VPC CNI and Flannel all do this, but they do it in different ways.

**Detailed explanation (how to explain it to the interviewer):**
- **The rules of the model:**
  1. Every pod has a unique IP in the cluster.
  2. Pods can reach all other pods on any node without NAT.
  3. Node agents (like the kubelet) can reach all pods on their node.
- **What happens when a pod starts:** the kubelet asks the container runtime (containerd) to create the pod sandbox. The runtime calls the CNI binary that is configured in `/etc/cni/net.d/`. The plugin creates a veth pair, puts one end inside the pod network namespace, assigns an IP (this is IPAM), and adds routes.
- **Services are a separate layer.** kube-proxy (iptables or IPVS mode), or Cilium in eBPF mode, turns the Service ClusterIP into real pod IPs.
- **How the main plugins differ:**
  - **Flannel:** simple VXLAN overlay. It does not enforce NetworkPolicy. Good for labs.
  - **Calico:** BGP routing or an overlay (IPIP/VXLAN), and strong NetworkPolicy support. Very common on-prem.
  - **Cilium:** built on eBPF. It can replace kube-proxy, supports L7 policies, and comes with Hubble for flow visibility.
  - **AWS VPC CNI:** no overlay. Pods get real VPC IPs from the node's ENIs. This gives native VPC performance and security groups for pods, but it uses a lot of subnet IPs.
- **Overlay vs native routing:** an overlay hides pod IPs from the underlying network. It is easy to set up but adds encapsulation overhead. Native routing is faster and easier to trace, but it needs IP planning.

```bash
kubectl get pods -o wide                 # pod IPs and nodes
kubectl -n kube-system get ds            # aws-node / calico-node / cilium
ls /etc/cni/net.d/                       # on the node: active CNI config
```

**Likely follow-ups:**
- *Why is a pod stuck in ContainerCreating with "failed to set up sandbox"?* Usually the CNI is the cause. Either the CNI pod on that node is unhealthy, or there are no free IPs left. I check `kubectl describe pod` and then the CNI DaemonSet logs on that node.
- *Can you run two CNIs?* Yes, with Multus for extra interfaces, or by chaining. For example, VPC CNI does the IPs and Cilium runs in chaining mode for policy.

---

### Q52. AWS VPC CNI — how pods get IPs, max pods per node, IP exhaustion, prefix delegation, custom networking/secondary CIDR.

**Short answer (say this first, ~20–30 sec):** The VPC CNI attaches extra ENIs to the node and keeps a warm pool of secondary IPs. Each pod gets one of those real VPC IPs. So the max pods on a node depends on how many ENIs and IPs per ENI the instance type allows. In large clusters you can run out of subnet IPs. The fixes are prefix delegation, a secondary CIDR with custom networking, or bigger subnets.

**Detailed explanation (how to explain it to the interviewer):**
- **How it works:** the `aws-node` DaemonSet runs the IPAM daemon (ipamd). It attaches ENIs and secondary IPs to the node ahead of time. When a pod starts, it takes a free IP from this warm pool.
- **Max pods formula (without prefix delegation):** `ENIs x (IPs per ENI - 1) + 2`. For an m5.large: 3 ENIs and 10 IPs each, so `3 x 9 + 2 = 29` pods. That is why small nodes fill up fast.
- **IP exhaustion:** each node also keeps warm IPs. So a /24 subnet with many nodes runs out quickly, and new pods stay in ContainerCreating. You can tune the warm pool with `WARM_IP_TARGET` and `MINIMUM_IP_TARGET`.
- **Prefix delegation:** the CNI assigns a /28 prefix (16 IPs) to each ENI slot instead of a single IP. Pod density goes up a lot. AWS recommends max pods of 110 for instances with fewer than 30 vCPUs, and 250 for larger ones. It needs Nitro instances, and the subnet needs free contiguous /28 blocks. Subnet CIDR reservations help with fragmentation.
- **Custom networking / secondary CIDR:** add a secondary CIDR to the VPC, often from `100.64.0.0/10`, and create pod subnets in it. Then create one `ENIConfig` per AZ. Pods get IPs from those subnets, and nodes stay in the main subnets. The trade-off is that the primary ENI is not used for pods, so max pods per node goes down.

```bash
kubectl set env daemonset aws-node -n kube-system ENABLE_PREFIX_DELEGATION=true
kubectl set env daemonset aws-node -n kube-system AWS_VPC_K8S_CNI_CUSTOM_NETWORK_CFG=true \
  ENI_CONFIG_LABEL_DEF=topology.kubernetes.io/zone
```

```yaml
apiVersion: crd.k8s.amazonaws.com/v1alpha1
kind: ENIConfig
metadata:
  name: us-east-1a            # matches the zone label value
spec:
  subnet: subnet-0abc123      # pod subnet in 100.64.x.x
  securityGroups: ["sg-0123"]
```

- In production I set these values through the EKS managed add-on configuration, not with `kubectl set env`, so an add-on update does not undo them. Node max-pods also has to match (in Karpenter, `maxPods` in the EC2NodeClass kubelet section).

**Likely follow-ups:**
- *How do you check free IPs?* `aws ec2 describe-subnets --query 'Subnets[].[SubnetId,AvailableIpAddressCount]'`. I also check the CloudWatch / ipamd metrics from aws-node.
- *Can VPC CNI enforce NetworkPolicy now?* Yes. Turn on `enableNetworkPolicy` in the add-on config. It uses an eBPF node agent, so you do not need Calico just for policies.

---

### Q53. NetworkPolicy — default deny, allowing specific traffic, the namespaceSelector/podSelector AND vs OR trap, DNS egress.

**Short answer (say this first, ~20–30 sec):** By default all pods can talk to all pods. A NetworkPolicy selects pods and makes them isolated for ingress, egress, or both. After that, only the traffic you allow can pass. The good pattern is a default deny in every namespace, then small allow rules. Always allow DNS egress, or everything breaks. Also watch the YAML: one list item with both selectors means AND, two list items mean OR.

**Detailed explanation (how to explain it to the interviewer):**
- The CNI must support policies (Calico, Cilium, or VPC CNI with network policy turned on). If it does not, the policy objects are accepted but do nothing.
- Policies only add allows. There is no "deny" rule in the standard API. You get deny by selecting the pods and allowing nothing.

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-all
  namespace: payments
spec:
  podSelector: {}
  policyTypes: ["Ingress", "Egress"]
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-dns
  namespace: payments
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
    - { protocol: UDP, port: 53 }
    - { protocol: TCP, port: 53 }
```

- **The AND vs OR trap:**
  - `- namespaceSelector: ...` followed by `podSelector: ...` with **no dash** = one rule = **AND** (pods with that label, in namespaces with that label). This is what the DNS rule above uses.
  - `- namespaceSelector: ...` and a separate `- podSelector: ...` = two rules = **OR**. The second rule means "any pod with this label in **my own** namespace", and the first means "every pod in those namespaces". This is often much wider than you wanted.
- **Allow a specific flow:** for example, allow ingress to `app: api` only from `app: frontend` on port 8080. Remember that egress from the frontend must also be allowed if it is under default deny too.
- **Testing:**

```bash
kubectl -n payments run tmp --rm -it --image=busybox:1.36 -- wget -qO- -T 3 http://api:8080
kubectl describe networkpolicy -n payments
```

**Likely follow-ups:**
- *Can NetworkPolicy allow by domain name?* Not in the standard API. It works with IPs (`ipBlock`). For FQDN rules you need Cilium or Calico extensions.
- *Is traffic on existing connections cut?* It depends on the CNI. Do not rely on it. Test before and after the change.

---

### Q54. RBAC — Role, ClusterRole, RoleBinding, ClusterRoleBinding, ServiceAccounts; give an example and how to verify.

**Short answer (say this first, ~20–30 sec):** RBAC decides who can do which verbs on which resources. A Role lists permissions inside one namespace. A ClusterRole lists permissions cluster-wide or for reusable sets. A RoleBinding or ClusterRoleBinding gives a Role to a user, a group, or a ServiceAccount. ServiceAccounts are identities for pods and pipelines. I always verify with `kubectl auth can-i`.

**Detailed explanation (how to explain it to the interviewer):**
- RBAC only allows. There are no deny rules. Anything not allowed is denied.
- **Four objects:**
  - **Role:** rules in one namespace.
  - **ClusterRole:** rules for cluster-scoped things (nodes, PVs, namespaces), or a reusable template.
  - **RoleBinding:** grants a Role **or a ClusterRole** but only inside its namespace. This is a nice trick: define `deployer` once as a ClusterRole and bind it per namespace.
  - **ClusterRoleBinding:** grants across all namespaces. Use it rarely.
- **Example:** a CI ServiceAccount that can deploy only in `dev`:

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: ci-deployer
  namespace: dev
---
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: deployer
  namespace: dev
rules:
- apiGroups: ["apps"]
  resources: ["deployments", "statefulsets"]
  verbs: ["get", "list", "watch", "create", "update", "patch"]
- apiGroups: [""]
  resources: ["services", "configmaps", "pods"]
  verbs: ["get", "list", "watch", "create", "update", "patch"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: ci-deployer-binding
  namespace: dev
subjects:
- kind: ServiceAccount
  name: ci-deployer
  namespace: dev
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: Role
  name: deployer
```

- **Verify:**

```bash
kubectl auth can-i patch deployments -n dev --as=system:serviceaccount:dev:ci-deployer   # yes
kubectl auth can-i delete nodes --as=system:serviceaccount:dev:ci-deployer               # no
kubectl auth can-i --list -n dev --as=system:serviceaccount:dev:ci-deployer
kubectl auth whoami
```

- **Good practice:** least privilege. Avoid wildcards (`*`). Be careful with `secrets` get/list, `pods/exec`, and `escalate`/`bind`/`impersonate` verbs. Since Kubernetes 1.24, SA tokens are short-lived and projected. For a token use `kubectl create token ci-deployer -n dev --duration=1h`. Set `automountServiceAccountToken: false` for pods that do not call the API.
- Note: Helm needs rights on every kind the chart creates, plus Secrets in the namespace, because it stores release state there.

**Likely follow-ups:**
- *Role vs ClusterRole bound with a RoleBinding?* Both give rights only in that namespace. The ClusterRole is simply reusable.
- *What is aggregation?* A ClusterRole with `aggregationRule` collects rules from other ClusterRoles by label. The built-in `admin`/`edit`/`view` roles work this way, so CRDs can extend them.

---

### Q55. How do users and CI/CD authenticate to EKS (Access Entries vs aws-auth ConfigMap, kubeconfig, aws eks get-token)?

**Short answer (say this first, ~20–30 sec):** Authentication to EKS uses AWS IAM. kubectl runs `aws eks get-token`, which creates a signed STS token. EKS checks it and finds the IAM role behind it. Then authorization happens. The old way mapped IAM roles to Kubernetes users and groups in the `aws-auth` ConfigMap. The current way is EKS Access Entries, managed through the EKS API. For CI/CD, the pipeline assumes an IAM role, and that role has an access entry with limited rights.

**Detailed explanation (how to explain it to the interviewer):**
- **Flow:**
  1. `aws eks update-kubeconfig --name prod --region us-east-1` writes a kubeconfig. Its `exec` section calls `aws eks get-token`.
  2. The token is a pre-signed STS `GetCallerIdentity` URL (prefix `k8s-aws-v1.`). It is short-lived, about 15 minutes.
  3. The EKS authenticator checks it with STS and gets the IAM ARN.
  4. That ARN is mapped to a Kubernetes identity through Access Entries or aws-auth. Then RBAC (or EKS access policies) decides what it can do.
- **aws-auth ConfigMap problems:** it is one YAML file in kube-system. One bad edit can lock everyone out. It is not visible in IAM/CloudTrail as a clear API action, and it is hard to manage with IaC. It is now deprecated.
- **Access Entries:** set the cluster `authenticationMode` to `API` (or `API_AND_CONFIG_MAP` while migrating). Each principal is an EKS API object, so Terraform and CloudTrail handle it well.

```bash
aws eks create-access-entry --cluster-name prod \
  --principal-arn arn:aws:iam::111122223333:role/jenkins-deployer --type STANDARD

aws eks associate-access-policy --cluster-name prod \
  --principal-arn arn:aws:iam::111122223333:role/jenkins-deployer \
  --policy-arn arn:aws:eks::aws:cluster-access-policy/AmazonEKSEditPolicy \
  --access-scope type=namespace,namespaces=payments-dev

aws eks list-access-entries --cluster-name prod
kubectl auth whoami
```

- **Two ways to authorize an access entry:** attach an AWS-managed access policy (`AmazonEKSClusterAdminPolicy`, `AmazonEKSAdminPolicy`, `AmazonEKSEditPolicy`, `AmazonEKSViewPolicy`) with a cluster or namespace scope. Or set `--kubernetes-groups` on the entry and write your own RBAC bindings for that group. I use the second way when I need fine-grained rights.
- **CI/CD:** the pipeline should not use long-lived access keys. Jenkins on EC2/EKS uses an instance role or Pod Identity. GitHub Actions or GitLab use OIDC federation to assume a role. That role has a narrow access entry.
- **Break-glass:** keep one admin role with an access entry, and turn off `bootstrapClusterCreatorAdminPermissions` when IaC creates the cluster, so admin is explicit.

**Likely follow-ups:**
- *"You must be logged in to the server (Unauthorized)" — what do you check?* `aws sts get-caller-identity` to see which role I really am, then `aws eks list-access-entries` to check that this exact role ARN is there.
- *How to migrate from aws-auth?* Switch to `API_AND_CONFIG_MAP`, create matching access entries, test, then switch to `API`. This switch is one-way.

---

### Q56. IRSA vs EKS Pod Identity — how pods get AWS permissions.

**Short answer (say this first, ~20–30 sec):** Both give a pod its own IAM role, so we never put access keys in pods or give wide rights to the node role. IRSA uses the cluster OIDC provider and an annotation on the ServiceAccount. EKS Pod Identity is newer and simpler. You create an association in the EKS API, and an agent on each node gives the credentials. For new EKS work I use Pod Identity. IRSA is still needed for Fargate and for some older setups.

**Detailed explanation (how to explain it to the interviewer):**
- **IRSA (IAM Roles for Service Accounts):**
  1. Create an IAM OIDC provider for the cluster.
  2. The role trust policy trusts that OIDC provider, with a condition on `sub = system:serviceaccount:<ns>:<sa>` and `aud = sts.amazonaws.com`.
  3. Annotate the ServiceAccount. A webhook injects `AWS_ROLE_ARN` and `AWS_WEB_IDENTITY_TOKEN_FILE`. The SDK calls `AssumeRoleWithWebIdentity`.

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: orders
  namespace: payments
  annotations:
    eks.amazonaws.com/role-arn: arn:aws:iam::111122223333:role/orders-s3
```

- **Pain points with IRSA:** every cluster has a different OIDC issuer, so trust policies must change for every new cluster or blue/green cluster. There is also an IAM limit on OIDC providers per account, and trust policies have a size limit.
- **EKS Pod Identity:**
  1. Install the `eks-pod-identity-agent` add-on (a DaemonSet).
  2. The role trust policy trusts the service principal `pods.eks.amazonaws.com` with `sts:AssumeRole` and `sts:TagSession`. This is the same for every cluster, so the role is reusable.
  3. Create the association:

```bash
aws eks create-pod-identity-association --cluster-name prod \
  --namespace payments --service-account orders \
  --role-arn arn:aws:iam::111122223333:role/orders-s3
aws eks list-pod-identity-associations --cluster-name prod
```

  - The pod gets credentials from the agent at a link-local address through `AWS_CONTAINER_CREDENTIALS_FULL_URI`. No annotation is needed.
  - Session tags (cluster name, namespace, SA) let you write ABAC policies, so one role can serve many teams safely.
- **Both:** the app must use a recent AWS SDK. Restart pods after you change the association, because credentials are injected at pod start. Block pod access to the node instance metadata (IMDSv2 with hop limit 1), so pods cannot fall back to the node role.

**Likely follow-ups:**
- *Pod gets AccessDenied — how to debug?* `kubectl exec` and run `aws sts get-caller-identity` (or check env vars) to see which role is used. Then check the trust policy, the namespace/SA names, and CloudTrail for the denied call.
- *Does Pod Identity work on Fargate?* No. Fargate pods still use IRSA.

---

### Q57. How do you secure Secrets in Kubernetes (etcd KMS encryption, RBAC, External Secrets Operator, Secrets Store CSI, Vault, Sealed Secrets)?

**Short answer (say this first, ~20–30 sec):** A Kubernetes Secret is only base64, not encryption. So I secure secrets in layers. Encrypt etcd at rest with KMS. Limit who can read Secrets with RBAC. Keep the real source of truth in an external store like Vault or AWS Secrets Manager, and sync it in with External Secrets Operator or the Secrets Store CSI driver. Never commit plain secrets to Git. If secrets must live in Git, use Sealed Secrets or SOPS.

**Detailed explanation (how to explain it to the interviewer):**
- **Encryption at rest:** on self-managed clusters, use an `EncryptionConfiguration` (`apiserver.config.k8s.io/v1`) with a KMS v2 provider. On EKS, Kubernetes API data is now envelope-encrypted with KMS by default, and you can choose your own customer-managed KMS key for more control and audit.
- **RBAC:** `get`/`list`/`watch` on `secrets` is like reading the passwords. Also, anyone who can create pods in a namespace can mount any Secret in that namespace. So namespace boundaries matter.
- **External Secrets Operator (ESO):** the controller reads from Vault, Secrets Manager or SSM and creates a normal Kubernetes Secret. It also refreshes it on a schedule.

```yaml
apiVersion: external-secrets.io/v1
kind: ExternalSecret
metadata:
  name: db-creds
  namespace: payments
spec:
  refreshInterval: 1h
  secretStoreRef:
    name: aws-secrets-manager
    kind: ClusterSecretStore
  target:
    name: db-creds
  data:
  - secretKey: password
    remoteRef:
      key: prod/payments/db
      property: password
```

- **Secrets Store CSI driver:** mounts secrets as files directly from the provider (`SecretProviderClass`). It can avoid a Kubernetes Secret object completely, which is good for strict audits. Syncing to env vars is optional.
- **Vault:** Vault Agent Injector (annotations like `vault.hashicorp.com/agent-inject: "true"` and `vault.hashicorp.com/role`) or the Vault Secrets Operator. Pods log in with the Kubernetes auth method using their ServiceAccount token. Vault also supports dynamic DB credentials with a TTL, which is the strongest option.
- **Sealed Secrets / SOPS:** encrypt with a cluster public key (`kubeseal`) or KMS (SOPS), so the encrypted file is safe in Git. Good for GitOps, but rotation is still manual.
- **Hygiene:** do not print secrets in CI logs, mask them in Jenkins, rotate them, and prefer mounted files over env vars (env vars leak in crash dumps and `describe` output).

**Likely follow-ups:**
- *ESO vs CSI driver?* ESO creates a normal Secret, so apps need no changes and env vars work. CSI avoids storing the secret in etcd but needs a mounted volume and a running pod.
- *How do apps pick up a rotated secret?* Mounted files update after a short delay, but env vars do not. Use a reloader (like stakater Reloader) or a checksum annotation to roll the pods.

---

### Q58. Pod security — securityContext, Pod Security Admission (restricted/baseline), Kyverno/OPA Gatekeeper.

**Short answer (say this first, ~20–30 sec):** I secure pods at two levels. In the pod spec I set a securityContext: run as non-root, read-only root filesystem, no privilege escalation, and drop all capabilities. At the cluster level I enforce it. Pod Security Admission applies the built-in baseline or restricted profiles per namespace. Kyverno or OPA Gatekeeper add custom rules, like "only images from our registry" or "requests and limits are required".

**Detailed explanation (how to explain it to the interviewer):**
- **A hardened securityContext:**

```yaml
spec:
  securityContext:
    runAsNonRoot: true
    runAsUser: 10001
    fsGroup: 10001
    seccompProfile:
      type: RuntimeDefault
  containers:
  - name: app
    image: registry.example.com/app:1.4.2
    securityContext:
      allowPrivilegeEscalation: false
      readOnlyRootFilesystem: true
      capabilities:
        drop: ["ALL"]
```

  With `readOnlyRootFilesystem`, mount an `emptyDir` for `/tmp` if the app needs it.
- **Pod Security Admission (PSA):** it is built in and replaced PodSecurityPolicy (removed in 1.25). You label namespaces with three modes:

```bash
kubectl label ns payments \
  pod-security.kubernetes.io/enforce=restricted \
  pod-security.kubernetes.io/warn=restricted \
  pod-security.kubernetes.io/audit=restricted
```

  - **privileged:** no limits (for system namespaces like CNI or CSI).
  - **baseline:** blocks the obvious risks: privileged, hostNetwork/hostPID, hostPath, and dangerous capabilities.
  - **restricted:** baseline plus non-root, drop ALL, seccomp RuntimeDefault, and no privilege escalation.
  - Rollout tip: start with `warn` and `audit`, fix the workloads, then turn on `enforce`. Remember that PSA checks pods, so a bad Deployment is accepted but its ReplicaSet cannot create pods. `warn` shows this early.
- **Kyverno / Gatekeeper:** PSA has only three fixed profiles. For custom rules use a policy engine. Kyverno writes policies in YAML. Gatekeeper uses Rego. Both can audit existing resources, and Kyverno can also mutate and verify image signatures.

```yaml
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: require-requests-limits
spec:
  background: true
  rules:
  - name: check-resources
    match:
      any:
      - resources:
          kinds: ["Pod"]
    validate:
      failureAction: Enforce
      message: "CPU/memory requests and memory limit are required."
      pattern:
        spec:
          containers:
          - resources:
              requests: { cpu: "?*", memory: "?*" }
              limits: { memory: "?*" }
```

- Also good to know: **ValidatingAdmissionPolicy** (CEL rules) is GA since Kubernetes 1.30. It handles simple checks without installing an extra controller.

**Likely follow-ups:**
- *An app needs to bind port 80 as non-root — what do you do?* Run it on 8080 and map it in the Service. Only if you really must, add the `NET_BIND_SERVICE` capability.
- *Kyverno vs Gatekeeper?* Kyverno is easier for YAML-focused teams and can mutate and generate. Gatekeeper/Rego is more flexible for complex logic and is already common where OPA is used elsewhere.

---

### Q59. Container image security — scanning, signing (cosign), private registries, no :latest, admission policies.

**Short answer (say this first, ~20–30 sec):** I protect images across the whole supply chain. Build from small, trusted base images. Scan in CI and fail the build on critical CVEs. Sign the image with cosign. Push only to a private registry like Harbor or ECR. Deploy by fixed version or digest, never `:latest`. Then an admission policy in the cluster blocks images that are unsigned or come from unknown registries.

**Detailed explanation (how to explain it to the interviewer):**
- **Build:** use minimal or distroless base images, multi-stage builds, and a non-root user. Pin base image versions. Do not put secrets in layers.
- **Scan in CI (shift left):**

```bash
trivy image --exit-code 1 --severity CRITICAL,HIGH --ignore-unfixed \
  registry.example.com/payments/api:1.8.3
```

  Also scan in the registry. Harbor has Trivy built in and can block pulls of vulnerable images. ECR has enhanced scanning through Amazon Inspector, which rescans when new CVEs come out. Scanning once at build time is not enough.
- **Sign and verify:**

```bash
cosign sign --key awskms:///alias/cosign registry.example.com/payments/api@sha256:<digest>
cosign verify --key cosign.pub registry.example.com/payments/api@sha256:<digest>
```

  Keyless signing (Sigstore OIDC) is also an option in CI. You can attach an SBOM (from Syft) and provenance as attestations.
- **Why no `:latest`:** you cannot tell which code is running, rollback is unclear, and with `IfNotPresent` different nodes can run different images. Use immutable tags (for example, git SHA or semver) and turn on tag immutability in ECR or Harbor. Digests are the strongest option.
- **Admission control:** a Kyverno policy can check the registry and the signature.

```yaml
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: verify-signed-images
spec:
  webhookConfiguration:
    failurePolicy: Fail
  rules:
  - name: verify-cosign
    match:
      any:
      - resources:
          kinds: ["Pod"]
    verifyImages:
    - imageReferences: ["registry.example.com/*"]
      failureAction: Enforce
      attestors:
      - entries:
        - keys:
            publicKeys: |-
              -----BEGIN PUBLIC KEY-----
              <your cosign public key>
              -----END PUBLIC KEY-----
```

  Add a second rule that blocks any image not from `registry.example.com/`.
- **Private registry access:** on EKS, nodes pull from ECR using the node IAM role. For Harbor or Nexus, use `imagePullSecrets` (better attached to the ServiceAccount), or a pull-through cache.

**Likely follow-ups:**
- *A critical CVE has no fix yet — what do you do?* Check if it is actually exploitable in our context. Add a time-limited, documented exception (a `.trivyignore` entry with an expiry or ticket), and track it. Do not just disable the gate.
- *Why sign if you already scan?* Scanning says the image is safe. Signing proves the image came from our pipeline and was not changed or replaced.

---

### Q60. PV, PVC, StorageClass, dynamic provisioning, access modes, reclaim policies.

**Short answer (say this first, ~20–30 sec):** A PersistentVolume is the real piece of storage in the cluster. A PersistentVolumeClaim is the app's request: "I need 20Gi, ReadWriteOnce". A StorageClass describes how to create volumes, for example gp3 EBS through the CSI driver. With dynamic provisioning, a new PVC causes the CSI driver to create the disk and the PV automatically. Access modes say how many nodes can mount it. The reclaim policy says what happens to the disk when the PVC is deleted.

**Detailed explanation (how to explain it to the interviewer):**
- **Static vs dynamic:** static means an admin creates PVs by hand and PVCs bind to them. Dynamic is the normal way today: the PVC names a StorageClass and the CSI provisioner creates the volume.

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: gp3
  annotations:
    storageclass.kubernetes.io/is-default-class: "true"
provisioner: ebs.csi.aws.com
parameters:
  type: gp3
  encrypted: "true"
reclaimPolicy: Delete
allowVolumeExpansion: true
volumeBindingMode: WaitForFirstConsumer
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: data
  namespace: payments
spec:
  accessModes: ["ReadWriteOnce"]
  storageClassName: gp3
  resources:
    requests:
      storage: 20Gi
```

- **Access modes:**
  - **RWO (ReadWriteOnce):** read-write by one **node** (many pods on the same node can still use it). EBS, most block storage.
  - **ROX (ReadOnlyMany):** read-only by many nodes.
  - **RWX (ReadWriteMany):** read-write by many nodes. EFS, NFS, CephFS.
  - **RWOP (ReadWriteOncePod):** only one pod. GA since 1.29. Good for strict single-writer apps.
- **Reclaim policy:**
  - **Delete:** the disk is deleted with the PVC. This is the default for dynamic provisioning.
  - **Retain:** the PV goes to `Released` and the disk stays. An admin must clean up or rebind it. I use Retain for important production data.
  - `Recycle` is deprecated.
  - You can change it on an existing PV: `kubectl patch pv <pv> -p '{"spec":{"persistentVolumeReclaimPolicy":"Retain"}}'`.
- **Expansion:** with `allowVolumeExpansion: true`, just edit the PVC size. You cannot shrink a volume.
- **Debugging:**

```bash
kubectl get pvc,pv -n payments
kubectl describe pvc data -n payments      # events: provisioning errors
kubectl get csidrivers; kubectl -n kube-system logs deploy/ebs-csi-controller -c csi-provisioner
```

  A PVC stuck in `Pending` is usually caused by a wrong StorageClass name, a missing CSI driver or IAM permission, or `WaitForFirstConsumer` (which is normal until a pod uses it).

**Likely follow-ups:**
- *What protects a PVC from deletion while a pod uses it?* The `kubernetes.io/pvc-protection` finalizer. Deletion waits until no pod uses it.
- *How do you back up a PV?* CSI VolumeSnapshots (`snapshot.storage.k8s.io/v1`) or Velero, plus application-level backups for databases.

---

### Q61. EBS vs EFS on EKS — the AZ problem and volumeBindingMode: WaitForFirstConsumer.

**Short answer (say this first, ~20–30 sec):** EBS is block storage that lives in one Availability Zone and attaches to one node at a time, so it is RWO. EFS is a regional NFS file system, so it is RWX and works across AZs. The AZ problem: if the EBS volume is created in AZ-a but the pod is scheduled in AZ-b, the pod cannot start. `WaitForFirstConsumer` fixes this. The volume is created only after the scheduler picks a node, in that node's AZ.

**Detailed explanation (how to explain it to the interviewer):**
- **EBS:** low latency and good for databases and single-writer apps. gp3 lets you set IOPS and throughput separately. Limits: one AZ, RWO, and a per-instance limit on how many volumes can be attached.
- **EFS:** shared across pods and AZs. It is good for shared content, uploads, and ML datasets. It has higher latency, and the cost is per GB used. It is not a good fit for heavy database I/O.
- **The AZ problem in detail:**
  - With `Immediate` binding, the PV is created as soon as the PVC exists, in some AZ. The pod is then forced to that AZ by the PV's node affinity. If there is no free node there, the pod stays `Pending` with "volume node affinity conflict".
  - With `WaitForFirstConsumer`, the scheduler first picks a node, taking into account CPU, affinity, taints and so on. Then the volume is created in that AZ.
- **It still matters after creation:** a StatefulSet pod with an EBS volume in AZ-a can **only** run in AZ-a forever. So:
  - Make sure every AZ has node capacity. With Cluster Autoscaler, use one node group per AZ. Karpenter handles this naturally because it reads the volume's zone requirement.
  - Spread replicas across AZs with `topologySpreadConstraints` so losing one AZ does not take all replicas.
  - To move a volume to another AZ, use snapshot and restore.

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: efs
provisioner: efs.csi.aws.com
parameters:
  provisioningMode: efs-ap
  fileSystemId: fs-0123456789abcdef0
  directoryPerms: "700"
```

- **Setup needs:** EBS CSI and EFS CSI are EKS add-ons. Their controllers need IAM permissions (Pod Identity or IRSA). EFS also needs mount targets in each AZ, and a security group that allows NFS (TCP 2049) from the nodes.
- In EKS Auto Mode, block storage uses the provisioner `ebs.csi.eks.amazonaws.com` instead, so check StorageClasses when you move to Auto Mode.

**Likely follow-ups:**
- *A node in AZ-a died and the StatefulSet pod is stuck — why?* Its EBS volume can only attach in AZ-a. You need capacity in AZ-a (or Karpenter will create it). Also, the old attachment may need time to detach, so check VolumeAttachment objects.
- *Can you use EFS for a database?* Technically yes, but it is not recommended because of latency and locking behaviour. Use EBS or a managed database like RDS.

---

### Q62. StatefulSets in depth — stable identity, headless Service, volumeClaimTemplates, ordered rollout, scaling stateful apps.

**Short answer (say this first, ~20–30 sec):** A StatefulSet is for apps where each replica has its own identity and data, like Kafka, ZooKeeper, or database clusters. Each pod gets a fixed name (`app-0`, `app-1`), a stable DNS name through a headless Service, and its own PVC from `volumeClaimTemplates`. That PVC follows the pod even if it moves to another node. By default pods are created, updated and removed in order.

**Detailed explanation (how to explain it to the interviewer):**
- **Stable identity:** pod `kafka-0` is always `kafka-0`. Its DNS name is `kafka-0.kafka-headless.data.svc.cluster.local`. Peers use these names for cluster membership.
- **Headless Service:** `clusterIP: None`. DNS returns the pod IPs instead of one virtual IP, and creates per-pod records. The StatefulSet points to it with `serviceName`.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: kafka-headless
  namespace: data
spec:
  clusterIP: None
  selector: { app: kafka }
  ports: [{ name: broker, port: 9092 }]
---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: kafka
  namespace: data
spec:
  serviceName: kafka-headless
  replicas: 3
  podManagementPolicy: OrderedReady
  selector:
    matchLabels: { app: kafka }
  updateStrategy:
    type: RollingUpdate
    rollingUpdate:
      partition: 0
  persistentVolumeClaimRetentionPolicy:
    whenDeleted: Retain
    whenScaled: Retain
  template:
    metadata:
      labels: { app: kafka }
    spec:
      containers:
      - name: kafka
        image: registry.example.com/kafka:3.7.1
        volumeMounts: [{ name: data, mountPath: /var/lib/kafka }]
  volumeClaimTemplates:
  - metadata:
      name: data
    spec:
      accessModes: ["ReadWriteOnce"]
      storageClassName: gp3
      resources:
        requests: { storage: 100Gi }
```

- **Ordering:** with `OrderedReady`, pod 0 must be Ready before pod 1 starts. Scale-down goes from the highest number. `Parallel` skips this for faster start when the app does not need order.
- **Rolling update:** pods are updated one at a time from the highest number down. A **partition** gives a canary: with `partition: 2`, only pods with ordinal 2 or higher get the new version.
- **Scaling and data:** PVCs are **not** deleted on scale-down by default, so scaling back up reuses the data. `persistentVolumeClaimRetentionPolicy` (GA in recent versions) can delete them if you want. Scaling a database is not only about replicas. The app must rebalance (Kafka partitions) or join the cluster. That is why we use operators (Strimzi, CloudNativePG) for real databases.
- **Gotcha:** if an update gets stuck on a broken pod with `OrderedReady`, fixing the template is not always enough. You may need to delete the stuck pod.

**Likely follow-ups:**
- *Why not use a Deployment with a PVC?* All replicas would share one RWO PVC (which fails across nodes) and pod names are random, so you lose per-replica identity.
- *How do you resize a StatefulSet volume?* You cannot edit `volumeClaimTemplates`. Patch each PVC (if expansion is allowed), then recreate the StatefulSet with `--cascade=orphan` and the new template size.

---

### Q63. EKS architecture — what AWS manages vs you; managed node groups vs self-managed vs Fargate vs Karpenter; EKS add-ons.

**Short answer (say this first, ~20–30 sec):** In EKS, AWS runs the control plane: API servers and etcd across three AZs, with patching, scaling and backups. I own the data plane: the nodes, their OS and AMI, the add-ons, networking, IAM, workloads, and planning the upgrades. For compute there are managed node groups, self-managed nodes, Fargate, Karpenter, and now EKS Auto Mode, where AWS also manages nodes and core add-ons.

**Detailed explanation (how to explain it to the interviewer):**
- **Shared responsibility:**
  - **AWS:** control plane availability, etcd, control plane certificates, and the API endpoint (public, private, or both).
  - **Me:** starting version upgrades (one minor version at a time), node AMIs and patching, add-on versions, VPC and subnet design, security groups, IAM and access entries, and everything inside the cluster.
  - Versions get about 14 months of standard support, then about 12 months of paid extended support. Old versions cost more, so upgrades must be regular.
- **Compute options:**
  - **Managed node groups:** EC2 Auto Scaling groups that AWS creates and updates with graceful drain. Easy, and good for stable base capacity.
  - **Self-managed nodes:** your own ASG and AMI. Full control (custom OS, special bootstrap), but you do all the lifecycle work.
  - **Fargate:** serverless pods, one pod per micro-VM. No nodes to manage. Limits: no DaemonSets, no EBS volumes, no privileged pods, and it is slower to start. Good for small or bursty jobs.
  - **Karpenter:** watches pending pods and launches the right EC2 instance directly (no ASG), picking from many instance types, Spot or On-Demand. It also consolidates nodes to save cost. In v1 the objects are `NodePool` (`karpenter.sh/v1`) and `EC2NodeClass` (`karpenter.k8s.aws/v1`).
  - **EKS Auto Mode:** AWS runs Karpenter-based node management, plus VPC CNI, EBS CSI and the load balancer controller for you. Less control, less work.
- **Common pattern:** a small managed node group for system pods (CoreDNS, Karpenter itself), then Karpenter NodePools for application workloads.
- **EKS add-ons:** `vpc-cni`, `coredns`, `kube-proxy`, `aws-ebs-csi-driver`, `aws-efs-csi-driver`, `eks-pod-identity-agent`, and others. AWS tests the versions for compatibility, and I manage them through Terraform.

```bash
aws eks list-addons --cluster-name prod
aws eks describe-addon-versions --addon-name vpc-cni --kubernetes-version 1.32 \
  --query 'addons[].addonVersions[].addonVersion'
aws eks update-addon --cluster-name prod --addon-name coredns \
  --addon-version <version> --resolve-conflicts PRESERVE
```

- **Upgrade order:** check EKS Upgrade Insights and deprecated APIs, upgrade the control plane, then the add-ons, then the nodes (rolling, with PodDisruptionBudgets).

**Likely follow-ups:**
- *Karpenter vs Cluster Autoscaler?* Cluster Autoscaler scales existing ASGs with fixed instance types. Karpenter picks the best instance per pending pod and also consolidates, so it is usually faster and cheaper.
- *Can you SSH to the control plane?* No. You get control plane logs (api, audit, authenticator) by turning on control plane logging to CloudWatch.

---

### Q64. AWS Load Balancer Controller — ALB via Ingress vs NLB via Service, target-type ip vs instance, IngressGroup, subnet tags.

**Short answer (say this first, ~20–30 sec):** The AWS Load Balancer Controller runs in the cluster and creates AWS load balancers from Kubernetes objects. An Ingress with class `alb` creates an Application Load Balancer for HTTP/HTTPS with path and host rules. A Service of type LoadBalancer with the right annotations creates a Network Load Balancer for TCP/UDP. With target-type `ip`, traffic goes straight to pod IPs. With `instance`, it goes to a NodePort on the nodes.

**Detailed explanation (how to explain it to the interviewer):**
- **ALB through Ingress:**

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: payments
  namespace: payments
  annotations:
    alb.ingress.kubernetes.io/scheme: internet-facing
    alb.ingress.kubernetes.io/target-type: ip
    alb.ingress.kubernetes.io/listen-ports: '[{"HTTP":80},{"HTTPS":443}]'
    alb.ingress.kubernetes.io/ssl-redirect: "443"
    alb.ingress.kubernetes.io/certificate-arn: arn:aws:acm:us-east-1:111122223333:certificate/abc
    alb.ingress.kubernetes.io/group.name: shared-public
    alb.ingress.kubernetes.io/healthcheck-path: /healthz
spec:
  ingressClassName: alb
  rules:
  - host: pay.example.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service: { name: payments-api, port: { number: 8080 } }
```

- **NLB through Service:**

```yaml
apiVersion: v1
kind: Service
metadata:
  name: tcp-gateway
  annotations:
    service.beta.kubernetes.io/aws-load-balancer-type: external
    service.beta.kubernetes.io/aws-load-balancer-nlb-target-type: ip
    service.beta.kubernetes.io/aws-load-balancer-scheme: internal
spec:
  type: LoadBalancer
  selector: { app: tcp-gateway }
  ports: [{ port: 443, targetPort: 8443, protocol: TCP }]
```

  Without these annotations, the old in-tree cloud provider would create a Classic or NLB load balancer instead, so the annotations matter.
- **ip vs instance:**
  - **ip:** the ALB/NLB registers pod IPs directly. One hop less, health checks hit real pods, and it is required for Fargate. Works with VPC CNI because pod IPs are VPC IPs.
  - **instance:** registers nodes on a NodePort, then kube-proxy forwards to a pod, possibly on another node. Extra hop, and the client IP is lost unless you use `externalTrafficPolicy: Local`.
- **IngressGroup:** Ingresses with the same `group.name` share **one** ALB. This saves cost and keeps one DNS entry. The risk is that one team's bad annotation can affect the shared ALB, so I control groups per environment or per trust level. `group.order` sets rule priority.
- **Subnet discovery tags:** public subnets `kubernetes.io/role/elb=1`, private subnets `kubernetes.io/role/internal-elb=1`. Missing tags are the number one cause of "LB not created". You can also set subnets directly with the `alb.ingress.kubernetes.io/subnets` annotation.
- The controller needs IAM permissions (Pod Identity or IRSA). Newer versions also support the Gateway API, which is the future replacement for Ingress.

```bash
kubectl describe ingress payments -n payments        # events show errors
kubectl -n kube-system logs deploy/aws-load-balancer-controller
```

**Likely follow-ups:**
- *Pods are ready but the ALB returns 502/504 — what do you check?* Target group health in the console, the health check path and port, and security groups (ALB SG to pod/node SG on the target port). Also the app's keep-alive timeout compared to the ALB idle timeout.
- *How to get zero-downtime during rollouts?* Turn on pod readiness gates (label the namespace `elbv2.k8s.aws/pod-readiness-gate-inject=enabled`) and add a `preStop` sleep so the target is deregistered before the pod stops.

---

### Q65. Design a production-ready EKS platform (network, security, add-ons, deployments, observability, DR, cost).

**Short answer (say this first, ~20–30 sec):** I build it in layers, and all of it with Terraform. A VPC with private subnets in three AZs and enough IP space for pods. A private or restricted API endpoint, access entries and Pod Identity. Core add-ons and Karpenter. Policy enforcement. GitOps or pipeline deployments with Helm. Metrics, logs and traces with SLO alerts. Backups and a tested rebuild plan. Cost controls from day one.

**Detailed explanation (how to explain it to the interviewer):**
1. **Network:**
   - VPC across 3 AZs. Private subnets for nodes and pods, public subnets only for load balancers. Large CIDRs, or a secondary CIDR for pods, and maybe prefix delegation.
   - NAT gateway per AZ (no cross-AZ single point of failure). VPC endpoints for ECR, S3, STS and CloudWatch to cut NAT cost and keep traffic private.
   - Subnet tags for the load balancer controller.
2. **Cluster access and security:**
   - Private API endpoint (or public with a CIDR allow-list). Access entries for humans (SSO roles) and CI roles, with least privilege.
   - Pod Identity for workload IAM. KMS key for secrets encryption. IMDSv2 required.
   - PSA `restricted` on app namespaces, Kyverno for image registry, signature and resource rules, and default-deny NetworkPolicies.
   - Control plane audit logs to CloudWatch, plus GuardDuty EKS protection.
3. **Compute:** a small managed node group for system add-ons. Karpenter NodePools for apps (On-Demand for critical, Spot for stateless, Graviton where images support arm64). Bottlerocket or EKS-optimized AMIs.
4. **Add-ons:** VPC CNI, CoreDNS, kube-proxy, EBS/EFS CSI, Pod Identity agent, AWS Load Balancer Controller, ExternalDNS, cert-manager, External Secrets Operator, metrics-server, and Karpenter. All versions pinned in code.
5. **Deployments:** CI builds, scans and signs images. Deploy with Helm, through Argo CD (pull) or a pipeline (push). Every workload has requests/limits, probes, PDBs, topology spread across AZs, and HPA. Progressive delivery for critical services.
6. **Observability:** Prometheus (or Amazon Managed Prometheus) with Grafana. Logs with Fluent Bit to CloudWatch or OpenSearch. Traces with OpenTelemetry. Alerts on SLOs (error rate, latency), not only CPU.
7. **DR:** the cluster is rebuildable from Terraform plus Git. Velero for cluster objects and PV snapshots. Data in managed services with cross-region backups. Run a restore drill regularly.
8. **Cost:** right-size requests, Karpenter consolidation, Spot and Graviton, Kubecost or split cost allocation by namespace, and scale down non-prod outside office hours.
9. **Operations:** an upgrade runbook (one minor version at a time, check deprecated APIs), blue/green clusters for risky changes, and on-call runbooks.

**Likely follow-ups:**
- *One cluster or many?* At least separate prod and non-prod clusters. Inside prod, split further only for hard isolation (compliance, noisy tenants) or blast radius.
- *How do you make upgrades safe?* Test in non-prod first, check deprecated APIs with EKS Upgrade Insights and tools like Pluto or kubent, use PDBs, and roll nodes gradually. For a high-risk upgrade, use a blue/green cluster and shift traffic.

---

### Q66. Multi-tenancy in a shared cluster — namespaces, RBAC, quotas, network policies, node isolation.

**Short answer (say this first, ~20–30 sec):** In a shared cluster each team gets its own namespaces as the main boundary. RBAC limits who can do what there. ResourceQuotas and LimitRanges stop one team from using all the resources. Default-deny NetworkPolicies isolate traffic. Pod Security Admission blocks risky pods. For stronger isolation I add dedicated nodes with taints. But namespaces are a soft boundary. For untrusted tenants, separate clusters are safer.

**Detailed explanation (how to explain it to the interviewer):**
- **Namespace per team and environment**, with labels like `team=payments`. Tools (policies, cost reports) work by those labels.
- **RBAC:** bind the team group to a namespaced Role or the built-in `edit` ClusterRole using a RoleBinding. No cluster-wide rights. Platform admins only use ClusterRoleBindings.
- **Quotas and defaults:**

```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: team-quota
  namespace: payments
spec:
  hard:
    requests.cpu: "20"
    requests.memory: 40Gi
    limits.memory: 60Gi
    pods: "100"
    persistentvolumeclaims: "20"
    services.loadbalancers: "2"
---
apiVersion: v1
kind: LimitRange
metadata:
  name: defaults
  namespace: payments
spec:
  limits:
  - type: Container
    defaultRequest: { cpu: 100m, memory: 128Mi }
    default: { memory: 512Mi }
```

  With a quota on CPU or memory, every pod must have requests. The LimitRange gives defaults so pods are not rejected.
- **Network:** default-deny per namespace, allow inside the namespace, and allow from the ingress controller and monitoring namespaces only.
- **Pod security:** PSA `restricted` on tenant namespaces, plus Kyverno rules (approved registries, no `hostPath`, no NodePort or LoadBalancer without approval).
- **Node isolation:** for sensitive or noisy tenants, use dedicated nodes with a taint (`dedicated=payments:NoSchedule`) plus a matching toleration and node affinity. With Karpenter, make a NodePool per tenant with its own taints and labels. Kyverno can add the toleration automatically, so tenants cannot place pods on other nodes.
- **Fairness:** PriorityClasses so system pods win, and API Priority and Fairness protects the API server from one noisy client.
- **Cost:** chargeback per namespace with Kubecost or EKS split cost allocation.
- **Limits of soft multi-tenancy:** pods share the kernel, and cluster-scoped objects like CRDs are shared. Options for harder isolation: virtual clusters (vCluster), sandbox runtimes (gVisor, Kata), or a cluster per tenant.

**Likely follow-ups:**
- *How do you onboard a new team quickly?* A template (Helm chart or Kyverno generate policy) creates the namespace, RoleBinding, quota, LimitRange, default NetworkPolicies and PSA labels in one step.
- *A team needs a CRD — what do you do?* CRDs are cluster-wide, so the platform team reviews and installs them centrally. Tenants then get namespaced RBAC on the custom resources.

---

### Q67. Helm — what it is (explain simply), chart structure, release, values per environment, key commands, rollback.

**Short answer (say this first, ~20–30 sec):** Helm is the package manager for Kubernetes. A chart is a folder of YAML templates with placeholders, plus a `values.yaml` with default settings. When I install a chart with my values, Helm renders the final YAML and applies it. That installed copy is called a release. Helm keeps every revision, so I can see history and roll back with one command. We use one chart for all environments and only change the values file per environment.

**Detailed explanation (how to explain it to the interviewer):**
- **Simple way to say it:** the chart is the recipe, the values file is the ingredients for this environment, and the release is the dish that is cooking in the cluster.
- **Chart structure:**

```text
payments-api/
  Chart.yaml          # name, version (chart), appVersion, dependencies
  values.yaml         # defaults
  values-dev.yaml     # per-environment overrides (often kept in a separate config repo)
  values-prod.yaml
  templates/
    deployment.yaml
    service.yaml
    ingress.yaml
    hpa.yaml
    _helpers.tpl      # named templates: labels, names
    NOTES.txt
  charts/             # sub-chart dependencies
```

- **Template example:** `image: "{{ .Values.image.repository }}:{{ .Values.image.tag | default .Chart.AppVersion }}"`, and `replicas: {{ .Values.replicaCount }}`.
- **Values order:** chart defaults, then `-f` files from left to right, then `--set`. The last one wins. I avoid many `--set` flags in pipelines. Values files in Git are easier to review.
- **Key commands:**

```bash
helm lint ./payments-api -f values-prod.yaml
helm template payments ./payments-api -f values-prod.yaml | kubectl apply --dry-run=server -f -
helm upgrade --install payments ./payments-api -n payments --create-namespace \
  -f values-prod.yaml --set image.tag=1.8.3 --wait --timeout 10m
helm list -n payments
helm history payments -n payments
helm get values payments -n payments          # what values are live
helm get manifest payments -n payments        # what YAML is live
helm rollback payments 12 -n payments --wait
```

- **How Helm stores state:** each revision is saved as a Secret in the release namespace (`sh.helm.release.v1.payments.v13`). `--history-max` limits how many are kept. Rollback creates a **new** revision with the old content. It does not delete history.
- **Limits of rollback:** it does not roll back database migrations or PVC data. So schema changes must be backward compatible.
- **Note:** Helm 4 was released in late 2025 (with server-side apply and some flag changes). Most production teams still run Helm 3, so I explain things with Helm 3 commands.

**Likely follow-ups:**
- *`version` vs `appVersion` in Chart.yaml?* `version` is the chart package version (bump it when the templates change). `appVersion` is the application version it deploys, used for info or as a default tag.
- *A release is stuck in `pending-upgrade` — what do you do?* Usually a previous run was killed. Check `helm history`, then `helm rollback` to the last good revision. As a last step, remove the stuck release Secret, carefully.

---

### Q68. Helm advanced — hooks, helm diff, --atomic/--wait, library charts, OCI registries, helm-secrets.

**Short answer (say this first, ~20–30 sec):** Hooks let me run jobs at specific points, like a database migration before an upgrade. helm diff shows exactly what will change before I apply it. `--wait` waits until resources are ready, and `--atomic` rolls back automatically if the upgrade fails. Library charts share common templates across many charts. OCI registries store charts like images. helm-secrets with SOPS keeps encrypted values in Git.

**Detailed explanation (how to explain it to the interviewer):**
- **Hooks:** annotations on a resource, usually a Job.

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: "{{ .Release.Name }}-db-migrate"
  annotations:
    "helm.sh/hook": pre-upgrade,pre-install
    "helm.sh/hook-weight": "0"
    "helm.sh/hook-delete-policy": before-hook-creation,hook-succeeded
spec:
  backoffLimit: 1
  template:
    spec:
      restartPolicy: Never
      containers:
      - name: migrate
        image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
        args: ["migrate"]
```

  Other hooks: `post-install`, `post-upgrade`, `pre-delete`, `pre-rollback`, and `test` (`helm test`). Hook resources are not part of the release, so you must clean them up with the delete policy. If a pre-upgrade hook fails, the upgrade stops.
- **helm diff (plugin):** `helm diff upgrade payments ./chart -f values-prod.yaml -n payments`. In a pipeline I show the diff, and for prod a person approves it. This is how a push model gets a review step.
- **`--wait` and `--atomic`:** `--wait` waits for Deployments, StatefulSets and Jobs to be ready, up to `--timeout`. `--atomic` turns on `--wait` and rolls back on failure. Use it so a broken release does not stay half-deployed. In Helm 4 `--atomic` is renamed `--rollback-on-failure`. Note: `--wait` only checks readiness. It does not check error rates, so I still run smoke tests after.
- **Library charts:** `type: library` in Chart.yaml. It only has named templates (`define`), no resources of its own. App charts add it as a dependency and call `{{ include "common.deployment" . }}`. Labels, probes and security contexts then stay the same across teams. This is the Helm version of a Jenkins shared library.
- **OCI registries:**

```bash
helm package ./payments-api
helm push payments-api-1.4.0.tgz oci://harbor.example.com/charts
helm upgrade --install payments oci://harbor.example.com/charts/payments-api --version 1.4.0 -f values-prod.yaml
```

  Harbor, ECR and Nexus all support this. Charts are versioned and immutable like images.
- **helm-secrets:** `helm secrets upgrade --install payments ./chart -f secrets.prod.yaml`. The file is encrypted with SOPS and a KMS or age key. For runtime secrets I still prefer Vault or ESO, so values do not end up in the Helm release Secret.

**Likely follow-ups:**
- *Why not use a hook for everything?* Hooks are outside the normal release lifecycle and are hard to debug. Use them only for one-time actions like migrations.
- *How do you test a chart?* `helm lint`, `helm template` with kubeconform for schema checks, unit tests with the helm-unittest plugin, and `helm test` after deployment.

---

### Q69. Helm vs Kustomize — when to use which, and using them together.

**Short answer (say this first, ~20–30 sec):** Helm uses templates and values, and it also manages releases with history and rollback. It is great for packaging and sharing an app. Kustomize uses no templates. You keep plain base YAML and apply overlays and patches per environment. It is built into kubectl. I use Helm for packaged apps and third-party software, and Kustomize for small environment differences or to patch a chart I do not own. They also work well together.

**Detailed explanation (how to explain it to the interviewer):**
- **Helm strengths:** parameterisation, dependencies, versioned packages, release history, rollback, and hooks. Nearly every vendor ships a Helm chart.
- **Helm weaknesses:** templates get complex (`if`/`range` everywhere), and the YAML is hard to read until rendered.
- **Kustomize strengths:** plain, valid YAML. Patches are clear. No template language to learn. `kubectl apply -k`.
- **Kustomize weaknesses:** no release concept or rollback. It is not great for packaging an app for other teams with many options.

```text
base/            deployment.yaml service.yaml kustomization.yaml
overlays/dev/    kustomization.yaml (replicas 1, image tag)
overlays/prod/   kustomization.yaml (replicas 4, resources patch)
```

```yaml
# overlays/prod/kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
namespace: payments
resources:
- ../../base
images:
- name: payments-api
  newName: harbor.example.com/payments/api
  newTag: "1.8.3"
patches:
- target:
    kind: Deployment
    name: payments-api
  patch: |-
    - op: replace
      path: /spec/replicas
      value: 4
```

- **Using them together:**
  1. **Kustomize inflates a Helm chart:** the `helmCharts` field in kustomization.yaml, built with `kustomize build --enable-helm`. Good for adding a label or sidecar to a vendor chart without forking it.
  2. **Helm post-renderer:** `helm upgrade --install ... --post-renderer ./kustomize-wrapper.sh`. Helm renders, Kustomize patches, and Helm still manages the release.
  3. **Argo CD** supports both natively, so a GitOps repo can mix them.
- **My rule of thumb:** our own microservices use one shared Helm chart (or library chart) with values per environment. Third-party tools use the vendor chart. Small one-off differences use a Kustomize patch, not a fork.

**Likely follow-ups:**
- *Why not just use `helm template` and apply plain YAML?* You lose release tracking, `helm rollback`, and hooks. Some GitOps tools do this on purpose, though, because they handle drift and history themselves.
- *How do you avoid forking a vendor chart?* Use its values first. If something is missing, use a post-renderer or Kustomize patch, and raise a PR upstream.

---

### Q70. GitOps and Argo CD — push vs pull, drift detection/self-heal, sync waves, app-of-apps/ApplicationSets, secrets in GitOps. (Candidate uses Jenkins+Helm push model; give an honest bridge.)

**Short answer (say this first, ~20–30 sec):** GitOps means Git is the single source of truth for what runs in the cluster. An agent inside the cluster, like Argo CD, pulls from Git and keeps the cluster matching it. In a push model, CI like Jenkins holds cluster credentials and runs `helm upgrade`. In a pull model, CI only updates Git, and Argo CD applies the change, detects drift, and can fix it. I know Argo CD concepts well and I know how I would migrate to it.

**Detailed explanation (how to explain it to the interviewer):**
- **Push vs pull:**
  - **Push:** simple and familiar. But CI needs cluster-admin-like credentials, and nothing fixes manual changes after deploy. If someone runs `kubectl edit`, the cluster drifts and nobody knows.
  - **Pull:** no cluster credentials in CI. Every change is a Git commit with review and audit. Drift is shown and can be reverted automatically. Rollback means `git revert`.
- **Argo CD Application:**

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: payments-prod
  namespace: argocd
spec:
  project: payments
  source:
    repoURL: https://git.example.com/platform/deploy-config.git
    targetRevision: main
    path: apps/payments
    helm:
      valueFiles: ["values-prod.yaml"]
  destination:
    server: https://kubernetes.default.svc
    namespace: payments
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions: ["CreateNamespace=true"]
```

- **Drift and self-heal:** Argo CD compares live state with Git and shows `OutOfSync`. With `selfHeal: true`, it reverts manual changes. With `prune: true`, it deletes things removed from Git. You can ignore fields that controllers change (like HPA-managed replicas) with `ignoreDifferences`.
- **Sync waves:** annotation `argocd.argoproj.io/sync-wave: "-1"`. Lower waves apply first, for example CRDs and namespaces before apps. Resource hooks (`PreSync`, `PostSync`) handle things like migrations.
- **App-of-apps and ApplicationSets:** app-of-apps is one parent Application that points to a folder of child Applications, which is good for bootstrapping a cluster. ApplicationSet generates many Applications from generators (list, git directories, clusters, matrix). For example, one template for "every service times every cluster".
- **Secrets in GitOps:** never plain secrets in Git. Use External Secrets Operator (Git holds only the reference), Sealed Secrets, or SOPS.
- **Honest bridge (how I would migrate our Jenkins setup):**
  1. Keep Jenkins for CI: build, test, scan, push the image to Harbor.
  2. Replace the `helm upgrade` stage with a step that commits the new image tag to a config repo (or a PR for prod).
  3. Argo CD syncs it. Start with manual sync in prod, then automate.
  4. Move existing releases service by service. Argo CD can take over existing resources.
  5. The rollback logic in our shared library becomes "revert the commit".

**Likely follow-ups:**
- *Image tag updates without CI commits?* Argo CD Image Updater can watch the registry and write the new tag back to Git.
- *Argo CD vs Flux?* Both are CNCF graduated. Argo CD has a strong UI and multi-cluster view. Flux is more CLI and CRD-driven. The concepts are the same.

---

### Q71. Service mesh (Istio/Linkerd) — what problems it solves (mTLS, traffic splitting, retries, observability) and when not to use it.

**Short answer (say this first, ~20–30 sec):** A service mesh moves service-to-service networking out of the app code and into the platform. It gives automatic mTLS between services, traffic control like canary splits, retries and timeouts, and the same metrics and traces for every service. Istio and Linkerd do this with sidecar proxies, and Istio also has a sidecar-less ambient mode. I would not add a mesh for a small number of services. It adds cost, latency and a lot of operational work.

**Detailed explanation (how to explain it to the interviewer):**
- **How it works:** a data plane of proxies (Envoy for Istio, linkerd2-proxy for Linkerd) catches all pod traffic. A control plane (istiod) sends them config and certificates. In Istio ambient mode, a per-node `ztunnel` handles L4 and mTLS, and optional waypoint proxies handle L7. This removes the per-pod sidecar cost.
- **Problems it solves:**
  - **mTLS everywhere:** each workload gets an identity (SPIFFE, from its ServiceAccount) and certificates that rotate automatically. This gives zero-trust encryption without app changes, which is useful for compliance in banking.
  - **Authorization:** rules like "only `frontend` can call `payments` on POST /pay".
  - **Traffic management:** weighted canary, header-based routing, mirroring, fault injection.
  - **Resilience:** retries, timeouts, circuit breaking, outlier detection.
  - **Observability:** golden metrics (requests, errors, latency) for every service, plus trace propagation.

```yaml
apiVersion: security.istio.io/v1
kind: PeerAuthentication
metadata:
  name: default
  namespace: payments
spec:
  mtls:
    mode: STRICT
---
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: payments-api
  namespace: payments
spec:
  hosts: ["payments-api"]
  http:
  - route:
    - destination: { host: payments-api, subset: v1 }
      weight: 90
    - destination: { host: payments-api, subset: v2 }
      weight: 10
    retries: { attempts: 2, perTryTimeout: 2s, retryOn: "5xx,connect-failure" }
    timeout: 5s
```

  (The `v1`/`v2` subsets are defined in a DestinationRule.)
- **When not to use it:**
  - Few services, or one team. NetworkPolicy plus TLS at the ingress is enough.
  - The team has no capacity to run it. Mesh upgrades, certificates and Envoy debugging need real skill.
  - Very latency-sensitive paths, or tight resources. Sidecars add CPU, memory and some latency.
  - Hidden risk: retries at both the app and the mesh can multiply load during an outage (retry storms).
- **Lighter options:** Linkerd (simpler, very light), Istio ambient, Cilium for mTLS and L7 policy, or Argo Rollouts / Flagger with the ingress controller for canary only.

**Likely follow-ups:**
- *How do you roll out Istio safely?* Install the control plane, then enable injection (or ambient) one namespace at a time with mTLS in `PERMISSIVE` mode. Check that everything works, then switch to `STRICT`.
- *Istio vs Linkerd?* Istio has more features (L7 policy, Gateway API, ambient). Linkerd is simpler and lighter with fewer moving parts.

---

### Q72. On-prem Kubernetes vs EKS — what changes operationally (control plane, etcd, load balancers/MetalLB/HAProxy, storage, upgrades).

**Short answer (say this first, ~20–30 sec):** On EKS, AWS runs the control plane, etcd, load balancer integration and storage drivers. On-prem, my team owns all of it. That means highly available control plane nodes, etcd backups, certificate renewal, an API load balancer, a way to expose LoadBalancer Services (like MetalLB or HAProxy), a storage backend, and careful upgrades of every layer down to the OS. It is more work and more risk, but you get full control.

**Detailed explanation (how to explain it to the interviewer):**
- **Control plane:** three control plane nodes (kubeadm, RKE2, or OpenShift), with a VIP in front of the API server using HAProxy plus keepalived, or an F5 load balancer. Watch certificate expiry:

```bash
kubeadm certs check-expiration
kubeadm certs renew all        # then restart the control plane static pods
```

- **etcd:** I own its health, disk performance (it needs fast disks, because high fsync latency causes leader elections), defragmentation, and **backups**.

```bash
ETCDCTL_API=3 etcdctl --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key \
  endpoint health
```

- **Load balancing:** there is no cloud controller, so a `type: LoadBalancer` Service stays `<pending>` forever. Options:
  - **MetalLB** gives IPs from a pool, using L2 (ARP) or BGP with the network team's routers.
  - An external **HAProxy or F5** in front of the ingress controller running on NodePorts or hostNetwork.
  - Ingress (NGINX, HAProxy) is the main entry point. DNS and certificates usually go through internal processes.
- **Storage:** there is no EBS. Use vSphere CSI, NetApp Trident, Ceph with Rook, Longhorn, or NFS. Each has its own failure modes and backup method.
- **Networking:** you pick and run the CNI (Calico or Cilium), plan pod and service CIDRs so they do not overlap with the corporate network, and work with the firewall and proxy teams.
- **Upgrades:** you upgrade everything yourself. With kubeadm:

```bash
kubeadm upgrade plan
kubeadm upgrade apply v1.32.x       # first control plane node
kubeadm upgrade node                # other control plane nodes and workers
kubectl drain <node> --ignore-daemonsets --delete-emptydir-data   # then upgrade kubelet, uncordon
```

  Plus OS patching, container runtime, CNI and CSI versions. On EKS it is the API call plus node rollout.
- **Capacity:** no autoscaling into new hardware. Capacity planning is real, and cluster autoscaling only works if you have a virtualisation layer under it.
- **Hybrid platform tip:** keep the deploy experience the same on both (same Helm charts and pipelines). Only the platform add-ons should be different.

**Likely follow-ups:**
- *A LoadBalancer Service is pending on-prem — why?* There is no cloud controller or MetalLB to give an IP. Install or configure MetalLB (an IPAddressPool plus an L2Advertisement), or use NodePort with an external LB.
- *Can you skip minor versions on upgrade?* No. Upgrade the control plane one minor version at a time. Kubelets can lag behind the API server by a few minor versions (up to three in recent releases), but never be newer.

---

### Q73. OpenShift vs Kubernetes — Routes, SCCs, non-root by default, oc CLI, builds/image streams; migration issues.

**Short answer (say this first, ~20–30 sec):** OpenShift is Red Hat's Kubernetes distribution with a lot of extras built in and stricter defaults. It has Routes for ingress, Security Context Constraints that run containers as a random non-root UID by default, the `oc` CLI, Projects, built-in builds and image streams, an internal registry, and Operators for cluster lifecycle. The most common migration problem is images that expect to run as root.

**Detailed explanation (how to explain it to the interviewer):**
- **Routes:** OpenShift's older ingress object, served by the HAProxy-based router. TLS can be `edge`, `passthrough` or `reencrypt`. Normal Ingress objects also work, because OpenShift turns them into Routes.

```yaml
apiVersion: route.openshift.io/v1
kind: Route
metadata:
  name: payments
spec:
  host: payments.apps.example.com
  to: { kind: Service, name: payments-api }
  port: { targetPort: 8080 }
  tls: { termination: edge, insecureEdgeTerminationPolicy: Redirect }
```

- **SCCs:** the default `restricted-v2` SCC runs the pod as a random UID from the namespace's range, with group 0, drops capabilities, and blocks privilege escalation. So an image that writes to `/var/www` as root, or needs a fixed UID, fails with "permission denied" or CrashLoopBackOff.
- **Fix the image, not the security:**

```dockerfile
RUN chgrp -R 0 /app && chmod -R g=u /app
USER 1001
```

  As a last option: `oc adm policy add-scc-to-user anyuid -z my-sa -n my-project`. Avoid this, especially in banking.
- **oc CLI:** everything kubectl does, plus `oc login`, `oc new-project`, `oc new-app`, `oc start-build`, `oc adm` commands, and `oc debug node/<node>`.
- **Builds and ImageStreams:** a BuildConfig builds images in the cluster (Source-to-Image or Docker strategy). An ImageStream is a pointer to image tags that can trigger redeploys when a tag changes. Many teams now build in an external CI (Jenkins) and only use OpenShift to run the apps. DeploymentConfig is deprecated, so use normal Deployments.
- **Other differences:** Projects (namespaces with extra metadata), a built-in monitoring stack, the OperatorHub, and cluster upgrades through the Cluster Version Operator.
- **Typical migration issues (Kubernetes to OpenShift, or back):**
  1. Root or fixed-UID images fail under SCC.
  2. Routes vs Ingress, and router timeouts or annotations.
  3. hostPath, privileged pods and host ports are blocked.
  4. Helm charts that hard-code `runAsUser` conflict with the namespace UID range. Leave it unset on OpenShift.
  5. DeploymentConfigs and ImageStream triggers need rewriting when you move to plain Kubernetes.

**Likely follow-ups:**
- *How do you see which SCC a pod got?* `oc get pod <pod> -o yaml | grep scc` shows the `openshift.io/scc` annotation. `oc adm policy who-can use scc anyuid` shows who can use it.
- *Is OpenShift Kubernetes?* Yes. It is certified Kubernetes, so standard objects work. It adds extra APIs and stricter defaults on top.

---

### Q74. Disaster recovery for Kubernetes — Velero, GitOps rebuild, etcd snapshots, multi-region, RTO/RPO.

**Short answer (say this first, ~20–30 sec):** I plan DR from the business targets: RTO is how fast we must be back, and RPO is how much data we can lose. The cluster itself should be rebuildable from code: Terraform for infrastructure, and Git or pipelines for workloads. Data is protected separately: Velero for cluster objects and volume snapshots, etcd snapshots on self-managed clusters, and cross-region backups for databases. For very low RTO, run a second region warm or active. And we test restores, not just backups.

**Detailed explanation (how to explain it to the interviewer):**
- **What can be lost:**
  1. Cluster infrastructure: rebuild with Terraform.
  2. Kubernetes objects: rebuild from Git or Helm, or restore from Velero.
  3. Persistent data: snapshots and database-level backups.
  4. Secrets and certificates: these come from Vault or Secrets Manager, which need their own DR.
- **Velero:**

```bash
velero backup create payments-adhoc --include-namespaces payments --snapshot-volumes
velero schedule create daily --schedule="0 2 * * *" --ttl 720h0m0s
velero backup describe payments-adhoc --details
velero restore create --from-backup payments-adhoc --namespace-mappings payments:payments-restore
```

  It stores objects in S3 and takes volume snapshots (EBS snapshots or file-level backups through Kopia). The S3 bucket should be replicated to another region and protected from deletion with Object Lock.
- **etcd snapshots (self-managed and on-prem only, not EKS):**

```bash
ETCDCTL_API=3 etcdctl snapshot save /backup/etcd-$(date +%F).db \
  --endpoints=https://127.0.0.1:2379 --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt --key=/etc/kubernetes/pki/etcd/server.key
etcdutl snapshot restore /backup/etcd-2026-12-01.db --data-dir /var/lib/etcd-restored
```

  Then point the etcd static pod to the new data directory. An etcd restore brings the whole cluster back to that point in time, so it is a last-resort tool.
- **GitOps or pipeline rebuild:** if every manifest and values file is in Git, a new cluster plus an Argo CD bootstrap (or rerunning the deploy pipelines) restores all workloads. This is often faster and cleaner than restoring objects.
- **Multi-region patterns:**
  - **Backup and restore:** cheapest, RTO in hours.
  - **Pilot light / warm standby:** a smaller cluster always running in region B, with replicated data (Aurora Global Database, S3 CRR). RTO in minutes.
  - **Active-active:** both regions serve traffic through Route 53 or Global Accelerator. Lowest RTO, but the data layer is hard (conflicts, consistency).
- **Testing:** schedule DR drills, measure the real RTO and RPO, and keep a runbook. Cover DNS, certificates and IAM in the other region, which people often forget.

**Likely follow-ups:**
- *Multi-AZ vs multi-region?* Multi-AZ protects against a data centre failure and is standard. Multi-region protects against a regional outage, at much higher cost and complexity. Choose based on RTO/RPO and budget.
- *Is a Velero backup enough for a database?* Not on its own. A crash-consistent snapshot may not be safe. Use database-native backups or pre-backup hooks that freeze or dump the data.

---

### Q75. Cost optimization in Kubernetes/EKS — right-sizing requests, Karpenter consolidation, Spot, Graviton, Kubecost, idle namespaces.

**Short answer (say this first, ~20–30 sec):** Most Kubernetes waste comes from requests that are much higher than real usage, because nodes are sized by requests, not usage. So first I measure with Kubecost or OpenCost and right-size requests using real metrics or VPA recommendations. Then Karpenter packs pods onto fewer, cheaper nodes and consolidates. I run stateless and fault-tolerant work on Spot and Graviton, scale down idle non-prod environments, and cover the stable base with Savings Plans.

**Detailed explanation (how to explain it to the interviewer):**
1. **Visibility first:** Kubecost or OpenCost (or EKS split cost allocation data in the AWS cost reports) shows cost per namespace, team and label. Without labels and namespaces per team, nobody owns the cost.
2. **Right-size requests:** compare requests with real usage (p95 over 1–2 weeks) in Prometheus. VPA in recommendation mode (`updateMode: "Off"`) suggests values. Set CPU requests near real usage. Be careful with CPU limits, because they can cause throttling. Keep memory limits to protect the node. Use HPA so you do not over-provision for peak load.
3. **Karpenter consolidation and instance flexibility:**

```yaml
apiVersion: karpenter.sh/v1
kind: NodePool
metadata:
  name: general
spec:
  template:
    spec:
      nodeClassRef:
        group: karpenter.k8s.aws
        kind: EC2NodeClass
        name: default
      requirements:
      - key: karpenter.sh/capacity-type
        operator: In
        values: ["spot", "on-demand"]
      - key: kubernetes.io/arch
        operator: In
        values: ["arm64", "amd64"]
      - key: karpenter.k8s.aws/instance-category
        operator: In
        values: ["c", "m", "r"]
      expireAfter: 720h
  disruption:
    consolidationPolicy: WhenEmptyOrUnderutilized
    consolidateAfter: 1m
  limits:
    cpu: "1000"
```

   Karpenter removes empty nodes and replaces underused ones with cheaper ones. PDBs and the `karpenter.sh/do-not-disrupt` annotation protect sensitive pods.
4. **Spot:** up to about 90% cheaper, with a two-minute interruption notice. Use it for stateless services with several replicas, CI agents and batch jobs. Allow many instance types so capacity is available, and handle the termination gracefully.
5. **Graviton (arm64):** usually better price-performance. Build multi-arch images (`docker buildx build --platform linux/amd64,linux/arm64`) and let Karpenter choose.
6. **Idle and non-prod:** scale dev and test to zero at night and on weekends (CronJob or kube-downscaler), delete stale preview namespaces, and use TTLs on ephemeral environments.
7. **Hidden costs:** NAT gateway data (use VPC endpoints), cross-AZ traffic, unused EBS volumes and old snapshots, idle load balancers (share ALBs with IngressGroup), gp2 to gp3, log volume, and old EKS versions on extended support (extra cost).
8. **Commitments:** Compute Savings Plans for the steady On-Demand base.

**Likely follow-ups:**
- *Pods were evicted after you turned on consolidation — how do you control it?* Add PDBs, use Karpenter disruption budgets (`spec.disruption.budgets`, for example only during off-peak hours), and mark critical pods with `karpenter.sh/do-not-disrupt: "true"`.
- *Why do requests matter more than limits for cost?* The scheduler and Karpenter place pods and buy nodes based on requests. Too-high requests mean paying for capacity that is never used.
