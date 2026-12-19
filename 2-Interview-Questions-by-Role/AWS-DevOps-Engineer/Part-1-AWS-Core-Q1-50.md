# AWS DevOps Engineer — Part 1: AWS Core for DevOps (Q1–Q50)

> **How to use:** Questions go from easy (Q1) to hard (Q50). Read the "Answer" part out loud until you can say it in 30–60 seconds without looking.
> Use "Key points" to go deeper when the interviewer pushes, and practice the "Follow-up" as a quick second answer.

---

### Q1. What is the difference between an IAM user, group, role, and policy?

**Answer (say this, 30–60 sec):** An IAM user is a long-term identity for one person or one application, with a password or access keys. A group is just a collection of users so I can attach permissions once instead of to every user. A role is an identity with no long-term credentials — someone or something assumes it and gets temporary credentials from STS. A policy is the JSON document that says what is allowed or denied. In real projects I avoid IAM users for people; we use SSO and roles, and for EC2, Lambda or Kubernetes workloads we always use roles.

**Key points / details:**
- Policy types: identity-based (managed or inline), resource-based (S3 bucket policy, KMS key policy), permission boundaries, SCPs/RCPs, session policies.
- AWS managed vs customer managed policies — customer managed are versioned (up to 5 versions) and reusable.
- Roles have a **trust policy** (who can assume) and a **permissions policy** (what they can do).
- Best practice: IAM Identity Center for humans, MFA on root, no root access keys, rotate or remove old access keys.
- Groups cannot be nested and cannot be a principal in a policy.

**Follow-up:** *Can a role be added to a group?* No. Groups only contain users; roles are assumed, not joined.

---

### Q2. What is a Region, an Availability Zone, and why does Multi-AZ matter?

**Answer (say this, 30–60 sec):** A Region is a geographic area like Mumbai or Frankfurt, and it is fully independent from other Regions. Each Region has multiple Availability Zones, and each AZ is one or more data centers with its own power and network, connected with low-latency links. Multi-AZ matters because a single AZ can fail. If I put my instances, load balancer and database across at least two AZs, the application survives an AZ outage.

**Key points / details:**
- Most Regions have 3 or more AZs; AZ names (us-east-1a) are mapped differently per account — use AZ IDs (use1-az1) for cross-account alignment.
- Some services are global (IAM, Route 53, CloudFront), most are regional, some are zonal (EC2 instance, EBS volume, subnet).
- Choose Region by latency, compliance/data residency, service availability, and price.
- Edge locations serve CloudFront, Route 53 and Global Accelerator.
- Multi-AZ = high availability; multi-Region = disaster recovery and global latency.

**Follow-up:** *Is an EBS volume available across AZs?* No, EBS is zonal. To move it, take a snapshot and create a new volume in the other AZ.

---

### Q3. What is the difference between a Security Group and a Network ACL?

**Answer (say this, 30–60 sec):** A Security Group works at the instance or ENI level and it is stateful, so if inbound traffic is allowed, the reply is automatically allowed. It only has allow rules. A Network ACL works at the subnet level, it is stateless, so I must allow both the request and the return traffic, including ephemeral ports, and it supports both allow and deny rules processed in number order. In practice I use security groups for most control, and NACLs as an extra guardrail, for example to block a bad IP range at the subnet level.

**Key points / details:**
- SG: allow only, all rules evaluated, can reference other SGs (e.g., app SG allows from ALB SG).
- NACL: rules evaluated lowest number first, first match wins; default NACL allows all, custom NACL denies all until you add rules.
- Return traffic on NACL needs ephemeral ports, typically 1024–65535.
- Default SG allows all outbound and inbound only from itself.
- Debug with VPC Flow Logs: REJECT on return path usually means NACL.

**Follow-up:** *How do you block one specific IP?* Security groups cannot deny, so I add a DENY rule in the NACL with a low rule number, or use AWS WAF if traffic comes through an ALB or CloudFront.

---

### Q4. What makes a subnet public or private? Explain Internet Gateway vs NAT Gateway.

**Answer (say this, 30–60 sec):** A subnet is public when its route table has a route `0.0.0.0/0` to an Internet Gateway, and instances there have public IPs. A private subnet has no route to the IGW. If private instances need outbound internet, for example to download patches, I route `0.0.0.0/0` to a NAT Gateway that sits in a public subnet. The IGW allows two-way traffic for public IPs; the NAT Gateway only allows outbound-initiated connections, so nobody from the internet can start a connection to private instances.

**Key points / details:**
- IGW: one per VPC, horizontally scaled, no bandwidth limit to manage, free itself.
- NAT Gateway is zonal — for HA, deploy one per AZ and point each private route table to the NAT in its own AZ.
- NAT Gateway cost = hourly + per-GB processed; big S3/ECR traffic through NAT is expensive — use VPC endpoints.
- Egress-only Internet Gateway is the IPv6 equivalent of NAT for outbound-only.
- NAT instance is the old, self-managed option; avoid unless cost is extreme.

**Follow-up:** *What happens if the single NAT Gateway's AZ fails?* Private subnets in other AZs lose internet access, which is why we deploy one NAT Gateway per AZ.

---

### Q5. Explain EC2 purchasing options and when you use each.

**Answer (say this, 30–60 sec):** On-Demand is pay per second with no commitment — good for unpredictable or short workloads. Savings Plans and Reserved Instances give a big discount for a 1- or 3-year commitment, so I use them for the steady baseline like production databases or always-on app servers. Spot Instances use spare capacity at up to around 90% discount, but AWS can take them back with a two-minute warning, so I use them for CI build agents, batch jobs and stateless workers. Dedicated Hosts are for licensing or compliance needs.

**Key points / details:**
- Compute Savings Plans are flexible across instance family, Region, and even Fargate/Lambda; EC2 Instance Savings Plans give a higher discount but lock family + Region.
- Reserved Instances still exist, but AWS recommends Savings Plans for most cases; RIs can give capacity reservation when zonal.
- On-Demand Capacity Reservations reserve capacity without a discount; combine with Savings Plans.
- Spot best practices: diversify instance types, use capacity-optimized allocation, handle the rebalance recommendation and 2-minute notice.
- Mixed instances policy in ASG: On-Demand base + Spot for the rest.

**Follow-up:** *How do you handle Spot interruption for Jenkins agents?* Make agents ephemeral, retry the stage on another agent, and use multiple instance types so capacity is less likely to run out.

---

### Q6. Compare EBS, EFS, and S3.

**Answer (say this, 30–60 sec):** EBS is block storage, like a hard disk attached to one EC2 instance in one AZ — I use it for boot volumes and databases. EFS is a managed NFS file system that many instances across AZs can mount at the same time — good for shared content or shared config. S3 is object storage accessed over an API, practically unlimited, very durable, and the cheapest at scale — I use it for artifacts, backups, logs and static files. So the choice depends on access pattern: block for low latency on one host, file for shared POSIX access, object for scale and durability.

**Key points / details:**
- EBS: zonal, snapshots go to S3 (incremental), multi-attach only for io1/io2 and needs a cluster-aware file system.
- EFS: Linux only (NFSv4), regional or One Zone, throughput modes Elastic/Provisioned/Bursting, lifecycle to IA/Archive classes.
- S3: 11 nines durability, strong read-after-write consistency, object max size 5 TB, multipart upload recommended above ~100 MB.
- For Windows shared storage use FSx for Windows; for HPC use FSx for Lustre.
- Kubernetes: EBS CSI for RWO, EFS CSI for RWX.

**Follow-up:** *Which one for a shared folder between pods on EKS in multiple AZs?* EFS with the EFS CSI driver, because it supports ReadWriteMany across AZs.

### Q7. What are the S3 storage classes and how do you choose?

**Answer (say this, 30–60 sec):** S3 Standard is for frequently accessed data. Standard-IA and One Zone-IA are cheaper for data I read rarely but need fast, with a retrieval fee. Intelligent-Tiering moves objects between tiers automatically based on access, so it is great when I do not know the pattern. For archives there are Glacier Instant Retrieval, Glacier Flexible Retrieval and Glacier Deep Archive, which are very cheap but have retrieval time and minimum storage duration. I usually choose with lifecycle rules: for example, build logs in Standard for 30 days, then IA, then Glacier.

**Key points / details:**
- Minimum storage duration: IA classes 30 days, Glacier Instant/Flexible 90 days, Deep Archive 180 days.
- Retrieval: Glacier Instant = milliseconds; Flexible = minutes to hours; Deep Archive = up to ~12–48 hours.
- One Zone-IA stores data in one AZ — only for re-creatable data.
- Intelligent-Tiering has a small per-object monitoring fee; objects under 128 KB are not auto-tiered.
- S3 Express One Zone: single-AZ, very low latency, directory buckets — for ML/analytics hot data.

**Follow-up:** *Why not move everything to Glacier to save cost?* Minimum duration charges, retrieval fees and slow access can cost more than you save, especially for small or frequently read objects.

---

### Q8. What is an AMI and what is user data? How do you use them together?

**Answer (say this, 30–60 sec):** An AMI is the template for an EC2 instance — it has the root volume snapshot, block device mapping and launch permissions. User data is a script or cloud-init config that runs at first boot. My approach is "bake vs fry": I bake the slow, stable things into a golden AMI, like OS patches, agents and the runtime, and I use user data only for fast, environment-specific steps like pulling config or registering with a service. This makes Auto Scaling launches fast and predictable.

**Key points / details:**
- AMIs are regional; copy them to other Regions with `aws ec2 copy-image`.
- Build golden AMIs with EC2 Image Builder or Packer, and scan them with Amazon Inspector.
- User data runs as root, by default only on first boot; logs in `/var/log/cloud-init-output.log`.
- User data limit is 16 KB (raw, before base64) — for bigger logic, download a script from S3.
- Never put secrets in user data; anyone with `ec2:DescribeInstanceAttribute` can read it. Fetch from Secrets Manager/Parameter Store using the instance role.

```bash
#!/bin/bash
APP_ENV=$(aws ssm get-parameter --name /app/env --query Parameter.Value --output text)
systemctl start myapp
```

**Follow-up:** *How do you roll out a new AMI to an ASG?* Update the launch template version with the new AMI ID, then start an instance refresh on the ASG.

---

### Q9. What is an instance profile and why use it instead of access keys on EC2?

**Answer (say this, 30–60 sec):** An instance profile is the container that attaches an IAM role to an EC2 instance. The application on the instance gets temporary credentials from the instance metadata service, and the SDK rotates them automatically. This is much safer than putting access keys in a config file, because there is nothing long-lived to leak or rotate. I also enforce IMDSv2, which needs a session token, so SSRF-type attacks cannot easily steal the credentials.

**Key points / details:**
- One role per instance profile; console creates the profile automatically, CLI/Terraform needs `aws_iam_instance_profile`.
- Credentials URL: `http://169.254.169.254/latest/meta-data/iam/security-credentials/<role>`.
- Enforce IMDSv2: `HttpTokens=required` in launch template; set hop limit to 2 if containers need it.
- Can set account-level default to IMDSv2 for new launches.
- EKS equivalent: IRSA or EKS Pod Identity — do not rely on the node role for pods.

```bash
aws ec2 modify-instance-metadata-options --instance-id i-0abc \
  --http-tokens required --http-endpoint enabled
```

**Follow-up:** *Can you change the role on a running instance?* Yes, you can replace or associate an instance profile without stopping the instance; new credentials are picked up within minutes.

---

### Q10. What are EC2 status checks and what do you do when they fail?

**Answer (say this, 30–60 sec):** EC2 has system status checks, which test the AWS host and network, and instance status checks, which test my OS — for example kernel panic, full disk, or wrong network config. There is also an attached EBS status check. If the system check fails, I stop and start the instance so it moves to new hardware, or I rely on auto-recovery. If the instance check fails, it is my problem, so I look at the system log or screenshot, and fix the OS, often using EC2 Serial Console or by attaching the root volume to a rescue instance.

**Key points / details:**
- Checks run every minute; result is pass or fail (`impaired`).
- Simplified automatic recovery is on by default for supported instance types; or create a CloudWatch alarm on `StatusCheckFailed_System` with the recover action.
- Reboot does not move hosts; stop/start does (instance store data is lost).
- Common instance-check failures: full disk, bad `/etc/fstab`, wrong kernel, exhausted memory.
- In an ASG, a failed status check marks the instance unhealthy and it is replaced.

**Follow-up:** *How do you fix a bad fstab without SSH?* Use EC2 Serial Console, or stop the instance, detach the root volume, attach it to another instance, fix the file, and reattach.

---

### Q11. ALB vs NLB — when do you use which?

**Answer (say this, 30–60 sec):** ALB works at layer 7, so it understands HTTP and HTTPS. It can route by path, host header, query string, do redirects, authenticate with Cognito or OIDC, and integrate with WAF. NLB works at layer 4, TCP, UDP and TLS, with very high throughput and low latency, static IPs per AZ, and it preserves the client source IP. I use ALB for web apps and microservices, and NLB for non-HTTP protocols, for fixed IPs that partners must whitelist, or as the front end for PrivateLink services.

**Key points / details:**
- ALB targets: instances, IPs, Lambda; NLB targets: instances, IPs, and an ALB.
- NLB supports Elastic IPs per AZ; ALB IPs change, so use DNS (alias records).
- NLB now supports security groups (must be set at creation).
- Gateway Load Balancer (GWLB) is for inline third-party firewalls/appliances using GENEVE.
- Cross-zone load balancing: on by default for ALB; off by default for NLB (and cross-AZ data cost applies).
- On EKS, AWS Load Balancer Controller creates ALB for Ingress and NLB for Service type LoadBalancer.

**Follow-up:** *How do you get the client IP behind an ALB?* From the `X-Forwarded-For` header; for NLB, client IP is preserved or you enable Proxy Protocol v2.

---

### Q12. What is the difference between RDS Multi-AZ and Read Replicas?

**Answer (say this, 30–60 sec):** Multi-AZ is for high availability. RDS keeps a synchronous standby in another AZ, and if the primary fails, RDS fails over automatically by switching the DNS endpoint, usually in one to two minutes. In the classic setup, the standby does not serve reads. Read replicas are for scaling reads. They use asynchronous replication, so they can lag, they have their own endpoint, and they can be in another Region for DR. A replica can be promoted manually but that is not automatic failover.

**Key points / details:**
- Multi-AZ DB instance: one standby, not readable. Multi-AZ DB cluster (MySQL/PostgreSQL): two readable standbys, faster failover (typically under 35 seconds).
- Failover triggers: AZ failure, instance failure, storage failure, instance type change, manual reboot with failover.
- Apps must use the endpoint DNS and respect low TTL; RDS Proxy reduces failover impact.
- Read replicas: up to 15 for MySQL/MariaDB/PostgreSQL; cross-Region allowed; replica lag metric `ReplicaLag`.
- You can have both: Multi-AZ primary plus read replicas.

**Follow-up:** *Can the application write to a read replica?* No, replicas are read-only (MySQL can technically allow it with a parameter, but it breaks consistency and is not recommended).

### Q13. Explain Route 53 routing policies.

**Answer (say this, 30–60 sec):** Route 53 has several routing policies. Simple returns one record. Weighted splits traffic by percentage, which I use for canary or blue-green releases. Latency sends users to the Region with the lowest latency. Failover sends traffic to a primary and switches to secondary when a health check fails. Geolocation routes by user country or continent, for example for compliance. Geoproximity routes by distance with a bias. Multivalue answer returns up to eight healthy IPs. IP-based routing uses the client's CIDR ranges.

**Key points / details:**
- Weighted with weight 0 on a record = no traffic (useful to drain).
- Failover, weighted, latency, multivalue, geo policies can all be combined with health checks.
- Geolocation needs a "default" record, otherwise unmatched users get no answer.
- Geoproximity is configured via traffic flow (or directly in records).
- Multivalue is not a load balancer replacement — it is simple client-side DNS distribution.

```json
{"Name":"app.example.com","Type":"A","SetIdentifier":"blue","Weight":90,
 "AliasTarget":{"HostedZoneId":"Z123","DNSName":"blue-alb.elb.amazonaws.com","EvaluateTargetHealth":true}}
```

**Follow-up:** *What limits DNS-based blue-green?* Client and resolver caching of TTLs, so traffic does not shift instantly; keep low TTLs and plan for some lag.

---

### Q14. What is a Route 53 Alias record and how is it different from a CNAME?

**Answer (say this, 30–60 sec):** An Alias is a Route 53 extension that points a name directly to an AWS resource, like an ALB, CloudFront distribution, S3 website or another record in the same zone. The big differences: Alias works at the zone apex, like `example.com`, while a CNAME cannot be used at the apex. Alias queries to AWS resources are free, and Route 53 follows IP changes of the target automatically. A CNAME is standard DNS and can point to any hostname, including non-AWS ones.

**Key points / details:**
- Alias record type is A or AAAA (or others matching the target), not a CNAME type.
- `EvaluateTargetHealth=true` lets Alias use the target's health, e.g., ALB with healthy targets.
- Alias TTL is taken from the target; you cannot set it.
- CNAME queries are charged; CNAME cannot coexist with other records at the same name.
- Supported alias targets: ELB, CloudFront, API Gateway, VPC interface endpoint, S3 website, Global Accelerator, Elastic Beanstalk, another Route 53 record.

**Follow-up:** *Can an Alias point to an on-prem server?* No; for non-AWS hostnames use a CNAME (not at apex) or an A record with the IP.

---

### Q15. How do you use CloudWatch for monitoring — metrics, logs, alarms, and the agent?

**Answer (say this, 30–60 sec):** CloudWatch collects metrics from AWS services automatically, like CPU for EC2 or latency for ALB. But for memory and disk usage inside the OS, I need to install the CloudWatch agent, which also ships log files to CloudWatch Logs. Then I create alarms on metrics, for example high 5xx on the ALB or low free storage on RDS, and send them to SNS which goes to email, Slack or PagerDuty. For logs, I use Logs Insights to query errors, and metric filters to turn log patterns into metrics.

**Key points / details:**
- EC2 basic monitoring: 5-minute; detailed monitoring: 1-minute (paid). High-resolution custom metrics down to 1 second.
- Agent config stored in SSM Parameter Store; deploy with SSM Run Command (`AmazonCloudWatch-ManageAgent`).
- Alarm states: OK, ALARM, INSUFFICIENT_DATA; set "treat missing data" correctly.
- Composite alarms reduce noise; anomaly detection alarms for seasonal traffic.
- Set log group retention — default is never expire, which costs money.
- Container Insights for EKS/ECS; Application Signals for APM-style SLOs.

**Follow-up:** *Why is your memory alarm showing INSUFFICIENT_DATA?* Usually the agent is not running, the IAM role lacks `CloudWatchAgentServerPolicy`, or the alarm dimensions do not exactly match what the agent publishes.

---

### Q16. What is the difference between CloudWatch, CloudTrail, and AWS Config?

**Answer (say this, 30–60 sec):** CloudWatch is about performance and health — metrics, logs and alarms. CloudTrail is about "who did what" — it records API calls, like who deleted a security group, from which IP and when. AWS Config is about "what does my resource look like over time" — it records configuration history and checks compliance with rules, like "S3 buckets must be encrypted". In an incident, I use CloudWatch to see the impact, CloudTrail to find the change, and Config to see the before and after of the resource.

**Key points / details:**
- CloudTrail Event history keeps 90 days of management events for free; create a trail (ideally an organization trail) to S3 for long-term storage.
- Data events (S3 object-level, Lambda invoke) are off by default and cost extra.
- Enable log file validation and send trail to a separate log-archive account.
- CloudTrail Lake allows SQL queries on events.
- Config rules: managed or custom (Lambda/Guard); conformance packs; remediation via SSM Automation.

**Follow-up:** *Someone changed a production security group — how do you find them?* Search CloudTrail for `AuthorizeSecurityGroupIngress` or `RevokeSecurityGroupIngress` on that group ID, check `userIdentity`, and use the Config timeline to see the exact rule change.

---

### Q17. Secrets Manager vs SSM Parameter Store — which one do you use?

**Answer (say this, 30–60 sec):** Both can store secrets encrypted with KMS. Parameter Store is great for configuration and simple secrets — the standard tier is free and supports hierarchy like `/app/prod/db_host`. Secrets Manager costs per secret, but it gives built-in automatic rotation, especially for RDS, cross-Region replication, and resource policies for cross-account sharing. So I use Parameter Store for config and non-rotating values, and Secrets Manager for database passwords and API keys that must rotate.

**Key points / details:**
- Parameter Store: String, StringList, SecureString; standard up to 4 KB, advanced up to 8 KB with parameter policies (expiry).
- Secrets Manager: up to 64 KB, rotation via Lambda, managed rotation for RDS/Aurora/Redshift, versions with staging labels (`AWSCURRENT`, `AWSPREVIOUS`).
- RDS can manage the master password in Secrets Manager directly (`--manage-master-user-password`).
- Parameter Store can reference secrets: `/aws/reference/secretsmanager/<name>`.
- On EKS, use the Secrets Store CSI driver or External Secrets Operator.

**Follow-up:** *How does the app avoid downtime during rotation?* Rotation creates a new version (`AWSPENDING`) and tests it before moving `AWSCURRENT`; apps should cache with short TTL and retry on auth failure.

---

### Q18. How do S3 versioning and lifecycle rules work?

**Answer (say this, 30–60 sec):** With versioning on, every overwrite creates a new version and a delete only adds a delete marker, so I can recover from accidental deletes or bad uploads. Once enabled, versioning can only be suspended, not removed. Lifecycle rules automate cost control — they can transition current or noncurrent versions to cheaper classes and expire them after some days. I always pair versioning with a lifecycle rule for noncurrent versions, otherwise old versions grow forever and the bill grows too.

**Key points / details:**
- Versioning is required for replication and for Object Lock.
- MFA Delete adds protection for permanent deletes and versioning changes (root only, CLI only).
- Lifecycle actions: Transition, Expiration, NoncurrentVersionTransition/Expiration, AbortIncompleteMultipartUpload, expire delete markers.
- Lifecycle filters: prefix, tags, object size.
- Object Lock (WORM): governance vs compliance mode, used for regulatory retention.

```json
{"Rules":[{"ID":"logs","Status":"Enabled","Filter":{"Prefix":"logs/"},
 "Transitions":[{"Days":30,"StorageClass":"STANDARD_IA"},{"Days":90,"StorageClass":"GLACIER"}],
 "NoncurrentVersionExpiration":{"NoncurrentDays":30},
 "AbortIncompleteMultipartUpload":{"DaysAfterInitiation":7}}]}
```

**Follow-up:** *How do you restore a deleted object in a versioned bucket?* Delete the delete marker (or copy the previous version over), and the earlier version becomes current again.

### Q19. How do you plan VPC CIDR ranges and subnets?

**Answer (say this, 30–60 sec):** First I make sure the CIDR does not overlap with on-prem networks or other VPCs, because overlap blocks peering, Transit Gateway routing and VPN. I usually take a /16 or a /20 per VPC from a central IP plan, then split it into public, private app and private data subnets in each of at least two or three AZs. I keep private subnets larger because EKS pods and Lambda ENIs eat many IPs.

**Key points / details:**
- VPC size: /16 (65,536 IPs) to /28 (16 IPs). You can add secondary CIDRs later.
- AWS reserves 5 IPs per subnet: network, VPC router (+1), DNS (+2), future (+3), broadcast (last).
- Use RFC1918 ranges; for EKS pod IP exhaustion, add a secondary CIDR from 100.64.0.0/10 with custom networking, or use IPv6.
- Amazon VPC IPAM helps allocate non-overlapping CIDRs across accounts and Regions.
- Example layout for 10.20.0.0/16: public /24s, private-app /19s, private-data /24s per AZ.

**Follow-up:** *Can you change a VPC's primary CIDR?* No, but you can add secondary CIDR blocks; changing the primary means building a new VPC.

---

### Q20. Explain Auto Scaling scaling policies.

**Answer (say this, 30–60 sec):** There are a few types. Target tracking is the simplest and my default — I say "keep average CPU at 50%" or "keep request count per target at 1000", and the ASG adds or removes instances. Step scaling reacts to CloudWatch alarms with different step sizes based on how big the breach is. Scheduled scaling changes capacity at known times, like business hours. Predictive scaling uses machine learning on history to scale ahead of daily patterns. I usually combine target tracking with scheduled or predictive scaling for known peaks.

**Key points / details:**
- Target tracking creates and manages its own alarms — do not edit them.
- Good metrics: `ALBRequestCountPerTarget`, CPU, or a custom queue-depth-per-instance metric.
- Default instance warmup prevents new instances from skewing metrics too early.
- Scale-in is more conservative by design; you can disable scale-in on a policy.
- Simple scaling (older) waits for cooldown; prefer step or target tracking.
- Warm pools keep pre-initialized instances to reduce scale-out time.

```bash
aws autoscaling put-scaling-policy --auto-scaling-group-name web-asg \
  --policy-name cpu50 --policy-type TargetTrackingScaling \
  --target-tracking-configuration '{"PredefinedMetricSpecification":{"PredefinedMetricType":"ASGAverageCPUUtilization"},"TargetValue":50}'
```

**Follow-up:** *Why is CPU sometimes a bad scaling metric?* For I/O-bound or queue-based apps, CPU stays low while users wait; request count or queue depth reflects load better.

---

### Q21. ASG health checks: EC2 vs ELB, and what is the grace period?

**Answer (say this, 30–60 sec):** By default the ASG uses EC2 status checks, so it only replaces an instance if the VM itself is broken. If I enable ELB health checks, the ASG also replaces instances that the load balancer target group marks unhealthy, for example when the app returns 500 on the health path. The health check grace period tells the ASG to wait after launch before checking, so slow-starting apps are not killed during boot. A wrong grace period is a common reason for instances being replaced in a loop.

**Key points / details:**
- Enable ELB health type: `--health-check-type ELB --health-check-grace-period 300`.
- Target group health check: path, port, healthy/unhealthy threshold, interval, timeout, success codes.
- Health endpoint should be light; deep checks (DB) can cause full fleet replacement during a DB blip.
- Also available: EBS health checks and VPC Lattice health checks for ASG.
- Manually mark unhealthy: `aws autoscaling set-instance-health --health-status Unhealthy`.
- Use scale-in protection or standby to debug an instance without it being replaced.

**Follow-up:** *Instances keep launching and terminating — how do you debug?* Check ASG activity history, target group health reasons (`Target.Timeout`, `Target.ResponseCodeMismatch`), SG between ALB and instance, and the user data logs; then adjust grace period or the health path.

---

### Q22. What are the S3 encryption options?

**Answer (say this, 30–60 sec):** Since January 2023 all new objects in S3 are encrypted at rest by default with SSE-S3, where AWS manages the keys. For more control I use SSE-KMS, where a KMS key encrypts the data and I get key policies, CloudTrail audit of key usage, and the ability to restrict who can decrypt. There is also DSSE-KMS for dual-layer encryption for strict compliance, and SSE-C where the client provides the key on every request. Client-side encryption is also possible. In transit, I enforce HTTPS with a bucket policy.

**Key points / details:**
- Enable S3 Bucket Keys with SSE-KMS to reduce KMS request costs significantly.
- Deny unencrypted transport: condition `"aws:SecureTransport": "false"` → Deny.
- To force a specific key, deny `PutObject` when `s3:x-amz-server-side-encryption-aws-kms-key-id` does not match.
- SSE-C is being restricted — AWS has announced it is disabled by default for new buckets (verify current status); avoid it for new designs.
- Cross-account access with SSE-KMS needs both the bucket policy and the KMS key policy to allow the other account.

**Follow-up:** *Access works for the bucket but users get AccessDenied on GetObject — why?* Often the object is SSE-KMS encrypted and the user lacks `kms:Decrypt` on the key, or the key policy does not trust their account.

---

### Q23. How do you secure an S3 bucket?

**Answer (say this, 30–60 sec):** I start with Block Public Access at the account and bucket level, which is on by default for new buckets. ACLs are disabled by default now with "bucket owner enforced", so I control access only with IAM and bucket policies. I give least-privilege access through roles, enforce HTTPS and encryption with KMS, and turn on versioning. For sharing, I use pre-signed URLs or CloudFront with Origin Access Control instead of making the bucket public. For audit, I use CloudTrail data events or server access logs, and Macie if there is sensitive data.

**Key points / details:**
- Restrict to your org: condition `aws:PrincipalOrgID`; restrict to a VPC endpoint: `aws:SourceVpce`.
- Pre-signed URLs: max 7 days with SigV4 (IAM user), shorter when signed with role credentials.
- CloudFront OAC replaced OAI and supports SSE-KMS.
- IAM Access Analyzer flags buckets shared publicly or cross-account.
- Object Lock for immutable backups; Resource Control Policies can enforce org-wide S3 guardrails.

```json
{"Effect":"Deny","Principal":"*","Action":"s3:*",
 "Resource":["arn:aws:s3:::my-bkt","arn:aws:s3:::my-bkt/*"],
 "Condition":{"Bool":{"aws:SecureTransport":"false"}}}
```

**Follow-up:** *How do you let only your VPC access a bucket?* Use an S3 gateway endpoint and a bucket policy that denies requests where `aws:SourceVpce` is not your endpoint ID (careful not to lock out admins).

---

### Q24. What are VPC endpoints? Gateway vs Interface endpoints.

**Answer (say this, 30–60 sec):** VPC endpoints let private resources reach AWS services without going over the internet or through a NAT Gateway. Gateway endpoints exist only for S3 and DynamoDB — they are free and work by adding a route in the route table. Interface endpoints use PrivateLink — they create an ENI with a private IP in my subnet, they cost per hour and per GB, and they support most AWS services like ECR, STS, Secrets Manager and CloudWatch Logs. In private EKS clusters, we need interface endpoints for ECR, STS and others, plus the S3 gateway endpoint for image layers.

**Key points / details:**
- Gateway endpoint: regional, same-Region S3/DynamoDB only, not reachable from on-prem or peered VPCs.
- Interface endpoint: enable Private DNS so the normal service hostname resolves to private IPs; protected by security groups.
- S3 also supports interface endpoints — useful for on-prem access over Direct Connect/VPN.
- Endpoint policies restrict which actions/resources can be used through the endpoint.
- Big cost saver: large S3/ECR traffic via NAT Gateway → gateway endpoint.
- Centralize interface endpoints in a shared-services VPC with Route 53 Resolver to save cost at scale.

**Follow-up:** *Private EKS nodes cannot pull images — which endpoints do you need?* `ecr.api`, `ecr.dkr`, the S3 gateway endpoint, plus `sts` and others like `logs` and `ec2` depending on add-ons.

### Q25. VPC Peering vs Transit Gateway vs PrivateLink — when do you use each?

**Answer (say this, 30–60 sec):** VPC peering is a direct one-to-one connection between two VPCs. It is simple and has no hourly cost, but it is not transitive, and CIDRs cannot overlap, so with many VPCs it becomes a mesh. Transit Gateway is a regional hub — I attach many VPCs, VPNs and Direct Connect to it, and control routing with TGW route tables. It is transitive and scales to thousands of attachments, but there is a cost per attachment and per GB. PrivateLink exposes one service, behind an NLB, to consumer VPCs — it is one-way, works even with overlapping CIDRs, and does not open the whole network.

**Key points / details:**
- Peering: works cross-account and cross-Region; must update route tables on both sides; SG referencing across peered VPCs works in the same Region.
- TGW: route table segmentation (prod vs non-prod), inter-Region TGW peering, appliance mode for inspection VPCs.
- PrivateLink: provider creates an endpoint service; consumer creates an interface endpoint; supports acceptance and allowed principals.
- Cost thinking: peering cheapest for few VPCs; TGW for hub-and-spoke; PrivateLink for SaaS-like service exposure.
- Cloud WAN for global, policy-based networks across many Regions.
- VPC Lattice is the newer option for service-to-service connectivity at application layer.

**Follow-up:** *Two VPCs have the same CIDR — can they talk?* Not with peering or plain TGW routing; use PrivateLink for specific services, or NAT-based solutions such as a private NAT Gateway.

---

### Q26. How does IAM policy evaluation logic work?

**Answer (say this, 30–60 sec):** By default everything is denied — an implicit deny. AWS then checks all applicable policies. If any policy has an explicit Deny that matches, the request is denied, and nothing can override it. Then the request must be allowed by every guardrail that applies — SCPs and RCPs in Organizations, permission boundaries, and session policies — these only limit, they never grant. Finally it must be allowed by an identity-based policy or a resource-based policy. So the simple rule is: explicit deny wins, then every limiter must allow, then at least one grant must allow.

**Key points / details:**
- Order in practice: explicit Deny → SCP → RCP → resource-based policy → permission boundary → session policy → identity policy.
- Same-account: a resource-based policy that names the principal can allow on its own (except for roles/boundaries nuances); cross-account: both sides must allow.
- KMS keys and IAM role trust policies are special: the resource policy must allow explicitly.
- Conditions (`aws:SourceIp`, `aws:PrincipalTag`, `aws:RequestedRegion`) are evaluated as part of matching.
- Tools: IAM Policy Simulator, Access Analyzer policy validation, and the more detailed AccessDenied error messages that name the policy type.

**Follow-up:** *A user has AdministratorAccess but still gets AccessDenied — why?* Likely an explicit Deny somewhere: an SCP, a permission boundary, a bucket or key policy, or a condition like MFA or Region restriction.

---

### Q27. What is STS AssumeRole and how do you set up cross-account access?

**Answer (say this, 30–60 sec):** STS issues temporary credentials. For cross-account, in the target account I create a role with a trust policy that allows the source account or a specific role to assume it, and a permissions policy with what it can do. In the source account, the caller needs `sts:AssumeRole` permission on that role ARN. Then the caller runs AssumeRole, gets an access key, secret key and session token, and works in the target account. This is how our Jenkins pipelines deploy into different AWS accounts without any long-term keys.

**Key points / details:**
- Default session 1 hour; max session duration configurable on the role up to 12 hours; role chaining is limited to 1 hour.
- Use `ExternalId` when a third party assumes your role (confused deputy protection).
- Add `sts:SourceIdentity` and session tags for traceability in CloudTrail.
- For CI systems like GitHub Actions or GitLab use `AssumeRoleWithWebIdentity` via OIDC — no stored secrets.
- AWS CLI profile: `role_arn` + `source_profile` in `~/.aws/config`.

```json
{"Effect":"Allow",
 "Principal":{"AWS":"arn:aws:iam::111111111111:role/jenkins-agent"},
 "Action":"sts:AssumeRole",
 "Condition":{"StringEquals":{"sts:ExternalId":"[id]"}}}
```

**Follow-up:** *Why trust a specific role ARN instead of the whole account root?* Trusting `:root` lets any principal in that account with `sts:AssumeRole` permission assume it; naming the role is least privilege.

---

### Q28. What is a permission boundary and when would you use it?

**Answer (say this, 30–60 sec):** A permission boundary is a managed policy attached to a user or role that sets the maximum permissions it can ever have. The effective permissions are the intersection of the identity policy and the boundary. It does not grant anything by itself. The classic use case is delegation: I want developers or a pipeline to create IAM roles for their own apps, but I do not want them to create a role more powerful than themselves. So I allow `iam:CreateRole` only if the new role has our boundary attached.

**Key points / details:**
- Effective = identity policy ∩ boundary (and ∩ SCP); explicit deny in any wins.
- Resource-based policies that name the user/role directly are not limited by the boundary in some same-account cases — know this nuance.
- Enforce with condition `iam:PermissionsBoundary` on `iam:CreateRole`/`iam:PutRolePolicy`.
- Also deny changing or deleting the boundary policy itself.
- Boundaries are per identity; SCPs are per account/OU.

```json
{"Effect":"Allow","Action":["iam:CreateRole","iam:AttachRolePolicy"],
 "Resource":"arn:aws:iam::*:role/app-*",
 "Condition":{"StringEquals":{"iam:PermissionsBoundary":"arn:aws:iam::123456789012:policy/DevBoundary"}}}
```

**Follow-up:** *Boundary vs SCP in one line?* A boundary limits one user or role; an SCP limits every principal in an account or OU, except the management account.

---

### Q29. What are SCPs and RCPs in AWS Organizations?

**Answer (say this, 30–60 sec):** Service Control Policies are guardrails attached to the organization root, OUs or accounts. They define the maximum permissions for IAM users and roles in those accounts — even the account's root user. They never grant permissions. Typical SCPs: deny leaving the organization, deny disabling CloudTrail or GuardDuty, deny Regions we do not use, and deny creating IAM users. Resource Control Policies, added in late 2024, are the resource-side version — they limit what can be done to resources like S3 buckets or KMS keys, for example "no access from outside our organization".

**Key points / details:**
- SCPs do not affect the management account or service-linked roles.
- Default `FullAWSAccess` SCP must stay (or be replaced by an allow list) or everything is blocked.
- Region-deny SCPs must exempt global services (IAM, CloudFront, Route 53, STS, Support) with `NotAction`.
- RCPs support a subset of services (S3, STS, KMS, SQS, Secrets Manager and others — check current list).
- Test SCPs on a sandbox OU first; a bad SCP can break pipelines across many accounts.

```json
{"Effect":"Deny","NotAction":["iam:*","sts:*","cloudfront:*","route53:*","support:*"],
 "Resource":"*",
 "Condition":{"StringNotEquals":{"aws:RequestedRegion":["ap-south-1","eu-west-1"]}}}
```

**Follow-up:** *Can an SCP give an account access to a new service?* No, SCPs only filter; the IAM policies in the account must still grant the permission.

---

### Q30. How does AWS KMS work? Explain envelope encryption and key policies.

**Answer (say this, 30–60 sec):** KMS manages encryption keys that never leave its HSMs in plaintext. With envelope encryption, KMS generates a data key; the service uses the plaintext data key to encrypt the data and stores only the encrypted copy of the data key next to the data. To decrypt, it asks KMS to decrypt the data key. This way large data never goes to KMS, only small keys do. Access is controlled first by the key policy — every key must have one — and then by IAM policies and grants if the key policy allows that.

**Key points / details:**
- Key types: AWS owned, AWS managed (`aws/s3`), customer managed (you control policy, rotation, deletion).
- Automatic rotation for customer managed symmetric keys: default yearly, configurable 90–2560 days; on-demand rotation also available. Old key material is kept so old data still decrypts.
- Deletion has a 7–30 day waiting period; disable first to test impact.
- Multi-Region keys for cross-Region DR; asymmetric and HMAC keys for signing.
- Use encryption context and condition keys like `kms:ViaService` to limit use.
- Watch KMS request quotas; S3 Bucket Keys reduce calls.

**Follow-up:** *How do you share an encrypted EBS snapshot or AMI with another account?* Use a customer managed key, allow the other account in the key policy, share the snapshot, and the other account copies it, ideally re-encrypting with its own key.

### Q31. Explain EBS volume types and snapshots. When gp3 vs io2?

**Answer (say this, 30–60 sec):** gp3 is the default general-purpose SSD. It gives a baseline of 3,000 IOPS and 125 MiB/s regardless of size, and I can provision more IOPS and throughput separately, so it is usually cheaper than gp2. io2 Block Express is for critical databases that need very high, consistent IOPS, low latency and higher durability. st1 and sc1 are HDD for big sequential workloads like logs. Snapshots are incremental backups stored in S3; I automate them with Data Lifecycle Manager or AWS Backup.

**Key points / details:**
- gp2 ties IOPS to size (3 IOPS/GiB with burst); migrating gp2 → gp3 is online with `modify-volume` and often saves around 20%.
- io2 Block Express: up to 256,000 IOPS and 64 TiB per volume, 99.999% durability; supports multi-attach.
- Instance limits matter: EBS-optimized bandwidth of the instance type can cap throughput.
- Snapshots: first full, then incremental; Fast Snapshot Restore avoids first-read latency; Recycle Bin protects against accidental delete; archive tier for long retention.
- Encryption by default can be enabled per Region per account.

```bash
aws ec2 modify-volume --volume-id vol-0abc --volume-type gp3 --iops 6000 --throughput 250
```

**Follow-up:** *Can you shrink an EBS volume?* No; you can only grow it. To shrink, create a smaller volume and copy the data at OS level.

---

### Q32. What is Aurora and how is it different from standard RDS?

**Answer (say this, 30–60 sec):** Aurora is AWS's cloud-native engine compatible with MySQL and PostgreSQL. The big difference is storage: Aurora separates compute from a distributed storage layer that keeps six copies of data across three AZs and grows automatically. Replicas share the same storage, so replica lag is usually very low, and failover to a replica is typically under 30 seconds. It also offers Serverless v2 for automatic capacity scaling and Global Database for cross-Region DR with low lag. Standard RDS uses EBS per instance and is simpler and sometimes cheaper for small workloads.

**Key points / details:**
- Up to 15 Aurora Replicas; cluster endpoint (writer), reader endpoint (load-balanced reads), custom endpoints.
- Storage auto-scales up to 128 TiB (higher on some newer versions); you pay for I/O unless you choose Aurora I/O-Optimized.
- Backtrack (MySQL) rewinds the cluster without restore.
- Fast cloning for test environments (copy-on-write).
- Global Database: up to several secondary Regions, typical replication lag under a second, managed switchover/failover.
- Aurora DSQL is the newer distributed serverless SQL option for active-active use cases.

**Follow-up:** *When would you not pick Aurora?* For small, steady, low-I/O databases where RDS is cheaper, or when you need an engine Aurora does not support, like SQL Server or Oracle.

---

### Q33. How do RDS backups and point-in-time recovery work?

**Answer (say this, 30–60 sec):** RDS takes automated daily snapshots during the backup window and also saves transaction logs continuously. With these, I can restore to any second within the retention period, which is up to 35 days, usually up to about the last five minutes. Manual snapshots are kept until I delete them, which is good before big releases. Important point: a restore always creates a new DB instance with a new endpoint, so the application must be pointed to it, or I rename instances to keep the same endpoint.

**Key points / details:**
- Retention 0 disables automated backups (and PITR) — never do this in prod.
- Copy snapshots cross-Region and cross-account for DR; AWS Backup can centralize with vault lock.
- Automated backup replication to another Region is available for PITR in DR Region.
- Restore uses the default parameter/option group unless you specify yours — common mistake.
- Snapshots of Multi-AZ instances are taken from the standby, so there is no I/O freeze on the primary.
- Test restores regularly and measure RTO.

```bash
aws rds restore-db-instance-to-point-in-time --source-db-instance-identifier prod-db \
  --target-db-instance-identifier prod-db-restore --restore-time 2026-01-10T09:45:00Z
```

**Follow-up:** *Someone dropped a table at 10:00 — what do you do?* Restore PITR to 09:59 as a new instance, export only that table, and import it back into production, instead of replacing the whole database.

---

### Q34. Explain DynamoDB basics — keys, capacity modes and indexes.

**Answer (say this, 30–60 sec):** DynamoDB is a serverless key-value and document database with single-digit millisecond latency. Each table has a partition key, and optionally a sort key. Good design needs a high-cardinality partition key so traffic spreads evenly and I avoid hot partitions. There are two capacity modes: on-demand, which is pay per request and is now the recommended default for most workloads, and provisioned with auto scaling for steady, predictable traffic. For other access patterns I add Global Secondary Indexes. DevOps teams often use DynamoDB for Terraform state locking, though Terraform now also supports S3-native locking.

**Key points / details:**
- Max item size 400 KB; reads eventually consistent by default, strongly consistent optional (not on GSIs).
- GSI: different partition/sort key, can be added anytime, own capacity. LSI: same partition key, different sort key, only at table creation, 10 GB per partition key limit.
- Features: TTL for expiry, Streams for change events, PITR (up to 35 days), global tables (multi-Region, active-active).
- Use `Query` not `Scan`; Scans read the whole table.
- DAX for microsecond read caching.

**Follow-up:** *What causes throttling even with enough total capacity?* A hot partition key concentrating traffic; fix with better key design or write sharding.

---

### Q35. What is ElastiCache and when do you use Redis/Valkey vs Memcached?

**Answer (say this, 30–60 sec):** ElastiCache is a managed in-memory cache. I put it in front of a database to reduce read load and latency, or I use it for session storage, rate limiting and leaderboards. Valkey and Redis OSS support rich data types, replication, Multi-AZ automatic failover, persistence, pub/sub and cluster mode for sharding. Memcached is simpler — multi-threaded, pure cache, no replication or persistence. So if I need HA or anything beyond simple key-value caching, I choose Valkey or Redis; for a simple, disposable cache, Memcached is fine.

**Key points / details:**
- Valkey is the open-source Redis fork; AWS offers it at a lower price than Redis OSS and recommends it for new clusters.
- ElastiCache Serverless removes node sizing; billed by data stored and ECPUs.
- Caching patterns: lazy loading (cache-aside) and write-through; always set TTLs.
- Security: in-transit TLS, at-rest encryption, AUTH/RBAC users, deploy in private subnets with SG from app tier only.
- Monitor `CPUUtilization`/`EngineCPUUtilization`, `Evictions`, `CurrConnections`, `DatabaseMemoryUsagePercentage`.

**Follow-up:** *Evictions are high — what do you do?* Scale up node size or add shards, review TTLs and key sizes, and check the eviction policy (for example `allkeys-lru`).

---

### Q36. What are Auto Scaling lifecycle hooks and how have you used them?

**Answer (say this, 30–60 sec):** Lifecycle hooks pause an instance during launch or termination so I can run custom actions. On launch, the instance waits in `Pending:Wait` while I, for example, install software, register with a config tool, or warm a cache. On termination, it waits in `Terminating:Wait` so I can drain connections, copy logs to S3, or deregister from a non-AWS system. When the action is done, I call `complete-lifecycle-action` with CONTINUE or ABANDON. If nobody responds, the heartbeat timeout applies the default result.

**Key points / details:**
- Default heartbeat timeout 3600 seconds; extend with `record-lifecycle-action-heartbeat`.
- Notification targets: EventBridge (common), SNS, SQS; trigger Lambda or SSM Automation/Run Command.
- Spot interruption gives only 2 minutes, so termination hooks cannot extend beyond that.
- ABANDON on launch terminates the instance; on termination, both values still terminate.
- Use for Jenkins agents or K8s nodes: cordon and drain before termination.

```bash
aws autoscaling complete-lifecycle-action --auto-scaling-group-name web-asg \
  --lifecycle-hook-name drain-hook --instance-id i-0abc --lifecycle-action-result CONTINUE
```

**Follow-up:** *What if your script fails silently?* The instance waits until the heartbeat timeout and then the default result is applied, so set a sensible timeout and default and alert on failures.

### Q37. What is ASG instance refresh and how do you do safe rolling deployments with it?

**Answer (say this, 30–60 sec):** Instance refresh replaces instances in an Auto Scaling group in a rolling way, usually after I update the launch template with a new AMI or user data. I set a minimum healthy percentage, for example 90%, so capacity stays up, and an instance warmup so new instances are healthy before the next batch. I can add checkpoints to pause after a percentage, bake time to watch metrics, and auto rollback if CloudWatch alarms fire or the refresh fails. This gives me a blue-green-like safety without building a second ASG.

**Key points / details:**
- `MinHealthyPercentage` and `MaxHealthyPercentage` (above 100% launches new before terminating old).
- `SkipMatching=true` skips instances already on the desired config.
- `AutoRollback=true` with `AlarmSpecification` rolls back on alarm.
- Works with mixed instances policies and warm pools.
- Terraform: `instance_refresh` block in `aws_autoscaling_group` triggers on launch template change.

```bash
aws autoscaling start-instance-refresh --auto-scaling-group-name web-asg \
  --preferences '{"MinHealthyPercentage":90,"MaxHealthyPercentage":120,"InstanceWarmup":300,
  "CheckpointPercentages":[25,100],"SkipMatching":true,"AutoRollback":true,
  "AlarmSpecification":{"Alarms":["web-5xx-high"]}}'
```

**Follow-up:** *Refresh is stuck — why?* New instances fail health checks, so the healthy percentage never recovers; check activity history, target health and user data logs, then cancel or roll back.

---

### Q38. What are VPC Flow Logs and how do you use them for troubleshooting?

**Answer (say this, 30–60 sec):** Flow Logs capture metadata about IP traffic going to and from network interfaces — source, destination, ports, protocol, bytes, and whether it was ACCEPTED or REJECTED. They do not capture packet content. I enable them at VPC, subnet or ENI level and send them to CloudWatch Logs, S3 or Firehose. When an app cannot connect, I check if traffic reaches the ENI and whether it is rejected. If I see REJECT, it is a security group or NACL; if I see nothing, it is usually routing or DNS.

**Key points / details:**
- Default format: version, account, ENI, srcaddr, dstaddr, srcport, dstport, protocol, packets, bytes, start, end, action, log-status.
- Custom format adds `vpc-id`, `subnet-id`, `pkt-srcaddr`, `tcp-flags`, `flow-direction`, `traffic-path`.
- Not captured: traffic to Amazon DNS resolver, instance metadata (169.254.169.254), DHCP, Amazon Time Sync, Windows license activation.
- Inbound ACCEPT + outbound REJECT usually means NACL ephemeral ports missing (SG is stateful).
- Query with CloudWatch Logs Insights or Athena (S3, Parquet format, hourly partitions).
- Also feed GuardDuty (it reads flow logs independently, you need not enable them for it).

**Follow-up:** *Flow Logs show ACCEPT but the app still times out — what next?* The network allowed it, so check the app is listening on the port, the OS firewall, the return route, and use VPC Reachability Analyzer for path analysis.

---

### Q39. Site-to-Site VPN vs Direct Connect — how do you choose for hybrid connectivity?

**Answer (say this, 30–60 sec):** Site-to-Site VPN is an encrypted IPsec tunnel over the internet. It is quick to set up, cheap, and AWS gives two tunnels for redundancy, but bandwidth and latency depend on the internet. Direct Connect is a private dedicated link from my data center to AWS through a DX location, with consistent latency and higher bandwidth, but it takes weeks to provision and costs more.

**Key points / details:**
- VPN: two tunnels per connection, each up to about 1.25 Gbps; use BGP for dynamic failover; ECMP across multiple VPNs on Transit Gateway increases throughput.
- Accelerated VPN uses Global Accelerator edge for better paths.
- DX: dedicated 1/10/100 Gbps (and 400 Gbps in some locations), or hosted connections from partners at smaller speeds.
- DX is not encrypted by default — use MACsec (supported speeds) or run VPN over DX.
- Virtual interfaces: private VIF (VPC), transit VIF (TGW via DX Gateway), public VIF (AWS public services).
- For HA: two DX connections in different DX locations (maximum resiliency model).

**Follow-up:** *How does failover from DX to VPN work?* Both advertise routes via BGP; AWS prefers DX over VPN for the same prefix, so if DX fails, BGP withdraws routes and traffic shifts to VPN automatically.

---

### Q40. How do Route 53 health checks work, and how do you build DNS failover for DR?

**Answer (say this, 30–60 sec):** Route 53 health checkers from multiple locations call my endpoint over HTTP, HTTPS or TCP, and optionally look for a string in the response. If enough checkers see failures, the endpoint is marked unhealthy. For DR, I create a failover routing policy: a primary record pointing to the main Region's ALB with a health check, and a secondary record pointing to the DR Region or a static S3 maintenance page. When the primary is unhealthy, Route 53 returns the secondary. I also keep TTLs low so clients switch quickly.

**Key points / details:**
- Health check types: endpoint, calculated (combine child checks with AND/OR/threshold), CloudWatch alarm-based (useful for private resources).
- Defaults: 30-second interval (10-second fast option), failure threshold 3.
- Health checkers are on the internet — allow their IP ranges in the security group, or use CloudWatch alarm checks for private endpoints.
- For alias records to ALB, use `EvaluateTargetHealth` instead of a separate health check.
- Application Recovery Controller (ARC) gives routing controls and readiness checks for controlled Regional failover.
- The DR data layer (Aurora Global Database, S3 CRR, DynamoDB global tables) must be ready too — DNS is only the last step.

**Follow-up:** *Why do some users still hit the failed Region?* DNS caching beyond TTL by resolvers or clients, and long-lived connections; low TTLs and client retries help.

---

### Q41. What is Amazon EventBridge and how do you use it for automation?

**Answer (say this, 30–60 sec):** EventBridge is a serverless event bus. AWS services publish events, like an EC2 state change, an ECR image push, a GuardDuty finding, or any CloudTrail API call. I write rules with event patterns and send matching events to targets like Lambda, SNS, SQS, Step Functions, SSM Automation or another account's bus. I use it for auto-remediation — for example, if someone opens SSH to the world in a security group, a rule triggers a Lambda that removes the rule and alerts the team. EventBridge Scheduler is also my replacement for cron jobs.

**Key points / details:**
- Event buses: default (AWS events), custom, partner (SaaS like Datadog).
- Cross-account/cross-Region: send to a central security account bus.
- Pipes: point-to-point source → filter → enrich → target (e.g., SQS → Step Functions).
- Archive and replay events for testing and recovery.
- Use DLQs and retry policies on targets; set input transformers to shape messages.

```json
{"source":["aws.ec2"],"detail-type":["AWS API Call via CloudTrail"],
 "detail":{"eventName":["AuthorizeSecurityGroupIngress"]}}
```

**Follow-up:** *EventBridge vs SNS?* SNS is simple pub/sub fan-out; EventBridge has content-based filtering on the full event, schema registry, many AWS sources and targets, and archive/replay.

---

### Q42. Explain GuardDuty, Security Hub, and Inspector. How do they fit together?

**Answer (say this, 30–60 sec):** GuardDuty is threat detection — it analyses CloudTrail, VPC Flow Logs, DNS logs and more, and finds things like crypto-mining, credential exfiltration or calls from malicious IPs. Inspector is vulnerability management — it scans EC2, ECR images and Lambda for CVEs and network exposure. Security Hub is the central place that aggregates findings from GuardDuty, Inspector, Config, Macie and partners, and runs posture checks against standards like CIS and AWS Foundational Security Best Practices. I enable all of them org-wide with a delegated admin account and route high findings through EventBridge to the on-call team.

**Key points / details:**
- GuardDuty protection plans: S3, EKS audit logs, Runtime Monitoring (EKS/ECS/EC2 agent), Malware Protection (EBS, S3), RDS login activity, Lambda network; Extended Threat Detection correlates multi-stage attacks.
- Inspector integrates into CI with ECR scanning; can block deployments on critical CVEs.
- Security Hub posture product is now called Security Hub CSPM, and AWS expanded Security Hub into a unified view (verify current naming in console).
- Detective helps investigate root cause of GuardDuty findings.
- Use suppression rules carefully — do not hide real noise without a reason.

**Follow-up:** *GuardDuty reports EC2 credentials used from outside AWS — what do you do?* Treat it as compromised: revoke active sessions for the role, isolate the instance with a quarantine SG, snapshot for forensics, enforce IMDSv2, and find the entry point (often SSRF).

### Q43. What are AWS WAF and AWS Shield, and how do you protect a public application?

**Answer (say this, 30–60 sec):** AWS WAF is a layer 7 web application firewall. I attach a web ACL to CloudFront, an ALB or API Gateway, and add rules — AWS managed rule groups for OWASP-type attacks like SQL injection and XSS, known bad IPs, bot control, plus rate-based rules to block clients that send too many requests. Shield is DDoS protection. Shield Standard is free and automatic for layer 3 and 4 attacks. Shield Advanced is paid and adds advanced detection, the Shield Response Team, cost protection for scaling during attacks, and automatic layer 7 mitigation with WAF.

**Key points / details:**
- Start new rules in Count mode, check logs, then switch to Block.
- Rate-based rules: count per 5-minute window by default (shorter windows now configurable), keyed by IP or headers.
- Log WAF to CloudWatch Logs, S3 or Firehose; analyze blocked requests.
- Put CloudFront in front and restrict the ALB to CloudFront (managed prefix list plus a secret header) so attackers cannot bypass WAF.
- Shield Advanced costs a monthly fee per organization plus data charges; justified for critical, high-revenue apps.
- Firewall Manager deploys WAF/Shield/SG policies across all org accounts.

**Follow-up:** *A legitimate partner gets blocked by a managed rule — what do you do?* Find the rule label in WAF logs, add a scope-down or override that rule to Count for that path or IP set, instead of disabling the whole rule group.

---

### Q44. How does S3 replication work (CRR vs SRR) and what are the gotchas?

**Answer (say this, 30–60 sec):** S3 replication copies objects asynchronously from a source bucket to a destination bucket. Cross-Region Replication is for DR and latency; Same-Region Replication is for things like log aggregation or copying to a separate account for protection. Both buckets need versioning, and S3 needs an IAM role with permission to read the source and write to the destination. The big gotchas: existing objects are not replicated automatically — I need Batch Replication — and delete markers are not replicated unless I enable that.

**Key points / details:**
- Replication Time Control (RTC): 99.99% of objects in 15 minutes with SLA and metrics.
- KMS-encrypted objects need explicit config: source key decrypt + destination key encrypt permissions.
- Cross-account: set "owner override" so the destination account owns replicas.
- Replication is not chained by default (A→B→C needs rules on B; replicas are not re-replicated unless configured).
- Permanent version deletes are never replicated — protects against malicious deletes.
- Two-way replication with replica modification sync for active-active; Multi-Region Access Points for a single global endpoint.

**Follow-up:** *How do you check if an object was replicated?* Check `x-amz-replication-status` with `head-object` — PENDING, COMPLETED, FAILED on source, REPLICA on destination — and use replication metrics/events.

---

### Q45. Design a highly available three-tier web application on AWS.

**Answer (say this, 30–60 sec):** I would build one VPC across three AZs with public, private app and private data subnets. In front, Route 53 and CloudFront with WAF, then an ALB in the public subnets. The app tier runs in an Auto Scaling group or EKS across all AZs in private subnets, using roles and pulling secrets from Secrets Manager. The data tier is Aurora or RDS Multi-AZ with ElastiCache for caching, and static files in S3. One NAT Gateway per AZ, VPC endpoints for S3 and ECR, and CloudWatch alarms plus centralized logging. Everything is built with Terraform so I can recreate it in a DR Region.

**Key points / details:**
- Security groups chain: ALB SG → app SG → DB SG (SG references, not CIDRs).
- Stateless app tier: sessions in ElastiCache/DynamoDB so any instance can serve any user.
- Decide RTO/RPO first; DR strategies: backup-restore, pilot light, warm standby, multi-site active-active.
- Backups via AWS Backup with cross-Region and cross-account copies.
- Use deletion protection on DB and ALB, and termination protection where needed.
- Well-Architected review for reliability, security, cost.

**Follow-up:** *How do you avoid the database being the single point of failure?* Multi-AZ (or Aurora with replicas in other AZs), RDS Proxy for fast failover handling, and tested cross-Region backups or Aurora Global Database for regional failure.

---

### Q46. An EC2 instance in a private subnet cannot reach the internet or S3. How do you troubleshoot?

**Answer (say this, 30–60 sec):** I go layer by layer. First the route table of that subnet: is there `0.0.0.0/0` to a NAT Gateway, and for S3 is there a gateway endpoint route? Then the NAT Gateway itself: is it in a public subnet that has a route to the IGW, and is it available? Then security group outbound rules and the NACL, including ephemeral return ports. Then DNS: are `enableDnsSupport` and `enableDnsHostnames` on, can it resolve names? Finally IAM: for S3, does the instance role allow the action, and does the bucket or endpoint policy allow it?

**Key points / details:**
- Quick tests via SSM Session Manager: `curl -I https://aws.amazon.com`, `nslookup s3.ap-south-1.amazonaws.com`, `aws s3 ls s3://bucket`.
- Network timeout vs AccessDenied tells you network vs IAM.
- Common causes: NAT in a private subnet by mistake, route table not associated, endpoint policy too strict, bucket policy with `aws:SourceVpce` condition.
- S3 gateway endpoint works only in the same Region as the bucket.
- Proxy env vars (`HTTPS_PROXY`) on enterprise AMIs can break direct calls — add `NO_PROXY` for endpoints.
- Use VPC Reachability Analyzer and Flow Logs to confirm the path.

**Follow-up:** *Session Manager also does not work on that instance — why?* SSM agent needs outbound HTTPS to SSM endpoints (via NAT or `ssm`, `ssmmessages`, `ec2messages` interface endpoints) and the instance role needs `AmazonSSMManagedInstanceCore`.

---

### Q47. A pipeline gets AccessDenied in AWS. How do you debug it systematically?

**Answer (say this, 30–60 sec):** First I read the full error, because AWS now often says which policy type denied it — identity policy, SCP, permission boundary, resource policy or session policy. Then I confirm who the caller really is with `aws sts get-caller-identity`, because many issues are just the wrong role or profile. Next I check CloudTrail for the failed event to see the exact action, resource and error. Then I walk the evaluation logic: explicit denies in SCPs or resource policies, missing allow in the role, KMS key policy, and conditions like Region, tags or source VPC.

**Key points / details:**
- `aws sts get-caller-identity` — verify account and role ARN.
- CloudTrail: filter `errorCode = AccessDenied` or `UnauthorizedOperation`; decode EC2 errors with `aws sts decode-authorization-message`.
- IAM Policy Simulator for identity policies; Access Analyzer for unused/excessive access and policy generation from CloudTrail.
- Check for hidden needs: `iam:PassRole` when creating EC2/ECS/Lambda with a role, `kms:Decrypt`/`kms:GenerateDataKey` for encrypted resources.
- Cross-account: both the trust/resource policy and the caller's identity policy must allow.

**Follow-up:** *What is `iam:PassRole` and why does it fail often?* It lets a principal hand a role to an AWS service; without it, you cannot launch a resource with that role, and it is a key privilege-escalation control, so it should be scoped to specific role ARNs.

---

### Q48. How do you design secure cross-account CI/CD deployments, for example from Jenkins?

**Answer (say this, 30–60 sec):** I keep CI in a tools or shared-services account. Jenkins agents run with an instance role or pod identity, with no static access keys. In each target account — dev, QA, prod — there is a deployment role that trusts only the Jenkins agent role, with permissions limited to what the pipeline deploys, and a permission boundary if it creates IAM roles. The pipeline assumes the right role per stage, and prod requires an approval gate. Artifacts go to S3 or ECR with KMS keys shared to target accounts.

**Key points / details:**
- Jenkins: use the AWS credentials/assume-role step or the CLI `--profile` with `role_arn` per environment, wrapped in a shared library function.
- Use session names with build ID (`jenkins-${JOB_NAME}-${BUILD_NUMBER}`) for CloudTrail traceability.
- For SaaS CI (GitHub Actions, GitLab), use OIDC federation with trust conditions on repo and branch.
- ECR cross-account pull via repository policy; S3 artifacts via bucket policy plus KMS key policy.
- Terraform state per account, locked, with separate state roles.
- SCPs prevent the deployment role from disabling logging or touching security tooling.

```groovy
withAWS(role: 'deploy-role', roleAccount: '[prod-account-id]', region: 'ap-south-1',
        roleSessionName: "jenkins-${env.BUILD_NUMBER}") {
    sh 'aws sts get-caller-identity && terraform apply -auto-approve tfplan'
}
```

**Follow-up:** *How do you stop a dev pipeline from deploying to prod?* The prod role's trust policy only trusts the prod agent role or requires specific session tags, plus Jenkins folder-level credentials and approval gates.

---

### Q49. How would you set up a multi-account AWS strategy for an organization?

**Answer (say this, 30–60 sec):** I use AWS Organizations, usually with Control Tower to set up a landing zone. Accounts are grouped in OUs — Security, Infrastructure, Workloads split by prod and non-prod, Sandbox. The Security OU has a log archive account for org CloudTrail and Config, and an audit account as delegated admin for GuardDuty and Security Hub. Humans log in through IAM Identity Center with permission sets, not IAM users. SCPs and RCPs give guardrails, and networking is shared through Transit Gateway or RAM-shared subnets. New accounts are created through Account Factory, ideally with Terraform (AFT).

**Key points / details:**
- Account = strongest isolation boundary for blast radius, billing and quotas.
- Control Tower controls: preventive (SCP/RCP), detective (Config), proactive (CloudFormation hooks).
- Centralized networking account with TGW, Route 53 Resolver rules, shared interface endpoints.
- Tag policies and backup policies at org level; consolidated billing with cost allocation tags.
- Break-glass access: root credentials secured; centralized root access management lets you remove root credentials from member accounts.

**Follow-up:** *Why not just use one account with many VPCs?* IAM mistakes, quotas and costs leak across everything; separate accounts give hard isolation and simpler guardrails per environment.

---

### Q50. Walk me through migrating an on-prem banking application to AWS with high availability.

**Answer (say this, 30–60 sec):** We started with discovery — dependencies, data size, compliance, and agreed RTO and RPO. Then we built the landing zone with Terraform and CloudFormation: VPCs across multiple AZs, private subnets, VPN or Direct Connect to the data center, KMS encryption and IAM roles. The app tier moved to EC2, ECS or EKS depending on the app, the database moved to RDS Multi-AZ, and files to S3. Jenkins pipelines built and deployed everything. We did test migrations, data sync, a planned cutover with Route 53, and kept a rollback plan.

**Key points / details:**
- 7 Rs: rehost, replatform, refactor, repurchase, relocate, retain, retire — choose per application.
- Database: AWS DMS with full load + CDC for minimal-downtime cutover; schema conversion via DMS Schema Conversion if engines change.
- Servers: AWS Application Migration Service (MGN) for lift-and-shift with continuous block replication.
- Compliance for banking: encryption everywhere, private connectivity, CloudTrail/Config, data residency in the right Region.
- Cutover: freeze window, final CDC sync, smoke tests, lower DNS TTL beforehand, documented rollback.

**Follow-up:** *What would you do differently next time?* Invest earlier in automated testing and observability in AWS, so performance problems show up in rehearsal and not during cutover.
