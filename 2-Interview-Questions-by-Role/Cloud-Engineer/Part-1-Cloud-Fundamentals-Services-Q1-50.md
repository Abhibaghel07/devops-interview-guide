# Cloud Engineer — Part 1: Cloud Fundamentals & Core Services, AWS with Azure/GCP equivalents (Q1–Q50)

> **How to use:** Read the "Answer" part out loud until you can say it in 30–60 seconds without looking.
> Use the "Key points" to go deeper when the interviewer asks "how exactly?" and practice the "Follow-up" as a second answer.

---

### Q1. What are IaaS, PaaS, and SaaS? Give examples.

**Answer (say this, 30–60 sec):** These are the three main cloud service models, and the difference is how much the provider manages for you. In IaaS, I get raw infrastructure — virtual machines, disks, networks — and I manage the OS, runtime, and app. EC2 is a good example. In PaaS, the provider also manages the OS and runtime; I only deploy code and data, like Elastic Beanstalk, Azure App Service, or Google App Engine. In SaaS, I just use the finished software, like Microsoft 365, Salesforce, or Jira Cloud. More managed means less control but less operational work.

**Key points / details:**
- IaaS: AWS EC2/EBS/VPC, Azure Virtual Machines, GCP Compute Engine — you patch the OS.
- PaaS: Elastic Beanstalk, RDS, Azure App Service, Azure SQL Database, App Engine, Cloud Run.
- SaaS: Microsoft 365, Google Workspace, Salesforce, GitHub.com.
- Other models: CaaS (EKS, AKS, GKE), FaaS/serverless (Lambda, Azure Functions, Cloud Run functions).
- Trade-off: control and customization (IaaS) vs speed and less ops (PaaS/SaaS).
- From my experience: in our migrations we used EC2 for legacy apps (IaaS) and RDS for databases (PaaS) to reduce DBA work.

**Follow-up:** Is RDS IaaS or PaaS? — PaaS, because AWS manages the OS, patching, backups, and failover; I only manage the schema, parameters, and access.

---

### Q2. Explain public, private, hybrid, and multi-cloud.

**Answer (say this, 30–60 sec):** Public cloud is shared infrastructure run by a provider like AWS, Azure, or GCP, where I pay per use. Private cloud is infrastructure dedicated to one organization, either on-prem with something like VMware or OpenStack, or hosted. Hybrid cloud connects on-prem or private cloud with a public cloud, so workloads and data can move between them. Multi-cloud means using more than one public provider, for example AWS for apps and GCP for analytics.

**Key points / details:**
- Public: elastic, no hardware to buy, pay-as-you-go.
- Private: more control, compliance, but CapEx and capacity planning.
- Hybrid: connected via VPN or Direct Connect / ExpressRoute / Cloud Interconnect; tools like AWS Outposts, Azure Arc, Google Distributed Cloud.
- Multi-cloud reasons: avoid lock-in, best-of-breed services, regulatory needs, M&A.
- Multi-cloud cost: more skills needed, harder networking, identity, and monitoring.
- Common hybrid use: data must stay on-prem (banking), burst compute in cloud.

**Follow-up:** Is multi-cloud always better? — No. It adds complexity and cost; I would choose it only for a clear business reason, not just "to avoid lock-in".

---

### Q3. What is the shared responsibility model?

**Answer (say this, 30–60 sec):** The shared responsibility model says security is split between the cloud provider and the customer. AWS is responsible for security "of" the cloud — data centers, hardware, the hypervisor, and global network. I am responsible for security "in" the cloud — my data, IAM, OS patching on EC2, security groups, and encryption settings. The split moves with the service model: on EC2 I patch the OS, but on RDS or Lambda, AWS patches it. Azure and GCP use the same idea.

**Key points / details:**
- Provider: physical security, hardware, host OS, virtualization, managed-service infrastructure.
- Customer always: data, identities and access, client-side config, encryption choices.
- IaaS (EC2): customer patches guest OS and app, configures firewall.
- PaaS (RDS, Azure SQL): provider patches DB engine; customer handles users, network access, backups retention settings.
- SaaS: customer mainly handles users, data, and access policies.
- Most cloud breaches are customer misconfigurations — public S3 buckets, overly broad IAM.

**Follow-up:** Who is responsible for encrypting data in S3? — The customer decides; S3 encrypts new objects with SSE-S3 by default, but choosing KMS keys, key policies, and access control is still my job.

---

### Q4. What are regions, availability zones, and edge locations?

**Answer (say this, 30–60 sec):** A region is a geographic area, like us-east-1 or ap-south-1, and it is fully independent from other regions. Inside a region there are availability zones — one or more separate data centers with their own power, cooling, and networking, connected with low-latency links. I spread workloads across at least two AZs for high availability. Edge locations are smaller sites close to users, used by CloudFront, Route 53, and Global Accelerator to cache content and reduce latency.

**Key points / details:**
- AWS regions usually have 3 or more AZs; AZ names like `us-east-1a` are mapped per account, so use AZ IDs (`use1-az1`) to compare across accounts.
- Azure: regions, availability zones (in supported regions), region pairs for DR.
- GCP: regions and zones (e.g., `us-central1-a`); some services are global (VPC, global load balancer).
- Other edge types: AWS Local Zones, Wavelength Zones, Outposts.
- Choose region by: latency to users, data residency/compliance, service availability, price.
- `aws ec2 describe-availability-zones --region ap-south-1`

**Follow-up:** Is multi-AZ the same as DR? — No. Multi-AZ protects against a data center failure; for a full region outage I need a multi-region DR plan.

---

### Q5. What is the difference between elasticity and scalability?

**Answer (say this, 30–60 sec):** Scalability is the ability of a system to handle more load by adding resources — it is a design property. Elasticity is the ability to add and remove resources automatically and quickly as demand changes, so I pay only for what I use. For example, an Auto Scaling group that adds EC2 instances at peak and removes them at night is elastic. A system that can be scaled by manually adding bigger servers is scalable but not really elastic.

**Key points / details:**
- Vertical scaling (scale up): bigger instance type; simple but has limits and often needs a restart.
- Horizontal scaling (scale out): more instances behind a load balancer; needs stateless apps.
- Elasticity tools: EC2 Auto Scaling, Azure VM Scale Sets, GCP Managed Instance Groups, Kubernetes HPA/Cluster Autoscaler/Karpenter.
- Stateless design: keep sessions in ElastiCache/DynamoDB, files in S3.
- Serverless (Lambda, DynamoDB on-demand) is elastic by default.
- From my experience: on EKS we used HPA for pods plus node autoscaling for capacity.

**Follow-up:** Why can't every app scale horizontally? — If it stores state locally (sessions, files, local DB), new instances don't have that state; you must externalize state first.

---

### Q6. Explain CapEx vs OpEx and why the cloud changes it.

**Answer (say this, 30–60 sec):** CapEx is capital expenditure — buying servers, storage, and data center equipment upfront and depreciating it over years. OpEx is operational expenditure — paying monthly for what you consume. Cloud moves IT spending mostly from CapEx to OpEx: no big upfront purchase, pay-as-you-go, and the ability to stop paying when you shut resources down. It also reduces the risk of over- or under-provisioning. But OpEx needs cost governance, otherwise the monthly bill can grow quickly.

**Key points / details:**
- CapEx: hardware refresh cycles every few years, capacity planning for peak.
- OpEx: on-demand billing per second/hour/GB/request.
- Commitments (Reserved Instances, Savings Plans) are still OpEx but trade flexibility for discount.
- Cost governance: tagging, AWS Budgets, Cost Explorer, Cost Anomaly Detection; Azure Cost Management; GCP Billing reports and budgets.
- FinOps practice: show-back/charge-back per team using cost allocation tags.
- TCO comparison should include staff, power, licenses, and data center space — not just server price.

**Follow-up:** How do you stop surprise bills? — Mandatory tags, budgets with alerts, anomaly detection, and regular rightsizing and cleanup of unused resources like unattached EBS volumes and idle load balancers.

---

### Q7. Can you map the core AWS services to Azure and GCP?

**Answer (say this, 30–60 sec):** Yes. My hands-on work is on AWS, but the concepts map directly to Azure and GCP — the names change, the building blocks are the same. Every provider has virtual machines, autoscaling groups, object storage, virtual networks, load balancers, IAM, managed databases, messaging, and monitoring. One important difference is that GCP VPCs are global, while AWS VPCs and Azure VNets are regional. Here is a quick mapping I keep in mind.

**Key points / details:**

| Category | AWS | Azure | GCP |
|---|---|---|---|
| VMs | EC2 | Virtual Machines | Compute Engine |
| Autoscaling | Auto Scaling group | VM Scale Sets | Managed Instance Groups |
| Kubernetes | EKS | AKS | GKE |
| Serverless | Lambda | Azure Functions | Cloud Run functions |
| Object storage | S3 | Blob Storage | Cloud Storage |
| Block / File | EBS / EFS | Managed Disks / Azure Files | Persistent Disk, Hyperdisk / Filestore |
| Network | VPC | VNet | VPC (global) |
| L7 LB / CDN | ALB / CloudFront | App Gateway, Front Door | Application LB / Cloud CDN |
| DNS | Route 53 | Azure DNS | Cloud DNS |
| Identity | IAM, IAM Identity Center | Entra ID + Azure RBAC | Cloud IAM |
| Keys / Secrets | KMS / Secrets Manager | Key Vault | Cloud KMS / Secret Manager |
| Relational DB | RDS, Aurora | Azure SQL, Azure DB for PostgreSQL/MySQL | Cloud SQL, AlloyDB, Spanner |
| NoSQL | DynamoDB | Cosmos DB | Firestore, Bigtable |
| Messaging | SQS, SNS, EventBridge | Service Bus, Event Grid | Pub/Sub, Eventarc |
| Monitoring / Audit | CloudWatch / CloudTrail | Azure Monitor / Activity Log | Cloud Monitoring, Logging / Audit Logs |
| Private connectivity | Direct Connect | ExpressRoute | Cloud Interconnect |
| IaC | CloudFormation | ARM / Bicep | Infrastructure Manager (Terraform) |

**Follow-up:** What is the biggest conceptual difference you see? — Identity: AWS IAM lives inside each account, Azure identity lives in Entra ID tenant-wide, and GCP IAM is inherited down the org → folder → project hierarchy.

---

### Q8. What are EC2 instance families and how do you choose one?

**Answer (say this, 30–60 sec):** EC2 instance types are grouped into families by workload. General purpose like M and T are balanced; compute optimized C is for CPU-heavy work; memory optimized R and X are for databases and caches; storage optimized I and D are for high local disk I/O; and accelerated P, G, Inf, and Trn have GPUs or ML chips. The name tells me a lot — in `m7g.large`, "m" is the family, "7" is the generation, "g" means Graviton ARM processor, and "large" is the size. I choose based on the bottleneck from metrics, then rightsize.

**Key points / details:**
- Suffixes: `g` = Graviton (ARM), `a` = AMD, `i` = Intel, `d` = local NVMe, `n` = higher network, `e` = extra memory/storage.
- T family is burstable with CPU credits; `t3/t4g` unlimited mode can add cost if always bursting.
- Graviton usually gives better price-performance, but the app and container images must support ARM64.
- Azure: B (burstable), D (general), F (compute), E/M (memory), L (storage), N (GPU).
- GCP: E2/N2/N4 (general), C3/C4 (compute), M3 (memory), A3/G2 (GPU).
- Use Compute Optimizer / Azure Advisor / GCP Recommender for rightsizing.

**Follow-up:** When would you avoid T instances? — For steady, high-CPU production workloads; they run out of credits or cost extra in unlimited mode, so M or C is more predictable.

---

### Q9. How does EC2 Auto Scaling work?

**Answer (say this, 30–60 sec):** An Auto Scaling group keeps a fleet of EC2 instances between a minimum and maximum size, and tries to keep the desired capacity. It uses a launch template to know what to launch — AMI, instance type, security groups, user data. It replaces unhealthy instances automatically, and scaling policies change the desired count based on metrics like CPU or requests per target. I usually attach it to an ALB target group and use ELB health checks, so instances that fail the app health check are replaced.

**Key points / details:**
- Policies: target tracking (e.g., keep CPU at [50]%), step scaling, simple scaling, scheduled, predictive scaling.
- Health checks: EC2 status checks by default; enable ELB health checks; set a health check grace period.
- Spread across multiple AZs in multiple subnets; ASG rebalances across AZs.
- Instance refresh for rolling AMI updates; lifecycle hooks for drain/bootstrap; warm pools for faster scale-out.
- Mixed instances policy: combine On-Demand and Spot across several instance types.
- Azure VM Scale Sets and GCP Managed Instance Groups (with autoscaler) do the same job.

**Follow-up:** Why do instances keep getting terminated right after launch? — Usually the ELB health check fails before the app starts; increase the grace period or fix the health check path/port and security group.

---

### Q10. Explain On-Demand, Spot, Reserved Instances, and Savings Plans.

**Answer (say this, 30–60 sec):** On-Demand is pay per second or hour with no commitment — most flexible, most expensive. Reserved Instances and Savings Plans give a big discount, up to around 72%, in return for a 1- or 3-year commitment. Savings Plans commit to a dollar amount per hour and are more flexible; Compute Savings Plans even cover Fargate and Lambda. Spot uses spare capacity at up to 90% discount, but AWS can reclaim it with a two-minute warning, so it fits stateless, fault-tolerant work like batch jobs or CI runners.

**Key points / details:**
- Compute Savings Plan: any family, region, OS, plus Fargate/Lambda; EC2 Instance Savings Plan: fixed family+region, deeper discount.
- Standard RI vs Convertible RI; Zonal RIs also reserve capacity. On-Demand Capacity Reservations reserve capacity without discount.
- Spot best practices: diversify instance types and AZs, use capacity-optimized allocation, handle the interruption notice, checkpoint work.
- Azure: Reservations, Azure savings plan for compute, Spot VMs, Azure Hybrid Benefit.
- GCP: committed use discounts, sustained use discounts (automatic on some families), Spot VMs.
- Typical mix: baseline on Savings Plans, peaks On-Demand, batch on Spot.

**Follow-up:** How do you size a Savings Plan commitment? — Look at the last [30–60] days of steady usage in Cost Explorer recommendations and commit only to the stable baseline, not the peak.

---

### Q11. Containers vs VMs vs serverless — when do you use each?

**Answer (say this, 30–60 sec):** VMs virtualize hardware; each has a full OS, so they give the most control but are heavier and slower to start. Containers share the host OS kernel and package only the app and its dependencies, so they are light, portable, and start in seconds — good for microservices on ECS, EKS, AKS, or GKE. Serverless means I just give code or a container, and the platform handles servers and scaling, even to zero — good for event-driven or spiky workloads. I pick based on control needs, traffic pattern, and team skills.

**Key points / details:**
- VMs: legacy apps, special OS/kernel needs, licensed software, long-running stateful workloads.
- Containers: microservices, consistent dev-to-prod, dense packing, CI/CD friendly.
- Serverless: event triggers, APIs with variable traffic, scheduled jobs; pay per request/duration.
- Serverless containers: AWS Fargate, App Runner; Azure Container Apps/ACI; Google Cloud Run.
- Serverless limits: execution time (Lambda 15 min), cold starts, less control, possible lock-in.

**Follow-up:** Is serverless always cheaper? — No. For steady high traffic, per-request pricing can cost more than right-sized containers or VMs; it shines with spiky or low traffic.

---

### Q12. How does AWS Lambda work, and what are its key limits?

**Answer (say this, 30–60 sec):** Lambda runs my function code in response to events — an API Gateway request, an S3 upload, an SQS message, or a schedule from EventBridge. AWS creates an execution environment, runs the handler, and scales by creating more environments for concurrent requests. I pay for requests and for duration multiplied by memory. The first call to a new environment is a cold start, which adds latency. Azure Functions and Google Cloud Run functions work the same way conceptually.

**Key points / details:**
- Max timeout 15 minutes; memory 128 MB to 10,240 MB (CPU scales with memory); `/tmp` up to 10 GB.
- Packaging: zip or container image (up to 10 GB); layers for shared libraries.
- Concurrency: account-level regional quota (default [1,000], can be raised); reserved and provisioned concurrency.
- Cold start reduction: provisioned concurrency, SnapStart (Java, Python, .NET), smaller packages, avoid heavy init.
- Invocation types: synchronous, asynchronous (with retries, DLQ/destinations), event source mapping (SQS, Kinesis, DynamoDB Streams).
- Execution role gives permissions; put in a VPC only if it needs private resources.
- Azure Functions plans: Flex Consumption, Premium, Dedicated; GCP Cloud Functions is now "Cloud Run functions".

**Follow-up:** What happens when a Lambda processing SQS fails? — The message becomes visible again after the visibility timeout and is retried; after `maxReceiveCount` it goes to the DLQ. Partial batch responses avoid reprocessing successful messages.

---

### Q13. What is the difference between block, file, and object storage?

**Answer (say this, 30–60 sec):** Block storage gives raw volumes that the OS formats with a file system — like a hard disk attached to one server. EBS, Azure Managed Disks, and GCP Persistent Disk are examples; they are fast and good for databases and boot disks. File storage is a shared file system over NFS or SMB that many servers can mount at the same time — EFS, Azure Files, or Filestore. Object storage stores data as objects with metadata in a flat namespace, accessed over HTTP APIs — S3, Blob Storage, Cloud Storage. It is cheap, very durable, and scales almost without limit.

**Key points / details:**
- Block: low latency, usually one instance (EBS Multi-Attach exists only for io1/io2 with cluster-aware apps), AZ-scoped.
- File: shared POSIX access, regional (EFS across AZs), good for CMS, home directories, shared configs.
- Object: 11 nines durability design for S3, versioning, lifecycle, event notifications; not a mountable file system by default (Mountpoint for S3 exists).
- Object is ideal for backups, logs, static websites, data lakes, artifacts.
- Windows file shares: FSx for Windows File Server; high-performance: FSx for Lustre / NetApp ONTAP.

**Follow-up:** Can I run a database on S3? — Not a normal transactional database; databases need block storage with low-latency random writes. S3 is used for backups or for analytics engines like Athena.

---

### Q14. Explain S3 storage classes and lifecycle policies.

**Answer (say this, 30–60 sec):** S3 has storage classes that trade cost against access speed and retrieval fees. Standard is for frequently accessed data. Intelligent-Tiering automatically moves objects between tiers based on access, which is good when I don't know the pattern. Standard-IA and One Zone-IA are cheaper for infrequent access but charge retrieval fees. The Glacier classes — Instant Retrieval, Flexible Retrieval, and Deep Archive — are for archives. Lifecycle rules automatically transition objects to cheaper classes or expire them after a number of days.

**Key points / details:**
- Minimum storage duration: Standard-IA/One Zone-IA 30 days, Glacier Instant and Flexible 90 days, Deep Archive 180 days.
- Retrieval: Glacier Flexible minutes to hours; Deep Archive within about 12 hours (standard) — check current docs.
- One Zone-IA stores data in a single AZ — only for re-creatable data.
- S3 Express One Zone: single-digit millisecond latency for hot data.
- Lifecycle can also delete old noncurrent versions and abort incomplete multipart uploads.
- Azure Blob tiers: Hot, Cool, Cold, Archive; GCS: Standard, Nearline, Coldline, Archive (plus Autoclass).

**Follow-up:** Why can lifecycle transitions sometimes increase cost? — Each transition has a per-request charge, and small objects or objects deleted before the minimum duration still pay; for millions of tiny files it can cost more than it saves.

---

### Q15. What are EBS volume types, and how do snapshots work?

**Answer (say this, 30–60 sec):** EBS is block storage for EC2, and it lives in one availability zone. The main types are gp3 for general SSD, io2 Block Express for high-IOPS databases, and st1 and sc1 HDD for throughput-heavy or cold data. gp3 is my default because I can set IOPS and throughput independently of size. Snapshots are point-in-time backups stored in S3 by AWS; they are incremental, so only changed blocks are saved after the first one. I can restore a snapshot into any AZ or copy it to another region for DR.

**Key points / details:**
- gp3 baseline 3,000 IOPS and 125 MB/s included; provision more as needed (check current max limits).
- gp2 ties IOPS to size (3 IOPS/GB) — migrate gp2 to gp3 for cost and control, online with `aws ec2 modify-volume`.
- Automate snapshots with Amazon Data Lifecycle Manager or AWS Backup.
- Restored volumes lazy-load from S3; use Fast Snapshot Restore or pre-warm for production databases.
- Encrypted volumes create encrypted snapshots; enable "EBS encryption by default" per region.
- Snapshot Archive tier and Recycle Bin help with cost and accidental deletion.
- Azure Managed Disks (Standard HDD/SSD, Premium SSD v2, Ultra), GCP Persistent Disk/Hyperdisk.

**Follow-up:** How do you move an EBS volume to another AZ? — Take a snapshot and create a new volume from it in the target AZ; you cannot attach a volume across AZs.

---

### Q16. When would you choose EBS vs EFS vs S3?

**Answer (say this, 30–60 sec):** I choose EBS when one instance needs a fast local-like disk — a boot volume or a database on EC2. I choose EFS when many instances or containers across AZs must share the same files with NFS, like a shared upload folder or EKS persistent volumes with ReadWriteMany. I choose S3 for anything accessed through an API — backups, logs, static content, artifacts, data lakes — because it is cheapest at scale and extremely durable. In short: EBS for one server, EFS for shared files, S3 for objects.

**Key points / details:**
- EBS: AZ-scoped, pay for provisioned size, lowest latency.
- EFS: regional, multi-AZ, pay for used storage, elastic throughput; EFS IA/Archive classes with lifecycle.
- S3: pay per GB + requests + data transfer; no capacity planning.
- EKS: EBS CSI driver for RWO, EFS CSI driver for RWX.
- Windows SMB shares: FSx for Windows; HPC: FSx for Lustre.
- Azure: Managed Disks / Azure Files / Blob; GCP: Persistent Disk / Filestore / Cloud Storage.

**Follow-up:** Why not just use EFS for everything? — It costs more per GB than S3, has higher latency than EBS, and is not ideal for databases with heavy random I/O.

---

### Q17. How do you secure an S3 bucket?

**Answer (say this, 30–60 sec):** First, I keep Block Public Access turned on at the account and bucket level — it is on by default for new buckets. I control access with IAM policies for my own roles and bucket policies for cross-account or service access, following least privilege. I leave ACLs disabled with "Bucket owner enforced" object ownership. I enforce encryption — SSE-S3 is default, and I use SSE-KMS for sensitive data — and I deny non-TLS requests with a bucket policy condition. For static websites I serve through CloudFront with Origin Access Control instead of making the bucket public.

**Key points / details:**
- Deny HTTP: `"Condition": {"Bool": {"aws:SecureTransport": "false"}}` with Effect Deny.
- Private access from VPC: S3 gateway endpoint plus `aws:SourceVpce` condition.
- Versioning + MFA Delete or S3 Object Lock (WORM) for ransomware and compliance protection.
- Logging: CloudTrail data events, S3 server access logs; detect issues with IAM Access Analyzer and GuardDuty S3 protection.
- Pre-signed URLs for temporary access instead of public objects.
- Azure: disable anonymous blob access, use Entra ID RBAC, SAS tokens, private endpoints; GCP: uniform bucket-level access, public access prevention.

**Follow-up:** A user with IAM `s3:*` still gets AccessDenied — why? — Possibly an explicit deny in the bucket policy, an SCP, a KMS key policy that doesn't allow the user, or a VPC endpoint policy.

---

### Q18. How does encryption at rest and in transit work in the cloud? What is KMS?

**Answer (say this, 30–60 sec):** Encryption in transit protects data moving over the network, usually with TLS — I terminate HTTPS on the load balancer with certificates from ACM, and use TLS to databases too. Encryption at rest protects stored data on disks, S3, and databases. AWS KMS manages the encryption keys; services use envelope encryption, where KMS protects a data key and the data key encrypts the actual data. Access to keys is controlled by key policies plus IAM, and every key use is logged in CloudTrail. Azure Key Vault and GCP Cloud KMS do the same.

**Key points / details:**
- Key types: AWS owned, AWS managed (`aws/s3`, `aws/ebs`), and customer managed keys (CMK) with your own policy and rotation.
- Automatic rotation for customer managed keys, configurable period (default yearly); old key material is kept to decrypt.
- Multi-Region keys for cross-region DR; imported key material or CloudHSM for strict compliance.
- Cross-account access needs both the key policy and IAM permissions.
- Secrets: Secrets Manager (rotation) or SSM Parameter Store SecureString — never store secrets in code or AMIs.
- Azure: Key Vault / Managed HSM, customer-managed keys; GCP: Cloud KMS, CMEK, Cloud HSM.

**Follow-up:** What happens if you delete a KMS key? — Data encrypted with it becomes unrecoverable; that's why KMS forces a 7–30 day waiting period, and you should disable a key first to test impact.

---

### Q19. How do you design a VPC for a production application?

**Answer (say this, 30–60 sec):** I start by choosing a CIDR block that doesn't overlap with on-prem or other VPCs, because overlapping ranges block peering and VPN later — something like a /16 from a central IP plan. Then I create subnets in at least two, preferably three, AZs, with separate tiers: public subnets for load balancers and NAT gateways, private app subnets for EC2 or EKS nodes, and isolated data subnets for databases. I add route tables per tier, security groups per component, VPC endpoints for AWS services, and enable VPC Flow Logs.

**Key points / details:**
- AWS VPC CIDR size: /16 (largest) to /28 (smallest); you can add secondary CIDRs.
- Plan IP space generously for EKS — the VPC CNI gives each pod a VPC IP; use prefix delegation or secondary CIDRs (e.g., 100.64.0.0/10) if short.
- One NAT gateway per AZ for HA; route each private subnet to its own AZ's NAT.
- Separate accounts/VPCs per environment (dev, test, prod) with AWS Organizations.
- Use IPAM (AWS VPC IPAM) to avoid overlaps across accounts.
- Azure VNet (regional, subnets span zones); GCP VPC is global with regional subnets.

**Follow-up:** Why put databases in separate subnets? — So their route tables have no internet route and NACLs/security groups can allow only the app tier; it limits blast radius and simplifies audits.

---

### Q20. How do you calculate usable IPs in an AWS subnet?

**Answer (say this, 30–60 sec):** The number of IPs in a subnet is 2 to the power of (32 minus prefix). Then in AWS I subtract 5, because AWS reserves five addresses in every subnet. For example, a /24 has 256 addresses, so 251 are usable. A /28, the smallest allowed, has 16, so only 11 are usable. In a 10.0.1.0/24 subnet, the reserved ones are .0 for the network, .1 for the VPC router, .2 for DNS, .3 reserved for future use, and .255, the broadcast address, which AWS doesn't support but still reserves.

**Key points / details:**
- Formula: usable = 2^(32 − prefix) − 5.
- /16 = 65,536 − 5 = 65,531; /20 = 4,096 − 5 = 4,091; /24 = 251; /26 = 59; /27 = 27; /28 = 11.
- Splitting 10.0.0.0/16 into /20s gives 16 subnets; into /24s gives 256 subnets.
- The DNS resolver is at VPC base + 2 (e.g., 10.0.0.2), also reachable at 169.254.169.253.
- Azure also reserves 5 per subnet (.0, .1, .2, .3, and last); GCP reserves 4 in a subnet's primary range.
- Remember load balancers, EKS pods, Lambda ENIs, and endpoints all consume subnet IPs.

**Follow-up:** You need 500 hosts in one subnet — what prefix? — A /23 gives 512 − 5 = 507 usable, so /23 is the smallest that fits; I would likely go bigger for growth.

---

### Q21. What makes a subnet public or private? Explain route tables.

**Answer (say this, 30–60 sec):** In AWS, a subnet is not public because of a setting — it is public because its route table has a route `0.0.0.0/0` pointing to an Internet Gateway. Instances there also need a public or Elastic IP to be reachable. A private subnet has no route to the IGW; for outbound internet it usually routes `0.0.0.0/0` to a NAT gateway. Route tables decide where traffic goes: every route table has a local route for the VPC CIDR, and the most specific matching route wins.

**Key points / details:**
- Each subnet is associated with exactly one route table (main route table if not explicitly set).
- Longest prefix match: `10.1.0.0/16 → pcx-` beats `0.0.0.0/0 → nat-`.
- Targets: igw, nat, tgw, pcx (peering), vgw (VPN), vpce (gateway endpoint), eni.
- "Isolated" subnets: no IGW and no NAT — for databases, accessed only internally.
- Auto-assign public IPv4 is a subnet setting; public IPv4 addresses are charged hourly (since 2024).
- Azure: system routes give internet access by default; you control with UDRs (user-defined routes) and NSGs. Note Azure is retiring default outbound access for new VNets — use NAT Gateway. GCP: routes are VPC-level with a default internet route.

**Follow-up:** Can I route between two subnets in the same VPC through a firewall appliance? — Yes, with more-specific routes pointing to the appliance ENI (or a Gateway Load Balancer endpoint), since AWS supports routes more specific than the local route.

---

### Q22. What is the difference between an Internet Gateway and a NAT Gateway?

**Answer (say this, 30–60 sec):** An Internet Gateway allows two-way communication between the VPC and the internet for resources with public IPs. It is horizontally scaled, highly available, and free itself. A NAT Gateway lets instances in private subnets start outbound connections to the internet — for patches or calling APIs — but blocks inbound connections started from the internet. The NAT Gateway sits in a public subnet with an Elastic IP and itself uses the IGW. It is charged per hour and per GB processed, so it can become a big cost.

**Key points / details:**
- One IGW per VPC; NAT Gateway is zonal — deploy one per AZ for resilience.
- NAT Gateway cost reduction: use S3/DynamoDB gateway endpoints and interface endpoints for ECR, STS, CloudWatch, etc.
- Private NAT Gateway for routing to other networks with overlapping or private ranges.
- Egress-only Internet Gateway is the IPv6 equivalent of NAT behavior.
- NAT instance (self-managed EC2) is cheaper but you manage HA and scaling — rarely recommended now.
- Azure NAT Gateway; GCP Cloud NAT (managed, software-defined, attached to a Cloud Router).

**Follow-up:** Your NAT bill is very high — how do you investigate? — Check NAT Gateway `BytesOutToDestination` metrics and VPC Flow Logs to find top talkers; often it's ECR image pulls or S3 traffic that should go through VPC endpoints.

---

### Q23. Security groups vs NACLs — and how do Azure NSGs and GCP firewall rules compare?

**Answer (say this, 30–60 sec):** Security groups are stateful firewalls attached to ENIs, so instance level. They only have allow rules, and return traffic is allowed automatically. NACLs are stateless and work at the subnet level; they have both allow and deny rules, evaluated in number order, and because they are stateless I must allow return traffic on ephemeral ports. I use security groups as the main control and NACLs as an extra guardrail, for example to block a bad IP range. Azure NSGs are stateful with allow and deny rules by priority; GCP firewall rules are stateful VPC rules with allow/deny and priority.

**Key points / details:**
- SG can reference another SG as a source — e.g., DB SG allows 5432 only from the app SG.
- Default SG: all outbound allowed, inbound only from the same SG; default NACL: allow all.
- NACL ephemeral ports: allow 1024–65535 for return traffic.
- Rule changes on SGs apply immediately; existing tracked connections may persist.
- Azure: NSGs attach to subnet or NIC; Application Security Groups group VMs; Azure Firewall for central inspection.
- GCP: VPC firewall rules and hierarchical/network firewall policies, targeted by network tags or service accounts.
- Central inspection in AWS: AWS Network Firewall.

**Follow-up:** SG allows port 443 but connection still fails — what next? — Check NACL inbound and outbound (ephemeral ports), route table, the OS firewall, whether the app listens, and use VPC Reachability Analyzer or Flow Logs for REJECT records.

---

### Q24. Explain L4 vs L7 load balancers and the AWS, Azure, GCP options.

**Answer (say this, 30–60 sec):** A layer 4 load balancer works on TCP and UDP — it forwards connections based on IP and port without reading the content, so it is very fast. A layer 7 load balancer understands HTTP, so it can route by host name, path, headers, or query strings, terminate TLS, and integrate with WAF. In AWS, the Application Load Balancer is L7 and the Network Load Balancer is L4 with static IPs and very low latency. Gateway Load Balancer is for third-party firewall appliances. I mostly used ALB for web apps and NLB for TCP services.

**Key points / details:**
- ALB: path/host rules, HTTP/2, gRPC, WebSockets, OIDC/Cognito auth, targets: instance, IP, Lambda.
- NLB: TCP/UDP/TLS, preserves client IP, Elastic IP per AZ, PrivateLink service backend; supports security groups.
- GWLB: GENEVE on port 6081, transparent bump-in-the-wire for appliances.
- Cross-zone load balancing: on by default for ALB, off by default for NLB.
- Azure: Load Balancer (L4), Application Gateway (L7 regional + WAF), Front Door (global L7 + CDN), Traffic Manager (DNS).
- GCP: Application Load Balancer (global or regional, L7), Network Load Balancer (proxy or passthrough, L4).
- EKS: AWS Load Balancer Controller creates ALBs from Ingress and NLBs from Services.

**Follow-up:** Users get 502 from the ALB — what does it mean? — The ALB got an invalid response or connection reset from the target; check target health, app logs, keep-alive timeout (target should be longer than ALB idle timeout), and security groups.

---

### Q25. How does DNS work in AWS? Explain Route 53 routing policies.

**Answer (say this, 30–60 sec):** Route 53 is AWS's managed DNS service. It hosts public hosted zones for internet domains and private hosted zones that resolve only inside associated VPCs. The routing policy decides which answer a query gets. Simple returns one record set; weighted splits traffic by percentage, which is useful for canary releases; latency-based sends users to the lowest-latency region; failover sends traffic to a secondary when health checks fail on the primary; and geolocation routes by user location. I also use alias records to point a domain apex to an ALB or CloudFront.

**Key points / details:**
- Other policies: geoproximity (with bias), multivalue answer (up to 8 healthy records), IP-based routing.
- Alias records: free queries to AWS resources, work at the zone apex (`example.com`), unlike CNAME.
- TTL trade-off: low TTL = faster failover but more queries; health checks drive failover.
- Hybrid DNS: Route 53 Resolver inbound/outbound endpoints and forwarding rules to on-prem DNS.
- DNSSEC signing and Resolver DNS Firewall for security.
- Azure DNS (public/private zones) + Traffic Manager for DNS routing; GCP Cloud DNS with routing policies.

**Follow-up:** Why doesn't DNS failover happen instantly? — Clients and resolvers cache records for the TTL, and health checks need a few failed intervals; for faster failover use low TTLs or Global Accelerator.

---

### Q26. What is a CDN, and how does CloudFront work?

**Answer (say this, 30–60 sec):** A CDN caches content at edge locations close to users, so pages and files load faster and the origin gets less load. CloudFront is AWS's CDN. I create a distribution with one or more origins — S3, an ALB, or any HTTP server — and cache behaviors that match paths like `/static/*`. When a user requests a file, the nearest edge serves it from cache, or fetches it from the origin on a miss. It also gives TLS at the edge, AWS WAF integration, and Shield Standard DDoS protection.

**Key points / details:**
- S3 origin security: Origin Access Control (OAC) — the newer replacement for OAI — so the bucket stays private.
- Cache keys and TTL via cache policies; origin request policies for forwarded headers/cookies.
- Invalidation: `aws cloudfront create-invalidation --distribution-id <id> --paths "/*"`; better to use versioned file names.
- Edge logic: CloudFront Functions (lightweight) and Lambda@Edge (heavier).
- Signed URLs/cookies for private content; ACM certificate must be in `us-east-1` for CloudFront.
- Azure Front Door (CDN + global L7 LB + WAF); GCP Cloud CDN with the global Application Load Balancer.

**Follow-up:** Users still see the old version after deploy — fix? — Invalidate the changed paths or, better, use content-hashed file names so new versions have new URLs, and keep `index.html` with a short TTL.

---

### Q27. VPC peering vs Transit Gateway — when do you use each?

**Answer (say this, 30–60 sec):** VPC peering is a direct, private connection between two VPCs, in the same or different accounts and regions. It is simple and has no extra hourly charge, but it is not transitive — if A peers with B and B with C, A cannot reach C through B. With many VPCs, the number of peerings grows fast and becomes hard to manage. Transit Gateway is a regional hub: every VPC, VPN, and Direct Connect attaches once, and it supports transitive routing and route tables for segmentation. For more than a few VPCs or hybrid connectivity, I prefer Transit Gateway.

**Key points / details:**
- Peering: no overlapping CIDRs, update route tables on both sides, can reference peer SGs (same region).
- Full mesh peering for n VPCs needs n(n−1)/2 connections.
- TGW: per-attachment hourly + per-GB charges; TGW route tables for isolation (prod vs dev); inter-region TGW peering.
- Share TGW across accounts with AWS RAM.
- Alternatives: AWS Cloud WAN for global networks, PrivateLink for service-level exposure, VPC Lattice for service-to-service.
- Azure: VNet peering (non-transitive) and hub-spoke with Azure Virtual WAN or a hub VNet with a firewall; GCP: VPC Network Peering, Shared VPC, Network Connectivity Center.

**Follow-up:** Two VPCs have overlapping CIDRs but must talk — options? — Peering and TGW won't route overlaps; use PrivateLink to expose specific services, or a private NAT gateway, or re-IP one VPC.

---

### Q28. Site-to-site VPN vs Direct Connect / ExpressRoute — what's the difference?

**Answer (say this, 30–60 sec):** A site-to-site VPN creates encrypted IPsec tunnels over the public internet between on-prem and AWS. It is quick to set up and cheap, but bandwidth and latency depend on the internet. Direct Connect is a dedicated private connection from my data center or a colocation facility to AWS, with consistent latency and higher bandwidth, but it takes weeks to provision and costs more. Many companies use Direct Connect as primary and VPN as backup. Azure ExpressRoute and GCP Cloud Interconnect are the equivalents.

**Key points / details:**
- AWS Site-to-Site VPN: two tunnels per connection for HA, up to about 1.25 Gbps per tunnel; terminate on VGW or TGW; BGP or static routing.
- Direct Connect: dedicated ports (1, 10, 100, 400 Gbps) or hosted connections from partners; private, public, and transit virtual interfaces.
- Direct Connect is not encrypted by default — use MACsec (supported ports) or IPsec VPN over DX.
- Direct Connect Gateway lets one DX reach VPCs in multiple regions.
- Resilience: two DX connections at different locations for critical workloads.
- Azure: VPN Gateway, ExpressRoute (with Global Reach); GCP: HA VPN (99.99% SLA config), Dedicated/Partner Interconnect.

**Follow-up:** How do you make VPN highly available? — Use both tunnels with BGP, two customer gateway devices, and possibly multiple VPN connections; with TGW you can use ECMP to aggregate bandwidth.

---

### Q29. What are VPC endpoints and PrivateLink?

**Answer (say this, 30–60 sec):** VPC endpoints let resources in a private subnet reach AWS services without going over the internet or through a NAT gateway. There are two main types. Gateway endpoints are for S3 and DynamoDB only — they are free and work by adding a route in the route table. Interface endpoints, powered by PrivateLink, create ENIs with private IPs in my subnets for services like ECR, STS, Secrets Manager, or CloudWatch; they cost per hour and per GB. PrivateLink can also expose my own service behind an NLB to other VPCs or accounts privately.

**Key points / details:**
- Interface endpoints use private DNS so normal service hostnames resolve to the private IPs.
- Endpoint policies restrict which actions/resources can be used through the endpoint.
- Bucket policies can require `aws:SourceVpce` so data only comes from your endpoint.
- Private EKS nodes typically need endpoints for ECR (api + dkr), S3, STS, EC2, CloudWatch Logs if no NAT.
- Saves NAT data processing cost and improves security posture for compliance.
- Azure: Private Endpoints (Private Link) and Service Endpoints; GCP: Private Service Connect and Private Google Access.

**Follow-up:** Why is my interface endpoint not used even after creating it? — Private DNS may be disabled, the VPC needs DNS hostnames and DNS resolution enabled, or the endpoint's security group doesn't allow 443 from the clients.

---

### Q30. Explain IAM users, groups, roles, and policies.

**Answer (say this, 30–60 sec):** In AWS IAM, a user is an identity with long-term credentials for a person or application, a group is a collection of users that share policies, and a role is an identity with no long-term credentials that anyone trusted can assume to get temporary credentials from STS. Policies are JSON documents that allow or deny actions on resources, optionally with conditions. Today the best practice is to avoid IAM users for humans — use IAM Identity Center with SSO — and use roles for workloads like EC2, Lambda, and EKS pods.

**Key points / details:**
- Policy elements: `Effect`, `Action`, `Resource`, `Condition`, and `Principal` (only in resource-based policies).
- Identity-based policies (attached to users/groups/roles) vs resource-based (S3 bucket policy, KMS key policy, SQS policy).
- Managed policies: AWS managed and customer managed; inline policies are tied to one identity.
- Role has two parts: trust policy (who can assume) and permissions policy (what it can do).
- Access keys: rotate, never commit; prefer temporary credentials (`aws sts assume-role`, `aws sso login`).
- Check identity: `aws sts get-caller-identity`.

**Follow-up:** Can a group be a principal in a policy? — No. Groups only hold permissions for users; you cannot reference a group as a principal in a resource policy or have it assume a role.

---

### Q31. How does AWS evaluate IAM policies when a request is made?

**Answer (say this, 30–60 sec):** By default everything is denied — that's an implicit deny. AWS then collects all applicable policies: SCPs and RCPs from Organizations, resource-based policies, permission boundaries, session policies, and identity policies. If any policy has an explicit Deny that matches, the request is denied — explicit deny always wins. Otherwise, the request is allowed only if there is an explicit Allow and no guardrail layer, like an SCP or permission boundary, blocks it. So guardrails set the maximum, and identity policies grant within that maximum.

**Key points / details:**
- Order of thinking: explicit deny → Organizations SCP/RCP allow? → resource policy → permission boundary → session policy → identity policy.
- SCPs don't grant permissions; they only limit what accounts' principals can do (not the management account).
- Permission boundaries cap what a role/user can get — useful for letting developers create roles safely.
- Cross-account: both the caller's identity policy and the resource policy (or role trust) must allow.
- Debug: IAM Policy Simulator, CloudTrail `errorCode: AccessDenied`, and the newer detailed AccessDenied messages that name the policy type.
- IAM Access Analyzer finds external access and unused permissions, and generates least-privilege policies from CloudTrail.

**Follow-up:** Give an example SCP you'd use. — Deny all actions outside approved regions using `aws:RequestedRegion`, with exceptions for global services like IAM, and deny disabling CloudTrail or leaving the organization.

---

### Q32. How do applications on EC2, Lambda, or EKS get AWS permissions without access keys?

**Answer (say this, 30–60 sec):** I always use IAM roles, so the app gets temporary credentials that rotate automatically. On EC2, I attach the role through an instance profile, and the SDK reads credentials from the instance metadata service — I enforce IMDSv2. Lambda gets its execution role. On ECS, I set a task role per task. On EKS, I used IRSA, which maps a Kubernetes service account to an IAM role via OIDC; the newer option is EKS Pod Identity, which is simpler to set up. This way, no secrets are stored in code or images.

**Key points / details:**
- IMDSv2 uses a session token (PUT then GET), protecting against SSRF; enforce with `HttpTokens=required`.
- ECS: task execution role (pull images, write logs) vs task role (app permissions).
- IRSA: annotate service account `eks.amazonaws.com/role-arn`, trust policy conditions on `sub` and `aud`.
- EKS Pod Identity: agent add-on + `aws eks create-pod-identity-association`; no per-cluster OIDC trust edits.
- Cross-account: app role assumes a role in the other account with `sts:AssumeRole`, optionally with an external ID for third parties.
- Azure: managed identities (system/user-assigned), Workload Identity for AKS; GCP: attached service accounts, Workload Identity Federation for GKE.

**Follow-up:** Pods on EKS are using the node role instead of their own role — why? — The service account annotation or Pod Identity association is missing, the pod wasn't restarted, or the SDK is too old; also block pod access to IMDS so they can't fall back to the node role.

---

### Q33. How do identity and RBAC work in Azure (Entra ID)?

**Answer (say this, 30–60 sec):** I haven't worked hands-on in Azure, but the concepts map directly. Microsoft Entra ID, formerly Azure Active Directory, is the identity provider — it holds users, groups, app registrations, and service principals for a tenant. Access to Azure resources is controlled by Azure RBAC: I assign a role, like Reader or Contributor, to a security principal at a scope — management group, subscription, resource group, or single resource — and it inherits downward. For workloads, managed identities play the same role as IAM roles in AWS.

**Key points / details:**
- Built-in roles: Owner, Contributor, Reader, User Access Administrator, Role Based Access Control Administrator; plus service roles and custom roles.
- Role assignment = principal + role definition + scope.
- Entra ID roles (e.g., Global Administrator) manage the directory; Azure RBAC roles manage resources — different systems.
- Managed identities: system-assigned (tied to one resource) or user-assigned (reusable).
- Privileged Identity Management (PIM) for just-in-time elevation; Conditional Access for MFA and device rules.
- Azure Policy is like AWS SCP/Config rules combined — enforce or audit resource settings.
- AWS mapping: account ≈ subscription, IAM role ≈ managed identity/service principal, SCP ≈ Azure Policy (deny effect).

**Follow-up:** Why is a Contributor unable to grant access to others? — Contributor can manage resources but not role assignments; that needs Owner, User Access Administrator, or RBAC Administrator.

---

### Q34. How does GCP IAM work, and what are service accounts?

**Answer (say this, 30–60 sec):** Conceptually, GCP IAM is similar to AWS — my experience is AWS, but the concepts map directly. In GCP, I grant a role to a principal on a resource, and that binding is stored in an allow policy. Resources follow a hierarchy — organization, folders, projects, then resources — and permissions are inherited downward. Roles are basic, like Owner, Editor, Viewer, which are too broad; predefined roles per service; or custom roles. Service accounts are identities for workloads, like a VM or Cloud Run service, similar to an IAM role in AWS.

**Key points / details:**
- Principals: Google accounts, groups, service accounts, Workspace/Cloud Identity domains, workload identity pools.
- Avoid basic roles in production; use predefined roles like `roles/storage.objectViewer`.
- Avoid service account keys (JSON files); attach service accounts to resources or use Workload Identity Federation for external CI/CD (e.g., GitHub Actions, AWS).
- Impersonation: grant `roles/iam.serviceAccountTokenCreator` for short-lived tokens.
- Organization Policy Service for guardrails (e.g., restrict regions, disable SA key creation); IAM deny policies exist too.
- IAM Conditions for time- or resource-based restrictions.

**Follow-up:** What is the AWS equivalent of a GCP project? — Roughly an AWS account: a boundary for billing, quotas, and IAM; folders are similar to Organizational Units.

---

### Q35. What is SSO and federation in the cloud? How did you set it up?

**Answer (say this, 30–60 sec):** Federation means users log in with the company identity provider — like Entra ID, Okta, or Active Directory — and the cloud trusts that IdP, so we don't create separate cloud users. SSO means one login gives access to many accounts and apps. In AWS, the recommended way is IAM Identity Center: I connect the IdP using SAML 2.0 and SCIM for user and group sync, create permission sets, and assign groups to accounts. Users then get short-lived credentials, including for the CLI with `aws sso login`. Offboarding becomes easy — disable the user in the IdP and access is gone.

**Key points / details:**
- Protocols: SAML 2.0 (enterprise SSO), OIDC (modern apps, CI/CD), SCIM (provisioning).
- Permission sets in Identity Center become IAM roles in each member account.
- Alternative: direct SAML federation into IAM roles per account (older pattern).
- CI/CD: GitHub Actions/GitLab OIDC to `sts:AssumeRoleWithWebIdentity` — no static keys.
- Azure uses Entra ID natively; GCP uses Cloud Identity / Workspace or Workforce Identity Federation with external IdPs.

**Follow-up:** How do you give a Jenkins server on-prem access to AWS without keys? — Use IAM Roles Anywhere with X.509 certificates, or an OIDC-capable identity, to get temporary credentials; if keys are unavoidable, scope tightly and rotate.

---

### Q36. How do you apply least privilege and protect the root account?

**Answer (say this, 30–60 sec):** For the root user, I enable MFA, delete any root access keys, store the credentials securely, and use root only for the few tasks that require it. With AWS Organizations, member accounts can now even remove root credentials using centralized root access management. For least privilege, I start with narrow permissions, grant access to roles, not people directly, scope resources with ARNs and conditions, and review regularly. IAM Access Analyzer helps me find unused permissions and generate policies from real CloudTrail activity.

**Key points / details:**
- MFA everywhere: phishing-resistant (FIDO2/passkeys) for admins; AWS now requires MFA for root users.
- Use groups/permission sets per job function; temporary elevation (break-glass roles, Azure PIM).
- Avoid wildcards like `"Action": "*"`, `"Resource": "*"` except in tightly controlled admin roles.
- Conditions: `aws:PrincipalOrgID`, `aws:SourceIp`, `aws:MultiFactorAuthPresent`, tag-based ABAC (`aws:ResourceTag`).
- Guardrails: SCPs, permission boundaries; detective controls: Security Hub, GuardDuty, Config rules, credential report.
- Azure: Conditional Access, PIM; GCP: IAM Recommender, org policies.

**Follow-up:** How do you find unused IAM roles and permissions? — Check "last accessed" data in IAM, Access Analyzer unused-access findings, and the credential report, then remove or tighten.

---

### Q37. Managed database vs self-managed database on a VM — how do you decide?

**Answer (say this, 30–60 sec):** With a managed database like RDS, Azure SQL, or Cloud SQL, the provider handles provisioning, OS and engine patching, backups, point-in-time recovery, monitoring, and failover. I focus on schema, queries, and access. Self-managed on EC2 gives full control — any version, custom extensions, OS-level tuning, special licensing — but my team owns HA, backups, and patching. My default is managed, unless there is a clear need like an unsupported engine version or deep OS access.

**Key points / details:**
- Managed benefits: automated backups (up to 35 days retention on RDS), PITR, Multi-AZ, read replicas, Performance Insights / Database Insights.
- Managed limits: no OS/root access, limited superuser privileges, maintenance windows.
- RDS Custom (Oracle, SQL Server) is a middle option with OS access.
- Cost: managed costs more per hour but saves DBA and on-call time.
- Migration tools: AWS DMS + Schema Conversion, Azure Database Migration Service, GCP Database Migration Service.

**Follow-up:** How do you handle RDS major version upgrades with low downtime? — Test on a snapshot restore first, then use RDS Blue/Green Deployments to switch over, which usually takes about a minute.

---

### Q38. RDS Multi-AZ vs read replicas — what's the difference?

**Answer (say this, 30–60 sec):** Multi-AZ is for high availability. RDS keeps a standby in another AZ with synchronous replication, and if the primary fails, it fails over automatically by updating the DNS endpoint, usually in one to two minutes. In the classic Multi-AZ instance setup, the standby can't serve reads. Read replicas are for scaling reads. They use asynchronous replication, so there can be lag, and the app must send read queries to the replica endpoint. A replica can be promoted manually, and cross-region replicas help with DR.

**Key points / details:**
- Multi-AZ DB instance: one standby, not readable, sync replication.
- Multi-AZ DB cluster (MySQL/PostgreSQL): one writer + two readable standbys, faster failover (typically under 35 seconds).
- Read replicas: up to 15 for RDS MySQL/MariaDB/PostgreSQL; monitor `ReplicaLag`.
- Apps should use the endpoint DNS, not IPs, and handle reconnects (low DNS TTL in drivers, RDS Proxy helps).
- Test failover: `aws rds reboot-db-instance --db-instance-identifier <id> --force-failover`.
- Azure SQL: zone-redundant config, active geo-replication, failover groups; Cloud SQL: HA (regional) and read replicas.

**Follow-up:** Can you use both together? — Yes, common for production: Multi-AZ for availability, plus read replicas (which can themselves be Multi-AZ) for read scaling and cross-region DR.

---

### Q39. What is Aurora, and how is it different from standard RDS?

**Answer (say this, 30–60 sec):** Aurora is AWS's cloud-native relational database, compatible with MySQL and PostgreSQL. The big difference is storage: Aurora separates compute from a distributed storage layer that keeps six copies of data across three AZs, and grows automatically. Replicas share the same storage, so replica lag is usually very low and failover is fast, often around 30 seconds or less. It supports up to 15 read replicas with a reader endpoint for load balancing. Standard RDS uses EBS volumes per instance and is simpler and often cheaper for small workloads.

**Key points / details:**
- Endpoints: cluster (writer), reader (load-balanced), custom, and instance endpoints.
- Aurora Serverless v2: scales capacity in fine-grained ACUs, can scale to zero on supported versions.
- Aurora Global Database: cross-region replication typically under a second, for DR and global reads.
- Features: Backtrack (MySQL), fast database cloning, I/O-Optimized storage pricing for I/O-heavy workloads.
- Aurora DSQL (2025) is a newer distributed serverless SQL option for active-active multi-region.
- Azure equivalent ideas: Azure SQL Hyperscale; GCP: AlloyDB for PostgreSQL.

**Follow-up:** When would you not choose Aurora? — Small or dev databases where cost matters more, engines Aurora doesn't support (Oracle, SQL Server), or when the app needs a specific engine version RDS offers.

---

### Q40. Explain DynamoDB basics — keys, capacity modes, and indexes.

**Answer (say this, 30–60 sec):** DynamoDB is a fully managed serverless key-value and document NoSQL database with single-digit millisecond latency at any scale. Every table has a primary key: either a partition key alone, or a partition key plus a sort key. The partition key decides how data is spread, so it must have high cardinality to avoid hot partitions. There are two capacity modes — on-demand, where I pay per request, and provisioned, where I set read and write capacity units with optional autoscaling. For other query patterns, I add secondary indexes.

**Key points / details:**
- Max item size 400 KB; reads are eventually consistent by default, strongly consistent optional (on base table and LSI).
- GSI: different partition/sort key, eventually consistent, own capacity; LSI: same partition key, created only at table creation.
- Use `Query` with keys; avoid `Scan` on large tables.
- Features: TTL, DynamoDB Streams, transactions, PITR backups, global tables (multi-region active-active), DAX cache.
- Design access patterns first; single-table design is common.
- Azure Cosmos DB (NoSQL API) and GCP Firestore/Bigtable are the closest equivalents.

**Follow-up:** You see throttling on a DynamoDB table with spare total capacity — why? — Likely a hot partition key receiving most traffic; fix with a better key design or write sharding, and check GSI throttling, which can also throttle the base table.

---

### Q41. What are Azure SQL, Cosmos DB, Cloud SQL, Spanner, and Bigtable used for?

**Answer (say this, 30–60 sec):** My hands-on work is with RDS and AWS databases, but the concepts map directly. Azure SQL Database is managed SQL Server, like RDS for SQL Server but more PaaS. Cosmos DB is Azure's globally distributed multi-model NoSQL database, similar to DynamoDB with more API options. On GCP, Cloud SQL is managed MySQL, PostgreSQL, and SQL Server — like RDS. Spanner is a globally distributed relational database with strong consistency and horizontal scale. Bigtable is a wide-column NoSQL store for huge time-series or IoT data, like HBase.

**Key points / details:**
- Azure SQL options: SQL Database (single/elastic pool, Hyperscale), SQL Managed Instance (near-full SQL Server compatibility), SQL Server on VMs.
- Cosmos DB APIs: NoSQL, MongoDB, Cassandra, Gremlin, Table, plus Cosmos DB for PostgreSQL; five consistency levels from strong to eventual.
- Cosmos DB capacity in Request Units (RU/s): provisioned, autoscale, or serverless.
- Spanner: SQL + horizontal scaling + external consistency using TrueTime; regional or multi-region configs.
- Bigtable: low-latency, very high throughput, row-key design is critical; no multi-row SQL joins.
- Firestore: document DB for app backends; AlloyDB: high-performance PostgreSQL-compatible.

**Follow-up:** What's the closest AWS equivalent to Spanner? — There is no exact one; Aurora Global Database or the newer Aurora DSQL come closest, and DynamoDB global tables for NoSQL.

---

### Q42. How do you choose between SQL and NoSQL in the cloud?

**Answer (say this, 30–60 sec):** I start from the data and access patterns. If the data is relational, needs joins, complex queries, and strong ACID transactions — like banking ledgers or orders — I choose a relational database such as RDS or Aurora. If I need massive scale, predictable low latency, flexible schema, and simple access by key — like sessions, carts, IoT events, or user profiles — I choose NoSQL like DynamoDB. NoSQL needs the access patterns known upfront, while SQL is more flexible for new ad-hoc queries.

**Key points / details:**
- SQL: schema-on-write, joins, ACID, vertical + read-replica scaling.
- NoSQL: horizontal scaling, key-based access, eventual consistency options, schema flexibility.
- Other purpose-built options: ElastiCache/MemoryDB (in-memory), OpenSearch (search), Neptune (graph), Timestream (time-series), DocumentDB (MongoDB-compatible).
- Many systems use both — polyglot persistence.
- Cost model differs: instance-hours for RDS vs requests/storage for DynamoDB on-demand.
- Azure: Azure SQL vs Cosmos DB; GCP: Cloud SQL/Spanner vs Firestore/Bigtable.

**Follow-up:** Can DynamoDB do transactions? — Yes, `TransactWriteItems` and `TransactGetItems` give ACID across up to 100 items, but at higher cost than normal writes; it's not a replacement for complex relational transactions.

---

### Q43. SQS vs SNS vs EventBridge — when do you use each?

**Answer (say this, 30–60 sec):** SQS is a message queue. Producers send messages, and consumers pull and process them at their own speed — great for decoupling and buffering load, with one consumer group per message. SNS is pub/sub: a message published to a topic is pushed to many subscribers at once, like SQS queues, Lambda, HTTP endpoints, email, or SMS. EventBridge is an event bus with content-based rules — it routes events from AWS services, SaaS partners, or my apps to targets by matching event patterns. A common pattern is SNS fan-out to multiple SQS queues.

**Key points / details:**
- SQS Standard: at-least-once, best-effort ordering, nearly unlimited throughput; FIFO: ordered per message group, exactly-once processing with deduplication.
- SQS settings: visibility timeout (default 30 s, max 12 h), retention (default 4 days, max 14 days), long polling (`WaitTimeSeconds` up to 20), DLQ with `maxReceiveCount`.
- SNS: Standard and FIFO topics, message filtering policies per subscription.
- EventBridge: rules with event patterns, schema registry, archive and replay, Pipes (source → target), Scheduler (cron at scale).
- Choose: work queue → SQS; fan-out notifications → SNS; event routing across services/accounts → EventBridge.
- Kinesis Data Streams / MSK for ordered, replayable high-volume streaming.

**Follow-up:** How do you make consumers safe with at-least-once delivery? — Make processing idempotent, for example store processed message IDs or use conditional writes, so duplicates don't cause double effects.

---

### Q44. How do Azure Service Bus, Event Grid, and GCP Pub/Sub compare to AWS messaging?

**Answer (say this, 30–60 sec):** The concepts map directly to what I used on AWS. Azure Service Bus is an enterprise message broker with queues and topics — queues are like SQS, topics with subscriptions are like SNS plus SQS together, and it supports sessions for ordering and dead-lettering. Azure Event Grid is event routing, similar to EventBridge, and Event Hubs is for high-volume streaming, like Kinesis. On GCP, Pub/Sub is a global pub/sub service with topics and push or pull subscriptions, covering both SNS-style and SQS-style use cases. Eventarc routes events to Cloud Run, like EventBridge.

**Key points / details:**
- Service Bus tiers: Basic, Standard (topics), Premium (dedicated resources, larger messages, VNet integration).
- Azure Storage Queues: simple, cheap queue, like basic SQS.
- Pub/Sub features: at-least-once by default, ordering keys, exactly-once delivery option for pull, dead-letter topics, retention and seek/replay.
- GCP Cloud Tasks: explicit task dispatch with rate control.
- Mapping: SQS ≈ Service Bus queue / Pub/Sub pull subscription; SNS ≈ Service Bus topic / Pub/Sub topic; EventBridge ≈ Event Grid / Eventarc; Kinesis ≈ Event Hubs / Pub/Sub (or Managed Kafka).

**Follow-up:** What is a dead-letter queue and why use it? — It holds messages that failed processing after a set number of attempts, so they don't block the queue and can be inspected and replayed later; always alarm on DLQ depth.

---

### Q45. How do you monitor cloud resources with CloudWatch (and Azure Monitor / Cloud Monitoring)?

**Answer (say this, 30–60 sec):** CloudWatch collects metrics, logs, and events from AWS services and my applications. I create dashboards for key metrics like CPU, latency, errors, and queue depth, and alarms that notify through SNS to email, Slack, or PagerDuty, or trigger Auto Scaling. For memory and disk metrics on EC2, I install the CloudWatch agent, because those are not collected by default. Application logs go to CloudWatch Logs, and I query them with Logs Insights. Azure Monitor and Google Cloud Monitoring and Logging work the same way.

**Key points / details:**
- EC2 basic monitoring: 5-minute metrics; detailed: 1-minute (extra cost); custom high-resolution down to 1 second.
- Alarms: static or anomaly detection; composite alarms to reduce noise; actions to SNS, ASG, EC2, Systems Manager.
- Logs: set retention per log group (default is never expire — a cost risk); metric filters turn log patterns into metrics.
- Container Insights for ECS/EKS, Application Signals and X-Ray for tracing, Synthetics canaries for endpoint checks.
- Many teams also use Prometheus/Grafana (Amazon Managed Prometheus/Grafana) for Kubernetes.
- Azure: Azure Monitor metrics, Log Analytics (KQL), Application Insights; GCP: Cloud Monitoring, Cloud Logging, Cloud Trace.
- Logs Insights example: `fields @timestamp, @message | filter @message like /ERROR/ | sort @timestamp desc | limit 20`.

**Follow-up:** What would you alarm on for a web application? — Golden signals: latency (p95/p99 `TargetResponseTime`), traffic, errors (`HTTPCode_Target_5XX_Count`), and saturation (CPU, memory, DB connections), plus unhealthy host count.

---

### Q46. What is the difference between CloudTrail, CloudWatch, and AWS Config? What are the Azure/GCP equivalents?

**Answer (say this, 30–60 sec):** CloudWatch answers "how is my system performing?" — metrics, logs, and alarms. CloudTrail answers "who did what, when, and from where?" — it records API calls in the account for auditing and security investigations. AWS Config answers "what does my resource configuration look like, and how did it change?" — it records configuration history and checks compliance with rules. In Azure, the Activity Log is like CloudTrail for control-plane operations; in GCP, Cloud Audit Logs fill that role.

**Key points / details:**
- CloudTrail Event history: 90 days of management events, free, per region; create an organization trail to S3 (and optionally CloudWatch Logs) for long-term retention.
- Data events (S3 object-level, Lambda invoke) are off by default and cost extra; enable selectively.
- Protect trails: log file validation, S3 Object Lock, separate log-archive account; CloudTrail Lake for SQL queries.
- Config rules (managed or custom), conformance packs, auto-remediation via Systems Manager.
- Azure Activity Log: subscription-level, 90 days retained by default; export with diagnostic settings to Log Analytics.
- GCP Audit Logs: Admin Activity (always on), Data Access (mostly off by default), System Event, Policy Denied.

**Follow-up:** Someone deleted a production security group — how do you find who? — Search CloudTrail for `DeleteSecurityGroup` with the resource ID, check `userIdentity` and `sourceIPAddress`, and if it was an assumed role, trace back the session to the original user.

---

### Q47. How would you design a highly available three-tier web application on AWS?

**Answer (say this, 30–60 sec):** I'd use one VPC across at least two, ideally three, AZs. The web tier is an internet-facing ALB in public subnets, optionally with CloudFront and AWS WAF in front. The app tier runs in private subnets on an Auto Scaling group or EKS/ECS, spread across AZs, with stateless instances. The data tier is RDS or Aurora Multi-AZ in isolated subnets, plus ElastiCache for sessions and caching. Static files go to S3. Security groups allow traffic only tier to tier, and everything is defined with infrastructure as code — I used CloudFormation for this.

**Key points / details:**
- No single points of failure: NAT gateway per AZ, multi-AZ ASG, Multi-AZ DB, ALB is multi-AZ by design.
- Health checks at ALB and ASG levels; target tracking scaling.
- Secrets in Secrets Manager; KMS encryption at rest; TLS with ACM certificates.
- Observability: CloudWatch dashboards and alarms, ALB access logs, CloudTrail, Flow Logs.
- Backups: automated RDS backups, AWS Backup plans; cross-region copies for DR.
- Deployment: rolling or blue/green via CodeDeploy, ECS/EKS rolling updates, or ASG instance refresh.
- Azure version: Front Door → App Gateway → VMSS/AKS → Azure SQL zone-redundant; GCP: Global LB → MIG/GKE → Cloud SQL HA.

**Follow-up:** How do you handle user sessions so any instance can serve any user? — Store sessions in ElastiCache or DynamoDB, or use stateless JWT tokens; avoid sticky sessions as the main solution because they hurt balancing and failover.

---

### Q48. Explain RTO, RPO, and the common cloud DR strategies.

**Answer (say this, 30–60 sec):** RPO, recovery point objective, is how much data we can afford to lose, measured in time — for example, 15 minutes of transactions. RTO, recovery time objective, is how long we can be down before service is restored. AWS describes four DR strategies, from cheapest to most expensive: backup and restore, pilot light, warm standby, and multi-site active-active. Lower RTO and RPO need more running infrastructure and cost more, so the business decides the targets and I pick the matching strategy.

**Key points / details:**
- Backup and restore: hours of RTO; cross-region snapshot/backup copies, IaC to rebuild.
- Pilot light: core data replicated live (e.g., cross-region read replica), compute off or minimal; tens of minutes RTO.
- Warm standby: scaled-down full copy running; scale up and switch DNS on failover.
- Active-active: both regions serve traffic (Route 53 latency/failover, DynamoDB global tables, Aurora Global Database); near-zero RTO/RPO.
- Tools: AWS Backup (cross-region/cross-account), AWS Elastic Disaster Recovery, S3 Cross-Region Replication; Azure Site Recovery; GCP Backup and DR.
- Most important: regular DR drills — an untested plan is not a plan.

**Follow-up:** Is Multi-AZ enough for DR? — It covers AZ failures, not region-wide outages, accidental deletions, or ransomware; you still need backups, ideally in another region and account.

---

### Q49. How would you approach migrating an on-prem application to AWS?

**Answer (say this, 30–60 sec):** I follow three phases: assess, mobilize, and migrate and modernize. First I discover servers, dependencies, and performance data, then group applications into waves. For each app I choose a strategy from the 7 Rs — retire, retain, rehost, relocate, repurchase, replatform, or refactor. Before moving apps, I build the landing zone: accounts, networking, IAM, logging, and connectivity to on-prem.

**Key points / details:**
- 7 Rs: Retire, Retain, Rehost (lift and shift), Relocate (e.g., VMware Cloud on AWS), Repurchase (move to SaaS), Replatform (lift-tinker-shift, e.g., to RDS), Refactor (re-architect, cloud-native).
- Tools: AWS Application Discovery Service / Migration Evaluator, AWS Application Migration Service (MGN) for rehost, DMS for databases, DataSync / Snow Family for data transfer, Migration Hub for tracking.
- Landing zone: AWS Control Tower, Organizations, SCPs, centralized logging, network hub.
- Plan cutover: data sync, DNS TTL lowering, rollback plan, freeze window, smoke tests.
- Compliance for banking: encryption, audit logging, data residency, change approvals.
- Azure Migrate and Google Migration Center are the equivalents.


---

### Q50. An EC2 instance in a private subnet cannot reach the internet or another service. How do you troubleshoot?

**Answer (say this, 30–60 sec):** I go layer by layer. First, the route table of the private subnet — is there a `0.0.0.0/0` route to a NAT gateway, and is that NAT gateway in a public subnet with a route to the Internet Gateway? Then security groups — outbound rules on the instance and inbound on the target. Then NACLs, both directions, including ephemeral ports. Then DNS — can the instance resolve the name, are VPC DNS settings enabled? Finally the OS firewall and proxy settings. I use VPC Reachability Analyzer and Flow Logs to confirm where packets are dropped.

**Key points / details:**
- Connect without SSH or bastion: SSM Session Manager (needs SSM agent, instance role, and NAT or endpoints for `ssm`, `ssmmessages`, `ec2messages`).
- Tests: `curl -v https://example.com`, `nslookup` / `dig`, `nc -zv host 443`, `traceroute`.
- Flow Logs: `REJECT` entries point to SG/NACL; no entries at all may mean a routing issue.
- Check NAT gateway state, Elastic IP, and `ErrorPortAllocation` metric; check the right AZ routing.
- For AWS services, missing VPC endpoint or wrong endpoint policy is common; for on-prem targets, check TGW/VGW routes and propagation.
- Other causes: IMDS/instance role issues for AWS API calls, overlapping CIDRs, proxy env vars.
- Azure: Network Watcher (IP flow verify, next hop); GCP: Connectivity Tests.

**Follow-up:** Everything looks correct but only some instances fail — what then? — Compare their subnets and AZs; often one AZ's route table points to a deleted NAT gateway (blackhole route) or a different NACL is attached.
