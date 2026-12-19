# Cloud Engineer — Part 2: Architecture, Migration, Security, Cost & Scenarios (Q51–Q100)

> **How to use:** Read the "Answer (say this)" part out loud until you can say it in 30–60 seconds without reading.
> Use "Key points" only if the interviewer goes deeper; use "Follow-up" to prepare for the next question.

---

### Q51. What is the AWS Well-Architected Framework and what are its six pillars?
**Answer (say this, 30–60 sec):** The Well-Architected Framework is AWS's set of best practices and review questions for building good cloud workloads. It has six pillars: Operational Excellence, Security, Reliability, Performance Efficiency, Cost Optimization, and Sustainability. Sustainability was added in 2021. In practice, we use the Well-Architected Tool to review a workload, find high-risk issues, and create an improvement plan. Azure has its own Well-Architected Framework with five pillars, and Google has the Cloud Architecture Framework, so the concepts map directly.

**Key points / details:**
- Operational Excellence: IaC, small reversible changes, runbooks, observability, learning from incidents.
- Security: least privilege, traceability (CloudTrail), encryption, protect every layer, automate controls.
- Reliability: multi-AZ, auto recovery, tested backups, quotas, scale horizontally.
- Performance Efficiency: right resource types, serverless/managed services, caching, experiment often.
- Cost Optimization: pay for what you use, measure, commitments, remove waste.
- Sustainability: maximize utilization, efficient instance types (for example Graviton), reduce idle resources.
- Lenses exist for specific domains (Serverless, SaaS, Financial Services, Containers).


---

### Q52. How would you design a highly available, scalable, fault-tolerant 3-tier web application?
**Answer (say this, 30–60 sec):** I split it into web, application, and data tiers inside a VPC across at least two, ideally three, Availability Zones. In front, Route 53 and CloudFront, then an Application Load Balancer in public subnets. The app tier runs in private subnets on an Auto Scaling group or on EKS/ECS, and it must be stateless, so sessions go to ElastiCache or DynamoDB. The data tier is RDS or Aurora with Multi-AZ, in isolated subnets. Static files go to S3. Everything is defined in Terraform, with health checks, alarms, and backups.

**Key points / details:**
- Subnets per AZ: public (ALB, NAT), private app, private data; one NAT gateway per AZ for AZ independence.
- Security groups chain: ALB SG -> app SG -> DB SG; no direct internet access to app or DB.
- Auto Scaling on target tracking (CPU, request count per target) with min capacity across AZs.
- Aurora: storage replicated 6 ways across 3 AZs; read replicas for read scaling.
- WAF on CloudFront/ALB; ACM certificates for TLS.
- Fault tolerance means losing one AZ does not cause an outage — size so N-1 AZs can carry the load.

**Follow-up:** *What is the difference between high availability and fault tolerance?* — HA means minimal downtime with fast recovery; fault tolerance means no visible interruption at all when a component fails, which usually costs more redundancy.

---

### Q53. Multi-AZ vs multi-region — when do you choose each?
**Answer (say this, 30–60 sec):** Multi-AZ protects against a data-center or AZ failure inside one region. It is cheap, latency between AZs is low, so synchronous replication works, and most services support it natively. Multi-AZ should be the default for any production workload. Multi-region protects against a full regional outage, and also helps with global latency and some data-residency needs. But it is more complex and expensive: replication is usually asynchronous, so you accept some data loss, and you need DNS failover and duplicated infrastructure. I choose multi-region only when the business RTO/RPO or regulation requires it.

**Key points / details:**
- Multi-AZ examples: RDS Multi-AZ (synchronous standby), ALB across AZs, EKS node groups across AZs.
- Multi-region tools: Aurora Global Database, DynamoDB global tables, S3 Cross-Region Replication, Route 53 failover/latency routing, Route 53 Application Recovery Controller.
- Watch for global dependencies: IAM and Route 53 are global, but some control planes live in us-east-1.
- Cost: duplicate compute (even scaled down), cross-region data transfer charges.
- Banking: regulators often ask for a DR site, which may drive multi-region.

**Follow-up:** *What is a cell-based or static stability design?* — Static stability means the system keeps working during a failure without needing to make control-plane changes, for example having enough capacity pre-provisioned in the remaining AZs.

---

### Q54. Explain the DR strategies on AWS and how RTO and RPO relate to them.
**Answer (say this, 30–60 sec):** RPO is how much data we can lose, measured in time. RTO is how long we can be down. There are four common strategies, from cheapest to most expensive. Backup and restore: backups copied to another region, restore when needed — RPO and RTO in hours. Pilot light: core data is replicated live, like the database, but compute is off — RTO in tens of minutes. Warm standby: a scaled-down but fully working copy runs all the time, and we scale it up — RTO in minutes. Multi-site active-active: both regions serve traffic — near-zero RTO and RPO. The business decides the targets, and we pick the cheapest strategy that meets them.

**Key points / details:**
- Backup/restore: AWS Backup with cross-region and cross-account copies, IaC to rebuild the environment.
- Pilot light: Aurora Global Database or cross-region read replica; AMIs and launch templates ready.
- Warm standby: small ASG/EKS cluster always running; health checks prove it works.
- Active-active: needs data conflict handling, global tables, latency-based routing.
- AWS Elastic Disaster Recovery (DRS) gives block-level replication for server-based apps.
- DR is only real if tested — run regular DR drills and game days.

**Follow-up:** *Which did your banking project use?* — Say only what is true, for example: "Production was multi-AZ with [strategy] for DR; I supported the DR drill by [your task]."

---

### Q55. How do you use caching in the cloud — CloudFront and ElastiCache?
**Answer (say this, 30–60 sec):** Caching reduces latency and load on the backend. At the edge, CloudFront caches static content and even some API responses close to users, using S3 or the ALB as origin. It also gives TLS, WAF integration, and Shield Standard. Inside the application, ElastiCache with Redis, Valkey, or Memcached caches database query results or session data. The common pattern is cache-aside: the app checks the cache first, and on a miss it reads the database and writes into the cache with a TTL. The hard part is invalidation and consistency, so I set clear TTLs and invalidate on writes when needed.

**Key points / details:**
- CloudFront: cache policies, origin access control (OAC) for private S3, invalidations, cache hit ratio metric.
- Use versioned file names (app.v123.js) instead of frequent invalidations.
- ElastiCache patterns: cache-aside (lazy loading), write-through, TTL plus jitter to avoid stampedes.
- Redis/Valkey supports replication, Multi-AZ failover, cluster mode; Memcached is simple and multi-threaded but no persistence.
- Other caches: DAX for DynamoDB, API Gateway caching, RDS read replicas.
- Monitor evictions, memory usage, and hit rate.

**Follow-up:** *What is a cache stampede?* — When a popular key expires and many requests hit the database at once; fix with locking, request coalescing, or staggered TTLs.

---

### Q56. How do you decouple components using queues and events?
**Answer (say this, 30–60 sec):** Decoupling means services don't call each other directly and wait. Instead, a producer puts a message in a queue or publishes an event, and consumers process it at their own speed. This absorbs traffic spikes and isolates failures. On AWS, SQS is a queue for point-to-point work, SNS is pub/sub fan-out, and EventBridge is an event bus with content-based routing rules. For streaming and ordering at scale, Kinesis or MSK Kafka. I design consumers to be idempotent, because delivery is at-least-once, and I always add a dead-letter queue.

**Key points / details:**
- SQS Standard: nearly unlimited throughput, at-least-once, best-effort ordering; FIFO: ordering and exactly-once processing per message group.
- Visibility timeout must be longer than processing time; use DLQ with maxReceiveCount.
- SNS + SQS fan-out: one event, many independent subscribers.
- EventBridge: rules, schema registry, archive/replay, Pipes, Scheduler.
- Scale consumers on queue depth (ApproximateNumberOfMessagesVisible) — KEDA on Kubernetes.
- Azure equivalents: Service Bus, Event Grid, Event Hubs; GCP: Pub/Sub, Eventarc.

**Follow-up:** *How do you make a consumer idempotent?* — Store a unique message or business ID in a table with a conditional write, and skip processing if it already exists.

---

### Q57. What is a serverless architecture, and when would you not use it?
**Answer (say this, 30–60 sec):** Serverless means I don't manage servers, it scales automatically, and I pay per use. A typical design is API Gateway, Lambda, DynamoDB, S3, and Step Functions for workflows, with EventBridge or SQS for events. It is great for spiky or event-driven workloads, glue automation, and small teams. I would not use it for long-running jobs over 15 minutes, very steady high traffic where containers are cheaper, workloads needing special hardware or very low, predictable latency, or legacy apps that need a full OS. Cold starts and vendor lock-in are other trade-offs.

**Key points / details:**
- Lambda limits: 15-minute max duration, up to 10 GB memory, up to 10 GB ephemeral /tmp storage.
- Cold start mitigation: provisioned concurrency, SnapStart (Java, Python, .NET), smaller packages.
- Concurrency: account-level quota per region; use reserved concurrency to protect downstream systems.
- Lambda to RDS: use RDS Proxy to avoid connection exhaustion.
- Observability: CloudWatch Logs, X-Ray or OpenTelemetry, structured logging.
- Azure Functions and Google Cloud Run/Cloud Run functions are the equivalents; concepts map directly.

**Follow-up:** *Lambda or Fargate?* — Lambda for short, event-driven tasks; Fargate for containers that run longer, need more control, or already exist as container images.

---

### Q58. Compare EKS, ECS, and Fargate. How do AKS and GKE map?
**Answer (say this, 30–60 sec):** ECS is AWS's own container orchestrator — simple, deeply integrated with AWS, no Kubernetes knowledge needed. EKS is managed Kubernetes — AWS runs the control plane, and we get the standard Kubernetes API, Helm, operators, and portability. Fargate is a serverless compute option for both ECS and EKS, so there are no nodes to patch. On Azure, AKS is managed Kubernetes, and on Google, GKE, including Autopilot mode, which is similar to Fargate-style operations. In my banking migration we chose Kubernetes — EKS and OpenShift — because the teams already used Kubernetes on-prem and wanted portability.

**Key points / details:**
- EKS cost: control plane hourly fee plus nodes; extended support costs more for old Kubernetes versions.
- Node options: managed node groups, Karpenter for fast right-sized scaling, EKS Auto Mode (AWS manages nodes and core add-ons).
- Pod IAM: IRSA or EKS Pod Identity; never put AWS keys in pods.
- Fargate limits: no DaemonSets, no privileged pods, no GPUs on EKS Fargate.
- ECS is often cheaper to operate for small teams; EKS suits platform teams with many services.
- Upgrades: plan Kubernetes minor version upgrades regularly; check deprecated APIs first.

**Follow-up:** *Why OpenShift and EKS together?* — Some workloads stayed on OpenShift for existing tooling and support while others went to EKS; the containerization work was mostly the same for both [adjust to your real situation].

---

### Q59. How do you design an application to scale? Horizontal vs vertical scaling?
**Answer (say this, 30–60 sec):** Vertical scaling means a bigger machine — simple, but there is a limit and often downtime. Horizontal scaling means more instances behind a load balancer — it is the cloud way, and it gives resilience too. To scale horizontally, the app must be stateless: sessions in Redis or a database, files in S3 or EFS, not on local disk. Then I use Auto Scaling, or HPA and Karpenter on Kubernetes, based on metrics like CPU, request count, or queue depth. The database is usually the bottleneck, so I add caching, read replicas, connection pooling, and sometimes sharding or a NoSQL store.

**Key points / details:**
- Auto Scaling policies: target tracking (preferred), step scaling, scheduled, predictive scaling.
- Kubernetes: HPA for pods, Cluster Autoscaler or Karpenter for nodes, KEDA for event-driven scaling.
- Set health checks and warm-up time so new instances don't get traffic too early.
- Load test before go-live to find the real bottleneck.
- Check service quotas (vCPU limits, ENIs, IPs in subnets) before scaling events.
- Design for graceful shutdown: connection draining, SIGTERM handling.

**Follow-up:** *What breaks when you scale out a legacy app?* — Usually sticky local sessions, local file uploads, in-memory caches, and scheduled jobs that start running on every instance.

---

### Q60. RDS Multi-AZ vs read replicas vs Aurora — what is the difference?
**Answer (say this, 30–60 sec):** RDS Multi-AZ is for high availability. There is a synchronous standby in another AZ, and on failure the DNS endpoint moves to it automatically, usually in one to two minutes. In the classic one-standby mode, the standby does not serve reads. Read replicas are for read scaling; replication is asynchronous, they can be cross-region, and they can be promoted, but not automatically. Aurora is AWS's cloud-native engine: storage is shared and replicated six ways across three AZs, replicas share that storage, failover is usually faster, and it supports Global Database for cross-region DR.

**Key points / details:**
- RDS Multi-AZ DB cluster option: one writer plus two readable standbys, faster failover.
- Read replicas: watch ReplicaLag; apps must tolerate stale reads.
- Aurora: up to 15 read replicas, reader endpoint load-balances reads, Aurora Serverless v2 for variable load.
- Aurora Global Database: typical cross-region lag under a second; managed planned switchover and unplanned failover.
- Apps must reconnect after failover — use retries and short DNS TTL caching; RDS Proxy helps.
- Backups: automated backups with point-in-time restore, plus manual snapshots copied cross-region.

**Follow-up:** *Does Multi-AZ protect against bad data?* — No, a bad delete replicates to the standby too; you need point-in-time restore or backups for that.

---

### Q61. How do you start a cloud migration — assessment and discovery?
**Answer (say this, 30–60 sec):** First we understand what we have and why we are moving. We build a business case, then do discovery: inventory of servers, applications, databases, dependencies, utilization, licenses, and owners. Tools help — AWS Application Discovery Service or Migration Evaluator on AWS, Azure Migrate, or Google Migration Center — but we also interview app teams, because tools miss things like hard-coded IPs or batch jobs. Then we group servers into applications, map dependencies, pick a 7R strategy for each, and estimate cost.

**Key points / details:**
- Collect: CPU/memory utilization, storage, network flows, OS versions, middleware, DB engines and sizes.
- Dependency mapping prevents splitting tightly coupled apps across waves.
- Identify compliance needs early (PCI, data residency, encryption).
- Readiness: landing zone, network connectivity, IAM, and skills must be ready before wave 1.
- AWS uses Assess, Mobilize, Migrate & Modernize phases; programs like MAP follow this.
- Output: application portfolio with strategy, wave plan, target architecture, and TCO.

**Follow-up:** *What is the biggest risk in discovery?* — Hidden dependencies; an app that looks standalone may call an on-prem service or share a database, which breaks after cutover.

---

### Q62. Explain the 7 Rs of migration.
**Answer (say this, 30–60 sec):** The 7 Rs are the options for each application. Retire — switch it off. Retain — keep it on-prem for now. Rehost — lift and shift, for example with AWS MGN. Relocate — move the platform as-is, like VMware Cloud on AWS. Replatform — lift, tinker, and shift, like moving to RDS or containers without big code changes. Repurchase — move to SaaS. Refactor — re-architect to cloud-native. In my banking project, most apps were replatformed: we containerized them onto EKS or OpenShift and moved databases to RDS, which gave managed operations without a full rewrite.

**Key points / details:**
- Rehost: fastest, lowest risk, but limited cost savings; good for deadline-driven exits.
- Replatform: balance of speed and benefit (managed DB, containers, managed middleware).
- Refactor: highest benefit and cost; use when the business needs agility or scale.
- Retire and retain decisions reduce scope early — discovery often finds unused or duplicate apps.
- Decision drivers: business value, technical debt, licensing, compliance, team skills, timeline.
- Common pattern: rehost first, then optimize later ("move then improve").

**Follow-up:** *What containerization fixes did you do?* — For example externalizing config into ConfigMaps/Secrets, fixing file-system writes, adjusting health checks and JVM memory for container limits [use only what is true].

---

### Q63. How do you do wave planning for a migration?
**Answer (say this, 30–60 sec):** A wave is a group of applications that we migrate together. We group apps by dependencies, so tightly coupled systems move together, and by risk. The first wave is a pilot with simple, low-risk apps, to prove the landing zone, network, pipelines, and runbooks. Later waves get bigger and more critical. Each wave has a schedule, owners, a test plan, a cutover window agreed with the business, and a rollback plan. After each wave we do a retrospective and improve the runbook. In my project, I supported waves by preparing Terraform modules and Jenkins pipelines so each new app followed the same pattern.

**Key points / details:**
- Inputs: dependency map, business calendar (freeze periods, month-end in banking), team capacity.
- Pattern: pilot wave -> repeatable "factory" waves -> complex/critical apps last.
- Reusable assets: IaC modules, pipeline templates, Helm charts, checklists.
- Each wave: readiness review, test migration, UAT, go/no-go, cutover, hypercare.
- Track in a migration tracker or AWS Migration Hub.
- Keep waves small enough to roll back in one change window.

**Follow-up:** *What goes into hypercare?* — A period after cutover with extra monitoring, on-call support from app and platform teams, and quick fixes before handing over to BAU operations.

---

### Q64. What is AWS Application Migration Service (MGN) and how does it work?
**Answer (say this, 30–60 sec):** AWS MGN is the main AWS tool for rehost or lift-and-shift migrations. We install a replication agent on the source server, physical, VMware, or another cloud. It does continuous block-level replication to a lightweight staging area in AWS, so the source keeps running. When ready, we launch test instances, validate them, and then do the cutover: stop writes on the source, let final replication finish, and launch the cutover instances. Launch templates control instance type, subnet, and security groups. Downtime is usually only minutes, and post-launch actions can install agents or run scripts.

**Key points / details:**
- Replaced CloudEndure Migration; supports Windows and Linux.
- Staging area uses small replication servers and cheap EBS; production instances launch only at test/cutover.
- Needs network path from source to AWS (TCP 443 to MGN endpoint, TCP 1500 for replication).
- Test launch first, then mark ready for cutover, finalize cutover, archive source.
- Right-size instance types in launch templates instead of copying on-prem sizes.
- AWS Elastic Disaster Recovery uses similar technology for DR.

**Follow-up:** *Did you use MGN?* — Our apps were mostly replatformed to containers, so I worked more with container pipelines than MGN; but I understand the flow and it maps to rehost waves [adjust if you used it].

---

### Q65. How do you migrate databases with AWS DMS — full load plus CDC — and when do you need SCT?
**Answer (say this, 30–60 sec):** DMS moves data from a source database to a target with minimal downtime. It first does a full load of existing data, then change data capture — CDC — which reads the source transaction logs and applies ongoing changes, so the target stays in sync. At cutover we stop the application, wait until CDC lag is near zero, validate, and point the app to the new database. For homogeneous moves, like Oracle to Oracle, native tools may be better. For heterogeneous moves, like Oracle to PostgreSQL, we first convert the schema and code using AWS SCT or the newer DMS Schema Conversion in the console.

**Key points / details:**
- Components: replication instance (or DMS Serverless), source and target endpoints, replication tasks.
- CDC prerequisites: archive logs / binlog enabled with enough retention, supplemental logging for Oracle.
- DMS doesn't migrate everything: secondary indexes, triggers, stored procedures, sequences need separate handling.
- Use DMS data validation and row counts; monitor CDCLatencySource and CDCLatencyTarget.
- Large LOBs need special settings (limited LOB mode vs full LOB mode).
- Native alternatives: RDS snapshot import, pg_dump, Oracle Data Pump, native replication.

**Follow-up:** *What if CDC lag keeps growing?* — Check replication instance CPU/memory, target write throughput, and large transactions; scale the instance, split tables into parallel tasks, or tune batch apply.

---

### Q66. How do you move large amounts of data to the cloud — DataSync, Snowball, or network transfer?
**Answer (say this, 30–60 sec):** It depends on data size, available bandwidth, and timeline. First I calculate: how long would it take over our Direct Connect or VPN? If it fits the timeline, AWS DataSync is usually best — it is an agent-based managed service that copies NFS, SMB, HDFS, or object storage to S3, EFS, or FSx, with encryption, verification, and scheduling. For ongoing file sync or hybrid access, Storage Gateway. If the network is too slow for tens or hundreds of terabytes, offline devices like Snowball Edge were the classic choice, but AWS has restricted Snow Family availability, so I'd confirm current options first.

**Key points / details:**
- Quick math: 100 TB over 1 Gbps at full use is roughly 9–10 days, before overhead.
- DataSync: bandwidth throttling, incremental transfers, task reports, works over DX via private endpoints.
- Transfer Family for SFTP/FTPS partner feeds into S3.
- S3 Transfer Acceleration for long-distance uploads over the internet.
- Databases: use DMS or native tools, not file copy, for live data.
- Azure: Data Box, AzCopy; GCP: Storage Transfer Service, Transfer Appliance.

**Follow-up:** *How do you handle data that changes during the transfer?* — Do a bulk copy first, then incremental syncs, and a final short sync during the cutover window with writes frozen.

---

### Q67. How do you plan a migration cutover and a rollback?
**Answer (say this, 30–60 sec):** I write a detailed runbook with every step, owner, time, and validation check, and we rehearse it in a lower environment. Before cutover: data is in sync, DNS TTLs are lowered days in advance, monitoring and alerts are ready, and the business has signed off. During cutover: freeze changes, stop writes on source, final sync, switch DNS or load balancer, run smoke tests and business checks. We define clear go/no-go points and rollback triggers, for example failed critical transactions. Rollback means pointing traffic back to the source, which stays intact.

**Key points / details:**
- Rollback must be decided before the window, with a time limit ("point of no return").
- Plan for data written in the new environment if you roll back — reverse replication or reconciliation.
- Keep source systems read-only, not deleted, until hypercare ends.
- Communication plan: bridge call, status updates, stakeholder contacts.
- Smoke tests automated where possible; business users verify key journeys.
- Capture timings from rehearsals to size the change window realistically.

**Follow-up:** *What is a point of no return?* — The step after which rolling back costs more than fixing forward, usually once real customer writes start on the new system without reverse sync.

---

### Q68. How do you set up hybrid DNS between on-prem and AWS?
**Answer (say this, 30–60 sec):** In a hybrid setup, on-prem servers must resolve AWS private names, and AWS workloads must resolve on-prem names. On AWS I use Route 53 Resolver endpoints. An inbound endpoint gives IP addresses in the VPC that on-prem DNS servers forward to, for private hosted zones and VPC names. An outbound endpoint, with forwarding rules, sends queries for on-prem domains, like corp.bank.local, to the on-prem DNS servers. In multi-account setups, we create the endpoints in a central networking account and share the rules using AWS RAM. Connectivity goes over Direct Connect or VPN.

**Key points / details:**
- Inbound endpoint: on-prem conditional forwarders point to its IPs (UDP/TCP 53 allowed).
- Outbound endpoint + resolver rules: forward specific domains; share rules to spoke VPCs via RAM.
- Private hosted zones must be associated with each VPC that needs them (cross-account association possible).
- Place endpoints in at least two AZs for HA.
- Route 53 Resolver DNS Firewall can block malicious domains.
- Azure: Private DNS Resolver; GCP: Cloud DNS forwarding zones and inbound policies — concepts map directly.

**Follow-up:** *How do you debug a hybrid DNS failure?* — Test with dig/nslookup from both sides against the endpoint IPs, check security groups and on-prem firewalls for port 53, and check the rule is associated with the right VPC.

---

### Q69. What is a landing zone, and how do AWS Organizations and Control Tower help?
**Answer (say this, 30–60 sec):** A landing zone is a well-designed, secure, multi-account starting environment, so every new workload lands on the same foundation. AWS Organizations groups accounts into organizational units, gives consolidated billing, and lets us apply policies like SCPs. Control Tower automates the landing zone on top of Organizations: it creates a management account, a log archive account, and an audit account, sets up IAM Identity Center, CloudTrail and Config, and applies controls — preventive, detective, and proactive. Account Factory creates new accounts with baselines. Separate accounts give a strong blast-radius and billing boundary.

**Key points / details:**
- Typical OUs: Security, Infrastructure (network, shared services), Workloads (Prod, Non-Prod), Sandbox, Suspended.
- Controls: preventive (SCPs/RCPs), detective (AWS Config rules), proactive (CloudFormation hooks).
- Account Factory for Terraform (AFT) lets you vend accounts with Terraform pipelines.
- Centralize: logs in log archive, security tooling delegated to the audit/security account.
- Central networking: Transit Gateway, shared VPCs via RAM, central egress and inspection.
- Alternative: Landing Zone Accelerator on AWS for regulated industries.

**Follow-up:** *Why multiple accounts instead of one big account with VPCs?* — Accounts give hard isolation for IAM, quotas, billing, and blast radius, which VPCs alone cannot provide.

---

### Q70. What are SCPs and how are they different from IAM policies?
**Answer (say this, 30–60 sec):** Service Control Policies are guardrails in AWS Organizations, attached to the root, OUs, or accounts. They do not grant permissions; they only set the maximum allowed permissions. So an action works only if both the SCP allows it and an IAM policy grants it. They also apply to the account root user, but not to the management account. IAM policies grant permissions to users and roles. Common SCP examples: deny leaving the organization, deny disabling CloudTrail or GuardDuty, restrict regions, and deny creating IAM users with access keys.

**Key points / details:**
- Evaluation: explicit deny anywhere wins; then SCP allow + identity/resource policy allow + permission boundary.
- SCPs don't affect service-linked roles.
- Resource Control Policies (RCPs, since late 2024) set maximum permissions on resources, like S3 buckets, from any principal — useful for a data perimeter.
- Region restriction SCPs must exempt global services (IAM, CloudFront, Route 53, Support).
- Test SCPs in a sandbox OU first; a bad deny can break pipelines.
- Azure Policy and GCP Organization Policy play a similar guardrail role.

**Follow-up:** *What is a permissions boundary?* — An IAM feature that limits the maximum permissions an IAM user or role can have, often used to let developers create roles safely.

---

### Q71. How do Azure Management Groups/Policy and GCP folders/org policies compare to AWS?
**Answer (say this, 30–60 sec):** I have not worked hands-on with Azure or GCP, but the concepts map directly. In Azure, the hierarchy is tenant root, management groups, subscriptions, then resource groups. A subscription is roughly like an AWS account. Azure Policy assigns rules at any level, with effects like deny, audit, modify, or deployIfNotExists, and RBAC role assignments inherit down. In GCP, the hierarchy is organization, folders, projects, and resources. A project is like an AWS account. Organization Policies set constraints like allowed regions or no public IPs, and IAM inherits down the hierarchy.

**Key points / details:**
- AWS OU ≈ Azure management group ≈ GCP folder.
- AWS account ≈ Azure subscription ≈ GCP project.
- Azure landing zones: Cloud Adoption Framework reference architecture; Azure Policy initiatives group policies.
- GCP: org policy constraints (for example restrict resource locations, disable service account key creation).
- Detective vs preventive: Azure Policy can audit or deny; AWS splits this between SCPs and Config.
- Identity: Microsoft Entra ID for Azure, Cloud Identity/Google Workspace for GCP, IAM Identity Center for AWS.

**Follow-up:** *How would you learn Azure quickly?* — Map each AWS service I know to its Azure equivalent, build a small landing zone with Bicep or Terraform, and study for AZ-104 [honest framing].

---

### Q72. What is a good tagging strategy?
**Answer (say this, 30–60 sec):** Tags are key-value labels used for cost allocation, ownership, automation, and security. A good strategy is a small set of mandatory tags, with fixed names and allowed values, for example Environment, Application, Owner, CostCenter, and DataClassification. The key is enforcement, not just documentation. I put default tags in Terraform provider config, use tag policies in AWS Organizations to standardize values, use SCPs or Config rules to block or flag untagged resources, and activate cost allocation tags in Billing.

**Key points / details:**
- Terraform: provider `default_tags` block, plus module variables for app-specific tags.
- AWS tag policies standardize case and values; Config rule `required-tags` detects gaps.
- Cost allocation tags must be activated, and only apply going forward.
- Tags drive automation: backup plans, instance scheduler, patch groups.
- ABAC: IAM conditions on `aws:ResourceTag` and `aws:PrincipalTag`.
- Don't put secrets or sensitive data in tags.

**Follow-up:** *What about resources that can't be tagged?* — Use account-level separation and cost categories to allocate them, for example shared networking split by usage.

---

### Q73. How do you handle encryption at rest and in transit?
**Answer (say this, 30–60 sec):** At rest, I encrypt everything by default: EBS, S3, RDS, EFS, snapshots, and backups, using KMS keys. For sensitive or regulated data, I use customer-managed keys so we control key policies, rotation, and audit. In transit, I use TLS 1.2 or higher everywhere: ACM certificates on load balancers and CloudFront, TLS from the load balancer to the backend where required, enforced SSL on databases, and S3 bucket policies that deny non-HTTPS requests. Inside Kubernetes, a service mesh can add mutual TLS between services. For banking, end-to-end encryption is usually a compliance requirement.

**Key points / details:**
- Enable EBS encryption by default per region; S3 encrypts new objects with SSE-S3 by default since 2023.
- S3 policy condition `aws:SecureTransport = false` -> Deny.
- RDS: encryption must be set at creation; to encrypt an existing DB, copy an encrypted snapshot and restore.
- ACM public certs are free and auto-renew; ACM Private CA for internal certificates.
- Use TLS security policies on ALB/NLB that disable old protocols.
- Client-side encryption for extra-sensitive fields (AWS Encryption SDK).

**Follow-up:** *Who can decrypt the data?* — Only principals allowed by both the KMS key policy and IAM; that is why key policies are a strong control for sensitive data.

---

### Q74. How does KMS work — envelope encryption, key types, rotation? How do Key Vault and Cloud KMS compare?
**Answer (say this, 30–60 sec):** KMS stores keys in HSMs and the key material never leaves. It uses envelope encryption: KMS generates a data key, the service encrypts data with that data key, and stores the data key encrypted by the KMS key. To read, it asks KMS to decrypt the data key. This is fast and scales because big data never goes to KMS. Key types are AWS-owned, AWS-managed, and customer-managed keys. Customer-managed keys give key policies, grants, automatic rotation, and CloudTrail audit of every use. Azure Key Vault and Google Cloud KMS do the same job; concepts map directly.

**Key points / details:**
- Automatic rotation for customer-managed symmetric keys: yearly by default, configurable period; old material is kept so old data still decrypts.
- Key policy is the primary access control; IAM only works if the key policy allows it.
- Multi-Region keys for cross-region DR of encrypted data.
- Imported key material (BYOK) and CloudHSM / external key store for strict compliance.
- Deleting a key has a 7–30 day waiting period — deletion means data loss.
- Azure Key Vault also stores secrets and certificates; Managed HSM for FIPS 140-3 Level 3 needs.

**Follow-up:** *How do you share an encrypted snapshot cross-account?* — Use a customer-managed key, allow the other account in the key policy, then share the snapshot; AWS-managed keys cannot be shared.

---

### Q75. How do you manage secrets in the cloud?
**Answer (say this, 30–60 sec):** Secrets like DB passwords, API keys, and certificates should never be in code, images, or plain environment files. I store them in a managed service — AWS Secrets Manager or SSM Parameter Store SecureString, Azure Key Vault, or Google Secret Manager — encrypted with KMS. Applications get them at runtime using their IAM role, not static keys. In Kubernetes, I use External Secrets Operator or the Secrets Store CSI driver to sync from Secrets Manager, with IRSA or Pod Identity. Secrets Manager can rotate database passwords automatically. In pipelines, I use Jenkins credentials and scanning tools like gitleaks to catch leaks before merge.

**Key points / details:**
- Secrets Manager: rotation with Lambda, cross-account access via resource policy, per-secret cost.
- Parameter Store: cheaper, good for config and simple secrets; no built-in rotation.
- Prefer short-lived credentials: IAM roles, OIDC federation for CI (GitHub Actions/Jenkins to AWS), RDS IAM auth.
- Kubernetes Secrets are only base64 by default — enable envelope encryption with KMS on EKS.
- Audit secret access through CloudTrail.
- Pre-commit and pipeline secret scanning; rotate anything that leaked.

**Follow-up:** *How do apps pick up a rotated secret?* — Cache with a short TTL and refetch, or reload on authentication failure; External Secrets can refresh and trigger a rolling restart.

---

### Q76. How do you design network security in a cloud VPC?
**Answer (say this, 30–60 sec):** I use defense in depth. First, segmentation: public subnets only for load balancers and NAT, private subnets for apps, isolated subnets for databases. Security groups are stateful and act at the instance or ENI level, and I reference other security groups instead of CIDRs. NACLs are stateless subnet-level rules, used as a coarse extra layer. For AWS service access, I use VPC endpoints so traffic stays private. For inspection, AWS Network Firewall in a central egress VPC via Transit Gateway. Admin access goes through SSM Session Manager, not open SSH. VPC Flow Logs give visibility.

**Key points / details:**
- Security groups: allow rules only, stateful; NACLs: allow and deny, stateless, need ephemeral return ports.
- Gateway endpoints (S3, DynamoDB) are free; interface endpoints (PrivateLink) cost per hour per AZ and per GB.
- PrivateLink to expose services across accounts without VPC peering.
- No 0.0.0.0/0 on SSH/RDP; remove bastions where possible.
- Kubernetes: network policies and security groups for pods.
- Azure NSGs/Private Endpoints and GCP firewall rules/Private Service Connect — concepts map directly.

**Follow-up:** *Security group vs NACL for blocking one bad IP?* — Use a NACL deny rule or WAF IP set, because security groups cannot deny.

---

### Q77. How do you protect against web attacks and DDoS?
**Answer (say this, 30–60 sec):** For DDoS, AWS Shield Standard is free and automatically protects against common network and transport layer attacks on CloudFront, Route 53, and load balancers. Shield Advanced adds tailored detection, DDoS response team support, cost protection, and L7 mitigation, which matters for critical banking apps. For application attacks, I put AWS WAF on CloudFront, ALB, or API Gateway, with AWS Managed Rules for OWASP risks like SQL injection and XSS, rate-based rules, IP reputation lists, and geo rules. Architecture also helps: CloudFront in front, auto scaling, and hiding origins so attackers can't bypass the edge.

**Key points / details:**
- WAF rule groups: Core rule set, Known bad inputs, SQL database, Bot Control, Account Takeover Prevention.
- Start rules in Count mode, check logs, then switch to Block to avoid false positives.
- Restrict ALB to CloudFront using the AWS-managed prefix list and a custom header.
- Rate-based rules for login and API endpoints.
- WAF logs to S3/CloudWatch/Firehose for analysis.
- Azure: Front Door/App Gateway WAF and DDoS Protection; GCP: Cloud Armor.

**Follow-up:** *How do you handle a WAF false positive?* — Find the rule ID in WAF logs, then add a scoped exclusion or override for that rule on that path instead of disabling the whole rule group.

---

### Q78. What are GuardDuty, Security Hub, and their Azure/GCP equivalents?
**Answer (say this, 30–60 sec):** GuardDuty is AWS's managed threat detection. It analyzes CloudTrail, VPC Flow Logs, DNS logs, and optional sources like EKS audit logs, S3 data events, RDS logins, and runtime monitoring, to find things like crypto mining, credential misuse, or calls from known bad IPs. Security Hub is the central place for security posture: it aggregates findings from GuardDuty, Inspector, Macie, Config, and partners, and checks against standards like CIS, AWS Foundational Security Best Practices, and PCI DSS. In Azure, Microsoft Defender for Cloud covers both roles; in GCP, Security Command Center does.

**Key points / details:**
- Enable org-wide with a delegated administrator account (the audit/security account).
- GuardDuty Extended Threat Detection correlates signals into attack sequences.
- Inspector: vulnerability scanning for EC2, ECR images, and Lambda; Macie: sensitive data discovery in S3.
- Detective helps investigate; Config tracks resource configuration history.
- Automate response: EventBridge rule on findings -> Lambda/SSM runbook or ticket.
- Tune and suppress noisy findings so real alerts get attention.

**Follow-up:** *What would you do with a high-severity GuardDuty finding on an EC2 instance?* — Isolate it with a restrictive security group, snapshot disks for forensics, check the IAM role usage in CloudTrail, then rebuild from a clean image.

---

### Q79. How do you meet compliance like PCI-DSS for banking workloads, and handle data residency?
**Answer (say this, 30–60 sec):** First, cloud compliance is a shared responsibility. AWS is PCI DSS certified for the infrastructure, and we can get the reports from AWS Artifact, but we are responsible for our configuration. For PCI DSS, now version 4.0.1, the key is to reduce scope: isolate the cardholder data environment in separate accounts and VPCs, tokenize card data, encrypt everything, enforce MFA and least privilege, log centrally and retain logs, scan for vulnerabilities, and review regularly. For data residency, I restrict regions with SCPs, keep backups and replicas in allowed regions, and check where managed services store data.

**Key points / details:**
- PCI DSS v4.0 future-dated requirements became mandatory from 31 March 2025.
- Use Security Hub PCI DSS standard and Config conformance packs as continuous evidence.
- Logging: CloudTrail org trail, immutable storage (S3 Object Lock) in the log archive account.
- Segmentation testing proves the CDE is isolated.
- Data residency: region-deny SCPs, watch global services and cross-region replication, local regulator rules (for example RBI data localisation in India).
- Policy as code in pipelines (Checkov, tfsec/Trivy, OPA) to stop non-compliant infra before deploy.

**Follow-up:** *What is your role as a cloud engineer in an audit?* — Provide evidence quickly — configs, logs, access reviews, pipeline approvals — ideally from automated reports, not screenshots.

---

### Q80. Terraform vs CloudFormation vs ARM/Bicep vs Pulumi — how do you choose?
**Answer (say this, 30–60 sec):** All are infrastructure as code. Terraform is multi-cloud, uses HCL, has a big provider ecosystem, and needs state management. Since 2023 it uses the BSL license, and OpenTofu is the open-source fork. CloudFormation is AWS-native, state is managed by AWS, it has stack rollback, StackSets, and is used by Service Catalog and Control Tower. ARM templates are Azure's native JSON, and Bicep is a cleaner language on top of ARM. Pulumi uses real programming languages like Python or TypeScript.

**Key points / details:**
- Choose Terraform for multi-cloud or multi-vendor (Kubernetes, Vault, DNS providers) in one workflow.
- Choose CloudFormation/CDK when AWS-only, deep integration, or org mandates (Service Catalog, StackSets).
- Bicep: no state file, Azure-native, day-zero support for new Azure features.
- Pulumi/CDK: loops, testing, abstractions in a general-purpose language; higher risk of over-complex code.
- Whatever the tool: version control, code review, plan before apply, policy checks, pipeline-only applies.
- Avoid managing the same resource with two tools.

**Follow-up:** *Why use Service Catalog with CloudFormation?* — It lets app teams launch pre-approved, compliant products (like a standard S3 bucket or RDS) without needing broad IAM permissions.

---

### Q81. How do you structure Terraform modules and manage state safely?
**Answer (say this, 30–60 sec):** I write small, reusable modules — for example VPC, EKS, RDS, S3 — with clear inputs, outputs, sensible secure defaults, and versions pinned by Git tag or registry version. Environments call these modules from separate root configurations, so dev, test, and prod have separate state files. State is remote: an S3 backend with encryption, versioning, and locking. Since Terraform 1.10, the S3 backend supports native locking with a lock file, and DynamoDB locking is deprecated. State contains secrets, so access is restricted.

**Key points / details:**
- Split state by environment and by layer (network, platform, apps) to reduce blast radius.
- Pin provider and module versions; use `terraform.lock.hcl`.
- Use `moved` and `import` blocks for refactoring and adopting existing resources, not manual state edits.
- Never commit `.tfstate` or `.tfvars` with secrets.
- Run `fmt`, `validate`, tflint, and Checkov/Trivy in CI; post plan output to the PR.
- Workspaces are fine for identical copies; separate directories are clearer for real environment differences.

**Follow-up:** *What if the state lock is stuck?* — First confirm no apply is really running; then use `terraform force-unlock <LOCK_ID>` carefully.

---

### Q82. How do you run IaC through pipelines and handle drift?
**Answer (say this, 30–60 sec):** Changes go through Git: a pull request triggers format, validate, security scans, and a plan, and reviewers approve the plan. After merge, the pipeline applies with a role that has the needed permissions — people don't apply from laptops in production. Drift happens when someone changes a resource in the console. I detect it with a scheduled plan job that alerts when the plan is not empty, or CloudFormation drift detection, and AWS Config for configuration changes. Then we either bring the change into code or revert it.

**Key points / details:**
- Use OIDC or instance roles for pipeline credentials instead of long-lived keys.
- Separate plan and apply roles; save the plan file and apply exactly that plan.
- Manual approval for production; auto-apply allowed for dev.
- Restrict console write access in prod with SCPs/IAM; break-glass role for emergencies.
- `terraform plan -detailed-exitcode` returns 2 when changes exist — good for drift jobs.
- Tools: Atlantis, Terraform Cloud/HCP, Spacelift, env0, or plain Jenkins/GitHub Actions.

**Follow-up:** *How do you handle an emergency console fix?* — Allow it via break-glass, log it, then raise a PR the same day to bring code in line so the next apply doesn't revert it.

---

### Q83. How do you approach cost optimization, starting with right-sizing?
**Answer (say this, 30–60 sec):** I start with visibility: Cost Explorer, Cost and Usage Reports, and tags, to know who spends what. Then quick wins: delete idle resources like unattached EBS volumes, old snapshots, unused Elastic IPs and load balancers, and stop non-prod at night. Then right-sizing: use Compute Optimizer and CloudWatch metrics, including memory through the CloudWatch agent, to find over-provisioned instances, and move to newer generations or Graviton where the app supports it. In Kubernetes, right-size pod requests, because over-requesting wastes nodes. Only after right-sizing do I buy commitments, so we don't commit to waste.

**Key points / details:**
- Order: visibility -> remove waste -> right-size -> commitments -> architecture changes.
- Compute Optimizer covers EC2, ASG, EBS, Lambda, ECS on Fargate, RDS.
- Graviton generally gives better price-performance; test for compatibility (ARM images).
- Kubernetes: tools like Kubecost/OpenCost, VPA recommendations, Karpenter consolidation.
- Schedule dev/test shutdown (Instance Scheduler, or scale node groups to zero).
- Storage: gp2 -> gp3 migration is usually cheaper with configurable IOPS.


---

### Q84. Explain Reserved Instances, Savings Plans, and Spot. When do you use each?
**Answer (say this, 30–60 sec):** On-demand is flexible but the most expensive. Savings Plans are a commitment to spend a fixed amount per hour for one or three years. Compute Savings Plans are the most flexible: they apply across instance families, regions, Fargate, and Lambda. EC2 Instance Savings Plans give a bigger discount but are tied to a family in a region. Reserved Instances are still used for services like RDS, ElastiCache, OpenSearch, and Redshift. Spot uses spare capacity at a big discount but can be interrupted with a two-minute warning, so it is for fault-tolerant work like batch, CI runners, or stateless Kubernetes nodes.

**Key points / details:**
- Cover the steady baseline with commitments; cover peaks with on-demand or Spot.
- Use Cost Explorer recommendations and coverage/utilization reports; buy in steps.
- Commitments are shared across the organization by default (can be restricted).
- Spot best practice: diversify instance types and AZs, use capacity-optimized allocation, handle interruptions.
- Karpenter and ASG mixed instances policies support Spot plus on-demand.
- Azure: Reservations, Savings Plan for compute, Spot VMs; GCP: committed use discounts, sustained use discounts, Spot VMs.

**Follow-up:** *What is the risk of commitments?* — If you migrate, modernize, or shrink, you may pay for unused commitment; so commit only to a well-understood baseline.

---

### Q85. How do you optimize storage costs with tiering and lifecycle policies?
**Answer (say this, 30–60 sec):** Not all data needs fast, expensive storage. In S3, I use storage classes: Standard for hot data, Intelligent-Tiering when access patterns are unknown, Standard-IA for infrequent access, and Glacier Instant, Flexible, or Deep Archive for archives. Lifecycle rules move objects between classes after a number of days and delete old versions and incomplete multipart uploads. For block storage, move gp2 to gp3, delete unattached volumes, and manage snapshot retention with Data Lifecycle Manager or AWS Backup. For banking, retention rules come from compliance, so lifecycle policies must match the retention policy.

**Key points / details:**
- IA and Glacier classes have minimum storage duration and retrieval charges — don't use for frequently read data.
- Small objects (under 128 KB) are not auto-tiered by Intelligent-Tiering.
- Versioned buckets: add noncurrent version expiration, or costs grow silently.
- S3 Storage Lens shows usage and optimization opportunities across accounts.
- S3 Object Lock for WORM compliance retention.
- Logs: set CloudWatch Logs retention instead of "never expire"; archive to S3.

**Follow-up:** *Why did S3 costs rise after enabling versioning?* — Every overwrite or delete keeps old versions; add lifecycle rules to expire noncurrent versions.

---

### Q86. Why are data egress and NAT gateway costs often a surprise, and how do you reduce them?
**Answer (say this, 30–60 sec):** Data transfer is easy to forget. Data going out to the internet is charged, cross-region transfer is charged, and even cross-AZ traffic is charged in both directions. NAT gateways charge per hour and per GB processed, so if private workloads pull images or talk to S3 through NAT, the bill grows fast. To reduce it: add free gateway endpoints for S3 and DynamoDB, interface endpoints for heavily used services like ECR, use CloudFront for internet delivery, keep chatty services in the same AZ where safe, and cache container images. Also, public IPv4 addresses are charged hourly since February 2024.

**Key points / details:**
- Inbound data from the internet is generally free; outbound is not.
- Find the source: Cost Explorer usage types (NatGateway-Bytes, DataTransfer-Regional-Bytes), VPC Flow Logs.
- ECR pulls through NAT are a classic cost leak on EKS — use ECR interface endpoints and S3 gateway endpoint.
- Topology-aware routing in Kubernetes can reduce cross-AZ traffic.
- Balance: one NAT per AZ costs more hourly but avoids cross-AZ charges and single-AZ failure.
- Direct Connect has lower outbound data rates than internet egress for hybrid flows.

**Follow-up:** *Do interface endpoints always save money?* — No, they have hourly and per-GB charges per AZ; they save money only when traffic volume through NAT is high enough.

---

### Q87. How do you set up budgets, anomaly detection, and showback/chargeback (FinOps)?
**Answer (say this, 30–60 sec):** FinOps means engineering, finance, and business share responsibility for cloud cost. Practically, I set AWS Budgets per account, team, or tag, with alerts at thresholds like 80 and 100 percent of forecast, sent to email, Slack, or SNS. Budget actions can even apply a restrictive policy in sandbox accounts. Cost Anomaly Detection uses machine learning to flag unusual spend by service, account, or cost category, so we catch spikes in days, not at month end. For showback, I use tags and cost categories to show each team its spend in dashboards; chargeback actually bills it back to their cost center.

**Key points / details:**
- Data: Cost and Usage Report 2.0 / Data Exports to S3, query with Athena, visualize in QuickSight or CUDOS dashboards.
- Cost categories group accounts/tags into business units; split shared costs fairly.
- Unit economics: cost per transaction or per customer is more useful than total spend.
- Review commitments coverage and utilization monthly.
- FOCUS is the FinOps Foundation's open billing data format, supported by major clouds.
- Azure Cost Management + Budgets; GCP Budgets and billing export to BigQuery.

**Follow-up:** *Showback or chargeback first?* — Showback first, to build trust in the data and tagging; move to chargeback once allocation is accurate.

---

### Q88. Scenario: An EC2 instance in a private subnet cannot reach the internet. How do you troubleshoot?
**Answer (say this, 30–60 sec):** First I confirm scope: one instance or all instances in the subnet, and is it DNS or connectivity — I test with curl to an IP and to a hostname. Then I follow the path. Route table of the subnet: is there a 0.0.0.0/0 route to a NAT gateway? Is the NAT gateway available and in a public subnet, and does that public subnet route 0.0.0.0/0 to an internet gateway? Then security group outbound rules, and NACLs on both subnets, including ephemeral return ports. Then the OS: proxy settings, local firewall. VPC Reachability Analyzer checks the path automatically, and Flow Logs show accepts or rejects.

**Key points / details:**
- Public subnet instance? It needs a public IP or Elastic IP plus IGW route; private needs NAT.
- NAT gateway needs an Elastic IP (public NAT) and must be in a public subnet.
- NACLs are stateless: allow outbound 443 and inbound 1024–65535 return traffic.
- DNS: check VPC `enableDnsSupport`, DHCP options, Route 53 Resolver rules or DNS Firewall.
- Corporate setups may force egress through Transit Gateway to a central firewall — check TGW route tables and firewall rules.
- If only AWS APIs are needed, add VPC endpoints instead of internet access.

**Follow-up:** *Instance can't be reached by SSM Session Manager?* — Needs the SSM agent, an instance profile with AmazonSSMManagedInstanceCore, and a path to SSM endpoints via NAT or the ssm, ssmmessages, and ec2messages interface endpoints.

---

### Q89. Scenario: Users say the website is slow. What do you do?
**Answer (say this, 30–60 sec):** First mitigate if it is serious: check dashboards and recent changes, and if a deploy just happened, roll back. Then investigate layer by layer. Is it all users or one region? CloudFront metrics and cache hit ratio. ALB: TargetResponseTime, 5xx, surge queue, unhealthy targets. App: CPU, memory, garbage collection, thread pools, pod throttling, APM traces to find the slow call. Database: slow query logs, Performance Insights, connections, locks, IOPS limits or burst credits. Then fix the root cause, like a missing index, scaling, or caching. Prevent with SLO-based alerts, load tests, and capacity planning.

**Key points / details:**
- Compare to baseline: p50 vs p99 latency, when did it start, what changed (deploy, traffic, data growth).
- Burstable instances (T family) or gp2 volumes can run out of credits and slow down.
- Downstream dependencies: third-party APIs, DNS, NAT, timeouts without circuit breakers.
- Kubernetes: CPU throttling from low limits, HPA at max replicas, node pressure.
- Front-end: large assets, no compression, no CDN caching.

**Follow-up:** *What metric best shows user experience?* — Latency percentiles (p95/p99) and error rate from the user side, using synthetic checks or real user monitoring, not just server CPU.

---

### Q90. Scenario: An application gets "Access Denied" on S3. How do you debug it?
**Answer (say this, 30–60 sec):** First I check which identity is actually making the call — with `aws sts get-caller-identity` or the CloudTrail event — because often it's a different role than expected. Then I check every layer of policy: the IAM policy on the role, the bucket policy, S3 Block Public Access, any SCP or RCP in the organization, a permissions boundary, VPC endpoint policies if traffic goes through an endpoint, and the KMS key policy if the objects are encrypted with a customer-managed key. Cross-account access needs permission on both sides. An explicit deny anywhere wins. I fix the narrowest policy and test.

**Key points / details:**
- Error messages now often include which policy type denied (SCP, identity policy, resource policy) — read it.
- KMS: role needs kms:Decrypt (and GenerateDataKey for writes), and the key policy must allow it.
- Object Ownership: with "bucket owner enforced", ACLs are disabled; old ACL-based access stops working.
- Check correct resource ARNs: `arn:aws:s3:::bucket` for ListBucket vs `arn:aws:s3:::bucket/*` for objects.
- Bucket policies with `aws:SourceVpce` or `aws:SecureTransport` conditions can deny unexpectedly.
- Tools: IAM Policy Simulator, IAM Access Analyzer.

**Follow-up:** *Why does a missing object return 403 instead of 404?* — Without s3:ListBucket permission, S3 returns 403 for non-existent keys so it doesn't reveal what exists.

---

### Q91. Scenario: The cloud bill suddenly spiked. What do you do?
**Answer (say this, 30–60 sec):** First, find what changed: in Cost Explorer, group by service, account, region, and usage type, and compare daily. Cost Anomaly Detection may already point to the root cause. If the spike is still growing, mitigate first — for example scale down a runaway Auto Scaling group, stop an unknown resource, or fix a looping Lambda. Also check security: unknown instances in unused regions can mean compromised credentials and crypto mining, so check GuardDuty and CloudTrail. Then fix the root cause, like NAT traffic, logs without retention, or a missing lifecycle rule. Prevent with budgets, anomaly alerts, tagging, and region-restriction SCPs.

**Key points / details:**
- Usual suspects: NAT gateway data, cross-AZ traffic, CloudWatch Logs ingestion, debug logging left on, forgotten test clusters, large GPU instances.
- Use CloudTrail to see who created the resource and when.
- Lambda/SQS loops, or S3 event triggers writing back to the same bucket.
- Check commitments that expired — on-demand costs return silently.
- Open an AWS Support case if fraud is suspected; AWS may help with charges.
- Write a short RCA and add a guardrail so it can't repeat.

**Follow-up:** *How do you stop crypto-mining in unused regions?* — Use an SCP that denies all actions outside approved regions (with exemptions for global services) and enable GuardDuty in all regions.

---

### Q92. Scenario: A whole AWS region is having an outage. What do you do?
**Answer (say this, 30–60 sec):** First I confirm it: AWS Health Dashboard, our own monitoring, and whether it affects our services or just one AZ. Then I follow the DR runbook. If we have a DR region with pilot light or warm standby, we decide with the incident commander and business whether to fail over, based on RTO and expected recovery. Failover: promote the database in the DR region, for example Aurora Global Database failover, scale up compute, and switch traffic with Route 53 — ideally using pre-tested data-plane controls like Route 53 ARC, not control-plane actions in the failing region. Communicate status throughout. Afterwards, plan the failback and review.

**Key points / details:**
- Decide failover criteria in advance; failing over has data-loss risk equal to replication lag (RPO).
- Avoid depending on the impacted region's control plane during failover; Route 53 health checks are data plane.
- Make sure DR region has quotas, AMIs/images, secrets, KMS multi-region keys, and IaC ready.
- Pipelines and artifact repos must work from the DR region too.
- Failback is a planned activity: resync data back, then switch in a maintenance window.
- If no DR exists: communicate, wait, and use the incident to justify the right DR investment.

**Follow-up:** *How do you know DR will work?* — Only by testing it regularly with real failover drills and measuring the achieved RTO/RPO against targets.

---

### Q93. Scenario: AWS access keys were leaked on GitHub. What do you do?
**Answer (say this, 30–60 sec):** I treat it as a security incident and act fast. Mitigate: deactivate the access key immediately, then delete it after creating a replacement if needed, and if the user had high privileges, also revoke active sessions. AWS often detects public leaks and attaches a quarantine policy, but I don't rely on that. Investigate: in CloudTrail, check everything done with that key ID — new IAM users, roles, keys, instances in any region, data access in S3. Remove anything the attacker created. Fix: remove the secret from Git history and rotate other secrets that were nearby. Prevent: no long-lived keys, use roles and OIDC, secret scanning, and SCP guardrails.

**Key points / details:**
- Commands: `aws iam update-access-key --status Inactive`, then `delete-access-key`.
- For roles, revoke sessions issued before now (IAM console "Revoke active sessions" adds a deny on older tokens).
- Check all regions — attackers often launch instances in unused regions.
- GuardDuty findings and Cost Explorer help find attacker activity.
- Removing from Git history isn't enough — assume the key is compromised forever.
- Enable GitHub secret scanning/push protection and pre-commit hooks (gitleaks).

**Follow-up:** *Why prefer OIDC for CI/CD?* — The pipeline gets short-lived credentials per run by assuming a role, so there are no static keys to leak.

---

### Q94. Scenario: The database is running out of connections. How do you handle it?
**Answer (say this, 30–60 sec):** First mitigate: check the DatabaseConnections metric and what is connecting. If the app is down, I can kill idle or stuck sessions, and temporarily scale down a runaway consumer, or scale up the DB instance because max_connections depends on instance memory. Then investigate: did we just scale out pods or Lambdas, each with its own pool? Is there a connection leak, or long-running queries holding connections? Fix: right-size each app's pool so pods times pool size stays below the limit, add RDS Proxy or PgBouncer for pooling, and fix leaks. Prevent with alarms at around 80 percent of max connections.

**Key points / details:**
- Formula check: replicas × pool size per replica × services < max_connections (minus admin reserve).
- RDS Proxy: pooling and multiplexing, faster failover, IAM auth; ideal for Lambda.
- PostgreSQL: check `pg_stat_activity` for idle in transaction; MySQL: `SHOW PROCESSLIST`.
- Set timeouts: idle connection timeout, statement timeout, pool max lifetime.
- Raising max_connections too much costs memory and can hurt performance.
- HPA max replicas should consider DB limits, not just CPU.

**Follow-up:** *Why do Lambdas cause this?* — Each concurrent Lambda environment may open its own connection, so a traffic burst creates hundreds of connections; RDS Proxy shares them.

---

### Q95. Scenario: You need to migrate a legacy monolith to the cloud. How would you approach it?
**Answer (say this, 30–60 sec):** I don't start with a big rewrite. First, assess: dependencies, state, data size, compliance, and the business goal — speed, cost, or agility. Usually step one is rehost or replatform: containerize the monolith, run it on EKS or ECS with a managed database like RDS, externalize config and sessions, and set up CI/CD and monitoring. That gets value quickly with low risk. Then modernize gradually with the strangler fig pattern: put a router or API gateway in front, and move one capability at a time into a new service, until the monolith shrinks. This was close to our banking approach — replatform to EKS/OpenShift and RDS first.

**Key points / details:**
- Containerization issues: local file writes, hard-coded IPs/hostnames, config files baked in, JVM memory vs container limits, long startup needing proper probes.
- Database often the hardest part — don't split it too early; use DMS for migration.
- Strangler fig: route by path or feature; keep data consistency in mind (events, CDC).
- Build observability before splitting, so you can compare behavior.
- Plan cutover and rollback per step; feature flags help.
- Avoid a "distributed monolith" — services that must deploy together.

**Follow-up:** *When is a full rewrite justified?* — Rarely; only when the platform is unsupported, the code can't be maintained, and the business accepts the time and risk.

---

### Q96. Scenario: Design a system for 1 million users.
**Answer (say this, 30–60 sec):** First I ask about the requirements: 1 million registered or concurrent users, read-heavy or write-heavy, latency targets, regions, and compliance. Then a typical design: Route 53 and CloudFront with WAF at the edge, serving static content from S3. An ALB or API Gateway in front of stateless services on EKS, ECS, or Lambda, with auto scaling across three AZs. Caching with ElastiCache to protect the database. Data in Aurora with read replicas, or DynamoDB for high-scale key-value access. Async work through SQS or EventBridge. Observability, load testing, and IaC from day one. Later, multi-region if needed.

**Key points / details:**
- Estimate load: daily active users, peak requests per second, data growth — do back-of-envelope numbers aloud.
- Read-heavy: CDN + cache + read replicas; write-heavy: queue writes, partition data, DynamoDB.
- Stateless app tier; sessions in Redis or tokens (JWT).
- Protect dependencies: timeouts, retries with backoff and jitter, circuit breakers, rate limiting.
- Check service quotas and pre-scale for known events.
- Cost awareness: Spot for stateless workers, commitments for baseline.

**Follow-up:** *What fails first as you grow?* — Usually the relational database (connections, writes, hot rows), so caching, pooling, and splitting reads/writes come early.

---

### Q97. Scenario: Applications on AWS cannot reach an on-prem system over hybrid connectivity. How do you troubleshoot?
**Answer (say this, 30–60 sec):** First scope: all apps or one, all on-prem destinations or one, and did anything change recently? Then check the path step by step. Is the Direct Connect virtual interface or VPN tunnel up, and is BGP established? Are the right prefixes being advertised and received on both sides? Next, AWS routing: subnet route tables to the Transit Gateway or virtual private gateway, TGW route tables and attachments, and route propagation. Then security: security groups, NACLs, and on-prem firewalls. Also DNS, because the name may resolve wrong. Reachability Analyzer and Flow Logs show where packets stop.

**Key points / details:**
- Check overlapping CIDRs — a common cause of asymmetric or wrong routing.
- BGP: prefix limits on DX (too many routes drops the session), AS path, more specific routes win.
- VPN: two tunnels per connection; check both, and Phase 1/2 settings, DPD.
- Asymmetric routing through stateful firewalls drops return traffic.
- MTU: DX supports jumbo frames on some paths; VPN needs lower MTU — large packets may fail while ping works.
- Mitigate: fail over to backup VPN if DX is down; prevent with redundant DX connections and monitoring of tunnel/BGP state.

**Follow-up:** *Ping works but the app fails — why?* — Likely a port blocked by firewall or security group, MTU/fragmentation problems, TLS/certificate issues, or DNS resolving to a different IP.

---

### Q98. Scenario: A migration cutover failed in the middle of the night. What do you do?
**Answer (say this, 30–60 sec):** First, follow the runbook's go/no-go rules — don't improvise under pressure. If we are still before the point of no return and the issue can't be fixed within the agreed time box, we roll back: point DNS or load balancer back to the source, re-enable writes on source, verify the old system works, and confirm with business users. If we are past that point, we fix forward with the right people on the bridge. Then investigate calmly: logs, the timeline, what was different from the rehearsal. Fix and re-plan the cutover. Prevent with better rehearsals, automated checks, and clear rollback triggers.

**Key points / details:**
- Common causes: missed dependency, firewall rules, DNS TTL not lowered, data sync lag, wrong config/secret, certificate issues, performance at real load.
- Reconcile any data written to the target before rollback.
- Keep a timeline during the incident for the RCA.
- Communicate early to stakeholders, even with partial information.
- Blameless post-mortem with owners and dates for each action.

**Follow-up:** *How do you decide between rollback and fix forward?* — Based on the pre-agreed time box, customer impact, data risk, and whether the root cause is understood; if not understood, roll back.

---

### Q99. Scenario: An auditor asks for evidence that your cloud environment is compliant. How do you respond?
**Answer (say this, 30–60 sec):** First, I clarify scope: which standard — PCI DSS, SOC 2, ISO 27001, or a regulator — which accounts and applications, and which time period. Then I collect evidence from automated sources rather than screenshots: AWS Artifact for AWS's own certifications, Security Hub and Config conformance pack reports, CloudTrail logs, IAM access reviews and Access Analyzer findings, encryption settings, backup reports from AWS Backup Audit Manager, and pipeline records showing approvals and IaC history. AWS Audit Manager can map evidence to frameworks automatically. If we find gaps, we document them honestly with a remediation plan and dates.

**Key points / details:**
- Shared responsibility: AWS reports cover the cloud; we prove our configuration in the cloud.
- Change management evidence: Git PRs, approvals, Jenkins/CI logs, change tickets.
- Access evidence: IAM Identity Center assignments, MFA enforcement, quarterly reviews, break-glass usage logs.
- Logging evidence: org trail, log retention, Object Lock, alerting on critical events.
- Never alter or backfill evidence; provide read-only access when appropriate.
- Continuous compliance makes audits routine instead of a fire drill.

**Follow-up:** *What if you find a non-compliant resource during the audit?* — Report it, assess risk, fix or add a compensating control quickly, and add a guardrail so it can't happen again.

---

### Q100. Scenario: Design a secure, compliant cloud platform for a bank moving many applications from on-prem.
**Answer (say this, 30–60 sec):** I would start with a landing zone: AWS Organizations and Control Tower, with OUs for security, infrastructure, prod, non-prod, and sandbox, plus log archive and audit accounts. Guardrails with SCPs and RCPs: approved regions only, no disabling of CloudTrail, GuardDuty, or Config. Identity through IAM Identity Center federated with the corporate IdP and MFA. Central networking: Transit Gateway, Direct Connect with VPN backup, central inspection with Network Firewall, hybrid DNS. Security: KMS customer-managed keys, Secrets Manager, Security Hub with PCI standards, GuardDuty everywhere. Then a migration factory: IaC modules, pipeline templates, and wave plans, with DR and cost controls built in.

**Key points / details:**
- Account vending via Account Factory or AFT with baseline IaC (VPC, roles, logging, tags).
- Platform: EKS/OpenShift with standard Helm charts, IRSA/Pod Identity, image scanning, signed images.
- Data: RDS/Aurora Multi-AZ, encrypted, backups cross-account and cross-region per DR targets.
- Policy as code in pipelines; no console changes in prod; break-glass process.
- Observability: centralized logs, metrics, traces, and alerting tied to SLOs.
- FinOps from day one: mandatory tags, budgets, anomaly detection, commitments after right-sizing.

**Follow-up:** *What would you build first?* — The landing zone, connectivity, and identity, because every migration wave depends on them; then a pilot wave to prove the factory end to end.

