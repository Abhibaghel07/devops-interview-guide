# Part 5 — AWS Scenarios, Migration, DR, Security & Cost (Q101–Q125)

> **How to use this part:** Say the short answer first, then go deeper only if the interviewer looks interested.
> For scenario questions, always follow the same flow: scope/impact, what changed, layer-by-layer checks, mitigate, root cause fix, prevention.
> The interviewer is SRE-minded (CKA, Google Cloud DevOps) — talk about user impact, SLOs, blast radius and "stop the bleeding first".
> Lines in [brackets] are placeholders — replace them with your real numbers or drop them.

---

### Q101. An EC2 instance in a private subnet can't reach the internet — how do you troubleshoot?

**Short answer (say this first, ~20–30 sec):** A private subnet has no direct route to the internet, so outbound traffic must go through a NAT Gateway in a public subnet. I check the path hop by hop: the private route table, the NAT Gateway and its Elastic IP, the public subnet route to the Internet Gateway, then security groups, NACLs and DNS. Most of the time it is a wrong route table or NACL ephemeral ports.

**Detailed explanation (how to explain it to the interviewer):**
1. **Scope first.** Is it one instance, one subnet, or every private subnet? Did anything change — a Terraform apply, a new route table, a NACL edit? CloudTrail tells me who changed what.
2. **Route table of the private subnet.** It needs `0.0.0.0/0 -> nat-xxxx`. If the subnet is not explicitly associated, it uses the main route table, which is a common surprise.
   `aws ec2 describe-route-tables --filters Name=association.subnet-id,Values=subnet-abc`
3. **NAT Gateway.** State must be `available`, it must sit in a **public** subnet, and it needs an Elastic IP (for public NAT). `aws ec2 describe-nat-gateways`. Check CloudWatch metrics `ErrorPortAllocation` and `PacketsDropCount`.
4. **Public subnet route table.** It needs `0.0.0.0/0 -> igw-xxxx`, and the IGW must be attached to the VPC.
5. **Security group.** Outbound rules must allow 443/80 (SGs are stateful, so return traffic is fine).
6. **NACLs.** They are stateless — on both subnets you must allow outbound 443 and inbound **ephemeral ports 1024–65535** for the return traffic. This is the classic hidden cause.
7. **DNS.** If `curl https://example.com` fails but `curl https://<ip>` works, check `enableDnsSupport`/`enableDnsHostnames` and the resolver.
8. **Proxy or firewall.** In enterprise setups traffic may go via Transit Gateway to an inspection VPC or a proxy, so the route may point to TGW, not NAT.

Tools that save time: **VPC Reachability Analyzer** shows exactly which hop blocks the path, and **VPC Flow Logs** show REJECT records. If the instance only needs AWS services (S3, ECR, SSM), I prefer **VPC endpoints** — cheaper than NAT data processing and more secure.

**Likely follow-ups:**
- *NAT Gateway vs NAT instance?* NAT Gateway is managed, scales automatically and is HA inside one AZ; a NAT instance is cheaper but you manage patching, failover and source/dest check.
- *How do you make NAT highly available?* One NAT Gateway per AZ, and each private subnet routes to the NAT in its own AZ — this also avoids cross-AZ data charges.

---

### Q102. You can't SSH into an EC2 instance — what do you check? Why prefer SSM Session Manager?

**Short answer (say this first, ~20–30 sec):** I check the network path (public IP or bastion, route table, security group on port 22, NACL), then the instance itself (status checks, sshd running, disk not full), then authentication (right key, right user, file permissions). In practice I prefer SSM Session Manager because it needs no open port 22, no bastion and no SSH keys, and every session is logged.

**Detailed explanation (how to explain it to the interviewer):**
1. **Error message tells the layer.** `Connection timed out` = network (SG, NACL, route, no public IP). `Connection refused` = reached the host but sshd is not listening. `Permission denied (publickey)` = wrong key or user.
2. **Network:** instance has a public IP/EIP or I go through a bastion/VPN; subnet route to IGW; SG allows 22 from my IP; NACL allows 22 inbound and ephemeral ports outbound. Reachability Analyzer confirms quickly.
3. **Instance health:** `aws ec2 describe-instance-status --instance-ids i-xxx`. Then **Get System Log** and **Get Instance Screenshot** in the console — they show kernel panic, fsck stuck, or full disk.
4. **Auth:** correct user (`ec2-user`, `ubuntu`), correct key pair, `~/.ssh` permissions 700 and `authorized_keys` 600.
5. **Recovery if locked out:** use **EC2 Serial Console**, or `AWS-StartSSHSession`/EC2 Instance Connect to push a temporary key, or as last resort stop the instance, detach the root volume, attach to a rescue instance, fix, reattach.

**Why SSM Session Manager:**
- No inbound port, no bastion, no key management — the SSM agent makes an outbound HTTPS connection.
- Access is controlled by **IAM**, so I can restrict by tag and use MFA/SSO.
- Full session logging to CloudWatch Logs/S3 and CloudTrail — good for audits, especially in banking.
- Works in fully private subnets using VPC endpoints `ssm`, `ssmmessages`, `ec2messages`.
Requirements: SSM agent running, instance profile with `AmazonSSMManagedInstanceCore`, and outbound path to SSM.
`aws ssm start-session --target i-xxx`

**Likely follow-ups:**
- *Instance does not show in Fleet Manager — why?* Usually missing instance profile/permissions, agent not running, or no route to SSM endpoints (no NAT and no VPC endpoints).
- *Can you do port forwarding with SSM?* Yes, `AWS-StartPortForwardingSession` or `...ToRemoteHost` — useful to reach a private RDS without a bastion.

---

### Q103. The ALB returns 502 / 503 / 504 — what does each mean and how do you debug?

**Short answer (say this first, ~20–30 sec):** 502 Bad Gateway means the ALB reached the target but got an invalid response — connection reset, bad headers, or the target closed the connection. 503 means the ALB has no healthy targets to send traffic to, or no matching rule. 504 means the target did not answer within the ALB idle timeout. I separate ALB errors from target errors using `HTTPCode_ELB_5XX_Count` vs `HTTPCode_Target_5XX_Count`, then read the ALB access logs.

**Detailed explanation (how to explain it to the interviewer):**
First I check who generated the error. If `HTTPCode_Target_5XX_Count` rises, it is the application. If `HTTPCode_ELB_5XX_Count` rises, the ALB generated it, and the code tells me why.

**502:**
- Target closed the connection or reset it — often app **keep-alive timeout shorter than the ALB idle timeout** (default 60s). Fix: app keep-alive > ALB idle timeout (for example Node.js `keepAliveTimeout` 65s).
- Target crashed/OOM-killed mid-request, malformed HTTP response, or TLS handshake failure to an HTTPS target.
- Lambda target returned an invalid response format.

**503:**
- **Zero healthy targets** in the target group — `HealthyHostCount` = 0. Check health check path, port, matcher codes, and the SG allowing ALB → target.
- No target registered, or listener rule forwards to an empty target group.
- In EKS, the AWS Load Balancer Controller may have deregistered pods during a bad rollout.

**504:**
- App takes longer than the idle timeout — slow DB query, downstream dependency hanging.
- SG/NACL silently drops packets so the connection never completes.
- Fix the slow call first; raise the idle timeout only if long requests are expected.

**Debug steps:**
`aws elbv2 describe-target-health --target-group-arn <arn>` shows the reason, like `Target.ResponseCodeMismatch` or `Target.Timeout`.
Enable **ALB access logs** to S3 and query with Athena: fields `elb_status_code`, `target_status_code`, `target_processing_time`, `error_reason`. If `target_status_code` is `-`, the target never responded.
Then correlate with app logs, pod restarts (`kubectl get pods`, `kubectl describe`), and recent deployments.

**Likely follow-ups:**
- *What is deregistration delay?* The time the ALB waits for in-flight requests to finish before removing a target (default 300s); tune it with graceful shutdown in the app.
- *Health check passing but users get errors?* The health endpoint is too shallow; add a meaningful readiness check, but do not make it depend on every downstream or one dependency failure takes down all targets.

---

### Q104. The application suddenly became slow in production — walk me through your investigation.

**Short answer (say this first, ~20–30 sec):** First I confirm the impact — which endpoints, which users, how much latency vs the SLO — and what changed recently, because most incidents come from a change. Then I go layer by layer: load balancer, application, compute, database, dependencies, network. I mitigate first, for example rollback or scale out, and do the deep root cause after users are safe.

**Detailed explanation (how to explain it to the interviewer):**
1. **Scope and impact.** Check p50/p95/p99 latency and error rate — `TargetResponseTime` on the ALB. Is it all endpoints or one? One AZ or all? All customers or one tenant? This drives the severity.
2. **What changed?** Deployments (Jenkins/Argo history, `helm history`), config changes, feature flags, infra changes in CloudTrail, traffic spike, a batch job, or an AWS event in **AWS Health Dashboard**.
3. **Layer by layer (USE/RED method):**
   - **Edge/ALB:** `RequestCount`, `TargetResponseTime`, `HealthyHostCount`, surge queue.
   - **Application:** APM traces (X-Ray/OpenTelemetry) show which span is slow. Check thread pools, GC pauses, connection pool waits.
   - **Compute:** CPU, memory, **CPU credit balance** on T-type instances (`CPUCreditBalance` at 0 = throttled), in Kubernetes CPU throttling (`container_cpu_cfs_throttled_seconds_total`), pod restarts, HPA at max replicas.
   - **Database:** RDS `CPUUtilization`, `DatabaseConnections`, `ReadLatency`/`WriteLatency`, `DiskQueueDepth`, **burst balance** on gp2, and **Performance Insights** for top SQL and wait events. Missing index or new query plan is common.
   - **Dependencies:** third-party APIs, DNS, cache hit ratio drop on ElastiCache (`CacheMisses`, `Evictions`).
   - **Network:** NAT `ErrorPortAllocation`, cross-AZ or on-prem link saturation via Direct Connect metrics.
4. **Mitigate:** roll back the last change, scale out, fail over, rate-limit, or disable the heavy feature flag. Communicate status to stakeholders.
5. **Root cause and fix:** reproduce, fix the query or code, add the missing index, right-size.
6. **Prevention:** blameless postmortem, alert on SLO burn rate, load tests in the pipeline, canary deployments.

**Likely follow-ups:**
- *Latency high only in one AZ?* Check that AZ's targets and dependencies; you can use ALB zonal shift / ARC to move traffic away while you investigate.
- *How do you avoid guessing?* Start from the user-facing metric and follow traces downward instead of checking random servers.

---

### Q105. An application gets Access Denied reading from S3 — how do you debug (IAM, bucket policy, KMS, endpoint policy, SCP)?

**Short answer (say this first, ~20–30 sec):** S3 access is allowed only if every policy layer allows it and no layer has an explicit deny. So I first confirm which principal the app is really using, then check the identity policy, the bucket policy, the KMS key policy if the object is SSE-KMS encrypted, the VPC endpoint policy, and finally SCPs or permission boundaries. CloudTrail shows the exact denied call.

**Detailed explanation (how to explain it to the interviewer):**
1. **Who am I really?** `aws sts get-caller-identity` from inside the pod or instance. In EKS, a wrong IRSA/Pod Identity setup means the pod falls back to the node role — very common.
2. **Read the error.** New AWS error messages often say which policy type denied, for example "...because no identity-based policy allows..." or "...with an explicit deny in a service control policy".
3. **Identity policy:** has `s3:GetObject` on `arn:aws:s3:::bucket/*` (object ARN) and `s3:ListBucket` on `arn:aws:s3:::bucket` (bucket ARN). Mixing these two ARNs is a classic mistake. Without `ListBucket`, a missing key returns 403, not 404.
4. **Bucket policy:** look for explicit `Deny` — conditions like `aws:SourceVpce`, `aws:SecureTransport`, `aws:PrincipalOrgID`. For cross-account, **both** the bucket policy and the caller's IAM policy must allow.
5. **KMS:** if the object uses SSE-KMS, the principal needs `kms:Decrypt` in its IAM policy **and** the key policy must allow it. Cross-account with the AWS-managed `aws/s3` key will not work — you need a customer managed key.
6. **Object ownership:** if ACLs are enabled and another account uploaded the object, the bucket owner may not own it. Setting **Object Ownership = Bucket owner enforced** fixes this.
7. **VPC endpoint policy:** a gateway endpoint with a restricted policy can block buckets not listed.
8. **SCPs, RCPs and permission boundaries:** org-level denies (region restriction, deny outside org). Session policies for assumed roles too.
9. **Block Public Access** only matters for public access, not normal IAM access.

Tools: **IAM Policy Simulator**, **IAM Access Analyzer**, and CloudTrail (S3 data events must be enabled to see `GetObject` calls).

**Likely follow-ups:**
- *Explicit deny vs implicit deny?* Everything is implicitly denied by default; an allow overrides that, but an explicit deny anywhere always wins.
- *How do you allow only access through a VPC endpoint?* Bucket policy with `Deny` when `aws:SourceVpce` is not your endpoint ID — but be careful not to lock out admins.

---

### Q106. EC2 system vs instance status check failed — what do you do?

**Short answer (say this first, ~20–30 sec):** A system status check failure is an AWS-side problem with the underlying host — hardware, power, network. The fix is to stop and start the instance so it moves to a new host, or let auto recovery do it. An instance status check failure is inside my OS — kernel panic, full disk, bad network config, out of memory — so I need to troubleshoot and fix the OS. There is also an attached EBS status check for storage.

**Detailed explanation (how to explain it to the interviewer):**
`aws ec2 describe-instance-status --instance-ids i-xxx --include-all-instances`
CloudWatch metrics: `StatusCheckFailed_System`, `StatusCheckFailed_Instance`, `StatusCheckFailed_AttachedEBS`.

**System status check failed (AWS problem):**
- **Stop and start** (not reboot) — the instance moves to healthy hardware. Note: instance store data is lost, and the public IP changes unless you use an Elastic IP.
- Many current instance types support **simplified automatic recovery** by default; you can also create a CloudWatch alarm with the `recover` action. Recovery keeps instance ID, private IP, EIP and metadata.
- Check **AWS Health Dashboard** for scheduled retirement events.

**Instance status check failed (my problem):**
- **Get System Log** and **Instance Screenshot** to see boot errors.
- Common causes: wrong `/etc/fstab` entry (boot stops waiting for a volume — use `nofail`), disk full, kernel or driver issue after an update, memory exhaustion, wrong network config.
- Try reboot. If it is still broken, use **EC2 Serial Console**, or detach the root volume, attach to a rescue instance, fix, reattach. **EC2Rescue** / the SSM Automation runbook `AWSSupport-ExecuteEC2Rescue` automates this.

**Prevention — the real answer:**
- Don't treat instances as pets. Put them in an **Auto Scaling group** with ELB health checks, so a failed instance is replaced automatically.
- Use immutable AMIs (Packer/Image Builder) and keep data on EBS/EFS/RDS, not on the instance.
- Alarm on `StatusCheckFailed` and route it to on-call.

**Likely follow-ups:**
- *Reboot vs stop/start?* Reboot stays on the same host, so it does not fix a host problem; stop/start moves it to new hardware.
- *Will an ASG replace an instance with a failed status check?* Yes, EC2 health checks are on by default; adding ELB health checks also catches app-level failures.

---

### Q107. RDS has high CPU or runs out of connections — how do you handle it?

**Short answer (say this first, ~20–30 sec):** I first stabilise — find and kill the runaway query, or scale up / add a read replica if it is real load. Then I find the root cause with Performance Insights: which SQL and which wait events. High CPU is usually bad queries or missing indexes; connection exhaustion is usually the application not pooling connections, which RDS Proxy or proper pool sizing fixes.

**Detailed explanation (how to explain it to the interviewer):**
**Investigate:**
- CloudWatch: `CPUUtilization`, `DatabaseConnections`, `FreeableMemory`, `ReadIOPS`/`WriteIOPS`, `DiskQueueDepth`, `ReadLatency`, `BurstBalance`/`CPUCreditBalance` on burstable classes.
- **Performance Insights:** DB load by top SQL, wait events, hosts and users. It tells me if load is CPU, IO, or lock waits.
- **Enhanced Monitoring** for OS-level process view.
- On the DB: `SHOW FULL PROCESSLIST` (MySQL) or `pg_stat_activity` (PostgreSQL) to see long-running or idle-in-transaction sessions.
- What changed? New release with a new query, a missing index, stale statistics, a batch job, or a traffic spike.

**High CPU — mitigate then fix:**
- Kill the runaway query, pause the batch job, or roll back the release.
- Short term: scale the instance class up (Multi-AZ makes this a short failover), move read traffic to **read replicas**.
- Long term: add indexes, fix N+1 queries, use `EXPLAIN`, `ANALYZE` for stats, cache hot reads in ElastiCache, schedule batch jobs off-peak.

**Out of connections:**
- `max_connections` depends on instance memory. Raising it via the parameter group is a temporary fix.
- Root cause is usually each pod/Lambda opening its own connections. 50 pods × pool size 20 = 1,000 connections.
- Fix with **RDS Proxy** (connection pooling and faster failover, great for Lambda and spiky workloads), right-sized app pools (HikariCP etc.), and closing idle connections.
- Watch for connection leaks after a deployment.

**Prevention:** alarms on CPU > [80%] for 10 minutes and connections > [80%] of max, slow query log to CloudWatch Logs, load tests before release, and query review in the pipeline.

**Likely follow-ups:**
- *Read replica vs Multi-AZ?* Multi-AZ is for availability (standby, synchronous); read replicas are for read scaling (asynchronous). Multi-AZ DB cluster gives both readable standbys.
- *Does scaling up cause downtime?* With Multi-AZ, the change is applied to the standby first, then a failover — usually around a minute or two of interruption.

---

### Q108. The AWS bill jumped 40% this month — how do you investigate?

**Short answer (say this first, ~20–30 sec):** I open Cost Explorer and break the increase down by service, then by account, region, usage type and tags, comparing with last month. That quickly shows whether it is compute, data transfer, NAT, storage or something new. Then I find the owner, fix the waste, and add guardrails like budgets and Cost Anomaly Detection so we catch it in days, not at month end.

**Detailed explanation (how to explain it to the interviewer):**
1. **Break it down.** Cost Explorer, daily granularity, group by **Service**, then **Linked account**, **Region**, **Usage type**, and **Tag** (team, env). Look at the day it started — that points to a change.
2. **Usual suspects:**
   - **Data transfer and NAT Gateway** — `NatGateway-Bytes`, cross-AZ traffic, internet egress. A new service pulling images or S3 data through NAT is common. Fix with VPC gateway endpoints for S3/DynamoDB and interface endpoints for ECR.
   - **Compute** — ASG/Karpenter scaled out and never scaled in, bigger instance types, a forgotten load test environment, GPU instances.
   - **Savings Plans / RIs expired** — same usage, but now on-demand price. Check Savings Plans utilisation and coverage.
   - **Storage** — EBS snapshots piling up, unattached volumes, S3 without lifecycle, old ECR images.
   - **CloudWatch** — Logs ingestion from debug logging, high-cardinality custom metrics.
   - **New region or account** — maybe something unexpected, even a compromise (crypto mining). Check CloudTrail if usage looks strange.
3. **Detail.** **CUR 2.0 / Data Exports** with Athena for resource-level analysis:
   group by `line_item_product_code`, `line_item_usage_type`, `line_item_resource_id`.
4. **Fix with owners.** Tags tell me which team; agree on actions — scale in, rightsize (Compute Optimizer), delete unused, add endpoints.
5. **Prevent.** **AWS Budgets** with alerts per account/team, **Cost Anomaly Detection** monitors, tag enforcement, a weekly cost review, and cost checks in Terraform PRs (for example Infracost).

**Likely follow-ups:**
- *How do you show cost per team?* Activate cost allocation tags, enforce them, and use Cost Categories for shared costs.
- *How fast can you detect it next time?* Cost Anomaly Detection alerts daily, and budgets can alert on forecasted spend, not only actual.

---

### Q109. Disaster recovery strategies (backup/restore, pilot light, warm standby, multi-site) and RTO/RPO — what happens if a whole region fails?

**Short answer (say this first, ~20–30 sec):** RTO is how long we can be down, RPO is how much data we can lose. AWS describes four DR strategies, from cheap and slow to expensive and fast: backup and restore, pilot light, warm standby, and multi-site active/active. The business sets RTO/RPO per application, and that decides the strategy. If a region fails, we fail over to the DR region using replicated data, pre-built infrastructure from Terraform, and a DNS switch.

**Detailed explanation (how to explain it to the interviewer):**
| Strategy | What runs in DR region | RTO / RPO (rough) | Cost |
|---|---|---|---|
| Backup & restore | Only backups (AWS Backup cross-region copy, S3 CRR) | Hours / hours | Lowest |
| Pilot light | Data replicated live (Aurora Global DB, RDS cross-region replica); app servers off or zero | Tens of minutes / minutes or less | Low |
| Warm standby | Full stack running at small scale | Minutes / seconds | Medium |
| Multi-site active/active | Full capacity serving traffic in both regions | Near zero / near zero | Highest |

**What happens when a region fails (warm standby example):**
1. **Detect and decide.** Alarms plus AWS Health. Failover is usually a **human decision** — automatic region failover can cause more damage on a false alarm.
2. **Promote data.** Aurora Global Database managed failover/switchover, or promote the RDS read replica. DynamoDB global tables are already active.
3. **Scale compute.** Increase ASG / EKS node groups in DR. Images must already be in the DR region (ECR replication), and secrets and config replicated.
4. **Switch traffic.** Route 53 failover records with health checks, or **Route 53 Application Recovery Controller** routing controls — data-plane based, so it works even if a control plane in the failed region is down.
5. **Verify and communicate.** Smoke tests, then plan failback once the region is healthy.

**Key design points:**
- Infrastructure as code so DR is reproducible; avoid manual drift.
- Avoid dependencies on the failed region (for example a config bucket only in us-east-1).
- Design for **static stability** — DR should not need control plane calls during the event.
- **Test it.** A DR plan never tested is just a document. Game days, and AWS Fault Injection Service for experiments. **AWS Elastic Disaster Recovery** is an option for rehosted servers.

**Likely follow-ups:**
- *Multi-AZ vs multi-region?* Multi-AZ protects against a data-centre failure and is the default for HA; multi-region protects against a regional failure and is a DR or latency decision because of cost and complexity.
- *Biggest DR risk?* Untested runbooks and hidden single-region dependencies like IAM Identity Center, a central CI server, or DNS hosted somewhere else.

---

### Q110. Design a highly available, scalable web application on AWS for 1 million users.

**Short answer (say this first, ~20–30 sec):** I would start by clarifying requirements — concurrent users, read/write ratio, latency, RTO/RPO, compliance. Then a standard layered design: Route 53 and CloudFront with WAF at the edge, an ALB across three AZs, stateless app tier on EKS or ECS with autoscaling, Aurora with read replicas, ElastiCache for caching, S3 for static content, and SQS for async work. Everything in Terraform, with monitoring and CI/CD from day one.

**Detailed explanation (how to explain it to the interviewer):**
**1. Clarify:** 1 million registered users is very different from 1 million concurrent. Ask peak RPS, global or one region, data size, availability target (for example 99.95%).

**2. Edge:**
- **Route 53** for DNS with health checks.
- **CloudFront** caches static assets and even some API responses — this removes most of the load. **AWS WAF** for OWASP rules and rate limiting, **Shield** for DDoS.

**3. Load balancing and app tier:**
- **ALB** across 3 AZs, TLS with ACM certificates.
- **Stateless** app on EKS (HPA + Karpenter) or ECS Fargate. Sessions in ElastiCache/DynamoDB, not in memory.
- Private subnets for compute, NAT per AZ, VPC endpoints.

**4. Data tier:**
- **Aurora** Multi-AZ with read replicas (or Aurora Serverless v2 for variable load). Reads go to the reader endpoint.
- **ElastiCache (Redis/Valkey)** for hot data — cache-aside pattern.
- **DynamoDB** for high-scale key-value data like sessions or carts.
- **S3** for user uploads, with presigned URLs so uploads skip the app servers.

**5. Decoupling:** **SQS/SNS/EventBridge** for emails, reports, payments — spikes are absorbed by queues, and workers scale on queue depth.

**6. Operations:**
- IaC with Terraform, CI/CD with canary or blue/green deployments.
- Observability: CloudWatch, Prometheus/Grafana, X-Ray traces, SLO-based alerts.
- Security: least-privilege IAM, KMS, Secrets Manager, GuardDuty.
- Load test before launch to find the real bottleneck — usually the database.

**7. Growth path:** multi-region active/passive for DR, then active/active with DynamoDB global tables or Aurora Global Database if latency or availability needs it.

**Likely follow-ups:**
- *Where is the bottleneck usually?* The database — so cache, read replicas, queues and good indexes matter more than adding app servers.
- *Why stateless?* So any instance can serve any request and autoscaling or instance loss does not log users out.

---

### Q111. How do you secure a new AWS account / build a security baseline?

**Short answer (say this first, ~20–30 sec):** Lock down the root user with MFA and no access keys, use IAM Identity Center for human access, and least-privilege roles for workloads. Then turn on detection everywhere — organization CloudTrail, AWS Config, GuardDuty, Security Hub, IAM Access Analyzer — sending logs to a separate log archive account. Add preventive guardrails with SCPs, block S3 public access, default EBS encryption, and deploy all of this as code so every new account gets the same baseline.

**Detailed explanation (how to explain it to the interviewer):**
**Identity:**
- Root: MFA (hardware or passkey), no access keys, correct contact info. In an Organization you can use **centralized root access management** to remove root credentials from member accounts.
- Humans: **IAM Identity Center** with corporate SSO, permission sets, MFA. No IAM users with long-lived keys.
- Workloads: IAM roles, instance profiles, IRSA/EKS Pod Identity, OIDC for CI (no static keys in Jenkins if possible).
- Password policy and access key rotation where keys cannot be avoided.

**Logging and detection:**
- **Organization CloudTrail** (all regions) to a locked log-archive bucket with Object Lock, KMS, and log file validation.
- **AWS Config** with conformance packs (CIS, PCI for banking).
- **GuardDuty** (including S3, EKS, runtime protection), **Security Hub** for one dashboard, **Inspector** for EC2/ECR/Lambda vulnerabilities, **Macie** for sensitive data in S3.
- **IAM Access Analyzer** for external and unused access.
- Delegated admin to a security account.

**Preventive guardrails:**
- **SCPs**: deny leaving the org, deny disabling CloudTrail/GuardDuty/Config, restrict regions, deny root usage.
- **S3 Block Public Access** at account level, **EBS default encryption**, IMDSv2 required by default.
- Remove default VPCs; standard VPC from a module.

**Network:** private subnets, VPC endpoints, flow logs, Network Firewall if needed.

**Response:** alerts from GuardDuty/Security Hub into EventBridge → SNS/Slack/PagerDuty, with runbooks.

**Automation:** Control Tower + Account Factory (or AFT) or CloudFormation StackSets / Terraform so the baseline is the same everywhere.

**Likely follow-ups:**
- *SCP vs IAM policy?* An SCP grants nothing; it sets the maximum permissions for accounts in the org. IAM policies grant permissions inside that boundary.
- *How do you enforce IMDSv2?* Account-level default for new instances, an SCP/IAM condition `ec2:MetadataHttpTokens = required`, and a Config rule to detect old ones.

---

### Q112. Encryption at rest and in transit on AWS — how do you implement it end to end?

**Short answer (say this first, ~20–30 sec):** At rest, I use KMS everywhere — S3, EBS, RDS, EFS, DynamoDB, secrets — preferably with customer managed keys for sensitive data so we control the key policy, rotation and audit. In transit, TLS on every hop: ACM certificates on CloudFront and ALB, TLS from ALB to targets where required, TLS to databases, and policies that deny non-TLS access. Then I enforce it with SCPs and Config rules so it cannot drift.

**Detailed explanation (how to explain it to the interviewer):**
**At rest:**
- **KMS** uses envelope encryption: a data key encrypts the data, the KMS key encrypts the data key. Keys never leave KMS unencrypted.
- **Key types:** AWS owned, AWS managed (`aws/s3`), and **customer managed keys (CMK)** — CMKs give you key policy control, cross-account use, and automatic rotation (yearly by default, configurable).
- **S3:** SSE-S3 is default for all new objects; use **SSE-KMS with S3 Bucket Keys** for sensitive data (Bucket Keys reduce KMS request cost).
- **EBS:** enable default encryption per region. RDS/Aurora: enable at creation — you cannot simply turn it on later; you snapshot, copy encrypted, and restore.
- **Secrets Manager / Parameter Store SecureString** for credentials, also KMS-backed. EKS: envelope encryption of Kubernetes secrets with KMS (on by default for newer clusters).
- Backups and snapshots inherit encryption; cross-region copies need a key in the target region (or multi-Region keys).

**In transit:**
- **ACM** for public certificates with auto-renewal; **AWS Private CA** for internal mTLS.
- CloudFront and ALB with a modern TLS security policy (TLS 1.2+, TLS 1.3 policies available).
- ALB → targets over HTTPS where compliance needs end-to-end encryption, or a service mesh with mTLS inside the cluster.
- RDS: `rds.force_ssl=1` (PostgreSQL) or `require_secure_transport` (MySQL).
- S3 bucket policy: deny if `aws:SecureTransport` is false.
- Hybrid: Site-to-Site VPN is IPsec; Direct Connect is not encrypted by default — use MACsec or VPN over DX.

**Enforcement and audit:**
- SCPs/IAM conditions to deny unencrypted resource creation, Config rules (`encrypted-volumes`, `s3-bucket-ssl-requests-only`, `rds-storage-encrypted`).
- CloudTrail logs every KMS `Decrypt` call — useful for audits.
- Separate key admins from key users in key policies.

**Likely follow-ups:**
- *What happens if you delete a KMS key?* The data becomes unreadable forever; that is why deletion has a 7–30 day waiting period — disable it first and watch CloudTrail for usage.
- *How to encrypt an existing unencrypted RDS?* Snapshot, copy the snapshot with encryption, restore from it, then cut over — or use DMS for lower downtime.

---

### Q113. An access key is leaked/compromised — what is your incident response?

**Short answer (say this first, ~20–30 sec):** Contain first: deactivate the key immediately, and if the key's identity could have created other access, revoke active sessions and look for new users, keys or roles. Then investigate in CloudTrail what the key did, clean up anything the attacker created, rotate secrets, and fix how the key leaked. Long term, remove long-lived keys and use roles and short-lived credentials.

**Detailed explanation (how to explain it to the interviewer):**
**1. Contain (minutes):**
- `aws iam update-access-key --user-name <user> --access-key-id AKIA... --status Inactive` — deactivate rather than delete first, so you keep the evidence and can quickly re-enable if you broke production.
- Attach an explicit **deny-all** policy to the user if needed. For a compromised role, use **Revoke active sessions** (it adds a deny for tokens issued before now).
- Check if AWS already applied the `AWSCompromisedKeyQuarantine` policy — AWS scans public GitHub and notifies via Health/Support.
- Declare an incident, involve security team, open a case with AWS Support if needed.

**2. Investigate scope:**
- CloudTrail Lake / Athena: filter on `userIdentity.accessKeyId`. Look at source IPs, regions, time range.
- Look for persistence: `CreateUser`, `CreateAccessKey`, `CreateRole`, `AttachUserPolicy`, `UpdateAssumeRolePolicy`, new Lambda functions, new key pairs.
- Look for cost/abuse: `RunInstances` in unusual regions (crypto mining), and data access: S3 `GetObject` (needs data events), `GetSecretValue`.
- **GuardDuty** findings like `UnauthorizedAccess:IAMUser/InstanceCredentialExfiltration` or anomalous behaviour help.

**3. Eradicate and recover:**
- Delete attacker-created users, keys, roles, instances, Lambdas in **all regions**.
- Rotate any secret the key could read (DB passwords, API keys in Secrets Manager).
- Issue a new key to the real owner only if still needed, then delete the old key.
- Check billing for charges; AWS may help if reported.

**4. Root cause and prevention:**
- How did it leak? Git commit, Jenkins log, Docker image layer, laptop.
- Remove the secret from Git history and rotate anyway — assume it is copied.
- Prevent: secret scanning in CI (gitleaks/trufflehog, GitHub push protection), no long-lived keys — use IAM Identity Center, OIDC federation for CI, IRSA/Pod Identity, Vault dynamic credentials.
- SCP region restrictions limit the blast radius; alerts on root use and new IAM users.
- Blameless postmortem.

**Likely follow-ups:**
- *Why deactivate instead of delete?* Deactivate is reversible and keeps the key ID for investigation; delete once you are sure.
- *Does deactivating the key stop existing sessions?* Not STS sessions created with `GetSessionToken`/`AssumeRole` earlier — you also need to deny old sessions with an `aws:TokenIssueTime` condition.

---

### Q114. Walk me through your on-prem to AWS migration project — give a strong 2-minute version with your ownership.

**Short answer (say this first, ~20–30 sec):** (Example answer; replace with your own project.) "I worked on migrating [banking] applications from on-prem data centres to AWS. We moved in waves — most apps were replatformed into containers on EKS or OpenShift, some rehosted to EC2, and databases moved to RDS, with hybrid connectivity during the transition. Architects led the design; as a DevOps engineer I owned the Terraform modules, the Jenkins pipelines, containerisation fixes, monitoring and parts of the cutover runbooks.

**Detailed explanation (how to explain it to the interviewer):**
Use this 2-minute structure — **context, approach, my ownership, challenges, outcome**:

**Context (15 sec):** "The client was a bank with applications in on-prem data centres. The goal was to reduce data-centre dependency, improve scalability and availability, and standardise deployments. We migrated [~N applications] in waves over [N months]."

**Approach (30 sec):** "We did discovery and grouped apps into waves by dependency and risk — low-risk apps first to build the pattern. For each app we chose a strategy: mostly replatform to containers on EKS/OpenShift, rehost to EC2 for apps that could not be containerised quickly, and RDS for databases. Hybrid connectivity between on-prem and AWS kept dependent systems working during the transition."

**My ownership (45 sec):** "I was a DevOps engineer on the team. I:
- built and maintained **reusable Terraform modules** — VPC pieces, EKS/EC2, RDS, security groups — and supported **CloudFormation** where the account baseline used it (adjust to what you actually did);
- created **Jenkins CI/CD pipelines** to build Docker images, scan and push them, and deploy to the clusters;
- **fixed containerisation problems** — externalising config, logging to stdout, health checks, file system assumptions;
- set up **monitoring and alerting** for the migrated apps;
- wrote and executed **cutover steps** and supported **hypercare** after go-live."

**Challenges (20 sec):** "Legacy apps had hard-coded IPs and local file storage, and banking compliance meant encryption, audit logging and approvals for every change. We handled these with config externalisation, shared storage or S3, and pipelines that produced the evidence auditors needed."

**Outcome (10 sec):** "Apps ran multi-AZ with standard pipelines, and deployments became repeatable instead of manual. [Add a real metric if you have one — e.g., deployment time or number of apps.]"

**Likely follow-ups:**
- *What would you do differently?* Invest earlier in automated testing and observability before the first wave, so issues found in hypercare are caught in pre-prod.

---

### Q115. The 7 Rs of migration — how did you decide the strategy per application?

**Short answer (say this first, ~20–30 sec):** The 7 Rs are Retire, Retain, Rehost, Relocate, Repurchase, Replatform and Refactor. The choice per app depends on business value, technical fit, time and risk, licences, and the team's skills. In our banking migration, most apps were replatformed to containers, some were rehosted to EC2 when containerising was too risky for the timeline, and databases were replatformed to RDS.

**Detailed explanation (how to explain it to the interviewer):**
**The 7 Rs, simply:**
- **Retire** — switch off apps nobody uses.
- **Retain** — keep on-prem for now (compliance, dependency, recently upgraded hardware).
- **Rehost** (lift and shift) — move VMs to EC2 as they are, e.g., with AWS Application Migration Service (MGN). Fast, little benefit.
- **Relocate** — move a whole platform at hypervisor level, e.g., VMware workloads to Amazon Elastic VMware Service (EVS) or VMware Cloud on AWS.
- **Repurchase** — move to SaaS (for example CRM to a SaaS product).
- **Replatform** (lift, tinker and shift) — small changes for cloud benefit: containerise the app, move DB to RDS.
- **Refactor/re-architect** — redesign as cloud-native (microservices, serverless). Most benefit, most effort.

**How we decided (decision factors):**
1. **Discovery:** inventory of apps, servers, dependencies, OS/runtime versions, data size, licences. Tools like AWS Migration Hub / Application Discovery Service, plus interviews with app owners.
2. **Business criticality and timeline:** a data-centre exit date pushes toward rehost; strategic apps get replatform/refactor.
3. **Technical fit for containers:** stateless or easy to make stateless, supported runtime (Java/.NET Core), no hard OS dependency → replatform to EKS/OpenShift. Old Windows or vendor apps with licences → rehost.
4. **Risk:** core banking systems often moved with the least change first, then optimised later ("move then improve").
5. **Cost and licences:** BYOL constraints, commercial DB licences → RDS or keep.
6. **Dependencies:** apps that talk heavily to each other moved in the same wave to avoid latency over the hybrid link.

We recorded this in a simple scoring sheet per app, reviewed with architects and app owners.

**Likely follow-ups:**
- *Why not refactor everything?* Time and risk — refactoring a core banking app takes long, so you move first with less change and modernise later with real cloud data.
- *Rehost vs replatform trade-off?* Rehost is fast and low risk but keeps old operational problems; replatform needs some change but gives autoscaling, standard pipelines and managed services.

---

### Q116. How do you migrate databases with minimal downtime (DMS full load + CDC, SCT, native tools) and validate data?

**Short answer (say this first, ~20–30 sec):** For minimal downtime, I do a full load first and then keep the target in sync with change data capture until cutover, so downtime is only the final switch. AWS DMS does full load plus CDC; for a different engine, the Schema Conversion Tool or DMS Schema Conversion converts the schema first. For same-engine moves, native tools like replication, Data Pump or pg_dump with logical replication are often faster and more reliable. Validation is DMS data validation plus row counts, checksums and app tests.

**Detailed explanation (how to explain it to the interviewer):**
**1. Choose the method:**
- **Homogeneous** (Oracle → RDS Oracle, PostgreSQL → RDS PostgreSQL): native tools — Oracle Data Pump + GoldenGate/DMS CDC, MySQL binlog replication, PostgreSQL logical replication. Keeps types and objects exact.
- **Heterogeneous** (Oracle → Aurora PostgreSQL): **SCT / DMS Schema Conversion** converts schema and reports what needs manual rewrite (stored procedures, packages). Then DMS for data.
- **Large data / slow network:** initial load via backup restore or Snowball, then CDC.

**2. DMS flow:**
- Prerequisites on source: supplemental logging (Oracle), binlog `ROW` format (MySQL), logical replication (PostgreSQL), enough log retention.
- Create schema on target first, often **without secondary indexes, triggers and FKs** to speed full load; add them before cutover.
- Replication instance (or DMS Serverless) in the VPC with network path to on-prem over DX/VPN.
- Task type **full load + CDC**; watch `CDCLatencySource` and `CDCLatencyTarget`.
- LOB settings matter — limited LOB mode is faster but can truncate; check max LOB size.

**3. Validate:**
- **DMS data validation** compares rows between source and target and reports mismatches.
- Row counts per table, checksums/hash of key columns, sample business queries, and app-team testing on the target.
- Check sequences/identity values, character sets, time zones, and job schedules.

**4. Cutover:**
- Stop writes on source (app maintenance mode), wait for CDC latency to reach zero, final validation, reset sequences, switch connection strings (preferably via DNS/Secrets), start app on target.
- **Rollback:** keep the source untouched, or set up reverse replication from target to source so you can switch back without data loss.

**Likely follow-ups:**
- *Biggest DMS pitfalls?* Missing primary keys (CDC and validation suffer), LOB truncation, and unsupported objects like stored procedures, which DMS does not migrate.
- *How do you minimise the cutover window?* Rehearse the cutover in a lower environment, keep CDC latency near zero, and automate the final steps in a runbook.

---

### Q117. Explain a cutover plan and a rollback plan for a banking application migration.

**Short answer (say this first, ~20–30 sec):** A cutover plan is a timed, step-by-step runbook with owners, go/no-go checkpoints and validation for moving production traffic to AWS, usually in an approved low-traffic window. The rollback plan is prepared before we start: clear rollback triggers, a decision deadline, and the steps to send traffic back to on-prem — which works only if the on-prem system and its data are kept ready. We rehearse both in a lower environment first.

**Detailed explanation (how to explain it to the interviewer):**
**Before cutover (T-minus weeks/days):**
- Change approval (CAB), business sign-off, communication to customers and support teams.
- **Rehearsal** in pre-prod with timings — the real cutover follows the same runbook.
- Data in sync (DMS CDC or native replication), latency near zero.
- **DNS TTL lowered** days before (for example from 3600s to 60s) so the switch is fast.
- Target environment tested: functional, performance, security scans, DR check, monitoring dashboards ready.
- Go/no-go criteria written down: all tests green, sync latency OK, key people available.

**Cutover runbook (example, time-boxed):**
1. T-0: **Go/no-go call** with all owners.
2. Put the app in maintenance mode / stop writes on-prem; stop batch jobs and integrations.
3. Wait for replication to reach zero lag; take a final backup/snapshot of source.
4. Final data validation (row counts, checksums, key business balances).
5. Switch config: connection strings, Route 53 records / load balancer, firewall rules, integrations with partner systems.
6. Start the app on AWS, run **smoke tests** and business verification (test transactions by business users).
7. **Go-live decision**, open traffic gradually if possible (weighted routing), monitor closely.
8. **Hypercare** — extra monitoring and on-call support for [1–2 weeks].

**Rollback plan:**
- **Triggers:** for example, failed critical test, data mismatch, error rate above [X%], or not complete by [time]. A **point of no return** is defined — after real customer writes happen on AWS, rollback needs reverse sync.
- Keep the on-prem environment **intact and read-only** — do not decommission until after hypercare.
- **Reverse replication** (AWS → on-prem) if writes on AWS must be preserved during rollback.
- Steps: stop traffic to AWS, sync data back or accept defined loss, switch DNS/config back, smoke test on-prem, communicate.
- Rollback is rehearsed too, not just written.

**Likely follow-ups:**
- *What is the most common cutover failure?* A forgotten dependency — a batch job, firewall rule, or partner integration with a hard-coded IP — which is why dependency mapping and rehearsals matter.
- *When do you decommission on-prem?* Only after hypercare ends and the business signs off, plus data retention and backups are handled.

---

### Q118. Hybrid connectivity and DNS during migration (Direct Connect + VPN backup, Transit Gateway, Route 53 Resolver, non-overlapping CIDRs).

**Short answer (say this first, ~20–30 sec):** During a migration, apps in AWS still talk to on-prem systems, so we need reliable private connectivity and DNS that works both ways. The standard pattern is Direct Connect as the primary link with Site-to-Site VPN as backup, a Transit Gateway as the hub connecting many VPCs and on-prem, Route 53 Resolver endpoints for hybrid DNS, and a CIDR plan with no overlap between on-prem and AWS.

**Detailed explanation (how to explain it to the interviewer):**
**Connectivity:**
- **Direct Connect (DX):** dedicated private link — consistent latency and bandwidth, lower data transfer cost. For resilience, use two connections at two DX locations (AWS resiliency toolkit recommendations).
- **Site-to-Site VPN:** IPsec over the internet, quick to set up — used as **backup** to DX or as a temporary link until DX is ready. BGP prefers DX; if DX fails, traffic moves to VPN.
- DX is not encrypted by default — use MACsec or VPN over DX if policy requires it.
- **Transit Gateway (TGW):** hub-and-spoke router. Attach all VPCs, the DX gateway and the VPN once, instead of a mesh of VPC peerings. **TGW route tables** separate prod, non-prod and shared services. Share it across accounts with **RAM**.

**CIDR planning:**
- On-prem and all VPCs must **not overlap**, otherwise routing breaks. Plan big blocks per environment/region early; use **VPC IPAM** to allocate and track.
- For EKS, pods also take VPC IPs — plan large subnets or use secondary CIDRs (for example from 100.64.0.0/10) for pods.

**DNS (the part people forget):**
- **Route 53 Resolver inbound endpoint:** on-prem DNS forwards AWS zones (private hosted zones) to these IPs.
- **Outbound endpoint + forwarding rules:** AWS resources resolve on-prem domains (for example `corp.bank.local`) by forwarding to on-prem DNS.
- Share Resolver rules across accounts with RAM; associate private hosted zones with all VPCs that need them.
- During cutover, change a DNS record (with low TTL) instead of changing app configs.

**Security:** on-prem firewalls + SGs/NACLs, optionally AWS Network Firewall in an inspection VPC through TGW.

**Troubleshooting:** BGP status and route propagation in TGW route tables, VPC route tables pointing to TGW, Reachability Analyzer, flow logs, and `dig` against resolver endpoints.

**Likely follow-ups:**
- *TGW vs VPC peering?* Peering is simple and cheap for a few VPCs but not transitive; TGW scales to many VPCs and on-prem with central routing, at a per-attachment and per-GB cost.
- *What if CIDRs already overlap?* Use NAT (private NAT gateway) or PrivateLink to expose only specific services, or re-IP one side — no clean option, so plan early.

---

### Q119. Landing zone / multi-account structure (Organizations, Control Tower, SCPs, log archive, shared services).

**Short answer (say this first, ~20–30 sec):** A landing zone is a pre-built, secure multi-account foundation. With AWS Organizations we group accounts into OUs — Security, Infrastructure, Workloads split by prod and non-prod, Sandbox — and apply SCPs as guardrails. Control Tower automates this: it creates the log archive and audit accounts, central CloudTrail and Config, and Account Factory for new accounts. Shared services like networking, CI/CD and DNS live in their own accounts.

**Detailed explanation (how to explain it to the interviewer):**
**Why multiple accounts?** The account is the strongest isolation boundary in AWS — for blast radius, security, quotas and billing. Prod and non-prod in separate accounts means a mistake in dev cannot touch prod.

**Typical OU structure:**
- **Management account** — only Organizations, billing, SSO. No workloads.
- **Security OU:** **Log Archive** (immutable CloudTrail, Config, flow logs; S3 with Object Lock) and **Audit/Security Tooling** (delegated admin for GuardDuty, Security Hub, Config aggregator).
- **Infrastructure OU:** **Network** account (Transit Gateway, DX, egress/inspection VPC, Route 53 Resolver), **Shared Services** (CI/CD, artifact registry, AD, monitoring).
- **Workloads OU:** Prod and Non-Prod sub-OUs, often one account per app/team per environment.
- **Sandbox OU** for experiments with budget limits; **Suspended OU** for closing accounts.

**Guardrails:**
- **Preventive:** SCPs — deny leaving the org, deny disabling logging/security services, region restriction, deny root actions, protect Control Tower roles. **RCPs** (resource control policies) to stop external access to resources. Declarative policies for things like IMDSv2 or blocking public AMI sharing.
- **Detective:** Config rules / Control Tower detective controls; **proactive** controls with CloudFormation Hooks.
- SCPs never grant permissions — they set the maximum.

**Account vending:** Control Tower **Account Factory**, or **AFT (Account Factory for Terraform)** so new accounts come with VPC, IAM roles, logging and tags from code via a pipeline.

**Identity:** IAM Identity Center with permission sets mapped to groups per account — one login for all accounts.

**Networking:** central TGW in the network account shared via RAM; IPAM for CIDRs; centralised egress and inspection.

**Likely follow-ups:**
- *Control Tower vs plain Organizations?* Control Tower is Organizations plus an opinionated, automated baseline and governance dashboard; with plain Organizations you build it all yourself.
- *How do you test an SCP safely?* Apply it to a test OU first, check CloudTrail for denies, then roll out — SCPs do not affect the management account.

---

### Q120. Challenges when containerising legacy applications and how you solved them.

**Short answer (say this first, ~20–30 sec):** Legacy apps assume they live on one long-running server — config files on disk, local file storage, sessions in memory, logs written to files, hard-coded IPs, and slow start-up. Containers are ephemeral and can move anytime, so I externalise config and secrets, move state to shared storage or managed services, log to stdout, add proper health probes and graceful shutdown, and right-size resources. The goal is to change as little code as possible while making the app container-friendly.

**Detailed explanation (how to explain it to the interviewer):**
| Challenge | What breaks | How we solved it |
|---|---|---|
| Hard-coded config / environment-specific builds | Need a new image per environment | One image for all envs; config via env vars, ConfigMaps, Helm values; secrets from Vault/Secrets Manager |
| Hard-coded IPs/hostnames | Breaks when moved | Use DNS names and Kubernetes Services; update config |
| Local file storage | Data lost when pod restarts; not shared across replicas | S3 for objects, EFS/shared PV for shared files, DB for state |
| In-memory sessions | Users logged out on scale-in or failover | Sticky sessions short term; Redis/ElastiCache session store long term |
| Logs to files | Logs lost, disk fills | Log to stdout/stderr; Fluent Bit to CloudWatch/ELK |
| Slow startup (big Java apps) | Killed by liveness probe, failed rollouts | `startupProbe`, correct readiness, JVM tuning (`-XX:MaxRAMPercentage`) |
| Runs as root / needs privileged ports | Blocked by security policies (OpenShift restricted SCC) | Non-root user, ports > 1024, fix file permissions in Dockerfile |
| Large images | Slow pulls and deployments | Multi-stage builds, slim base images, layer caching |
| Memory limits | OOMKilled, JVM ignores container limits on old versions | Container-aware JVM, set requests/limits from real usage |
| Cron/batch inside the app | Runs N times with N replicas | Kubernetes CronJob or leader election |
| Licensing / OS dependencies | Vendor app tied to a host | Keep on EC2 (rehost) instead |

**Process I follow:** start with the Dockerfile and run locally, then deploy to a dev namespace, watch probes, logs and resource usage, then load test. Use the **12-factor app** principles as a checklist.

**Likely follow-ups:**
- *Why did the app work on the VM but fail in the pod?* Usually a different user/permissions, missing file or env variable, memory limits, or the liveness probe killing it before startup completed.
- *OpenShift-specific issue?* It runs containers with a random non-root UID, so the app must not need root and files must be group-writable (group 0).

---

### Q121. Cost optimisation strategies on AWS.

**Short answer (say this first, ~20–30 sec):** I think of cost in four steps: see it, remove waste, right-size, and then buy smarter. Visibility comes from tags, Cost Explorer and budgets. Then delete idle resources, right-size with Compute Optimizer, scale down non-prod at night, use Spot for fault-tolerant work, and cover the steady baseline with Savings Plans. Architecture choices like VPC endpoints, Graviton and S3 lifecycle policies give the biggest long-term savings.

**Detailed explanation (how to explain it to the interviewer):**
**1. Visibility (you can't fix what you can't see):**
- Cost allocation tags, Cost Explorer, CUR/Data Exports, Budgets, Cost Anomaly Detection, Cost Optimization Hub, Trusted Advisor.
- Show cost per team so owners care (showback/chargeback).

**2. Remove waste:**
- Unattached EBS volumes, old snapshots, idle load balancers, unused Elastic IPs (public IPv4 is charged per hour), old AMIs, forgotten test environments.
- Stop non-prod outside working hours (Instance Scheduler, or scale EKS node groups/Karpenter NodePools to zero).

**3. Right-size:**
- **Compute Optimizer** for EC2, EBS, Lambda, ECS, RDS.
- In Kubernetes, requests are what you pay for — set requests from real usage (VPA recommendations, Goldilocks/Kubecost). Over-requested pods waste whole nodes.
- **Karpenter** consolidation packs pods onto fewer, right-sized nodes.
- **EBS gp3** instead of gp2 — cheaper and IOPS independent of size.
- **Graviton** instances — typically better price/performance.

**4. Pricing models:**
- **Savings Plans** (Compute SP is flexible across EC2, Fargate, Lambda) or RIs for steady baseline; check utilisation and coverage.
- **Spot** for stateless, CI agents, batch and non-prod — with diversification across instance types and interruption handling.
- On-demand only for the spiky part.

**5. Storage and data transfer:**
- S3 lifecycle to Infrequent Access/Glacier, **Intelligent-Tiering** for unknown access patterns, expire incomplete multipart uploads.
- CloudWatch Logs retention policies (default is never expire).
- **VPC gateway endpoints** for S3/DynamoDB (free) to avoid NAT processing; keep traffic in one AZ where possible; CloudFront to reduce egress.
- ECR lifecycle policies for old images.

**6. Make it continuous:** cost review in sprint/weekly ops, Infracost in Terraform PRs, policies that block oversized instance types in non-prod.

**Likely follow-ups:**
- *Savings Plans vs Reserved Instances?* Compute Savings Plans commit to a $/hour spend and apply across instance families, regions, Fargate and Lambda; RIs are tied to more specific attributes but can be used for RDS, ElastiCache and others.
- *Risk of Spot?* Two-minute interruption notice; use it only for interruption-tolerant workloads with multiple instance types and PodDisruptionBudgets.

---

### Q122. Tagging strategy and governance (tag policies, cost allocation, enforcement).

**Short answer (say this first, ~20–30 sec):** I define a small set of mandatory tags — like Application, Environment, Owner/Team, CostCenter, and maybe DataClassification — with fixed key names and allowed values. Then I enforce them at three levels: default tags in Terraform, tag policies and SCPs in Organizations to block untagged or wrongly tagged resources, and Config rules to detect anything that slipped through. Finally I activate them as cost allocation tags so finance can see cost per team.

**Detailed explanation (how to explain it to the interviewer):**
**1. Define the standard (keep it small):**
- Mandatory: `Application`, `Environment` (prod/stage/dev), `Owner` or `Team`, `CostCenter`.
- Optional/automation: `DataClassification`, `Backup` (for AWS Backup selection), `Schedule` (for start/stop), `ManagedBy=terraform`.
- Decide **case** (for example PascalCase keys, lowercase values) — `env` vs `Env` vs `Environment` breaks reports.

**2. Apply automatically:**
- Terraform AWS provider **`default_tags`** block so every resource gets common tags; modules pass app-specific tags.
- Kubernetes: Karpenter/EKS node tags, and the AWS Load Balancer Controller/EBS CSI driver can add tags to resources they create.
- Account-level tags on AWS accounts for whole-account cost views.

**3. Enforce:**
- **Tag policies** (Organizations): standardise key case and allowed values; can enforce for specific resource types — they mainly prevent non-compliant values, not missing tags.
- **SCPs** with `aws:RequestTag` / `aws:TagKeys` conditions to **deny creation** of resources without required tags (for services that support tag-on-create).
- **AWS Config** rule `required-tags` to detect, with auto-remediation or a ticket to the owner.
- Policy-as-code in CI: checkov/tflint/OPA to fail a Terraform PR without tags.

**4. Use tags for cost:**
- Activate **cost allocation tags** in Billing (data shows from activation; you can request a backfill of up to 12 months).
- **Cost Categories** to group by business unit and split shared costs (networking, shared clusters).
- For EKS, split cost allocation data (pod-level costs) or Kubecost for namespace/label-level cost.

**5. Use tags for access and operations:** ABAC — IAM conditions on `aws:ResourceTag/Team`, backup plans by tag, patch groups by tag.

**Likely follow-ups:**
- *Tag policy vs SCP for tags?* Tag policy standardises values and keys; SCP can hard-block creation of untagged resources — use both.
- *How do you handle shared resources like a NAT Gateway or EKS cluster?* Tag them as shared and split cost using Cost Categories or usage-based allocation (for example EKS split cost allocation).

---

### Q123. AWS Well-Architected Framework — the 6 pillars and how you apply them.

**Short answer (say this first, ~20–30 sec):** The six pillars are Operational Excellence, Security, Reliability, Performance Efficiency, Cost Optimization and Sustainability. It is a set of best practices and questions to review a workload, find high-risk issues, and prioritise improvements. I use it as a checklist during design and in periodic reviews with the Well-Architected Tool, and I accept trade-offs consciously — for example, multi-region improves reliability but costs more.

**Detailed explanation (how to explain it to the interviewer):**
**1. Operational Excellence** — run and improve the system. Everything as code (Terraform, Helm), small and reversible changes through CI/CD, runbooks and playbooks, observability, blameless postmortems.
*Me:* Jenkins shared libraries for standard pipelines, RCA practice from on-call.

**2. Security** — protect data and systems. Strong identity (least privilege, no long-lived keys), traceability (CloudTrail, Config), security at every layer, encryption at rest and in transit, automated detection and incident response.
*Me:* Vault for secrets, image scanning in pipelines, private subnets, KMS.

**3. Reliability** — recover from failures and meet demand. Multi-AZ, autoscaling, health checks, backups, tested DR, managing quotas, and automatic recovery. "Stop guessing capacity."
*Me:* multi-AZ EKS and RDS, PodDisruptionBudgets, readiness probes.

**4. Performance Efficiency** — use resources efficiently as demand changes. Right instance types (Graviton), managed services, caching (CloudFront, ElastiCache), load testing, experiment often.

**5. Cost Optimization** — deliver value at the lowest price. Cloud financial management, tagging, right-sizing, Savings Plans and Spot, scale-to-zero for non-prod, measure cost per unit (per transaction/customer).

**6. Sustainability** — minimise environmental impact. Maximise utilisation, right-size, use managed services and efficient hardware (Graviton), delete unused data and resources. Many cost actions also help sustainability.

**How I apply it in practice:**
- At **design time**, walk through the pillars as a checklist so nothing is missed (backups, logging, alarms, tagging).
- **Periodic review** with the **AWS Well-Architected Tool** and **lenses** (Serverless, Containers, Financial Services lens for banking) — produces a list of high- and medium-risk issues.
- Turn findings into backlog items with owners, and track them like any other work.
- Make trade-offs explicit: for a non-critical internal tool, single-region multi-AZ is fine; for payments, warm standby DR is justified.

**Likely follow-ups:**
- *Which pillar is most important?* Security and reliability are usually non-negotiable; the others are balanced against business needs — the framework is about conscious trade-offs.
- *What is a "lens"?* Extra questions for a specific domain or technology, like the Serverless lens or Financial Services Industry lens.

---

### Q124. Blue/green and canary deployments on AWS (ALB weighted target groups, Route 53 weighted, CodeDeploy, EKS).

**Short answer (say this first, ~20–30 sec):** Blue/green runs the new version (green) next to the old one (blue) and switches traffic at once, with instant rollback by switching back. Canary sends a small percentage of traffic to the new version first, watches metrics, then increases gradually. On AWS I can split traffic with ALB weighted target groups, Route 53 weighted records, CodeDeploy for EC2/ECS/Lambda, and on EKS with Argo Rollouts or Flagger, or a service mesh.

**Detailed explanation (how to explain it to the interviewer):**
**Options and trade-offs:**
- **ALB weighted target groups:** one listener rule forwards to two target groups with weights (for example 90/10). Shift is fast and precise per request. Use target group stickiness if users must stay on one version. Best default for most web apps.
- **Route 53 weighted records:** split at DNS level — good for whole-stack or cross-region blue/green. Downside: DNS caching and TTL make the shift slow and imprecise, and rollback is not instant.
- **CodeDeploy:**
  - **ECS** blue/green with two target groups and a test listener; traffic configs like `Canary10Percent5Minutes` or `Linear10PercentEvery1Minute`; automatic rollback on CloudWatch alarms. (ECS now also supports built-in blue/green in the ECS deployment controller.)
  - **Lambda** — alias traffic shifting.
  - **EC2/ASG** — in-place or blue/green with a new ASG.
- **EKS:**
  - Native Deployment rolling update is not a real canary.
  - **Argo Rollouts** or **Flagger** — canary steps with automated analysis (Prometheus/CloudWatch queries for error rate and latency) and auto rollback. With the AWS Load Balancer Controller, Argo Rollouts can drive **ALB weights** directly.
  - Service mesh (Istio, or Gateway API implementations; AWS App Mesh reached end of support in 2026) for fine-grained traffic split.
  - Blue/green of the **whole cluster** for Kubernetes version upgrades.

**What makes it safe:**
- **Automated analysis** on SLIs — 5xx rate, p99 latency, business metrics — not only "pods are running".
- **Database changes** must be backward compatible (expand and contract migrations), because both versions run together.
- Sessions and caches must work across versions.
- Smoke tests on the green/test listener before any real traffic.
- Decide rollback criteria before you start.

**Blue/green vs canary:** blue/green is simpler and gives instant full rollback but needs double capacity and exposes all users at once at switch time. Canary limits blast radius and catches issues with real traffic, but needs good metrics and takes longer.

**Likely follow-ups:**
- *How do you handle DB schema changes in blue/green?* Expand-and-contract: add new columns in a backward-compatible way, deploy code, migrate data, and remove old columns only in a later release.
- *Rolling update vs canary?* Rolling update replaces pods gradually but traffic share follows pod count and there is no automated metric gate; canary controls traffic percentage and promotion based on metrics.

---

### Q125. Design monitoring and alerting for an AWS workload (what to alert on, avoiding alert fatigue).

**Short answer (say this first, ~20–30 sec):** I start from the user: define SLIs and SLOs like availability and latency, and page only on symptoms that hurt users — ideally using SLO burn-rate alerts. Causes like high CPU or disk filling go to dashboards or tickets, not pages, unless they will cause an outage soon. Every alert must be actionable, have an owner and a runbook link, and we review noisy alerts regularly. Metrics, logs and traces together give the full picture.

**Detailed explanation (how to explain it to the interviewer):**
**1. Collect the three signals:**
- **Metrics:** CloudWatch (ALB, RDS, EKS Container Insights), Prometheus/Amazon Managed Prometheus for app and Kubernetes metrics, Grafana dashboards.
- **Logs:** structured JSON logs to CloudWatch Logs or OpenSearch/ELK via Fluent Bit; set retention.
- **Traces:** OpenTelemetry (ADOT) to X-Ray or another backend, to find which service is slow.
- Plus **synthetic checks** (CloudWatch Synthetics canaries) to test from the user's side, and CloudTrail/AWS Health for platform events.

**2. Decide what to alert on:**
- **Golden signals / RED:** request rate, **errors** (ALB `HTTPCode_Target_5XX_Count`, `HTTPCode_ELB_5XX_Count`), **latency** (`TargetResponseTime` p99), saturation.
- **SLO burn rate:** for example, SLO 99.9% over 30 days. Page if we burn the error budget fast (like 14x over 1 hour and 5 minutes — multi-window), ticket if slow burn (like 1x over 3 days). This catches real problems and ignores short blips.
- **Hard limits before outage:** disk will be full in 4 hours (predictive), certificate expires in 14 days, RDS storage low, DB connections near max, Kafka/SQS queue age growing (`ApproximateAgeOfOldestMessage`).
- **Platform:** node NotReady, pods CrashLooping, failed deployments, backup job failed, GuardDuty high findings.

**3. Avoid alert fatigue:**
- **Page = urgent + actionable + user impact.** Everything else is a ticket or dashboard.
- Severity levels (P1 page, P2 business hours, P3 ticket).
- Use durations and **M of N datapoints** to avoid flapping; **composite alarms** to combine signals; anomaly detection for traffic-shaped metrics.
- Group and dedupe in Alertmanager/PagerDuty/Opsgenie; inhibit child alerts when the parent (region, cluster) is down.
- Every alert has an **owner and a runbook**; if no one acts on an alert, delete or tune it.
- Monthly review of alert volume and false positives; track MTTA/MTTR.

**4. As code:** CloudWatch alarms and dashboards in Terraform, PrometheusRules in Helm charts, so every new service gets standard alerts automatically.

**Likely follow-ups:**
- *SLI vs SLO vs SLA?* SLI is the measurement (percent of good requests), SLO is the internal target (99.9%), SLA is the contract with customers and penalties — the SLO should be stricter than the SLA.
- *Why not alert on CPU?* High CPU without user impact is not urgent — autoscaling may handle it; alert on the symptom and use CPU for diagnosis and capacity planning.
