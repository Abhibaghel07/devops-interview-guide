# AWS for DevOps - Cheat Sheet

One-page revision. Read it the night before and the morning of the interview.

## Services by purpose

| Purpose | Service(s) | Remember |
|---------|-----------|----------|
| Identity and access | IAM, IAM Identity Center, STS, Organizations (SCPs) | Roles over keys; explicit Deny wins |
| Private network | VPC, subnets, route tables, IGW, NAT GW | Public/private = route table |
| Connect networks | Peering, Transit Gateway, VPN, Direct Connect, PrivateLink | Peering is not transitive |
| Virtual servers | EC2, Auto Scaling, Image Builder | Launch template + ASG across AZs |
| Load balancing | ALB (L7), NLB (L4), GWLB | Health checks drive traffic |
| Block / file / object | EBS (AZ), EFS (Region, NFS), S3 (Region, objects) | EBS is AZ-scoped |
| Relational DB | RDS, Aurora | Multi-AZ = HA, replica = reads |
| NoSQL | DynamoDB | Partition key design matters |
| Cache | ElastiCache (Redis/Valkey, Memcached) | Reduce DB load |
| DNS / CDN | Route 53, CloudFront | Alias records at the apex |
| Containers | ECR, ECS, Fargate, EKS | Task role vs execution role |
| Serverless | Lambda, API Gateway, Step Functions | 15-minute max per run |
| Messaging | SQS (queue), SNS (pub/sub), EventBridge (routing) | Make consumers idempotent |
| Monitoring | CloudWatch (metrics, logs, alarms), X-Ray | Memory needs the agent |
| Audit / compliance | CloudTrail (who did what), Config (what changed) | Data events are off by default |
| Encryption / secrets | KMS, Secrets Manager, Parameter Store | Rotation = Secrets Manager |
| Threat detection | GuardDuty, Security Hub, Inspector, Macie, WAF, Shield | Managed first |
| Infrastructure as code | CloudFormation, CDK, SAM (and Terraform) | Change sets + drift detection |
| Cost | Budgets, Cost Explorer, Anomaly Detection, Compute Optimizer | Billing metric only in us-east-1 |
| Backup / DR | AWS Backup, Elastic Disaster Recovery, S3 CRR | Test the restore |

## Security group vs NACL

| | Security group | Network ACL |
|--|----------------|-------------|
| Level | ENI / instance | Subnet |
| State | **Stateful** (return traffic auto-allowed) | **Stateless** (allow return traffic, ephemeral ports 1024-65535) |
| Rules | Allow only | Allow and Deny |
| Evaluation | All rules together | In number order, first match wins |
| Default | In: deny all; Out: allow all | Default NACL: allow all; custom NACL: deny all |
| Can reference | CIDRs, prefix lists, other SGs | CIDRs only |
| Typical use | Main firewall for every resource | Extra layer, block bad IP ranges |

## ALB vs NLB

| | ALB | NLB |
|--|-----|-----|
| OSI layer | 7 (HTTP, HTTPS, gRPC, WebSocket) | 4 (TCP, UDP, TLS) |
| Routing | Host, path, header, query, method | Port / protocol only |
| Static IP | No (DNS name only) | Yes, one per AZ (or Elastic IP) |
| Client IP | `X-Forwarded-For` header | Preserved |
| Performance | High | Extreme, very low latency |
| Targets | Instance, IP, Lambda | Instance, IP, ALB |
| Extras | WAF, OIDC/Cognito auth, redirects, fixed responses | PrivateLink provider, non-HTTP protocols |
| Pick when | Web apps, microservices, path routing | Games, IoT, fixed IPs, extreme scale, TCP/UDP |

## RDS Multi-AZ vs read replica

| | Multi-AZ (instance) | Read replica |
|--|---------------------|--------------|
| Goal | High availability | Read scaling (and DR if cross-Region) |
| Replication | Synchronous | Asynchronous (lag) |
| Readable | No (standby only) | Yes |
| Failover | Automatic, same endpoint, ~1-2 min | Manual promotion, new endpoint |
| Location | Another AZ, same Region | Same AZ, other AZ, or other Region |
| Count | 1 standby (Multi-AZ cluster: 2 readable standbys) | Up to 15 (MySQL/PostgreSQL/MariaDB) |
| Aurora | Replicas are both readers and failover targets; storage 6 copies in 3 AZs | Aurora Global Database for cross-Region |

## S3 storage classes

| Class | Access | Min duration | Retrieval | AZs |
|-------|--------|--------------|-----------|-----|
| Standard | Frequent | None | Instant, no fee | 3+ |
| Intelligent-Tiering | Unknown / changing | None | Instant (archive tiers optional) | 3+ |
| Standard-IA | Infrequent | 30 days | Instant, per-GB fee | 3+ |
| One Zone-IA | Infrequent, re-creatable | 30 days | Instant, per-GB fee | 1 |
| Glacier Instant Retrieval | Rare, needs ms access | 90 days | Milliseconds | 3+ |
| Glacier Flexible Retrieval | Archive | 90 days | Minutes to hours | 3+ |
| Glacier Deep Archive | Long-term archive | 180 days | Up to ~12-48 hours | 3+ |
| Express One Zone | Very low latency | None | Single-digit ms | 1 |

S3 facts: 11 nines durability, strong consistency, 5 TB max object, Block Public Access on by default, SSE-S3 encryption by default, ACLs disabled by default.

## DR strategies (RTO / RPO)

| Strategy | What runs in DR Region | RPO | RTO | Cost |
|----------|------------------------|-----|-----|------|
| Backup and restore | Only backups | Hours | Hours (up to a day) | $ |
| Pilot light | Data replicated, app off | Minutes | Tens of minutes | $$ |
| Warm standby | Small full copy running | Seconds-minutes | Minutes | $$$ |
| Multi-site active/active | Full copy serving traffic | Near zero | Near zero | $$$$ |

**RTO** = how long down is acceptable. **RPO** = how much data loss (in time) is acceptable.

## CIDR quick math

Usable IPs in an AWS subnet = **2^(32 - prefix) - 5**.

AWS reserves 5 IPs per subnet (example `10.0.1.0/24`):
- `.0` network address
- `.1` VPC router
- `.2` DNS server (VPC base + 2)
- `.3` reserved for future use
- `.255` last address (broadcast not supported, still reserved)

| Prefix | Total IPs | Usable in AWS |
|--------|-----------|---------------|
| /16 | 65,536 | 65,531 |
| /20 | 4,096 | 4,091 |
| /22 | 1,024 | 1,019 |
| /24 | 256 | 251 |
| /25 | 128 | 123 |
| /26 | 64 | 59 |
| /27 | 32 | 27 |
| /28 | 16 | 11 (smallest subnet allowed) |

VPC size: /16 (largest) to /28 (smallest). Private ranges: `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`. Do not overlap CIDRs you may connect later.

## Purchasing options in one line each

- **On-Demand:** no commitment, full price.
- **Savings Plans:** commit USD/hour for 1 or 3 years; Compute SP covers EC2, Fargate, Lambda.
- **Reserved Instances:** older, commit to a configuration.
- **Spot:** up to ~90% cheaper, 2-minute interruption notice.
- **Dedicated Hosts:** physical server for licensing.

## Messaging in one line each

- **SQS:** queue, consumer pulls, at-least-once (Standard) or ordered exactly-once processing (FIFO), DLQ, visibility timeout.
- **SNS:** topic, pushes to many subscribers (fan-out).
- **EventBridge:** event bus with content-based rules, many AWS/SaaS sources, Scheduler.

## Monitoring trio

- **CloudWatch:** how is it performing? (metrics, logs, alarms)
- **CloudTrail:** who did what, when, from where? (API audit)
- **Config:** what does the configuration look like now and before? Is it compliant?

## Troubleshooting quick map

| Symptom | First checks |
|---------|-------------|
| Private EC2 no internet | Route `0.0.0.0/0 -> NAT`, NAT in public subnet with EIP, public RT `-> IGW`, NACL ephemeral ports |
| ALB 502 | App crash, wrong port, keep-alive shorter than ALB idle timeout, bad response |
| ALB 503 | No healthy targets / empty target group, health check path, SG from ALB |
| ALB 504 | Target slow or unreachable, idle timeout, SG/NACL, DB slow |
| S3 AccessDenied | Caller identity, IAM, bucket policy Deny, BPA, KMS, SCP, endpoint policy, ListBucket for 404 |
| SSH timeout | SG 22 from your IP, NACL, public IP, IGW route |
| SSH permission denied | Username, key, `chmod 400` |
| High bill | Cost Explorer by service/Region, NAT, data transfer, idle resources, compromise |

## 10 things to remember before an interview

1. **Shared responsibility:** AWS secures the cloud; you secure what you put in it (IAM, data, SGs, OS patches).
2. **Use roles, not access keys,** for EC2, Lambda, ECS, EKS and CI/CD (OIDC). Least privilege, MFA, no root use.
3. **Policy evaluation:** default deny -> explicit Deny always wins -> need an Allow (and SCPs/boundaries must allow). Cross-account needs both sides.
4. **Public vs private subnet** is decided by the route table (IGW route). Private outbound needs NAT (one per AZ for HA) or VPC endpoints.
5. **SG is stateful, allow-only; NACL is stateless, ordered, allow and deny.**
6. **High availability = at least two AZs** for every layer: ALB + ASG + RDS Multi-AZ, stateless app servers.
7. **Multi-AZ is for availability, read replicas are for reads (and cross-Region DR).**
8. **S3:** private by default, Block Public Access, versioning + lifecycle + encryption, OAC with CloudFront.
9. **DR:** start from RTO/RPO, then choose backup-restore, pilot light, warm standby or active/active. Test it.
10. **Cost:** budgets and alerts first, tags, right-size, Savings Plans + Spot, delete idle resources, watch NAT and data transfer.

---

Next: practise answers in [04-Interview-QA.md](04-Interview-QA.md).
