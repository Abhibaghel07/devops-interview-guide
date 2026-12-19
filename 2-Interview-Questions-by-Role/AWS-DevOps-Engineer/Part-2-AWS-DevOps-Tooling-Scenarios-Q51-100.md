# AWS DevOps Engineer — Part 2: DevOps on AWS, IaC, Containers & Scenarios (Q51–Q100)

> **How to use:** Read the "Answer" block out loud until you can say it in 30–60 seconds without notes.
> Use "Key points" to go deeper only when the interviewer asks; the "Follow-up" prepares you for the next push.

---

### Q51. What is the current status of AWS CodeCommit, and what do you use for source control on AWS?

**Answer (say this, 30–60 sec):** In July 2024 AWS closed CodeCommit to new customers and told teams to plan migrations to GitHub, GitLab or Bitbucket. Existing customers could keep using it. In late 2025 AWS announced it was bringing CodeCommit back to general availability, so I always check the current status before recommending it. In practice, most teams I see keep code in GitHub, GitLab or Bitbucket and connect to AWS with CodeConnections (earlier called CodeStar Connections) or with OIDC from the CI tool.

**Key points / details:**
- July 2024: closed to new accounts; existing repos kept working. Late 2025: AWS announced a return to GA — verify the latest status in the AWS docs before an interview.
- Migration path: `git clone --mirror` from CodeCommit, then `git push --mirror` to the new host; recreate triggers, branch protections and approval rules.
- CodePipeline V2 connects to GitHub/GitLab/Bitbucket through CodeConnections (a connection ARN, approved once in the console).
- Replace CodeCommit triggers (SNS/Lambda) with webhooks or EventBridge rules from the new host or pipeline.
- Use IAM-free auth for CI: OIDC federation instead of long-lived keys.

**Follow-up:** *How would you migrate 50 CodeCommit repos?* Script it: list repos with `aws codecommit list-repositories`, mirror-clone and push each one with the host's API to create repos, then switch pipeline sources to CodeConnections and archive the old repos as read-only.

---

### Q52. Explain the structure of a CodeBuild `buildspec.yml`.

**Answer (say this, 30–60 sec):** The buildspec is a YAML file in the repo root that tells CodeBuild what to do. It has a version, an `env` section for variables and secrets, and `phases`: install, pre_build, build and post_build. After the phases you define `artifacts` to send to S3 or the next pipeline stage, `reports` for test results, and `cache` to speed up builds. I keep it small and push the real logic into scripts, so the same steps can run in Jenkins or locally. Secrets come from Parameter Store or Secrets Manager, never hard-coded.

**Key points / details:**
- Phases run in order; if a phase fails, later phases are skipped except `post_build` (use `on-failure: ABORT|CONTINUE` to control it).
- `env.parameter-store` and `env.secrets-manager` pull values at runtime; the CodeBuild service role needs `ssm:GetParameters` / `secretsmanager:GetSecretValue` and KMS decrypt.
- Cache types: S3 cache, or local cache (`LOCAL_DOCKER_LAYER_CACHE`, `LOCAL_SOURCE_CACHE`, `LOCAL_CUSTOM_CACHE`).
- Docker builds need privileged mode on the project; run CodeBuild in a VPC to reach private resources (needs NAT or VPC endpoints).
- `reports` supports JUnit, Cucumber, TestNG and code coverage formats.

```yaml
version: 0.2
env:
  variables: { APP: "orders" }
  secrets-manager: { SONAR_TOKEN: "ci/sonar:token" }
phases:
  pre_build:
    commands:
      - aws ecr get-login-password | docker login --username AWS --password-stdin $ECR_URI
  build:
    commands:
      - docker build -t $ECR_URI:$CODEBUILD_RESOLVED_SOURCE_VERSION .
  post_build:
    commands:
      - docker push $ECR_URI:$CODEBUILD_RESOLVED_SOURCE_VERSION
      - printf '[{"name":"app","imageUri":"%s"}]' $ECR_URI:$CODEBUILD_RESOLVED_SOURCE_VERSION > imagedefinitions.json
artifacts:
  files: [imagedefinitions.json]
```

**Follow-up:** *How do you make CodeBuild faster?* Use local Docker layer cache or S3 cache for dependencies, choose a larger compute type only when CPU-bound, and use reserved-capacity fleets if cold provisioning time is the bottleneck.

---

### Q53. What is a CodeDeploy `appspec` file, and what are the lifecycle hooks?

**Answer (say this, 30–60 sec):** The appspec tells CodeDeploy how to deploy and which scripts to run at each stage. For EC2 or on-prem servers it is `appspec.yml` in the bundle, with a `files` section for where to copy code and a `hooks` section that runs scripts at events like ApplicationStop, BeforeInstall, AfterInstall, ApplicationStart and ValidateService. For ECS, the appspec names the task definition, container and port, and hooks are Lambda functions that run tests before and after traffic shifts. For Lambda, it names the function, alias and versions. ValidateService is the hook I care about most, because a good health check there is what makes automatic rollback useful.

**Key points / details:**
- EC2/on-prem order: ApplicationStop → DownloadBundle → BeforeInstall → Install → AfterInstall → ApplicationStart → ValidateService (plus traffic hooks when behind a load balancer: BeforeBlockTraffic, AfterBlockTraffic, BeforeAllowTraffic, AfterAllowTraffic).
- ECS hooks: BeforeInstall, AfterInstall, AfterAllowTestTraffic, BeforeAllowTraffic, AfterAllowTraffic (each a Lambda that calls `PutLifecycleEventHookExecutionStatus`).
- Lambda hooks: BeforeAllowTraffic, AfterAllowTraffic.
- Each hook has a `timeout` (max 3600 s) and `runas` user on EC2.
- ApplicationStop runs the script from the *previous* revision — a broken stop script breaks the next deploy.

```yaml
version: 0.0
os: linux
files:
  - source: /
    destination: /opt/orders
hooks:
  BeforeInstall:   [{ location: scripts/stop.sh,  timeout: 120, runas: root }]
  AfterInstall:    [{ location: scripts/config.sh, timeout: 120 }]
  ApplicationStart: [{ location: scripts/start.sh, timeout: 120 }]
  ValidateService: [{ location: scripts/health.sh, timeout: 300 }]
```

**Follow-up:** *Where are hook logs on EC2?* In `/opt/codedeploy-agent/deployment-root/deployment-logs/codedeploy-agent-deployments.log` and the agent log under `/var/log/aws/codedeploy-agent/`.

---

### Q54. What deployment types and configurations does CodeDeploy support?

**Answer (say this, 30–60 sec):** CodeDeploy supports three compute platforms: EC2/on-prem, ECS, and Lambda. On EC2 you can do in-place, where it stops the app and installs the new version on the same instances in batches, or blue/green, where it creates or uses a new set of instances and switches the load balancer to them. ECS and Lambda are always blue/green style, with traffic shifted all at once, as a canary, or linearly. The deployment configuration controls the speed and the minimum healthy hosts. I connect CloudWatch alarms to the deployment group so it rolls back automatically if errors go up.

**Key points / details:**
- EC2 configs: `CodeDeployDefault.AllAtOnce`, `HalfAtATime`, `OneAtATime`, or custom minimum healthy hosts (count or percent).
- Lambda: `CodeDeployDefault.LambdaCanary10Percent5Minutes`, `LambdaLinear10PercentEvery1Minute`, `LambdaAllAtOnce`, etc.
- ECS: `CodeDeployDefault.ECSCanary10Percent5Minutes`, `ECSLinear10PercentEvery1Minutes`, `ECSAllAtOnce`.
- Rollback triggers: deployment failure and/or CloudWatch alarm state ALARM.
- EC2 blue/green: copy Auto Scaling group or use manually tagged instances; choose to terminate the old fleet after a wait time.
- Note: since 2025 ECS also has native blue/green, linear and canary in the ECS service itself, so CodeDeploy is no longer the only option for ECS.

**Follow-up:** *In-place or blue/green for a banking app?* Blue/green, because rollback is just switching traffic back, and you never have a mixed or half-installed state on the live hosts.

---

### Q55. How is CodePipeline structured, and what changed with pipeline type V2?

**Answer (say this, 30–60 sec):** A pipeline is a set of stages, like Source, Build, Test, Deploy, and each stage has one or more actions. Actions pass artifacts through an S3 artifact bucket. Actions can run in parallel using the same run order, and you can add manual approval actions between stages. V2 pipelines added real triggers with filters on branches, file paths and Git tags, pipeline-level variables, execution modes like QUEUED and PARALLEL, and stage-level rollback and conditions. V2 is billed per action execution minute instead of per pipeline per month. For new pipelines I always use V2.

**Key points / details:**
- Action categories: Source, Build, Test, Deploy, Approval, Invoke (Lambda, Step Functions), plus "Commands" action for simple shell steps.
- Execution modes: SUPERSEDED (default, newer run replaces older waiting one), QUEUED, PARALLEL (V2 only).
- Cross-account deploy: artifact bucket encrypted with a customer-managed KMS key, and the action assumes a role in the target account.
- Cross-region actions need an artifact bucket in each region.
- Stage conditions (V2) can block or roll back a stage based on CloudWatch alarms or rules.

**Follow-up:** *How do you trigger only on changes under `services/orders/`?* In a V2 pipeline, set a trigger on push with a file path filter `services/orders/**` and a branch filter `main`.

---

### Q56. How do you let GitHub Actions deploy to AWS without storing access keys?

**Answer (say this, 30–60 sec):** I use OpenID Connect. First I create an IAM OIDC identity provider for `token.actions.githubusercontent.com` in the AWS account. Then I create an IAM role whose trust policy only allows tokens from my specific repo and branch or environment. In the workflow I give the job `id-token: write` permission and use the `aws-actions/configure-aws-credentials` action with the role ARN. GitHub gives a short-lived token, AWS exchanges it for temporary credentials, and nothing secret is stored in GitHub. The most important part is the `sub` condition — without it, any repo could assume the role.

**Key points / details:**
- Audience `aud` must be `sts.amazonaws.com`; condition on `sub`, e.g. `repo:org/orders:environment:prod`.
- Use `StringEquals` for exact match; if using `StringLike` with wildcards, keep it tight.
- Separate roles per environment; prod role trusts only the `prod` environment that has required reviewers.
- Credentials last 1 hour by default (role max session up to 12 h).

```yaml
permissions: { id-token: write, contents: read }
steps:
  - uses: aws-actions/configure-aws-credentials@v4
    with:
      role-to-assume: arn:aws:iam::[ACCOUNT_ID]:role/gha-orders-prod
      aws-region: [REGION]
```

```json
"Condition": {
  "StringEquals": {
    "token.actions.githubusercontent.com:aud": "sts.amazonaws.com",
    "token.actions.githubusercontent.com:sub": "repo:[org]/orders:environment:prod"
  }
}
```

**Follow-up:** *What if the role assumption fails with "Not authorized to perform sts:AssumeRoleWithWebIdentity"?* Usually the `sub` claim does not match the trust policy (wrong branch, environment, or repo name case), or `id-token: write` is missing.

---

### Q57. How do you connect Jenkins to AWS securely?

**Answer (say this, 30–60 sec):** The best option depends on where Jenkins runs. If the agents run on EC2 or EKS, I give them an instance profile or a pod role, and the pipeline assumes a deploy role per account with `sts:AssumeRole`. If Jenkins is on-prem, I avoid static keys where I can — options are OIDC federation from Jenkins, IAM Roles Anywhere with certificates, or Vault's AWS secrets engine that issues short-lived credentials.

**Key points / details:**
- Pattern: base identity (instance role / Vault / Roles Anywhere) → `AssumeRole` into a narrow per-account deploy role.
- Jenkins plugins: "Pipeline: AWS Steps" (`withAWS(role: ..., roleAccount: ...)`), or `aws sts assume-role` inside a shared library step.
- If static keys are unavoidable: store as Jenkins credentials, scope to one folder, rotate, and alert on use from unexpected IPs.
- Add `ExternalId` or `aws:SourceIp`/`aws:SourceVpce` conditions on the trust policy for extra control.
- Mask credentials in logs; never `set -x` around them.

**Follow-up:** *What does Vault's AWS secrets engine do?* It creates temporary IAM credentials or STS credentials on request with a TTL, so a leaked credential expires quickly and every request is audited in Vault.

---

### Q58. How do you handle secrets in CI/CD pipelines on AWS?

**Answer (say this, 30–60 sec):** My rule is: no secrets in Git, no secrets in images, and no secrets in plain environment variables in the pipeline config. I store them in AWS Secrets Manager or SSM Parameter Store SecureString, or in Vault, and the pipeline or the app reads them at runtime using its IAM role. For ECS, the task definition references the secret ARN and the agent injects it. For EKS, I use the Secrets Store CSI driver with the AWS provider or External Secrets Operator. I also run secret scanning in the pipeline to catch mistakes before merge.

**Key points / details:**
- Secrets Manager: rotation with Lambda, cross-account sharing via resource policy, ~$0.40/secret/month. Parameter Store standard tier: free, no built-in rotation.
- Encrypt with a customer-managed KMS key when you need cross-account access or tight key policies.
- ECS: `secrets: [{ name: DB_PASS, valueFrom: arn:aws:secretsmanager:... }]` — needs the *execution role* permission.
- Scanning: gitleaks/trufflehog in pre-commit and CI; GitHub push protection if on GitHub.
- Short-lived credentials (OIDC, Vault dynamic secrets) are better than any stored secret.

**Follow-up:** *Secrets Manager or Parameter Store?* Secrets Manager when I need automatic rotation (like RDS passwords) or cross-account access; Parameter Store for config and simple secrets where cost matters.

---

### Q59. How do you design a cross-account CI/CD pipeline on AWS?

**Answer (say this, 30–60 sec):** I keep the pipeline in a central tooling account and deploy into separate dev, test and prod accounts. In each target account there is a deploy role that trusts only the tooling account's pipeline role. Artifacts go to an S3 bucket encrypted with a customer-managed KMS key, and both the bucket policy and the key policy allow the target roles to read. The pipeline promotes the same artifact or image digest from dev to prod — we never rebuild for prod. Prod has a manual approval or change ticket gate.

**Key points / details:**
- Tooling account: pipeline, CodeBuild, artifact bucket, KMS key, ECR (shared via repository policy to workload accounts).
- Target accounts: `cfn-deploy-role` / `terraform-deploy-role` with least privilege; CloudFormation execution role separate from the role that calls it.
- AWS-managed `aws/s3` key cannot be used cross-account — must be a customer-managed key.
- Promote by image digest (`@sha256:...`), not by mutable tag.
- Use SCPs so only the deploy role can change prod infrastructure.

**Follow-up:** *Why not one pipeline per account?* You can, but a central pipeline gives one audit trail and one promotion flow; the trade-off is that the tooling account becomes high-value and must be locked down hard.

---

### Q60. How do you manage images in ECR — lifecycle policies and scanning?

**Answer (say this, 30–60 sec):** I create one ECR repository per service, turn on tag immutability so a tag like `1.4.2` can never be overwritten, and enable scanning. Basic scanning is free and checks OS packages. Enhanced scanning uses Amazon Inspector, scans continuously, and also covers language packages. Lifecycle policies keep costs and clutter under control — for example, keep the last 30 release images and delete untagged images after 7 days. I fail the pipeline if Critical findings appear, with an exception process for false positives.

**Key points / details:**
- Basic scanning uses AWS-native technology (Clair-based basic scanning was retired); scan on push or manual.
- Enhanced scanning: continuous rescans when new CVEs are published; findings in Inspector and EventBridge.
- Other features: replication (cross-region/cross-account), pull-through cache for Docker Hub/Quay/GHCR, repository creation templates, KMS encryption.
- Lifecycle rules are evaluated by `rulePriority`; test with a lifecycle policy preview first.

```json
{"rules":[
 {"rulePriority":1,"description":"expire untagged","selection":{"tagStatus":"untagged","countType":"sinceImagePushed","countUnit":"days","countNumber":7},"action":{"type":"expire"}},
 {"rulePriority":2,"description":"keep 30 releases","selection":{"tagStatus":"tagged","tagPrefixList":["v"],"countType":"imageCountMoreThan","countNumber":30},"action":{"type":"expire"}}
]}
```

**Follow-up:** *Risk of lifecycle policies?* They can delete an image that a running service or rollback still needs; keep enough releases to cover your rollback window and pin deployments by digest.

---

### Q61. ECS on EC2 vs ECS on Fargate — how do you choose?

**Answer (say this, 30–60 sec):** With the EC2 launch type, I manage the container instances — the AMI, patching, scaling with capacity providers and an Auto Scaling group. I get more control: GPUs, custom kernels, daemon tasks, and lower cost at high and steady utilisation, especially with Reserved Instances or Spot. With Fargate there are no servers to manage; I pay per task vCPU and memory, and each task gets its own isolation boundary and ENI. For most web services I start with Fargate because it removes patching work. I pick EC2 when I need GPUs, very high density, or the cost at scale is clearly better.

**Key points / details:**
- Fargate: up to 16 vCPU / 120 GB per task, ephemeral storage up to 200 GiB, `awsvpc` networking only, no privileged containers, no daemon scheduling.
- Fargate Spot: up to ~70% cheaper, can be interrupted with 2-minute warning — good for workers.
- EC2: capacity providers with managed scaling and managed termination protection; ECS-optimised AMIs; `bridge`, `host`, `awsvpc` modes.
- ECS Managed Instances (launched 2025) is a middle option where AWS manages EC2 instances for you — mention if asked about newer features.
- Graviton (ARM64) works on both and is usually cheaper.

**Follow-up:** *How do you mix Fargate and Fargate Spot?* Use a capacity provider strategy, for example `base: 2` on FARGATE and `weight` split between FARGATE and FARGATE_SPOT, so a minimum always runs on-demand.

---

### Q62. What are the key parts of an ECS task definition, and what is the difference between the task role and the execution role?

**Answer (say this, 30–60 sec):** A task definition is the blueprint for a task: the container images, CPU and memory, port mappings, environment variables, secrets, logging config, health checks, and the network mode. Two roles are often confused. The task execution role is used by the ECS agent to start the task — to pull the image from ECR, fetch secrets, and send logs to CloudWatch. The task role is used by the application code inside the container, for example to read from S3 or write to DynamoDB. If image pull or secrets fail, I check the execution role; if the app gets AccessDenied, I check the task role.

**Key points / details:**
- Execution role typical policy: `AmazonECSTaskExecutionRolePolicy` + `secretsmanager:GetSecretValue`/`ssm:GetParameters` + `kms:Decrypt`.
- Task definitions are versioned (`family:revision`); services point to a revision.
- `essential: true` containers stop the task if they exit; use `dependsOn` for sidecar order.
- Container `healthCheck` runs inside the container; ALB health check is separate.
- Logging: `awslogs` driver or FireLens (Fluent Bit) for routing.

```json
"executionRoleArn": "arn:aws:iam::[ACCOUNT]:role/ecsTaskExecutionRole",
"taskRoleArn": "arn:aws:iam::[ACCOUNT]:role/orders-app-role",
"containerDefinitions": [{
  "name": "app", "image": "[ACCOUNT].dkr.ecr.[REGION].amazonaws.com/orders@sha256:[digest]",
  "portMappings": [{ "containerPort": 8080 }],
  "secrets": [{ "name": "DB_PASS", "valueFrom": "arn:aws:secretsmanager:[REGION]:[ACCOUNT]:secret:orders/db" }],
  "logConfiguration": { "logDriver": "awslogs", "options": { "awslogs-group": "/ecs/orders", "awslogs-region": "[REGION]", "awslogs-stream-prefix": "app" } }
}]
```

**Follow-up:** *Can you change the image without a new revision?* No — any change creates a new revision; the service is then updated to that revision (or `--force-new-deployment` if the tag is mutable, which I avoid).

---

### Q63. How do ECS service deployments and service auto scaling work?

**Answer (say this, 30–60 sec):** An ECS service keeps a desired number of tasks running and registers them with a target group. The default deployment is rolling: `minimumHealthyPercent` and `maximumPercent` control how many old tasks stay and how many new ones can start. I always turn on the deployment circuit breaker with rollback, so if new tasks keep failing, ECS rolls back by itself. For scaling, I use Application Auto Scaling — usually target tracking on CPU or on ALB request count per target, and step scaling or SQS queue depth for workers. The cluster capacity scales separately, through capacity providers on EC2 or automatically on Fargate.

**Key points / details:**
- Example: `minimumHealthyPercent: 100`, `maximumPercent: 200` = zero-downtime rolling with double capacity briefly.
- Circuit breaker: `deploymentCircuitBreaker: { enable: true, rollback: true }`; can also add CloudWatch alarm-based rollback.
- Deployment controllers: ECS (rolling, and since 2025 native blue/green, linear, canary), CODE_DEPLOY, EXTERNAL.
- Target tracking metrics: `ECSServiceAverageCPUUtilization`, `ECSServiceAverageMemoryUtilization`, `ALBRequestCountPerTarget`.
- Set `healthCheckGracePeriodSeconds` for slow-starting apps (JVM) so ALB checks do not kill them early.

```bash
aws application-autoscaling put-scaling-policy --service-namespace ecs \
  --resource-id service/[cluster]/orders --scalable-dimension ecs:service:DesiredCount \
  --policy-name cpu60 --policy-type TargetTrackingScaling \
  --target-tracking-scaling-policy-configuration '{"TargetValue":60,"PredefinedMetricSpecification":{"PredefinedMetricType":"ECSServiceAverageCPUUtilization"}}'
```

**Follow-up:** *How do you scale a queue worker?* Scale on a custom "backlog per task" metric (queue depth divided by running tasks) with target tracking, not raw queue depth alone.

---

### Q64. Explain EKS architecture.

**Answer (say this, 30–60 sec):** EKS gives you a managed Kubernetes control plane. AWS runs the API server and etcd across multiple Availability Zones in an AWS-owned account, and handles their scaling, patching and backups. I am responsible for the data plane — the worker nodes — which can be managed node groups, self-managed nodes, Fargate profiles, Karpenter-provisioned nodes, or EKS Auto Mode where AWS also manages the nodes. Pods get real VPC IP addresses through the VPC CNI. Access to the cluster API is controlled with IAM through access entries, and inside the cluster with Kubernetes RBAC.

**Key points / details:**
- Endpoint access: public, private, or both; restrict public CIDRs or go private-only with VPC endpoints.
- Core add-ons: VPC CNI, CoreDNS, kube-proxy, EBS CSI driver, Pod Identity agent — manage them as EKS add-ons with versions.
- Access entries (newer) replace the `aws-auth` ConfigMap for mapping IAM principals to Kubernetes permissions.
- VPC CNI uses ENI IPs; IP exhaustion is common — use prefix delegation or larger/secondary CIDRs.
- EKS Auto Mode (launched late 2024) manages compute, storage, load balancing and core add-ons for you.
- Pricing: control plane per hour per cluster (higher in extended support), plus your compute.

**Follow-up:** *Who patches the worker node OS?* In managed node groups you trigger AMI updates yourself (AWS provides the new AMI); in Auto Mode and Fargate AWS handles it.

---

### Q65. IRSA vs EKS Pod Identity — what is the difference?

**Answer (say this, 30–60 sec):** Both give AWS IAM permissions to a specific pod through its Kubernetes service account, so we don't use the node role for app permissions. IRSA, the older method, needs an IAM OIDC provider per cluster and a role trust policy that names the cluster's OIDC issuer and the service account. Annotate the service account with the role ARN. Pod Identity is the newer method: you install the Pod Identity agent add-on and create an association between namespace, service account and role using the EKS API. The role trusts one service principal, `pods.eks.amazonaws.com`, so the same role can be reused across clusters without editing trust policies. For new clusters I prefer Pod Identity.

**Key points / details:**
- IRSA: works on EKS, self-managed Kubernetes and Fargate; trust policy changes per cluster; there is a limit on OIDC providers per account.
- Pod Identity: no OIDC provider; supports session tags (cluster name, namespace, service account) for ABAC; supports cross-account target roles (2025).
- Pod Identity does not work on Fargate pods (as of my knowledge — verify current docs); IRSA does.
- Both use the AWS SDK default credential chain — use a recent SDK version.

```bash
aws eks create-pod-identity-association --cluster-name [cluster] \
  --namespace orders --service-account orders-sa \
  --role-arn arn:aws:iam::[ACCOUNT]:role/orders-s3-read
```

**Follow-up:** *How do you prove which role a pod is using?* Exec into the pod and run `aws sts get-caller-identity`; it should show the assumed app role, not the node role.

---

### Q66. What does the AWS Load Balancer Controller do?

**Answer (say this, 30–60 sec):** The AWS Load Balancer Controller runs in the EKS cluster and watches Kubernetes objects. When I create an Ingress with the `alb` ingress class, it creates and manages an Application Load Balancer, listeners, rules and target groups. When I create a Service of type LoadBalancer with the right annotations, it creates a Network Load Balancer. I normally use IP target mode, so the load balancer sends traffic directly to pod IPs, not through node ports. Ingress groups let many Ingresses share one ALB, which saves cost. It needs an IAM role through IRSA or Pod Identity.

**Key points / details:**
- Subnet discovery tags: `kubernetes.io/role/elb=1` (public), `kubernetes.io/role/internal-elb=1` (private).
- Key annotations: `alb.ingress.kubernetes.io/scheme`, `target-type: ip`, `group.name`, `certificate-arn`, `healthcheck-path`.
- `TargetGroupBinding` CRD attaches pods to an existing target group (useful for blue/green created outside Kubernetes).
- Pod readiness gates make rolling updates wait until the pod is healthy in the ALB.
- In EKS Auto Mode, load balancing is built in, so you don't install the controller yourself.

```yaml
metadata:
  annotations:
    alb.ingress.kubernetes.io/scheme: internet-facing
    alb.ingress.kubernetes.io/target-type: ip
    alb.ingress.kubernetes.io/group.name: shared-public
spec:
  ingressClassName: alb
```

**Follow-up:** *Ingress created but no ALB appears — first check?* Controller logs (`kubectl logs -n kube-system deploy/aws-load-balancer-controller`), usually IAM permissions or missing subnet tags.

---

### Q67. What is Karpenter, and how is it different from Cluster Autoscaler?

**Answer (say this, 30–60 sec):** Both add nodes when pods are pending. Cluster Autoscaler works through node groups and Auto Scaling groups, so each group has fixed instance types and it can only change the group size. Karpenter looks at the actual pending pods, picks the best instance types from a wide list, and launches EC2 instances directly through the Fleet API — usually faster. It also does consolidation: it removes or replaces under-used nodes to cut cost. I configure it with a NodePool, which sets limits, requirements like Spot or on-demand and CPU architecture, and disruption rules, and an EC2NodeClass for AMI, subnets and security groups.

**Key points / details:**
- Karpenter v1 APIs: `NodePool` and `EC2NodeClass` (old `Provisioner` is gone).
- Disruption: `consolidationPolicy: WhenEmptyOrUnderutilized`, `consolidateAfter`, `expireAfter` (forces node refresh, good for patching).
- Disruption budgets limit how many nodes can be replaced at once — protect peak hours.
- Handles Spot interruptions via an SQS interruption queue.
- Run Karpenter itself on a small managed node group or Fargate, not on nodes it manages.
- Pods need correct requests and PodDisruptionBudgets, or consolidation can cause disruption.

**Follow-up:** *Why might Karpenter not launch a node?* NodePool `limits` reached, no instance type matches requirements, subnet/SG discovery tags missing, or EC2 capacity/quota errors — check Karpenter controller logs.

---

### Q68. How do you upgrade an EKS cluster safely?

**Answer (say this, 30–60 sec):** EKS upgrades go one minor version at a time, and the control plane must be upgraded before the nodes. First I check for deprecated or removed APIs using EKS upgrade insights and tools like `pluto` or `kubent`, and I check add-on and Helm chart compatibility. I upgrade a non-prod cluster first. Then I upgrade the control plane, then the add-ons like VPC CNI, CoreDNS and kube-proxy, then the nodes — rolling managed node groups or letting Karpenter drift replace them. PodDisruptionBudgets keep apps available while nodes drain. Some teams prefer a blue/green cluster upgrade for big jumps.

**Key points / details:**
- Standard support ~14 months per version, then extended support for 12 more months at higher control plane cost (about $0.60/hr vs $0.10/hr).
- Nodes can be a few minor versions behind the control plane (kubelet skew policy) but never ahead.
- Control plane upgrade cannot be rolled back — this is why testing in lower env matters.
- Upgrade insights in the EKS console/API flag deprecated API usage seen in audit logs.
- Update IaC (`cluster_version` in Terraform) instead of clicking, to avoid drift.

```bash
aws eks update-cluster-version --name [cluster] --kubernetes-version [1.xx]
aws eks update-addon --cluster-name [cluster] --addon-name vpc-cni --addon-version [version]
aws eks update-nodegroup-version --cluster-name [cluster] --nodegroup-name [ng]
```

**Follow-up:** *What breaks most often?* Manifests or Helm charts using removed APIs, and old add-on versions that are not compatible with the new Kubernetes version.

---

### Q69. What are the main sections of a CloudFormation template?

**Answer (say this, 30–60 sec):** A CloudFormation template is JSON or YAML. The only required section is `Resources`, where I declare things like VPCs, buckets and roles. `Parameters` take input values at deploy time, `Mappings` are static lookup tables like AMI per region, `Conditions` turn resources on or off, for example only in prod, and `Outputs` return values and can export them for other stacks. Intrinsic functions like `!Ref`, `!GetAtt`, `!Sub`, `!If` and `!ImportValue` connect everything. I also set `DeletionPolicy` and `UpdateReplacePolicy` to `Retain` or `Snapshot` on stateful resources like RDS and S3.

**Key points / details:**
- Other sections: `AWSTemplateFormatVersion`, `Description`, `Metadata`, `Rules`, `Transform` (e.g. `AWS::Serverless-2016-10-31` for SAM).
- Dynamic references: `{{resolve:ssm:/path}}` and `{{resolve:secretsmanager:name:SecretString:password}}`.
- `DependsOn` only when implicit dependencies (Ref/GetAtt) are not enough.
- Lint with `cfn-lint`, policy-check with `cfn-guard`.
- Stack termination protection and stack policies protect critical stacks.

```yaml
Parameters:
  Env: { Type: String, AllowedValues: [dev, prod] }
Conditions:
  IsProd: !Equals [!Ref Env, prod]
Resources:
  DataBucket:
    Type: AWS::S3::Bucket
    DeletionPolicy: Retain
    Properties:
      BucketName: !Sub "orders-${Env}-${AWS::AccountId}"
Outputs:
  BucketArn:
    Value: !GetAtt DataBucket.Arn
    Export: { Name: !Sub "${AWS::StackName}-BucketArn" }
```

**Follow-up:** *Downside of exports?* You cannot change or delete an export while another stack imports it, which creates tight coupling; SSM parameters are a looser alternative.

---

### Q70. What are CloudFormation change sets and drift detection?

**Answer (say this, 30–60 sec):** A change set is a preview of what an update will do before you run it. It lists each resource that will be added, modified or removed, and — most importantly — whether a modification needs **replacement**, which can mean a new database or a lost IP. In prod pipelines I always create a change set, review it or check it automatically, then execute it. Drift detection compares the real resources with what the template says, so it finds manual changes made in the console. I run drift detection on a schedule and fix drift by updating the template, not by clicking again.

**Key points / details:**
- `Replacement: True | Conditional | False` in the change set output — block the pipeline on `True` for stateful resources.
- Drift status: `IN_SYNC`, `DRIFTED`, `NOT_CHECKED`, `DELETED`; not all resource types support drift.
- AWS Config rule `cloudformation-stack-drift-detection-check` can alert on drift.
- Resource import brings existing resources under a stack without recreating them.
- Newer: IaC generator can create a template from existing resources (useful before importing them).

```bash
aws cloudformation create-change-set --stack-name orders-prod \
  --change-set-name rel-[version] --template-body file://template.yaml \
  --capabilities CAPABILITY_NAMED_IAM
aws cloudformation describe-change-set --stack-name orders-prod --change-set-name rel-[version]
aws cloudformation detect-stack-drift --stack-name orders-prod
```

**Follow-up:** *What changes cause replacement?* Properties marked "Update requires: Replacement" in the docs, like changing an RDS `DBInstanceIdentifier` or a resource's physical name.

---

### Q71. When do you use CloudFormation StackSets vs nested stacks?

**Answer (say this, 30–60 sec):** They solve different problems. Nested stacks are for reuse and size inside one deployment: a parent stack calls child templates, like a standard VPC or security group template, using `AWS::CloudFormation::Stack`. StackSets are for spreading the same stack across many accounts and regions — for example, a baseline IAM role, CloudTrail or Config setup in every account. With service-managed permissions and AWS Organizations, StackSets can deploy automatically to new accounts when they join an OU. So: nested stacks for modular design, StackSets for fleet-wide rollout.

**Key points / details:**
- Nested stacks: update through the parent only; useful to stay under the 500-resource-per-stack limit.
- StackSets permission models: self-managed (admin + execution roles you create) or service-managed (Organizations, supports auto-deployment).
- Deployment options: `MaxConcurrentPercentage`, `FailureTolerancePercentage`, region order — roll out like a canary.
- Delegated administrator account can manage StackSets instead of the management account.
- Control Tower uses StackSets under the hood for baselines.

**Follow-up:** *A StackSet failed in 3 of 40 accounts — what do you do?* Check the stack instance status reason in those accounts (often a missing execution role, SCP block, or name conflict), fix it, and re-run with only those accounts.

---

### Q72. What is AWS CDK, and how does it relate to CloudFormation?

**Answer (say this, 30–60 sec):** CDK lets you write infrastructure in a normal programming language like TypeScript, Python or Java. When you run `cdk synth`, it generates a CloudFormation template, and `cdk deploy` deploys it as a CloudFormation stack. So CloudFormation is still the engine — CDK is a higher-level way to write it. The big benefit is constructs: L1 constructs map one-to-one to CloudFormation resources, L2 add sensible defaults and helper methods like `bucket.grantRead(role)`, and L3 patterns build complete solutions. You can use loops, functions and unit tests, which helps for large, repeated setups.

**Key points / details:**
- Structure: App → Stacks → Constructs.
- `cdk bootstrap` creates the staging bucket, ECR repo and deploy roles in each account/region (the `CDKToolkit` stack).
- `cdk diff` is like a change set preview; CDK Pipelines gives self-mutating CodePipeline.
- Test with `assertions` module (`Template.fromStack(...).hasResourceProperties(...)`).
- Risk: refactoring construct IDs changes logical IDs, which can replace resources — be careful when renaming.
- Since CDK v2, all stable libraries are in one package `aws-cdk-lib`.

**Follow-up:** *CDK or Terraform?* CDK if the team is AWS-only and strong in a programming language; Terraform if we have multi-cloud or many non-AWS providers, or an existing Terraform estate.

---

### Q73. How do you set up a Terraform S3 backend with state locking?

**Answer (say this, 30–60 sec):** I store Terraform state in a versioned, encrypted S3 bucket with public access blocked and a strict bucket policy. For locking, Terraform 1.10 added native S3 locking with `use_lockfile = true` — it writes a `.tflock` object using S3 conditional writes, so we don't need DynamoDB anymore. The older DynamoDB locking with `dynamodb_table` is deprecated and will be removed in a future version. During migration you can enable both. Each environment or component has its own state key, so one bad apply cannot break everything.

**Key points / details:**
- Bucket: versioning ON (to recover a bad state), SSE-KMS, Block Public Access, deny non-TLS, access only for CI roles.
- Separate state per env/component: `key = "prod/network/terraform.tfstate"`.
- State contains secrets in plain text — restrict read access and treat the bucket as sensitive.
- Locking prevents two applies at the same time; CI should also serialise runs per state.
- Run the backend bucket in a dedicated account, bootstrapped once.

```hcl
terraform {
  required_version = ">= 1.10"
  backend "s3" {
    bucket       = "[org]-tfstate-[account]"
    key          = "prod/network/terraform.tfstate"
    region       = "[region]"
    encrypt      = true
    use_lockfile = true
  }
}
```

**Follow-up:** *How do you move from DynamoDB locking to S3 locking?* Upgrade to 1.10+, set `use_lockfile = true` while keeping `dynamodb_table` for a while, run `terraform init -reconfigure`, then remove `dynamodb_table` once all pipelines use the new version.

---

### Q74. How do you structure Terraform modules and manage multiple AWS accounts?

**Answer (say this, 30–60 sec):** I split code into reusable modules, like `vpc`, `eks`, `rds`, and thin environment "root" folders that call those modules with different inputs. Modules are versioned with Git tags or a private registry, so prod can stay on a tested version. For multiple accounts, I don't use different access keys; the pipeline has one identity and each provider block uses `assume_role` into the target account. When one root needs two accounts or regions — for example VPC peering or Route 53 in a shared account — I use provider aliases and pass them into modules with the `providers` argument.

**Key points / details:**
- Pin versions: `required_providers { aws = { source = "hashicorp/aws", version = "~> [major].0" } }` and modules with `?ref=v1.3.0`.
- Use `default_tags` in the provider so every resource gets owner/env/cost tags.
- Keep modules small, with clear `variables.tf`, `outputs.tf`, validation blocks.
- Guardrails: `terraform fmt`, `validate`, tflint, Checkov/tfsec, and plan review in PR.
- Avoid huge monolithic states; split by lifecycle (network, platform, app).

```hcl
provider "aws" {
  alias  = "shared"
  region = "[region]"
  assume_role { role_arn = "arn:aws:iam::[SHARED_ACCOUNT]:role/terraform-deploy" }
  default_tags { tags = { owner = "platform", env = "prod" } }
}
module "dns" {
  source    = "git::https://[git-host]/tf-modules.git//route53?ref=v1.3.0"
  providers = { aws = aws.shared }
}
```

**Follow-up:** *Workspaces or separate folders per environment?* I prefer separate folders/state keys per environment for clear isolation and different backends/roles; workspaces are fine for identical, short-lived copies.

---

### Q75. Terraform vs CloudFormation — how do you choose?

**Answer (say this, 30–60 sec):** Both are declarative IaC. CloudFormation is AWS-native and managed by AWS: state is kept for you, rollback is automatic on failure, and it integrates with StackSets, Control Tower and Service Catalog. Terraform works across many providers — AWS, Kubernetes, Vault, GitHub, Datadog — with one workflow, has a strong module ecosystem, and a clear `plan` output. But I own the state file and its security. If the company is AWS-only and wants managed state, CloudFormation or CDK is fine. If we manage AWS plus other platforms, Terraform is usually better. Mixing both is common, as long as each resource has only one owner.

**Key points / details:**
- CFN: automatic rollback, drift detection, no state to manage, new AWS features sometimes arrive later than in the Terraform AWS provider (and sometimes earlier).
- Terraform: `plan`, `import` blocks, `moved` blocks for refactoring, wide provider support; licensed under BSL since 1.6 (OpenTofu is the open-source fork).
- Terraform has no automatic rollback — a failed apply leaves partial changes; you fix forward or re-apply.
- Never manage the same resource with both tools.
- Share outputs between them using SSM parameters or `aws_cloudformation_stack` outputs data sources.

**Follow-up:** *What is a `moved` block?* It tells Terraform a resource was renamed or moved into a module, so it updates the state address instead of destroying and recreating it.

---

### Q76. What are the key Lambda limits, and how do you deal with cold starts and layers?

**Answer (say this, 30–60 sec):** The limits I remember are: max timeout 15 minutes, memory from 128 MB to 10,240 MB with CPU scaling with memory, ephemeral `/tmp` storage up to 10 GB, a 250 MB unzipped package including layers, or 10 GB for container images, and a 6 MB payload for synchronous calls. A cold start happens when Lambda must create a new execution environment — download code, start the runtime, run init code. To reduce it I keep packages small, initialise clients outside the handler, add memory, use SnapStart for Java, Python or .NET, or provisioned concurrency for latency-critical APIs. Layers share libraries across functions — up to 5 layers per function.

**Key points / details:**
- Zip upload: 50 MB zipped direct, larger via S3; unzipped 250 MB including all layers.
- Async invocation payload was raised from 256 KB to 1 MB in 2025 (verify for your region); sync remains 6 MB.
- Default regional concurrency quota: 1,000 (can be raised).
- VPC-attached Lambdas use Hyperplane ENIs, so VPC cold-start penalty is mostly gone.
- Layers are versioned and immutable; container images do not use layers — bake dependencies into the image.
- Graviton (arm64) is usually cheaper with similar or better performance.

**Follow-up:** *SnapStart or provisioned concurrency?* SnapStart is cheap and good for heavy init (Java); provisioned concurrency gives guaranteed warm environments but you pay for it all the time it is configured.

---

### Q77. Explain Lambda concurrency — unreserved, reserved, and provisioned.

**Answer (say this, 30–60 sec):** Concurrency is how many requests a function handles at the same moment. All functions in a region share the account concurrency pool, by default 1,000. Reserved concurrency does two things: it guarantees that a function can always get that amount, and it also caps the function at that number — so it protects downstream systems like a database. If I set reserved concurrency to zero, the function is basically switched off, which is a useful kill switch. Provisioned concurrency is different: it keeps environments pre-initialised to remove cold starts, and it is billed even when idle.

**Key points / details:**
- Throttling returns `429 TooManyRequestsException` for sync; async events retry automatically (up to 6 hours, then DLQ/destination).
- Scaling rate: each function can scale by 1,000 concurrent executions every 10 seconds (current model).
- Rough sizing: concurrency ≈ requests per second × average duration in seconds.
- Provisioned concurrency is set on an alias or version, not `$LATEST`; can be auto scaled with Application Auto Scaling.
- SQS event source: use `maximumConcurrency` on the event source mapping to cap consumers.

```bash
aws lambda put-function-concurrency --function-name orders-api --reserved-concurrent-executions 100
aws lambda put-provisioned-concurrency-config --function-name orders-api --qualifier live \
  --provisioned-concurrent-executions 20
```

**Follow-up:** *Lambda is overloading RDS — fix?* Cap reserved concurrency, add RDS Proxy for connection pooling, and put SQS in front to buffer bursts.

---

### Q78. How do you deploy Lambda functions safely with versions and aliases?

**Answer (say this, 30–60 sec):** Every time I publish, Lambda creates an immutable numbered version. An alias, like `live`, is a pointer to a version, and clients or API Gateway call the alias, not `$LATEST`. For safe releases, the alias can split traffic between two versions with weights. CodeDeploy automates this: with SAM's `AutoPublishAlias` and `DeploymentPreference`, a new version gets for example 10% for five minutes; if CloudWatch alarms fire or a pre-traffic hook test fails, CodeDeploy rolls the alias back. Rollback is instant because the old version still exists.

**Key points / details:**
- Versions are immutable (code + config); `$LATEST` is the only mutable one.
- Alias weighted routing: `--routing-config AdditionalVersionWeights={"5"=0.1}`.
- SAM types: `Canary10Percent5Minutes`, `Linear10PercentEvery1Minute`, `AllAtOnce`.
- Hooks: `PreTraffic` / `PostTraffic` Lambda functions for smoke tests.
- Alarms to watch: Errors, Throttles, Duration p99 on the alias.

```yaml
OrdersFn:
  Type: AWS::Serverless::Function
  Properties:
    AutoPublishAlias: live
    DeploymentPreference:
      Type: Canary10Percent5Minutes
      Alarms: [!Ref OrdersErrorsAlarm]
      Hooks: { PreTraffic: !Ref PreTrafficCheckFn }
```

**Follow-up:** *Why not just update `$LATEST`?* Because there is no gradual rollout, no clean rollback target, and every caller gets the change immediately.

---

### Q79. API Gateway REST API vs HTTP API — what are the differences?

**Answer (say this, 30–60 sec):** HTTP APIs are the newer, simpler and cheaper option, with lower latency. They support Lambda and HTTP integrations, JWT authorizers for Cognito or any OIDC provider, Lambda authorizers, and CORS. REST APIs cost more but have more features: API keys and usage plans for throttling per customer, request validation and transformation, caching, WAF integration, private endpoints inside a VPC, and edge-optimised endpoints. If I just need a fast proxy to Lambda with JWT auth, I choose HTTP API. If I need usage plans, WAF, caching or a private API, I choose REST API. WebSocket APIs are a third type for two-way connections.

**Key points / details:**
- Integration timeout default 29 seconds; for REST regional and private APIs it can be raised (quota request, since 2024) at the cost of lower throttle limits.
- Throttling: account-level default 10,000 RPS steady with 5,000 burst per region (soft), plus stage/method limits.
- Payload limit 10 MB.
- Deployment: stages (`dev`, `prod`), stage variables, canary release settings on REST API stages.
- Custom domain + ACM certificate; mutual TLS supported on both types for regional custom domains.

**Follow-up:** *Clients get 504 after ~29 seconds — fix?* Make the backend async (return 202 and process via SQS/Step Functions, then poll or callback), or request a higher integration timeout for REST APIs if really needed.

---

### Q80. SQS vs SNS vs EventBridge — when do you use each?

**Answer (say this, 30–60 sec):** SQS is a queue: one consumer group pulls messages, it buffers load and retries, so it is great for decoupling and smoothing bursts. SNS is pub/sub: one message is pushed to many subscribers like SQS queues, Lambda, HTTP or email — fan-out. EventBridge is an event bus with content-based routing rules: it can filter on any field in the event, receives events from AWS services and SaaS partners, and has schedules, archive and replay. A common pattern is SNS or EventBridge to fan out, with an SQS queue per consumer for durability and retries.

**Key points / details:**
- SQS Standard: at-least-once, nearly unlimited throughput; FIFO: ordering per message group and deduplication.
- SQS visibility timeout should be at least 6× the Lambda timeout when Lambda is the consumer; use a DLQ with `maxReceiveCount`.
- Message size: SQS up to 1 MiB (raised from 256 KB in 2025), SNS 256 KB; use the S3 pointer pattern for bigger payloads. SQS retention up to 14 days.
- SNS filter policies on message attributes or body; SNS FIFO pairs with SQS FIFO.
- EventBridge: rules, Pipes (source → filter → enrich → target), Scheduler (replaces cron rules for many cases), cross-account buses.

**Follow-up:** *Consumers must be idempotent — why?* Standard SQS and most event delivery are at-least-once, so the same message can arrive twice; use an idempotency key, e.g. in DynamoDB with a conditional write.

---

### Q81. What is AWS Step Functions, and when do you use it?

**Answer (say this, 30–60 sec):** Step Functions is a managed workflow service. I define a state machine in JSON (Amazon States Language) or visually, with steps like Task, Choice, Parallel, Map, Wait, and built-in Retry and Catch. Instead of one big Lambda calling other Lambdas and handling errors in code, the workflow handles order, retries, timeouts and branching, and every execution is visible step by step. I use it for order processing, data pipelines, and operational runbooks like "snapshot, patch, verify, roll back". It can call over 200 AWS services directly with SDK integrations, so many steps need no Lambda at all.

**Key points / details:**
- Standard workflows: up to 1 year, exactly-once step execution, priced per state transition — for long or business-critical flows.
- Express workflows: up to 5 minutes, at-least-once, very high rate, priced per duration — for high-volume event processing.
- Integration patterns: request-response, `.sync` (wait for job like ECS/Glue to finish), `.waitForTaskToken` (wait for human approval/callback).
- Distributed Map processes millions of items from S3 in parallel.
- Payload limit between states: 256 KB by default (check current quotas) — pass S3 references for big data. JSONata and variables simplify data passing (2024).

```json
"ChargeCard": {
  "Type": "Task",
  "Resource": "arn:aws:states:::lambda:invoke",
  "Parameters": { "FunctionName": "charge-card", "Payload.$": "$" },
  "Retry": [{ "ErrorEquals": ["States.TaskFailed"], "IntervalSeconds": 2, "MaxAttempts": 3, "BackoffRate": 2 }],
  "Catch": [{ "ErrorEquals": ["States.ALL"], "Next": "RefundAndNotify" }],
  "Next": "ShipOrder"
}
```

**Follow-up:** *Standard or Express for a payment flow?* Standard, because I need exactly-once step semantics, long retention of execution history, and possibly human approval waits.

---

### Q82. How do you implement blue/green and canary deployments on AWS?

**Answer (say this, 30–60 sec):** There are three main levels. At the load balancer level, an ALB listener rule can forward to two target groups with weights, like 90 to blue and 10 to green; I move the weight step by step while watching errors and latency. CodeDeploy automates this for ECS, Lambda and EC2 with canary or linear configs and alarm-based rollback. At the DNS level, Route 53 weighted records split traffic between two stacks or regions, but DNS caching means the switch is slower and less precise. Inside EKS, I can use Argo Rollouts or the Load Balancer Controller's weighted target groups. The key is the same everywhere: automatic metrics checks and a quick way back.

**Key points / details:**
- ALB weighted forward: up to 5 target groups per rule; enable target group stickiness only if sessions need it.
- Route 53: weighted, failover or latency records; set a low TTL (e.g. 60 s) before the cutover; some clients ignore TTL.
- CodeDeploy ECS blue/green needs two target groups and a production (and optional test) listener.
- ECS native blue/green/canary/linear (2025) can replace CodeDeploy for ECS.
- Database changes must be backward compatible (expand → migrate → contract), or rollback will fail.

```bash
aws elbv2 modify-listener --listener-arn [listener-arn] --default-actions '[{"Type":"forward","ForwardConfig":{"TargetGroups":[{"TargetGroupArn":"[blue-tg]","Weight":90},{"TargetGroupArn":"[green-tg]","Weight":10}]}}]'
```

**Follow-up:** *What metrics decide promotion?* 5xx rate, p95/p99 latency and key business metrics of green versus blue over the bake time, wired as CloudWatch alarms that trigger rollback.

---

### Q83. What are SSM Session Manager and Run Command, and why use them?

**Answer (say this, 30–60 sec):** Session Manager gives shell access to EC2 and on-prem servers through the SSM agent, without opening port 22, without bastion hosts and without SSH keys. Access is controlled with IAM, and every session can be logged to S3 or CloudWatch Logs and recorded in CloudTrail — auditors like this. Run Command runs a document, like `AWS-RunShellScript`, on many instances at once, selected by tags, with rate control and error thresholds. I use it for fleet tasks like restarting a service, collecting logs, or checking a config, instead of looping SSH in a script.

**Key points / details:**
- Requirements: SSM agent running, instance profile with `AmazonSSMManagedInstanceCore`, and network path to SSM endpoints (NAT or VPC endpoints `ssm`, `ssmmessages`, `ec2messages`).
- Default Host Management Configuration can give all instances in an account SSM permissions automatically.
- Port forwarding: `AWS-StartPortForwardingSessionToRemoteHost` to reach a private RDS from a laptop.
- Run Command: `--max-concurrency 10%`, `--max-errors 1`, output to S3.
- Hybrid activations register on-prem servers as `mi-` managed nodes.

```bash
aws ssm start-session --target i-0abc123
aws ssm send-command --document-name AWS-RunShellScript \
  --targets Key=tag:App,Values=orders --max-concurrency 10% --max-errors 1 \
  --parameters commands='["systemctl restart orders"]'
```

**Follow-up:** *Instance not showing as managed — check?* Agent status, the instance profile role, and outbound HTTPS to SSM endpoints (NAT or the three VPC endpoints).

---

### Q84. How do you use SSM Patch Manager and Parameter Store?

**Answer (say this, 30–60 sec):** Patch Manager automates OS patching. A patch baseline defines which patches are approved — for example, security and critical patches auto-approved seven days after release. Patch groups or tags link instances to baselines, and maintenance windows or Quick Setup patch policies run `AWS-RunPatchBaseline` with scan or install on a schedule. Compliance reports show which servers are missing patches. Parameter Store is a key-value store for configuration and secrets: plain String, StringList, or SecureString encrypted with KMS, organised in paths like `/orders/prod/db_url`, and versioned. Apps and pipelines read it with their IAM role.

**Key points / details:**
- Patch flow: scan in non-prod → install in non-prod → wait → install in prod, using rate control and reboot options (`RebootIfNeeded`/`NoReboot`).
- Quick Setup patch policies can patch across accounts and regions in an Organization.
- Parameter Store tiers: Standard (free, 4 KB, 10,000 params) vs Advanced (8 KB, parameter policies like expiration, cost per param).
- `get-parameters-by-path --recursive --with-decryption` loads a whole config tree.
- Throughput: default limits are low; enable higher throughput if many tasks read at startup.

```bash
aws ssm put-parameter --name /orders/prod/db_url --type SecureString \
  --value "[jdbc-url]" --key-id alias/orders-prod
aws ssm get-parameters-by-path --path /orders/prod --recursive --with-decryption
```

**Follow-up:** *How do you patch EKS or ECS nodes?* Usually not with Patch Manager — I replace nodes with a new patched AMI (node group update, Karpenter drift/`expireAfter`), because immutable replacement is cleaner for containers.

---

### Q85. What is AWS Organizations, and how do SCPs work?

**Answer (say this, 30–60 sec):** AWS Organizations groups many accounts under one management account, organised into OUs like Security, Infrastructure, Workloads-Prod and Sandbox. It gives consolidated billing and central policies. Service control policies, SCPs, set the maximum permissions for accounts in an OU. They do not grant anything — IAM policies still have to allow the action — but if an SCP denies it, nobody in that account can do it, even root. I use them for guardrails like "deny leaving the organization", "deny disabling CloudTrail or GuardDuty", and "only allow approved regions".

**Key points / details:**
- Effective permission = IAM allow ∩ SCP allow ∩ (permission boundary, session policy, RCP).
- SCPs don't affect the management account — keep workloads out of it.
- Resource control policies (RCPs, late 2024) limit what external principals can do on your resources (e.g. S3, KMS, STS) — a data perimeter.
- Declarative policies (late 2024) enforce service settings like "block public AMI sharing".
- Use a deny-list approach with condition exceptions for break-glass and pipeline roles; test in a sandbox OU first.
- Other policy types: tag policies, backup policies.

```json
{ "Effect": "Deny", "NotAction": ["iam:*","organizations:*","sts:*","support:*","cloudfront:*","route53:*"],
  "Resource": "*",
  "Condition": { "StringNotEquals": { "aws:RequestedRegion": ["[region-1]","[region-2]"] } } }
```

**Follow-up:** *Why exclude global services in the region SCP?* Services like IAM and CloudFront are global and their calls go to `us-east-1`, so a strict region deny would break them.

---

### Q86. What is AWS Control Tower, and what is a landing zone?

**Answer (say this, 30–60 sec):** A landing zone is a well-designed, secure multi-account starting point: accounts for logging and security, standard OUs, central identity, guardrails, networking and logging from day one. Control Tower is AWS's managed way to build and run that landing zone. It sets up Organizations, a Log Archive and an Audit account, IAM Identity Center for login, and organization-wide CloudTrail and Config. It applies controls — preventive ones using SCPs, detective ones using Config rules, and proactive ones using CloudFormation hooks. Account Factory creates new accounts with the baseline already applied, and Account Factory for Terraform, AFT, lets you do that through a GitOps pipeline.

**Key points / details:**
- Core accounts: management, Log Archive, Audit (security tooling); add network/shared-services accounts yourself.
- Control types: mandatory, strongly recommended, elective; behaviour: preventive/detective/proactive.
- Drift: manual changes to Control Tower-managed resources cause drift — repair from the console or API.
- Customisations: Customizations for Control Tower (CfCT) with StackSets/SCPs, or AFT for Terraform-based account customisation.
- Typical add-ons: GuardDuty, Security Hub, IAM Access Analyzer with a delegated admin; Transit Gateway in a network account.

**Follow-up:** *Control Tower or build it yourself with Terraform?* Control Tower is faster and AWS keeps it updated; building yourself gives more control but you own every change — many teams use Control Tower plus AFT as a middle path.

---

### Q87. Explain DR strategies on AWS and the meaning of RTO and RPO.

**Answer (say this, 30–60 sec):** RTO, recovery time objective, is how long the business can accept the service being down. RPO, recovery point objective, is how much data loss is acceptable, measured in time. AWS describes four strategies, from cheap and slow to expensive and fast. Backup and restore: only backups in another region, RTO in hours. Pilot light: data is replicated and core pieces exist, but compute is off until disaster. Warm standby: a smaller full copy is running and scales up during failover. Multi-site active/active: full capacity in two regions, near-zero RTO. I choose based on business RTO/RPO and cost, and I test failover regularly — an untested DR plan is only a document.

**Key points / details:**
- Backup & restore: AWS Backup with cross-region/cross-account copy, vault lock for ransomware protection; RPO = backup frequency.
- Pilot light: RDS cross-region read replica or Aurora Global Database (RPO ~seconds), AMIs and IaC ready, ASG at 0.
- Warm standby: small ASG/EKS running, scale on failover; Route 53 failover records with health checks.
- Active/active: DynamoDB global tables, Aurora Global Database (write forwarding), Route 53 latency routing — must handle data conflicts.
- AWS Elastic Disaster Recovery (DRS) gives block-level replication for servers; Application Recovery Controller (ARC) for controlled failover.
- Multi-AZ is high availability, not DR for a region failure.

**Follow-up:** *How do you test DR?* Regular game days: fail over a non-prod or prod-like stack, measure actual RTO/RPO against targets, and update the runbook with what broke.

---

### Q88. How do you reduce AWS costs as a DevOps engineer?

**Answer (say this, 30–60 sec):** I start with visibility: cost allocation tags, Cost Explorer by service and team, AWS Budgets alerts, and Cost Anomaly Detection. Then I go after the big items. Right-size using Compute Optimizer. Buy Savings Plans for steady compute, and use Spot for stateless, fault-tolerant work like CI agents or Karpenter worker nodes. Move to Graviton where possible. Turn off non-prod at night. For storage, use gp3 instead of gp2, S3 lifecycle and Intelligent-Tiering, and delete old snapshots. Network is often hidden cost: NAT Gateway data processing and cross-AZ traffic — VPC gateway endpoints for S3 and DynamoDB are free and can help a lot.

**Key points / details:**
- Compute Savings Plans cover EC2, Fargate and Lambda; EC2 Instance Savings Plans give deeper discount but are tied to family/region.
- Spot: diversify instance types, handle 2-minute interruption notice; never for single stateful nodes.
- Logs: set CloudWatch Logs retention (default is never expire); use Infrequent Access log class where it fits.
- Cleanup: unattached EBS volumes, idle load balancers, unused Elastic IPs (all public IPv4 addresses are charged since Feb 2024), old ECR images.
- Containers: right-size requests/limits; Karpenter consolidation; split cost allocation data for EKS/ECS.
- Make cost a pipeline signal: Infracost on Terraform PRs.

**Follow-up:** *Savings Plans or Reserved Instances?* Savings Plans for most compute because they are flexible across instance families and services. For databases, RIs were the traditional choice; AWS announced Database Savings Plans in late 2025, so I check current coverage before buying.

---

### Q89. Scenario: An EC2 instance in a private subnet cannot reach the internet (e.g. `yum update` hangs). How do you troubleshoot?

**Answer (say this, 30–60 sec):** I follow the packet path. First, the private subnet's route table must have `0.0.0.0/0` pointing to a NAT Gateway. Second, that NAT Gateway must be in a **public** subnet, whose route table points `0.0.0.0/0` to an Internet Gateway, and the NAT must be in Available state. Third, security group outbound rules must allow the traffic — 443 and 80. Fourth, network ACLs on both subnets must allow outbound and the return ephemeral ports 1024–65535, because NACLs are stateless. Then I check DNS resolution in the VPC. VPC Reachability Analyzer can check this path automatically.

**Key points / details:**
- Common mistakes: NAT placed in a private subnet; route table not associated with the subnet (it uses the main table); NACL missing ephemeral return ports.
- Check DNS: VPC `enableDnsSupport` = true; `dig amazon.com` from the instance.
- Proxy setting on the OS (`http_proxy`) or a firewall (Network Firewall, on-prem egress via Transit Gateway) may be in the path.
- If you only need AWS services, use VPC endpoints instead of NAT (S3/DynamoDB gateway endpoints are free).
- No shell? Use Session Manager — which itself needs NAT or SSM VPC endpoints.
- VPC Flow Logs show `REJECT` entries and which side drops.

```bash
aws ec2 describe-route-tables --filters Name=association.subnet-id,Values=[subnet-id]
curl -m 5 -sI https://aws.amazon.com
```

**Follow-up:** *Why do yum repos for Amazon Linux work but other sites fail?* Amazon Linux repos are in S3, so an S3 gateway endpoint can serve them even without NAT; other internet sites need NAT.

---

### Q90. Scenario: Users get 502, 503 or 504 errors from an ALB. How do you troubleshoot?

**Answer (say this, 30–60 sec):** The code tells me where to look. 502 Bad Gateway means the ALB got an invalid response or the connection was closed by the target — often the app's keep-alive timeout is shorter than the ALB idle timeout, or the app crashed mid-request. 503 Service Unavailable means the target group has no registered or no healthy targets. 504 Gateway Timeout means the target did not answer within the idle timeout, often slow database calls or a security group blocking the port. I check the `HTTPCode_ELB_5XX` vs `HTTPCode_Target_5XX` metrics, target health, and ALB access logs, which show the exact error reason per request.

**Key points / details:**
- If the code comes from the target (`HTTPCode_Target_5XX_Count`), it is an app problem; if from ELB, it's between ALB and target.
- 502 fixes: app keep-alive timeout > ALB idle timeout (default 60 s), e.g. Node.js `server.keepAliveTimeout = 65000`; check for headers too large or TLS mismatch.
- 503: `aws elbv2 describe-target-health` — failing health check path, wrong port, tasks still in grace period, or listener rule pointing at an empty target group.
- 504: raise idle timeout only if long requests are expected; otherwise fix slow queries; check target SG allows ALB SG on the port.
- Access logs fields: `elb_status_code`, `target_status_code`, `target_processing_time` (`-1` means no response), `error_reason`.

```bash
aws elbv2 describe-target-health --target-group-arn [tg-arn] \
  --query 'TargetHealthDescriptions[].{id:Target.Id,state:TargetHealth.State,reason:TargetHealth.Reason}'
```

**Follow-up:** *Targets are "unhealthy" but the app works with curl on the box — why?* The health check path, port or expected code differs (e.g. returns 301/401), or the SG doesn't allow the ALB's SG on the health check port.

---

### Q91. Scenario: An application gets `AccessDenied` when reading from S3, and the bucket uses KMS encryption. How do you troubleshoot?

**Answer (say this, 30–60 sec):** S3 access can be blocked in many layers, so I go through them in order. First I confirm who is calling with `aws sts get-caller-identity` — often it's a different role than I think. Then the identity policy: does it allow `s3:GetObject` on the right ARN, with `/*` for objects? Then the bucket policy, especially explicit denies like VPC endpoint or TLS conditions. Then SCPs, RCPs and permission boundaries. And with SSE-KMS, the role also needs `kms:Decrypt` on the key, and the **key policy** must allow it — this is the most common miss, especially cross-account. CloudTrail shows the exact denied API call, and newer AccessDenied messages say which policy type denied it.

**Key points / details:**
- ARN mistakes: `arn:aws:s3:::bucket` for `ListBucket`, `arn:aws:s3:::bucket/*` for `GetObject`.
- No `s3:ListBucket` permission means a missing object returns 403 instead of 404.
- Cross-account: need both identity policy (caller account) and bucket policy (owner account); AWS-managed `aws/s3` key cannot be used cross-account.
- Object ownership: with ACLs enabled, objects uploaded by another account may be owned by them — set Object Ownership to "Bucket owner enforced".
- Check VPC endpoint policies if traffic goes through an S3 gateway endpoint.
- Tools: IAM Policy Simulator, IAM Access Analyzer, CloudTrail event `errorCode`/`errorMessage` (KMS denies appear as `kms.amazonaws.com` events).

**Follow-up:** *Upload works but download fails for another role — why?* Likely that role lacks `kms:Decrypt` on the key (upload needs `kms:GenerateDataKey`), or the key policy only lists the uploader.

---

### Q92. Scenario: An ECS task keeps stopping or never reaches RUNNING. How do you troubleshoot?

**Answer (say this, 30–60 sec):** I start with the service events and the stopped task's **stopped reason**, using `describe-tasks` — ECS keeps stopped tasks visible for a short time. The reason usually points to one of a few causes. `CannotPullContainerError` means image or network: wrong tag, missing execution role permissions, or no route to ECR. `ResourceInitializationError` usually means secrets or logs could not be fetched — execution role or network again. "Essential container exited" means the app crashed, so I read the CloudWatch logs. "Task failed ELB health checks" means the app is up but the health check path, port or grace period is wrong. OutOfMemory shows exit code 137.

**Key points / details:**
- Fargate in private subnets needs NAT or VPC endpoints: `ecr.api`, `ecr.dkr`, S3 gateway, `logs`, and `secretsmanager`/`ssm` if used.
- Fargate in a public subnet without `assignPublicIp: ENABLED` cannot pull images.
- Exit code 137 = killed (OOM or stop timeout); 1 = app error; check `memory`/`memoryReservation`.
- EC2 launch type: "unable to place task" = no instance with enough CPU/memory/ports — check capacity provider.
- Circuit breaker will roll back if tasks keep failing — check deployment status too.
- ECS Exec (`aws ecs execute-command`) to debug a running container.

```bash
aws ecs describe-services --cluster [c] --services orders --query 'services[0].events[:5]'
aws ecs list-tasks --cluster [c] --service-name orders --desired-status STOPPED
aws ecs describe-tasks --cluster [c] --tasks [task-id] \
  --query 'tasks[0].{reason:stoppedReason,containers:containers[].{n:name,exit:exitCode,r:reason}}'
```

**Follow-up:** *Logs are empty — why?* The container may fail before writing logs (pull/secrets failure), or the execution role can't write to the log group, or the log group doesn't exist and `awslogs-create-group` isn't set.

---

### Q93. Scenario: EKS pods show `ImagePullBackOff` for images in ECR. How do you troubleshoot?

**Answer (say this, 30–60 sec):** I run `kubectl describe pod` and read the Events — the exact error message tells me the category. "not found" or "manifest unknown" means the image name, tag or region is wrong. "no basic auth credentials" or 403 means authentication: the node IAM role needs ECR read permission, like `AmazonEC2ContainerRegistryReadOnly` or the newer pull-only policy. For an image in another account, the ECR repository policy must allow our node role or account. A timeout means networking: nodes in private subnets need NAT or VPC endpoints for `ecr.api`, `ecr.dkr` and the S3 gateway endpoint, because image layers come from S3.

**Key points / details:**
- Image pulls on EKS use the **node** role (kubelet), not IRSA/Pod Identity of the pod.
- KMS-encrypted repositories: node role also needs `kms:Decrypt` on the key.
- "no matching manifest for linux/arm64" = architecture mismatch (Graviton node, amd64-only image) — build multi-arch with `docker buildx`.
- Pull-through cache repos: need the cache rule and permission for `ecr:BatchImportUpstreamImage` / repository creation.
- Verify from the node: `crictl pull [image]` (via SSM session) to separate Kubernetes issues from IAM/network.
- Fargate pods use the Fargate pod execution role for pulls.

```bash
kubectl describe pod [pod] -n [ns] | sed -n '/Events/,$p'
aws ecr describe-images --repository-name orders --image-ids imageTag=[tag] --region [region]
```

**Follow-up:** *It worked yesterday and nothing changed — what could it be?* A lifecycle policy expired the tag, someone retagged a mutable tag to a different architecture, or an SCP/endpoint policy change blocked ECR.

---

### Q94. Scenario: A CodeDeploy deployment to EC2 fails. How do you troubleshoot?

**Answer (say this, 30–60 sec):** First I open the deployment in the console or CLI and find which instance and which lifecycle event failed, with the error code. If it says the agent is not reachable or instances are not found, I check that the CodeDeploy agent is installed and running, the instance profile allows reading the revision from S3, and the instance tags or Auto Scaling group match the deployment group. If a hook like ApplicationStart or ValidateService failed, I read the script output in the agent's deployment log on the instance. Script errors, missing execute permissions, wrong `runas` user, or timeouts are the usual reasons.

**Key points / details:**
- Common errors: `HEALTH_CONSTRAINTS` (too many instances failed vs minimum healthy hosts), `SCRIPT_FAILED`, `TIMEOUT`, `AGENT_ISSUE`.
- Agent: `sudo systemctl status codedeploy-agent`; logs `/var/log/aws/codedeploy-agent/codedeploy-agent.log` and `/opt/codedeploy-agent/deployment-root/deployment-logs/`.
- Service role for CodeDeploy needs `AWSCodeDeployRole`; instance profile needs S3 read (and KMS decrypt) for the artifact bucket.
- Files already exist at destination → use `file_exists_behavior: OVERWRITE` in appspec or deployment settings.
- Broken ApplicationStop script in the old revision: redeploy with "ignore ApplicationStop failures" option.
- ValidateService should check the real health endpoint, with retries, not just "process is running".

```bash
aws deploy get-deployment --deployment-id [d-ID] --query 'deploymentInfo.errorInformation'
aws deploy list-deployment-instances --deployment-id [d-ID] --instance-status-filter Failed
aws deploy get-deployment-instance --deployment-id [d-ID] --instance-id [i-ID]
```

**Follow-up:** *How do you prevent this in future?* Lint and test hook scripts in CI, run the same deployment in a lower environment first, and attach CloudWatch alarms for automatic rollback.

---

### Q95. Scenario: A Lambda function times out. How do you troubleshoot?

**Answer (say this, 30–60 sec):** I check CloudWatch Logs for "Task timed out after X seconds" and look at the duration pattern — is it every call or only some? If every call times out and the function is in a VPC, the usual cause is network: it is trying to reach the internet or an AWS API, like S3 or Secrets Manager, without a NAT Gateway or VPC endpoint, so the connection just hangs. If only some calls time out, it's a slow downstream — database, external API — or cold start with heavy init. I enable X-Ray tracing to see which call is slow, set client timeouts shorter than the function timeout, and add memory, since more memory also gives more CPU.

**Key points / details:**
- Lambda in VPC has no public IP even in a public subnet — internet needs NAT in a private subnet setup.
- SDK default timeouts/retries can exceed the function timeout; set connect/read timeouts explicitly.
- Database: connection opened per call or pool exhausted → reuse connections outside the handler, use RDS Proxy.
- Behind API Gateway, the client sees 504 after ~29 s even if Lambda still runs.
- SQS trigger: visibility timeout must be ≥ 6× function timeout, otherwise messages are processed twice.
- Use Lambda Insights or CloudWatch metrics `Duration` (p99), `Throttles`, `Errors`, `ConcurrentExecutions`.

**Follow-up:** *Should I just raise the timeout to 15 minutes?* No — find the slow part first; long timeouts hide problems, cost more, and synchronous callers like API Gateway will still time out.

---

### Q96. Scenario: The application reports "too many connections" from RDS. How do you troubleshoot and fix it?

**Answer (say this, 30–60 sec):** First I check the `DatabaseConnections` metric and compare it with `max_connections` for the instance — on MySQL and PostgreSQL the default depends on instance memory. Then I find who is holding connections, using `SHOW PROCESSLIST` in MySQL or `pg_stat_activity` in PostgreSQL. Usual causes are: too many app instances each with a large connection pool, connection leaks in code, Lambda scaling out with one connection per environment, or idle connections never closed. Short-term I can kill idle sessions or scale the instance. Long-term I size pools correctly and put RDS Proxy in front to pool and share connections.

**Key points / details:**
- Math: app instances × pool size per instance must stay below `max_connections` with headroom for admins/replication.
- Don't just raise `max_connections` in the parameter group — each connection uses memory.
- RDS Proxy: connection pooling, faster failover, IAM auth and Secrets Manager integration; watch for "pinning" that reduces sharing.
- Set idle timeouts (`wait_timeout` MySQL, `idle_in_transaction_session_timeout` Postgres).
- Lambda: cap reserved concurrency and reuse the connection across invocations.
- Performance Insights shows top sessions and waits; add a CloudWatch alarm at ~80% of max connections.

```sql
-- PostgreSQL
SELECT usename, application_name, state, count(*) FROM pg_stat_activity GROUP BY 1,2,3 ORDER BY 4 DESC;
```

**Follow-up:** *Does RDS Proxy work with any client?* It supports MySQL, PostgreSQL and SQL Server engines (and Aurora); the app just changes the endpoint, but session-level features can cause pinning.

---

### Q97. Scenario: The AWS bill suddenly spiked. How do you investigate?

**Answer (say this, 30–60 sec):** I open Cost Explorer, group by service, then by account, region and usage type, with daily granularity, to find exactly what jumped and on which day. If Cost Anomaly Detection is on, it often already points to the root cause. Then I match the day with changes — deployments, Terraform applies, CloudTrail events like `RunInstances` in an unusual region. Common causes are NAT Gateway data processing from a chatty service, cross-AZ or internet data transfer, a forgotten large instance or GPU, CloudWatch Logs ingestion from debug logging, or — worst case — a compromised account mining crypto. I fix the cause, then add budgets and alerts so we see it in a day, not at month end.

**Key points / details:**
- Usage types tell the story: `NatGateway-Bytes`, `DataTransfer-Regional-Bytes` (cross-AZ), `DataTransfer-Out-Bytes`, `TimedStorage`, `DataProcessing-Bytes` (CloudWatch Logs).
- Unexpected region usage → treat as security incident first (Q98).
- Cost and Usage Report (CUR 2.0 / Data Exports) + Athena for resource-level detail.
- NAT fix: S3/DynamoDB gateway endpoints, interface endpoints for ECR etc., keep traffic in-AZ.
- Prevent: AWS Budgets with actions, anomaly monitors per account/service, mandatory cost tags enforced with tag policies/SCPs.
- S3 spike: request costs from a loop, or versioning keeping many old versions without lifecycle.

**Follow-up:** *How do you stop it from happening again?* Budgets and anomaly alerts per team, Infracost in PRs, region-deny SCPs, and a weekly cost review with owners by tag.

---

### Q98. Scenario: An IAM access key was leaked (e.g. pushed to a public Git repo). What do you do?

**Answer (say this, 30–60 sec):** I treat it as a security incident and act fast. Step one: deactivate the key immediately in IAM — deactivate first, so I can still investigate, then delete it. Step two: check CloudTrail for everything that key did, filtered by access key ID, across all regions — new IAM users, roles, keys, instances, Lambda functions, changed policies. Step three: remove anything the attacker created and revoke active sessions for the user or role, because temporary credentials they generated may still work. Step four: remove the secret from Git history and rotate any other secrets it could reach. Finally I do an RCA and move that workload to short-lived credentials, so there is no long-lived key to leak.

**Key points / details:**
- AWS may detect public leaks and attach `AWSCompromisedKeyQuarantineV3` (or newer version) and open a support case — do not remove it until cleanup is done.
- CloudTrail Lake / Event history: filter `accessKeyId`; look at `GetCallerIdentity` (attacker recon), `CreateUser`, `CreateAccessKey`, `RunInstances` in unused regions.
- Revoke sessions: for roles use "Revoke active sessions" (adds a deny for tokens issued before now); for users, attach an explicit deny with `aws:TokenIssueTime` condition.
- GuardDuty findings help (e.g. `UnauthorizedAccess:IAMUser/...`); check billing for crypto-mining.
- Clean Git history with `git filter-repo` or BFG, but assume the key is compromised forever.
- Prevent: OIDC/roles instead of keys, secret scanning with push protection, SCP to deny `iam:CreateAccessKey` outside break-glass.

```bash
aws iam update-access-key --user-name [user] --access-key-id [AKIA...] --status Inactive
aws cloudtrail lookup-events --lookup-attributes AttributeKey=AccessKeyId,AttributeValue=[AKIA...] --region [region]
```

**Follow-up:** *Why check every region?* CloudTrail event history is per region and attackers often launch resources in regions you never use, hoping nobody looks there.

---

### Q99. Scenario: Terraform fails with "Error acquiring the state lock". How do you handle it?

**Answer (say this, 30–60 sec):** First I don't force anything. The error shows the lock ID, who holds it, when, and which operation. I check whether that run is still active — maybe another pipeline or a colleague is applying right now. If it is active, I wait. If the lock is stale — for example, a CI job was killed mid-apply — I confirm nobody is running, then use `terraform force-unlock` with the lock ID. After that I run a `terraform plan` to see if the interrupted apply left partial changes, and I check the state with `state list`. Long-term, the pipeline should serialise runs per state and handle cancellation cleanly.

**Key points / details:**
- S3 native locking (Terraform 1.10+, `use_lockfile = true`): the lock is a `.tflock` object next to the state key; DynamoDB locking: an item in the lock table.
- Never delete the lock object/item by hand unless `force-unlock` cannot work, and never while a run is active — two writers can corrupt state.
- Interrupted apply: state may be missing resources that were created → `terraform import` / `import` blocks, or restore a previous state version from S3 versioning.
- CI: use `-lock-timeout=5m` so short overlaps wait instead of failing; one concurrency group per state in Jenkins/GitHub Actions.
- Back up the state (`terraform state pull > backup.tfstate`) before any recovery step.

```bash
terraform plan -lock-timeout=5m
terraform force-unlock [LOCK_ID]
terraform state pull > state-backup-[date].tfstate
```

**Follow-up:** *How do you prevent two pipelines applying the same state?* A concurrency/lock in the CI tool per environment (e.g. Jenkins `lock` step or GitHub Actions `concurrency` group) on top of Terraform's state lock.

---

### Q100. Scenario: A CloudFormation stack is stuck in `UPDATE_ROLLBACK_FAILED`. How do you recover it?

**Answer (say this, 30–60 sec):** This state means the update failed, CloudFormation tried to roll back, and the rollback also failed — usually because a resource was changed or deleted outside CloudFormation, a dependency is missing, or permissions were removed. You can't update the stack in this state. First I read the stack events to find which resource failed during rollback and why. If I can fix the cause — recreate the missing resource, restore permissions, or fix a quota — I fix it and run **Continue update rollback**. If I can't, I continue the rollback while skipping that resource with `--resources-to-skip`, then I make the template and the real resource match again in a follow-up update.

**Key points / details:**
- Find the root event: `describe-stack-events` and look for the first `*_FAILED` with `ResourceStatusReason`.
- Common causes: resource deleted manually, Lambda custom resource not responding (stuck up to the timeout), IAM role used by CloudFormation lost permissions, resource limits.
- Skipped resources are marked `UPDATE_COMPLETE` by CloudFormation even though they may not match — fix drift right after.
- For nested stacks, skip using `NestedStackName.LogicalId` format.
- Prevention: change sets, `DeletionPolicy: Retain` on stateful resources, no manual changes (drift detection), stack policies, and test in lower environments.
- Different case: `UPDATE_ROLLBACK_COMPLETE` is fine (stack is usable); `ROLLBACK_COMPLETE` after a failed *create* means delete and recreate.

```bash
aws cloudformation describe-stack-events --stack-name orders-prod \
  --query "StackEvents[?contains(ResourceStatus,'FAILED')].[LogicalResourceId,ResourceStatusReason]" --output table
aws cloudformation continue-update-rollback --stack-name orders-prod --resources-to-skip OrdersCustomResource
```

**Follow-up:** *Can you just delete the stack?* Only if losing or retaining all its resources is acceptable; for prod stacks with data, recover with continue-update-rollback instead.
