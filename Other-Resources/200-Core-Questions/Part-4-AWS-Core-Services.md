# Part 4 — AWS Core Services (Q76–Q100)

> **How to use this part:** Say the short answer first, then go deeper only if the interviewer shows interest.
> The interviewer knows AWS and GCP well, so be precise with terms and mention trade-offs (cost, HA, security).
> Anything in [brackets] is a placeholder — fill it in only with true details or skip it.

---

### Q76. Regions, Availability Zones, Local Zones and edge locations — how do they affect architecture?

**Short answer (say this first, ~20–30 sec):** A Region is a separate geographic area, and each Region has multiple Availability Zones, which are isolated data centre groups with low-latency links. For high availability I spread workloads across at least two or three AZs; for disaster recovery or data residency I think about multiple Regions. Local Zones bring compute closer to specific cities, and edge locations are used by CloudFront, Route 53 and Global Accelerator for caching and fast entry into the AWS network.

**Detailed explanation (how to explain it to the interviewer):**

| Concept | What it is | Architecture impact |
|---|---|---|
| Region | Fully independent area (e.g. `ap-south-1`) | Data residency, latency to users, service availability, DR scope |
| AZ | One or more data centres with separate power/network | Multi-AZ = survive a data centre failure; subnets are AZ-scoped |
| Local Zone | Extension of a Region in a metro area | Single-digit ms latency for gaming, media, hybrid |
| Wavelength | AWS inside telecom 5G networks | Ultra-low latency mobile apps |
| Edge location / PoP | CloudFront, Route 53, Global Accelerator | Cache content, terminate TLS near users, DDoS absorption with Shield |

- **Why it matters:** many resources are AZ-scoped (subnets, EBS volumes, instances), so my design has to repeat subnets and NAT per AZ.
- **Cross-AZ data transfer costs money**, so chatty services across AZs add cost. I keep HA but watch traffic patterns.
- **AZ names are mapped per account** — `us-east-1a` in my account may not be the same physical AZ in yours. Use AZ IDs (`use1-az1`) when sharing across accounts.
- **Multi-Region** is for DR (RTO/RPO targets) or global users — it adds complexity: data replication, DNS failover, and duplicated pipelines.

```bash
aws ec2 describe-availability-zones --region ap-south-1 \
  --query "AvailabilityZones[].[ZoneName,ZoneId,ZoneType]" --output table
```

**Likely follow-ups:**
- *Is multi-AZ enough for DR?* It protects against a data-centre failure, but not a Regional issue or a bad deployment; for strict DR you add cross-Region backups or a warm standby.
- *Why use AZ IDs?* Because AZ names are shuffled per account; AZ IDs are the same physical location for everyone, which matters for PrivateLink and shared subnets.

---

### Q77. IAM — users, groups, roles, policies; how is a request evaluated (explicit deny, allow, implicit deny)?

**Short answer (say this first, ~20–30 sec):** Users are long-term identities, groups are collections of users to attach policies, roles are identities assumed for temporary credentials, and policies are JSON documents that allow or deny actions on resources. Evaluation is simple: everything starts as implicit deny, any explicit deny wins, and the request is allowed only if some policy explicitly allows it and nothing else — SCP, permission boundary or session policy — blocks it.

**Detailed explanation (how to explain it to the interviewer):**

- **Policy types:** identity-based (on user/group/role), resource-based (S3 bucket policy, KMS key policy, SQS policy), permission boundaries, SCPs/RCPs from Organizations, and session policies.
- **Evaluation order (simplified):**
  1. Default = **implicit deny**.
  2. Check all applicable policies for an **explicit Deny** — if found, final answer is Deny.
  3. SCPs (and RCPs) must allow it.
  4. Resource-based policy can allow it (in the same account it can grant access on its own).
  5. Permission boundary must allow it.
  6. Session policy must allow it (if used).
  7. Identity-based policy must allow it.
- So the effective permission is the **intersection** of guardrails (SCP, boundary, session) and the **union** of grants (identity + resource policy).

```json
{
  "Version": "2012-10-17",
  "Statement": [
    { "Effect": "Allow", "Action": ["s3:GetObject"], "Resource": "arn:aws:s3:::app-config/*" },
    { "Effect": "Deny", "Action": "s3:*", "Resource": "*",
      "Condition": { "Bool": { "aws:SecureTransport": "false" } } }
  ]
}
```

- **Best practices:** least privilege, no long-term access keys for humans (use IAM Identity Center/SSO), roles for workloads, MFA, use IAM Access Analyzer to find unused permissions and external access.
- **Debugging:** `aws iam simulate-principal-policy` and the CloudTrail `errorCode: AccessDenied` events. Newer AccessDenied messages also say which policy type caused the deny.

**Likely follow-ups:**
- *Cross-account: is a resource policy alone enough?* No — for cross-account, both the caller's identity policy and the resource policy must allow it.
- *Difference between inline and managed policies?* Managed policies are reusable and versioned; inline policies are tied to one identity and deleted with it — I prefer customer-managed policies.

---

### Q78. IAM role vs IAM user; STS AssumeRole; how does cross-account access work?

**Short answer (say this first, ~20–30 sec):** An IAM user has long-term credentials like a password or access keys, while a role has no credentials of its own — you assume it and STS gives you temporary credentials that expire. For cross-account access, the target account creates a role with a trust policy that trusts the source account or a specific role, and the source identity needs `sts:AssumeRole` permission on that role ARN.

**Detailed explanation (how to explain it to the interviewer):**

| | IAM user | IAM role |
|---|---|---|
| Credentials | Long-term (password, access keys) | Temporary (STS, 15 min to 12 h) |
| Who uses it | Legacy humans, some third-party tools | EC2, Lambda, EKS pods, CI/CD, SSO users, other accounts |
| Risk | Keys can leak and live forever | Short-lived, auto-rotated |

- A role has two parts: **trust policy** (who can assume it) and **permission policy** (what it can do).
- **Cross-account flow:** Account B (target) creates role `DeployRole` trusting Account A. Account A's Jenkins role has permission to call `sts:AssumeRole` on that ARN. STS returns AccessKey/SecretKey/SessionToken.

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": { "AWS": "arn:aws:iam::111111111111:role/jenkins-agent" },
    "Action": "sts:AssumeRole",
    "Condition": { "StringEquals": { "sts:ExternalId": "[external-id]" } }
  }]
}
```

```bash
aws sts assume-role --role-arn arn:aws:iam::222222222222:role/DeployRole \
  --role-session-name jenkins-build-123
aws sts get-caller-identity   # always check who you are
```

- **ExternalId** protects against the "confused deputy" problem when a third party assumes roles in your account.
- **Other STS flows:** `AssumeRoleWithWebIdentity` (OIDC — GitHub Actions, EKS IRSA), EKS Pod Identity, `AssumeRoleWithSAML` (corporate SSO).
- **Role chaining** limits the session to 1 hour.

**Likely follow-ups:**
- *How do pods in EKS get AWS access?* IRSA (OIDC + `AssumeRoleWithWebIdentity`) or the newer EKS Pod Identity agent — both give per-service-account roles instead of using the node role.
- *How do you find who did an action via an assumed role?* CloudTrail shows `assumed-role/RoleName/SessionName`, so meaningful session names are important.

---

### Q79. AWS Organizations, SCPs and permission boundaries — differences.

**Short answer (say this first, ~20–30 sec):** AWS Organizations groups many accounts into OUs with consolidated billing and central policies. SCPs are guardrails applied to accounts or OUs that set the maximum permissions for every principal in those accounts — they never grant anything. Permission boundaries do the same thing but at the level of a single IAM user or role, usually to let teams create their own roles safely.

**Detailed explanation (how to explain it to the interviewer):**

| | SCP | Permission boundary |
|---|---|---|
| Scope | Account / OU / root of org | One IAM user or role |
| Managed by | Org management (or delegated admin) | Account admins |
| Grants permissions? | No — max limit only | No — max limit only |
| Affects root user of member account? | Yes | No |
| Typical use | "No one can leave the org, disable CloudTrail, use non-approved Regions" | "Developers can create roles, but only with this boundary" |

- **Effective permissions** = identity policy ∩ SCP ∩ boundary (minus any explicit deny).
- SCPs do **not** affect the management account and do not affect service-linked roles.
- **RCPs (Resource Control Policies)** are newer — they limit what can be done *to resources* in your accounts (for example, block external principals from your S3 buckets), complementing SCPs which limit principals.
- **Declarative policies** can enforce service configuration (for example, block public AMI sharing) across the org.

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Sid": "DenyOutsideApprovedRegions",
    "Effect": "Deny",
    "NotAction": ["iam:*", "organizations:*", "sts:*", "support:*", "cloudfront:*", "route53:*"],
    "Resource": "*",
    "Condition": { "StringNotEquals": { "aws:RequestedRegion": ["ap-south-1", "eu-west-1"] } }
  }]
}
```

- **Typical landing zone:** Control Tower, OUs like Security, Infrastructure, Workloads (Prod/Non-Prod), Sandbox; central CloudTrail and Config into a log-archive account.

**Likely follow-ups:**
- *If an SCP allows `s3:*`, can a user with no IAM policy read S3?* No — SCPs only filter; the identity still needs an Allow.
- *Why does the deny-Region SCP exclude IAM and CloudFront?* They are global services that run through `us-east-1`, so blocking them would break normal operations.

---

### Q80. Design a production VPC for a 3-tier application.

**Short answer (say this first, ~20–30 sec):** I use one VPC spread across three AZs, with three subnet layers in each AZ: public subnets for the ALB and NAT Gateways, private app subnets for EC2, EKS or ECS, and isolated data subnets for RDS or ElastiCache with no internet route. Security groups chain tier to tier, VPC endpoints keep AWS traffic private, and Flow Logs plus infrastructure as code make it auditable and repeatable.

**Detailed explanation (how to explain it to the interviewer):**

```
VPC 10.20.0.0/16  (3 AZs)
 Public  /24 x3  -> ALB, NAT GW (one per AZ)        route 0.0.0.0/0 -> IGW
 App     /20 x3  -> EC2 ASG / EKS nodes / pods      route 0.0.0.0/0 -> NAT in same AZ
 Data    /24 x3  -> RDS Multi-AZ, ElastiCache       no internet route
```

- **Traffic flow:** Users -> Route 53 -> (CloudFront + WAF) -> ALB in public subnets -> app tier -> DB tier.
- **Security groups by reference:** `alb-sg` allows 443 from internet; `app-sg` allows 8080 only from `alb-sg`; `db-sg` allows 5432 only from `app-sg`. No IP-based rules between tiers.
- **NACLs:** mostly default; optionally a stricter NACL on the data subnets.
- **Egress:** NAT Gateway per AZ for HA; S3 and DynamoDB gateway endpoints (free); interface endpoints for ECR, STS, Secrets Manager, CloudWatch Logs, SSM.
- **Admin access:** no bastion with SSH open — use SSM Session Manager or EC2 Instance Connect Endpoint.
- **Size the app subnets large** if EKS uses VPC CNI, because every pod takes a VPC IP.
- **Observability and security:** VPC Flow Logs, CloudTrail, GuardDuty, ALB access logs.
- **Hybrid:** Transit Gateway or VPN/Direct Connect attachment, so CIDR must not overlap with on-prem.

```hcl
module "vpc" {
  source             = "terraform-aws-modules/vpc/aws"
  name               = "prod"
  cidr               = "10.20.0.0/16"
  azs                = ["ap-south-1a", "ap-south-1b", "ap-south-1c"]
  public_subnets     = ["10.20.0.0/24", "10.20.1.0/24", "10.20.2.0/24"]
  private_subnets    = ["10.20.16.0/20", "10.20.32.0/20", "10.20.48.0/20"]
  database_subnets   = ["10.20.100.0/24", "10.20.101.0/24", "10.20.102.0/24"]
  enable_nat_gateway = true
  one_nat_gateway_per_az = true
}
```

**Likely follow-ups:**
- *Why not put RDS in the private app subnet?* Separate data subnets give their own route table (no NAT) and a clear blast-radius boundary for NACLs and audits.
- *How do private instances get patches?* Through NAT Gateway or, better, through VPC endpoints and an internal repo like Nexus.

---

### Q81. CIDR and subnetting — how to calculate, AWS reserved IPs, how to plan VPC CIDRs.

**Short answer (say this first, ~20–30 sec):** The CIDR prefix tells how many bits are network bits; the number of addresses is 2 to the power of (32 minus prefix), so a /24 has 256 addresses. AWS reserves 5 IPs in every subnet, so a /24 gives 251 usable. A VPC can be from /16 to /28, and I plan CIDRs centrally so they never overlap with other VPCs or on-prem networks.

**Detailed explanation (how to explain it to the interviewer):**

| Prefix | Total IPs | Usable in AWS |
|---|---|---|
| /16 | 65,536 | 65,531 |
| /20 | 4,096 | 4,091 |
| /24 | 256 | 251 |
| /26 | 64 | 59 |
| /28 | 16 | 11 |

- **5 reserved IPs** in `10.0.1.0/24`: `.0` network, `.1` VPC router, `.2` DNS (Amazon-provided resolver, base+2), `.3` reserved for future, `.255` broadcast (not supported but reserved).
- **How I calculate quickly:** /16 split into /20 gives 16 subnets of 4,096; split into /24 gives 256 subnets. Each extra bit doubles the number of subnets and halves the size.
- **Planning rules:**
  - Use RFC 1918 ranges (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`); also 100.64.0.0/10 is used for secondary CIDRs in EKS.
  - **No overlap** with on-prem, other VPCs, or partners — peering and Transit Gateway cannot route overlapping CIDRs.
  - Give each account/environment its own block, e.g. `10.20.0.0/16` prod, `10.21.0.0/16` stage.
  - Leave room: you can add secondary CIDRs later, but you cannot resize a subnet.
  - Use **AWS VPC IPAM** to allocate CIDRs from pools and detect overlaps across the organisation.
  - EKS with VPC CNI eats IPs fast — use larger private subnets, prefix delegation, or a secondary CIDR for pods.

```bash
python3 -c "import ipaddress; print(list(ipaddress.ip_network('10.20.0.0/16').subnets(new_prefix=20))[:3])"
```

**Likely follow-ups:**
- *Can you change a VPC CIDR?* You cannot change the primary CIDR, but you can add up to several secondary CIDRs (default quota 5).
- *Smallest subnet?* /28, which gives 11 usable IPs.

---

### Q82. Public vs private subnets; Internet Gateway vs NAT Gateway (HA, cost).

**Short answer (say this first, ~20–30 sec):** A subnet is public only because its route table sends 0.0.0.0/0 to an Internet Gateway; a private subnet has no such route. The Internet Gateway allows two-way internet traffic for resources with public IPs, while a NAT Gateway lets private resources go out to the internet without being reachable from outside. NAT Gateway is zonal, so for HA I put one in each AZ, and it is charged per hour plus per GB processed, which can become a big cost.

**Detailed explanation (how to explain it to the interviewer):**

| | Internet Gateway | NAT Gateway |
|---|---|---|
| Direction | Inbound + outbound | Outbound only (connections initiated from inside) |
| Needs public IP on instance | Yes | No — NAT has an Elastic IP |
| HA | Highly available by design, one per VPC | Zonal — deploy one per AZ |
| Cost | Free (data transfer still charged) | Hourly + per-GB processing (approximate, check pricing page) |
| Bandwidth | Not a bottleneck | Scales up to ~100 Gbps |

- **Route tables:**
  - Public: `0.0.0.0/0 -> igw-xxx`
  - Private (AZ-a): `0.0.0.0/0 -> nat-in-az-a` — each AZ routes to its own NAT so an AZ failure doesn't kill egress in others and you avoid cross-AZ charges.
- **Cost reduction ideas:**
  - Gateway endpoints for S3/DynamoDB (free) so large S3 traffic bypasses NAT.
  - Interface endpoints for ECR, CloudWatch, STS if traffic is high.
  - Single NAT in non-prod accounts (accept the AZ risk).
  - Check NAT `BytesOutToDestination` metrics and Flow Logs to find top talkers.
- **IPv6:** use an **Egress-only Internet Gateway** for outbound-only IPv6.
- **NAT instance** is the old self-managed option — cheaper but you manage HA and patching. Not recommended for production.
- AWS now also offers a **Regional NAT Gateway** mode that spans AZs automatically — worth mentioning but I would confirm details for the Region.

**Likely follow-ups:**
- *Why does a private EC2 fail to pull from ECR?* No NAT route or missing ECR API/DKR + S3 endpoints, or security group blocks 443 to the endpoint.
- *Can a NAT Gateway be used for inbound?* No — for inbound you use a load balancer in the public subnet.

---

### Q83. Security Group vs NACL (stateful vs stateless, ephemeral ports).

**Short answer (say this first, ~20–30 sec):** Security groups work at the ENI level, are stateful, and have only allow rules — if inbound is allowed, the response is automatically allowed. NACLs work at the subnet level, are stateless, support allow and deny, and rules are evaluated in number order, so I must allow the return traffic on ephemeral ports explicitly. In practice I use security groups as the main control and NACLs as a coarse extra layer, for example to block a bad IP range.

**Detailed explanation (how to explain it to the interviewer):**

| | Security Group | NACL |
|---|---|---|
| Level | Instance / ENI | Subnet |
| State | Stateful | Stateless |
| Rules | Allow only | Allow and Deny |
| Evaluation | All rules together | Lowest number first, first match wins |
| Default | New SG: deny inbound, allow all outbound | Default NACL allows all; custom NACL denies all |
| References | Can reference other SGs | IP CIDRs only |

- **Ephemeral ports:** when a client connects to my server on 443, the client uses a random source port (Linux 32768–60999, Windows 49152–65535, ELB/NAT 1024–65535). With a NACL I must allow outbound `1024-65535` back to clients, and for my outbound calls, allow inbound `1024-65535` for the responses.

```
NACL inbound:  100 ALLOW TCP 443 0.0.0.0/0
               110 ALLOW TCP 1024-65535 0.0.0.0/0   (responses to my outbound calls)
               *   DENY all
NACL outbound: 100 ALLOW TCP 1024-65535 0.0.0.0/0   (responses to clients)
               110 ALLOW TCP 443 0.0.0.0/0
```

- **Good SG practice:** reference SGs instead of CIDRs (`db-sg` allows 5432 from `app-sg`), no `0.0.0.0/0` on SSH, tag and manage via Terraform.
- **Troubleshooting:** VPC Flow Logs show `REJECT`; if inbound is ACCEPT but the reply is REJECT, it is almost always a NACL (stateless) problem. **Reachability Analyzer** helps prove the path.
- Limits: SGs have rule quotas per SG and per ENI — large IP lists are better with **managed prefix lists**.

**Likely follow-ups:**
- *Can you block a single IP with a security group?* No, SGs have no deny — use NACL deny or AWS WAF for HTTP traffic.
- *Timeout vs connection refused?* Timeout usually means SG/NACL/routing dropped the packet; refused means the packet arrived but nothing listens on the port.

---

### Q84. VPC Peering vs Transit Gateway vs PrivateLink — when to use each.

**Short answer (say this first, ~20–30 sec):** VPC Peering is a simple one-to-one connection between two VPCs, with no transitive routing and no extra hourly charge. Transit Gateway is a regional hub that connects many VPCs, VPNs and Direct Connect with central route tables — it is the choice once you have more than a few VPCs. PrivateLink is different: it exposes one specific service through an endpoint, not the whole network, and it even works with overlapping CIDRs.

**Detailed explanation (how to explain it to the interviewer):**

| | VPC Peering | Transit Gateway | PrivateLink |
|---|---|---|---|
| Model | Mesh, 1:1 | Hub and spoke | Consumer endpoint -> provider NLB/service |
| Transitive | No | Yes (route tables control it) | N/A — service-level only |
| Overlapping CIDR | Not allowed | Not allowed (for routed traffic) | Allowed |
| Scale | n(n-1)/2 connections — messy beyond ~10 | Thousands of attachments | Many consumers per service |
| Cost | Only data transfer (free within same AZ) | Per attachment hour + per GB | Per endpoint hour + per GB |
| Hybrid (VPN/DX) | No | Yes | Consumers can reach via DX/VPN to the endpoint |

- **Peering** — two VPCs, low cost, low latency. Example: shared-services VPC with one app VPC.
- **Transit Gateway** — multi-account landing zones, central egress VPC (one set of NAT Gateways), inspection VPC with firewalls, hybrid connectivity. Separate TGW route tables give segmentation, e.g. prod cannot talk to dev. Share it across accounts with **AWS RAM**.
- **PrivateLink** — SaaS or internal platform team exposes an API to many consumer VPCs; consumers see only one ENI, very small attack surface, one-directional (consumer initiates).
- **VPC Lattice** — newer option for service-to-service connectivity at L7 with auth policies, across VPCs and accounts; good to mention for microservices.
- **Cloud WAN** — global managed network for multi-Region at larger scale.

```bash
aws ec2 create-transit-gateway-vpc-attachment --transit-gateway-id tgw-123 \
  --vpc-id vpc-abc --subnet-ids subnet-a subnet-b subnet-c
```

**Likely follow-ups:**
- *Two teams have the same CIDR and need to talk — what do you do?* Use PrivateLink (or VPC Lattice) to expose the specific service, or private NAT Gateway; routing-based options won't work.
- *GCP comparison?* VPC peering in GCP is similar and also non-transitive; Network Connectivity Center is the closest to Transit Gateway, and Private Service Connect is like PrivateLink.

---

### Q85. VPC Endpoints — gateway vs interface endpoints, endpoint policies, cost benefit.

**Short answer (say this first, ~20–30 sec):** VPC endpoints let resources in private subnets reach AWS services without going over the internet or NAT. Gateway endpoints exist only for S3 and DynamoDB; they are a route-table entry and are free. Interface endpoints use PrivateLink — an ENI with a private IP in your subnet — they work for most services, cost per hour per AZ plus per GB, and can be secured with security groups and endpoint policies.

**Detailed explanation (how to explain it to the interviewer):**

| | Gateway endpoint | Interface endpoint |
|---|---|---|
| Services | S3, DynamoDB | Most AWS services (ECR, STS, SSM, KMS, Secrets Manager, Logs, S3 too) |
| How | Prefix list route in route table | ENI + private DNS in each chosen subnet |
| Cost | Free | Hourly per AZ + per GB (approximate) |
| Security group | No | Yes |
| From on-prem / peered VPC | No | Yes |

- **Endpoint policy** — a resource policy on the endpoint to limit what can go through it. Example: only allow access to our own buckets, which stops data exfiltration to personal buckets.

```json
{
  "Statement": [{
    "Effect": "Allow",
    "Principal": "*",
    "Action": ["s3:GetObject", "s3:PutObject"],
    "Resource": "arn:aws:s3:::prod-artifacts-*/*"
  }]
}
```

- **Bucket side:** bucket policy with `aws:SourceVpce` condition to accept requests only through the endpoint.
- **Private DNS:** for interface endpoints, enable private DNS so the normal service name (`secretsmanager.ap-south-1.amazonaws.com`) resolves to private IPs — no code change.
- **Cost benefit:** NAT charges per GB processed. Pulling large container images or writing logs through NAT can cost much more than an endpoint. S3 gateway endpoint is free, so it's always worth adding.
- **Private EKS/ECS nodes typically need:** `ecr.api`, `ecr.dkr`, S3 gateway (image layers), `sts`, `logs`, `ec2`, `elasticloadbalancing`, `ssm`.
- In multi-account setups, centralise interface endpoints in a shared-services VPC and share them via Transit Gateway + Route 53 private hosted zones to reduce cost.

```bash
aws ec2 create-vpc-endpoint --vpc-id vpc-abc --vpc-endpoint-type Gateway \
  --service-name com.amazonaws.ap-south-1.s3 --route-table-ids rtb-app-a rtb-app-b
```

**Likely follow-ups:**
- *Why still need the S3 endpoint when using ECR endpoints?* ECR stores image layers in S3, so layer downloads go to S3.
- *Can on-prem use a gateway endpoint?* No — on-prem over VPN/DX must use an interface endpoint for S3.

---

### Q86. Site-to-Site VPN vs Direct Connect; hybrid DNS with Route 53 Resolver.

**Short answer (say this first, ~20–30 sec):** Site-to-Site VPN is an encrypted IPsec tunnel over the internet — quick to set up, cheaper, but with variable latency and about 1.25 Gbps per tunnel. Direct Connect is a dedicated private link from your data centre to AWS — consistent latency and high bandwidth, but it takes weeks to provision and is not encrypted by default. For hybrid DNS I use Route 53 Resolver inbound endpoints so on-prem can resolve AWS names, and outbound endpoints with forwarding rules so AWS can resolve on-prem domains.

**Detailed explanation (how to explain it to the interviewer):**

| | Site-to-Site VPN | Direct Connect |
|---|---|---|
| Path | Internet, IPsec | Private fibre via DX location |
| Setup time | Minutes/hours | Weeks |
| Bandwidth | ~1.25 Gbps per tunnel (ECMP with TGW to scale) | 1, 10, 100 Gbps dedicated; hosted smaller |
| Encryption | Yes | No by default — use MACsec or VPN over DX |
| Cost | Hourly + data out | Port hours + lower data transfer out rate |

- **HA:** each VPN connection has 2 tunnels to different AWS endpoints — use both with BGP. For DX, AWS recommends two connections at two DX locations for critical workloads; a common budget option is **DX primary + VPN backup**.
- **Attach to:** Virtual Private Gateway (single VPC) or **Transit Gateway** (many VPCs); DX uses a Direct Connect Gateway.
- **Hybrid DNS with Route 53 Resolver:**
  - **Inbound endpoint** — IPs in your VPC; on-prem DNS servers forward `aws.company.internal` to them.
  - **Outbound endpoint + forwarding rule** — VPC resolver forwards `corp.company.com` to on-prem DNS servers.
  - Share rules across accounts with **AWS RAM**.
  - **Resolver DNS Firewall** can block malicious domains.

```bash
aws route53resolver create-resolver-rule --rule-type FORWARD \
  --domain-name corp.example.com --resolver-endpoint-id rslvr-out-123 \
  --target-ips Ip=10.0.0.10,Port=53 Ip=10.0.0.11,Port=53 --creator-request-id rule-001
```

**Likely follow-ups:**
- *How do you encrypt Direct Connect?* MACsec on supported dedicated connections, or run IPsec VPN over a DX public/transit VIF.
- *Why does a hybrid name not resolve from an EC2?* Check the resolver rule is associated with that VPC, the outbound endpoint SG allows port 53 TCP/UDP, and on-prem firewalls allow the endpoint IPs.

---

### Q87. EC2 instance families and purchasing options (On-Demand, Reserved, Savings Plans, Spot) — how to choose.

**Short answer (say this first, ~20–30 sec):** Instance families are optimised for different needs: general purpose M and T, compute C, memory R and X, storage I and D, and accelerated P, G and Inf. For buying, I cover the steady baseline with Savings Plans or Reserved Instances, use On-Demand for spiky or unknown load, and use Spot for fault-tolerant work like CI agents or batch, which can save up to around 90% but can be interrupted with a two-minute warning.

**Detailed explanation (how to explain it to the interviewer):**

- **Naming:** `m7g.large` = family `m`, generation `7`, attribute `g` (Graviton/ARM), size `large`. Other letters: `i` Intel, `a` AMD, `d` local NVMe, `n` network-optimised.
- **Graviton** gives better price-performance (often ~20% or more) — needs ARM64 images (multi-arch Docker builds).
- **T instances** are burstable with CPU credits — fine for dev, risky for steady production load.

| Option | Commitment | Discount | Best for |
|---|---|---|---|
| On-Demand | None | 0% | Spiky, short-term, unknown |
| Compute Savings Plan | $/hour for 1 or 3 yr | Up to ~66% | Flexible: any family, Region, EC2/Fargate/Lambda |
| EC2 Instance Savings Plan | Family + Region | Up to ~72% | Stable known family |
| Reserved Instances | Specific type, 1/3 yr | Up to ~72% | Legacy; RDS/ElastiCache still use RIs |
| Spot | None, can be reclaimed | Up to ~90% | CI, batch, stateless, EKS workers with diversity |
| Capacity Reservations / Capacity Blocks | Capacity, not price | None (combine with SP) | Guarantee capacity in an AZ / GPUs |
| Dedicated Hosts | Physical server | — | BYOL licensing, compliance |

- **How I choose:** right-size first (Compute Optimizer), then commit Savings Plans to ~70–80% of the steady baseline, rest On-Demand, and push interruptible work to Spot.
- **Spot best practice:** diversify across many instance types and AZs, use `price-capacity-optimized` allocation, handle the 2-minute notice (Karpenter or node termination handler drains the node), and use capacity rebalancing.

```bash
aws ec2 describe-spot-price-history --instance-types m6i.large m7g.large \
  --product-descriptions "Linux/UNIX" --max-items 5
```

**Likely follow-ups:**
- *Savings Plans vs RIs?* Savings Plans commit to dollars per hour and apply automatically across families/Regions (Compute SP), so they're more flexible; RIs are still needed for services like RDS.
- *What happens when Spot is reclaimed?* You get a 2-minute interruption notice via metadata and EventBridge; the instance is terminated, stopped or hibernated as configured.

---

### Q88. EBS volume types (gp3, io2, st1), snapshots, encryption, resizing online.

**Short answer (say this first, ~20–30 sec):** EBS is network block storage for EC2, tied to one AZ. gp3 is the default general-purpose SSD — 3,000 IOPS and 125 MB/s baseline, and I can raise IOPS and throughput independently of size. io2 Block Express is for critical databases needing very high IOPS and durability, and st1/sc1 are cheap HDDs for large sequential workloads. Snapshots are incremental and stored in S3, encryption uses KMS, and I can resize or change type online with Elastic Volumes.

**Detailed explanation (how to explain it to the interviewer):**

| Type | Use case | Key numbers (approx.) |
|---|---|---|
| gp3 | Boot, most apps, dev DBs | 3,000 IOPS / 125 MB/s free baseline; since 2025 up to 80,000 IOPS / 2,000 MB/s and 64 TiB (earlier limit was 16,000 / 1,000) |
| gp2 | Legacy | IOPS tied to size (3 IOPS/GB, burst) — migrate to gp3, usually ~20% cheaper |
| io2 Block Express | Critical DBs (Oracle, SQL Server) | Up to 256,000 IOPS, 99.999% durability, Multi-Attach |
| st1 | Big data, logs, streaming | Throughput HDD, cannot be boot |
| sc1 | Cold data | Cheapest HDD |

- **Snapshots:** point-in-time, incremental, stored regionally (survive AZ failure). Copy across Regions/accounts for DR. Automate with **Data Lifecycle Manager** or **AWS Backup**. Snapshot Archive tier for long retention. **Fast Snapshot Restore** avoids first-read latency on restored volumes.
- **Encryption:** AES-256 with KMS; covers data at rest, in transit to the instance, and snapshots. Turn on **EBS encryption by default** per Region. You cannot encrypt an existing unencrypted volume directly — snapshot, copy with encryption, create a new volume.
- **Online resize:**

```bash
aws ec2 modify-volume --volume-id vol-123 --size 200 --volume-type gp3 --iops 6000 --throughput 250
# then inside the OS:
sudo growpart /dev/nvme0n1 1
sudo xfs_growfs -d /          # XFS
# or: sudo resize2fs /dev/nvme0n1p1   (ext4)
```

- You can only **increase** size, and you must wait (about 6 hours) between modifications on the same volume.
- **AZ-bound:** to move a volume to another AZ, snapshot and restore. This matters for Kubernetes — a pod with an EBS PVC must be scheduled in the same AZ (`WaitForFirstConsumer` binding mode in the StorageClass).

**Likely follow-ups:**
- *Why does my EKS pod stay Pending after rescheduling?* The EBS volume is in another AZ than the new node; use topology-aware StorageClass and node groups in each AZ.
- *Is a snapshot consistent?* It's crash-consistent; for app consistency, flush/freeze the filesystem or use AWS Backup with VSS for Windows.

---

### Q89. EBS vs EFS vs S3 vs instance store — when to use which.

**Short answer (say this first, ~20–30 sec):** EBS is block storage for a single instance in one AZ, good for boot disks and databases. EFS is a managed NFS file system that many instances across AZs can mount at the same time. S3 is object storage over an API, practically unlimited and very durable, best for artifacts, backups and static content. Instance store is physically attached temporary disk — very fast but data is lost when the instance stops.

**Detailed explanation (how to explain it to the interviewer):**

| | EBS | EFS | S3 | Instance store |
|---|---|---|---|---|
| Type | Block | File (NFS v4) | Object (HTTP API) | Block, local NVMe |
| Access | One instance (Multi-Attach only io1/io2) | Thousands of clients, multi-AZ | Anywhere via API | One instance |
| Scope | AZ | Region (or One Zone) | Region | Host |
| Persistence | Independent of instance | Persistent | Persistent, 11 nines durability | Lost on stop/terminate/host failure |
| Scaling | Provision size | Auto grows | Unlimited | Fixed by instance type |
| Typical use | Boot, DB, Kafka | Shared content, CMS, ML data, RWX volumes in K8s | Artifacts, logs, backups, data lake, static site | Cache, scratch, temp buffers |

- **Cost:** EFS costs more per GB than EBS, but you pay only for what's used; use EFS Infrequent Access / Archive tiers with lifecycle. S3 is cheapest per GB.
- **Kubernetes mapping:** EBS CSI -> `ReadWriteOnce`; EFS CSI -> `ReadWriteMany`; S3 via the Mountpoint for S3 CSI driver for read-heavy workloads (not a POSIX file system).
- **FSx** family when you need Windows SMB (FSx for Windows), high-performance HPC (FSx for Lustre), or NetApp features (FSx for ONTAP).
- **S3 Express One Zone** for very low-latency object access in a single AZ.
- **Decision questions I ask:** Does more than one server need it at the same time? Must it survive instance loss? Is it accessed as files or via API? What latency and throughput?

**Likely follow-ups:**
- *Can I run a database on EFS?* Possible but not recommended — latency is higher than EBS; use EBS or, better, RDS.
- *What happens to instance store on reboot?* Data survives a reboot, but not a stop, hibernate, or terminate.

---

### Q90. S3 storage classes, lifecycle policies, versioning, replication (CRR/SRR).

**Short answer (say this first, ~20–30 sec):** S3 has storage classes from Standard for hot data, through Intelligent-Tiering and Infrequent Access, down to Glacier Instant, Flexible and Deep Archive for archives. Lifecycle rules move objects between classes or delete them after a time. Versioning keeps every version of an object, protecting against deletes and overwrites, and replication — Cross-Region or Same-Region — copies objects to another bucket and requires versioning on both sides.

**Detailed explanation (how to explain it to the interviewer):**

| Class | Access pattern | Notes |
|---|---|---|
| Standard | Frequent | Default, multi-AZ |
| Intelligent-Tiering | Unknown/changing | Auto moves between tiers, small monitoring fee, no retrieval fee |
| Standard-IA | Monthly | Retrieval fee, 30-day min, 128 KB min billable |
| One Zone-IA | Re-creatable data | Single AZ, cheaper |
| Glacier Instant Retrieval | Quarterly, need ms access | 90-day min |
| Glacier Flexible Retrieval | Archive, minutes–hours | 90-day min |
| Glacier Deep Archive | Compliance, 12–48 h | Cheapest, 180-day min |
| Express One Zone | Very low latency | Directory buckets, single AZ |

```json
{
  "Rules": [{
    "ID": "logs-tiering",
    "Status": "Enabled",
    "Filter": { "Prefix": "logs/" },
    "Transitions": [
      { "Days": 30, "StorageClass": "STANDARD_IA" },
      { "Days": 90, "StorageClass": "GLACIER" }
    ],
    "Expiration": { "Days": 365 },
    "NoncurrentVersionExpiration": { "NoncurrentDays": 30 },
    "AbortIncompleteMultipartUpload": { "DaysAfterInitiation": 7 }
  }]
}
```

- **Versioning:** once enabled can only be suspended, not disabled. A delete adds a **delete marker**; restore by deleting the marker. Watch costs — always add a `NoncurrentVersionExpiration` rule.
- **MFA Delete** adds extra protection for version deletes (root only).
- **Replication:**
  - **CRR** — DR, compliance, lower latency in another Region. **SRR** — log aggregation, prod-to-test copies, separate account backup.
  - Needs versioning + IAM role; only new objects replicate — use **Batch Replication** for existing ones.
  - Options: replicate delete markers, change owner to destination account, **Replication Time Control** (15-minute SLA), replicate KMS-encrypted objects.
- **Gotcha:** small objects in IA/Glacier can cost more due to minimum size and duration charges.

**Likely follow-ups:**
- *Is replication chained?* No — if A replicates to B and B to C, objects from A don't go to C automatically.
- *How to analyse access patterns before choosing a class?* S3 Storage Class Analysis and Storage Lens.

---

### Q91. S3 security — Block Public Access, bucket policies, ACLs disabled, SSE-S3 vs SSE-KMS, presigned URLs, Object Lock.

**Short answer (say this first, ~20–30 sec):** By default new buckets are private: Block Public Access is on, ACLs are disabled with Object Ownership set to "bucket owner enforced", and every object is encrypted with SSE-S3. I control access with IAM and bucket policies, use SSE-KMS when I need key-level control and audit, give temporary access with presigned URLs, and use Object Lock for WORM compliance or ransomware protection.

**Detailed explanation (how to explain it to the interviewer):**

- **Block Public Access (BPA):** four settings at account and bucket level; keep it on at the **account level** and use CloudFront with **Origin Access Control (OAC)** for public websites instead of public buckets.
- **ACLs disabled (since April 2023 default):** bucket owner owns all objects; access is only through policies — simpler and safer.
- **Bucket policy example — enforce TLS and restrict to VPC endpoint:**

```json
{
  "Statement": [
    { "Sid": "DenyInsecure", "Effect": "Deny", "Principal": "*", "Action": "s3:*",
      "Resource": ["arn:aws:s3:::prod-data", "arn:aws:s3:::prod-data/*"],
      "Condition": { "Bool": { "aws:SecureTransport": "false" } } },
    { "Sid": "OnlyFromVpce", "Effect": "Deny", "Principal": "*", "Action": "s3:*",
      "Resource": ["arn:aws:s3:::prod-data", "arn:aws:s3:::prod-data/*"],
      "Condition": { "StringNotEquals": { "aws:SourceVpce": "vpce-0abc" } } }
  ]
}
```

| | SSE-S3 | SSE-KMS | DSSE-KMS / SSE-C |
|---|---|---|---|
| Key management | AWS fully | KMS key (AWS or customer managed) | Dual-layer / customer provides key |
| Audit in CloudTrail | No key usage logs | Yes, every key use | — |
| Access control | Bucket/IAM only | Also need KMS permissions | — |
| Cost | Free | KMS request charges — use **S3 Bucket Keys** to reduce | — |

- **Presigned URLs:** time-limited GET/PUT using the signer's permissions; max 7 days with IAM user (SigV4), but limited to the session expiry when signed with role credentials.

```bash
aws s3 presign s3://prod-reports/report.pdf --expires-in 900
```

- **Object Lock:** WORM; needs versioning. **Governance mode** (special permission can bypass) vs **Compliance mode** (nobody, even root, can delete until retention ends), plus **Legal Hold**.
- **Detection:** IAM Access Analyzer for S3 (external/public access), Amazon Macie for sensitive data, GuardDuty S3 protection, server access logs or CloudTrail data events.

**Likely follow-ups:**
- *User has s3:GetObject but still gets AccessDenied on a KMS-encrypted object — why?* They also need `kms:Decrypt` on the key, and the key policy must allow it.
- *How to share a bucket cross-account?* Bucket policy allowing the other account's role plus that role's IAM policy; if SSE-KMS, the key policy too.

---

### Q92. ALB vs NLB vs Gateway Load Balancer (and Classic) — differences and use cases.

**Short answer (say this first, ~20–30 sec):** ALB is a Layer 7 load balancer for HTTP, HTTPS and gRPC, with path and host routing, WAF and authentication. NLB is Layer 4 for TCP, UDP and TLS — very high performance, static IPs per AZ, and it preserves the client IP. Gateway Load Balancer is for inserting third-party firewalls or inspection appliances transparently using GENEVE. Classic Load Balancer is legacy and should be migrated.

**Detailed explanation (how to explain it to the interviewer):**

| | ALB | NLB | GWLB | CLB |
|---|---|---|---|---|
| Layer | 7 (HTTP/1.1, HTTP/2, gRPC, WebSocket) | 4 (TCP, UDP, TLS) | 3 (IP packets, GENEVE 6081) | 4/7 basic |
| Routing | Host, path, header, query, method | Port/protocol | Flow hash to appliances | Basic |
| Static IP | No (DNS name only; put NLB or Global Accelerator in front) | Yes, one EIP per AZ | — | No |
| Client IP | `X-Forwarded-For` header | Preserved (or Proxy Protocol v2) | Preserved | XFF |
| Targets | Instance, IP, Lambda | Instance, IP, ALB | Appliance instances/IP | Instances |
| Extras | WAF, Cognito/OIDC auth, sticky sessions, mTLS | PrivateLink provider, very low latency, security groups now supported | Firewall fleets | — |

- **When I choose:**
  - Web apps, microservices, Kubernetes Ingress -> **ALB** (AWS Load Balancer Controller with `Ingress`).
  - Non-HTTP protocols, gaming, IoT, MQTT, very high connections, need static IP for whitelisting, or exposing via PrivateLink -> **NLB** (`Service type: LoadBalancer` with LBC).
  - Central inspection VPC with Palo Alto / Fortinet appliances -> **GWLB** + GWLB endpoints.
- **Cross-zone load balancing:** on by default for ALB (no extra charge), off by default for NLB/GWLB (and cross-AZ data is charged when on).
- **Health checks:** ALB checks HTTP path/status; tune interval, thresholds and deregistration delay (connection draining) to avoid 5xx during deploys.
- **TLS:** ACM certificates on ALB/NLB, SNI for multiple certs, use modern TLS security policies.
- **Troubleshooting 5xx:** 502 = bad response from target (crash, wrong protocol, keep-alive mismatch), 503 = no healthy targets, 504 = target timeout. Check ALB access logs and `HTTPCode_Target_5XX_Count` vs `HTTPCode_ELB_5XX_Count`.

**Likely follow-ups:**
- *How to give an ALB a static IP?* Put Global Accelerator in front, or an NLB with an ALB as target.
- *gRPC support?* ALB supports gRPC with HTTP/2 target groups; NLB can pass it through at L4.

---

### Q93. Auto Scaling Groups — launch templates, scaling policies, health checks, lifecycle hooks, instance refresh, warm pools.

**Short answer (say this first, ~20–30 sec):** An ASG keeps a fleet of EC2 instances at the desired size across AZs, replaces unhealthy ones, and scales with policies. It uses a launch template that defines AMI, instance type, user data, IAM profile and security groups. I usually use target tracking on CPU or ALB requests per target, ELB health checks, lifecycle hooks for bootstrapping or draining, instance refresh for rolling AMI updates, and warm pools when boot time is slow.

**Detailed explanation (how to explain it to the interviewer):**

- **Launch template** (launch configurations are deprecated) — versioned; supports mixed instances policy with On-Demand base + Spot across many types.
- **Scaling policies:**

| Policy | How | Use |
|---|---|---|
| Target tracking | Keep metric at target (e.g. CPU 50%) | Default choice |
| Step / simple | Alarm thresholds -> add/remove N | Custom fine control |
| Scheduled | Cron-based capacity | Known business hours |
| Predictive | ML forecast from history | Regular daily patterns |

- **Health checks:** EC2 status checks by default; enable **ELB health checks** so app-level failures cause replacement. Set a health check **grace period** so booting instances aren't killed.
- **Lifecycle hooks:** pause in `Pending:Wait` (install agents, register in config) or `Terminating:Wait` (drain connections, push logs). Complete via `complete-lifecycle-action`, usually triggered through EventBridge -> Lambda/SSM.
- **Instance refresh:** rolling replacement after a new AMI or launch template version; set `MinHealthyPercentage`, checkpoints, skip matching, and auto rollback with alarms.

```bash
aws autoscaling start-instance-refresh --auto-scaling-group-name web-asg \
  --preferences '{"MinHealthyPercentage":90,"InstanceWarmup":300,"AutoRollback":true}'
```

- **Warm pools:** pre-initialised instances kept Stopped (cheap — only EBS cost) or Running, so scale-out takes seconds instead of minutes.
- **Other details:** termination policies (oldest launch template first, AZ balance), scale-in protection, instance maintenance policy, capacity rebalancing for Spot, default cooldown/instance warmup.
- **In EKS**, node scaling is better handled by Karpenter or Cluster Autoscaler on top of managed node groups.

**Likely follow-ups:**
- *ASG keeps replacing instances in a loop — why?* Usually ELB health check fails (wrong path/port/SG) or the grace period is shorter than boot time.
- *How to scale on queue depth?* Target tracking on a custom metric such as backlog per instance (SQS messages / running instances).

---

### Q94. RDS Multi-AZ vs read replicas; Aurora — what's different; backups and PITR; RDS Proxy.

**Short answer (say this first, ~20–30 sec):** Multi-AZ is for high availability — a synchronous standby in another AZ with automatic failover, usually in about a minute or two, and the classic standby doesn't serve reads. Read replicas are for read scaling and use asynchronous replication, can be cross-Region, and can be promoted manually. Aurora separates compute from a shared storage layer with six copies across three AZs, so failover is faster and replicas share the same storage. Automated backups give point-in-time restore up to 35 days, and RDS Proxy pools connections, which helps Lambda and failover.

**Detailed explanation (how to explain it to the interviewer):**

| | Multi-AZ (instance) | Multi-AZ DB cluster | Read replica | Aurora |
|---|---|---|---|---|
| Purpose | HA | HA + readable standbys | Read scale / DR | HA + scale |
| Replication | Sync | Semi-sync, 2 readable standbys | Async | Shared storage, 6 copies / 3 AZs |
| Failover | Automatic, ~60–120 s | Automatic, typically < 35 s | Manual promote | Automatic, ~30 s or less |
| Reads on standby | No | Yes | Yes | Up to 15 replicas |

- **Endpoints:** always connect via the DNS endpoint — failover flips DNS. Aurora gives writer, reader (load-balanced) and custom endpoints.
- **Aurora extras:** storage auto-grows to 128 TiB (larger in newer versions), Global Database (cross-Region < 1 s lag, fast Regional failover), Aurora Serverless v2, backtrack (MySQL), fast cloning, I/O-Optimized pricing.
- **Backups:**
  - Automated backups: daily snapshot + transaction logs -> **PITR** to any second within retention (1–35 days), typically within the last ~5 minutes.
  - Manual snapshots — kept until deleted; copy cross-Region/account for DR. AWS Backup for central policy.
  - **Restore always creates a new instance** — then switch the app endpoint.

```bash
aws rds restore-db-instance-to-point-in-time --source-db-instance-identifier prod-db \
  --target-db-instance-identifier prod-db-restore --restore-time 2026-12-09T10:15:00Z
```

- **RDS Proxy:** pools and reuses connections, reduces failover time for apps, supports IAM auth and Secrets Manager — great for Lambda bursts that open many connections.
- **Security:** private data subnets, SG from app tier only, encryption at rest with KMS (must be set at creation), TLS in transit, IAM DB auth or Secrets Manager rotation.
- **Blue/Green Deployments** for low-downtime major version upgrades.

**Likely follow-ups:**
- *Can I use a Multi-AZ standby for reporting?* Not with the classic instance standby; use a read replica, a Multi-AZ DB cluster, or Aurora replicas.
- *Replica lag issues?* Monitor `ReplicaLag`; send read-after-write queries to the writer.

---

### Q95. Route 53 — record types, Alias, routing policies, health checks.

**Short answer (say this first, ~20–30 sec):** Route 53 is AWS's managed DNS with a 100% availability SLA. It supports standard records like A, AAAA, CNAME, MX, TXT, NS, SRV and CAA, plus Alias records that point to AWS resources like ALB, CloudFront or S3 — Alias works at the zone apex and queries to AWS targets are free. Routing policies like weighted, latency, failover, geolocation and geoproximity, combined with health checks, let me do canary releases and DR failover at the DNS level.

**Detailed explanation (how to explain it to the interviewer):**

- **Hosted zones:** public (internet) and private (associated with VPCs; can be shared across accounts).
- **Alias vs CNAME:**

| | CNAME | Alias |
|---|---|---|
| Zone apex (`example.com`) | Not allowed | Allowed |
| Targets | Any hostname | AWS resources (ELB, CloudFront, S3 website, API GW, another record in the zone) |
| Query cost | Charged | Free for AWS targets |
| TTL | You set | Uses target's TTL |

- **Routing policies:**

| Policy | Use |
|---|---|
| Simple | One record, no health checks |
| Weighted | Canary / blue-green (90/10) |
| Latency | Send user to lowest-latency Region |
| Failover | Active-passive DR |
| Geolocation | By country/continent — compliance, language |
| Geoproximity | By distance with bias (traffic flow) |
| Multivalue answer | Up to 8 healthy random records |
| IP-based | By client CIDR |

- **Health checks:** endpoint (HTTP/HTTPS/TCP from global checkers), calculated (combine others), or CloudWatch alarm-based (for private resources — checkers cannot reach private IPs). Set `EvaluateTargetHealth` on Alias records.
- **TTL matters:** lower TTL before migrations or cutovers so changes propagate quickly; raise again after.
- **Other features:** DNSSEC signing, Resolver for hybrid DNS, query logging, domain registration, **Application Recovery Controller** for controlled Regional failover.

```bash
aws route53 change-resource-record-sets --hosted-zone-id Z123 --change-batch '{
 "Changes":[{"Action":"UPSERT","ResourceRecordSet":{"Name":"api.example.com","Type":"A",
 "SetIdentifier":"green","Weight":10,
 "AliasTarget":{"HostedZoneId":"<alb-canonical-hosted-zone-id>","DNSName":"green-alb-123.ap-south-1.elb.amazonaws.com","EvaluateTargetHealth":true}}}]}'
```

**Likely follow-ups:**
- *Why are some users still hitting the old endpoint after a change?* Client and resolver caching respect the old TTL; some clients (like JVMs) cache DNS longer.
- *Private hosted zone not resolving?* Check VPC association and that `enableDnsSupport` and `enableDnsHostnames` are on.

---

### Q96. CloudWatch (metrics, logs, alarms, agent, Logs Insights) vs CloudTrail vs AWS Config.

**Short answer (say this first, ~20–30 sec):** CloudWatch answers "how is my system performing?" — metrics, logs, alarms and dashboards. CloudTrail answers "who did what, and when?" — it records API calls for audit and security investigations. AWS Config answers "what does my resource configuration look like, how did it change, and is it compliant?" — it records configuration history and evaluates rules. I use all three together.

**Detailed explanation (how to explain it to the interviewer):**

| | CloudWatch | CloudTrail | AWS Config |
|---|---|---|---|
| Question | Performance & health | API activity / audit | Config state & compliance |
| Data | Metrics, logs, traces, events | Management + data events | Configuration items, timelines |
| Action | Alarms -> SNS, ASG, auto-actions | EventBridge rules, Lake queries | Rules + auto-remediation (SSM) |
| Example | CPU > 80% alarm | "Who deleted this SG?" | "Are all EBS volumes encrypted?" |

- **CloudWatch metrics:** default EC2 metrics have no memory or disk usage — install the **CloudWatch agent** (or ADOT) to collect them plus logs. Basic monitoring 5-minute, detailed 1-minute, custom high-resolution 1-second.
- **Alarms:** static threshold, anomaly detection, and **composite alarms** to reduce noise (alert only when error rate AND latency are high). Treat missing data properly.
- **Logs:** log groups with retention set (default is never expire — a common cost leak), metric filters, subscription filters to OpenSearch/Firehose, Infrequent Access log class for cheaper storage.
- **Logs Insights query:**

```
fields @timestamp, @message
| filter @message like /ERROR/
| stats count(*) as errors by bin(5m)
| sort errors desc
```

- **Container Insights** for EKS/ECS, **Application Signals** and X-Ray for APM/tracing, Synthetics canaries for endpoint checks.
- **CloudTrail:** management events on by default for 90 days in Event history; create an **organization trail** to S3 (with log file validation, KMS, in a log-archive account) for long-term. Data events (S3 object, Lambda invoke) cost extra. CloudTrail Lake for SQL queries.
- **Config:** conformance packs (CIS, PCI), aggregators across accounts, auto-remediation with SSM documents.

**Likely follow-ups:**
- *How to alert when someone disables CloudTrail or changes an SG?* EventBridge rule on the CloudTrail API event -> SNS/Slack, plus an SCP to prevent it.
- *GCP equivalent?* Cloud Monitoring/Logging ~ CloudWatch, Cloud Audit Logs ~ CloudTrail, Cloud Asset Inventory + Policy ~ Config.

---

### Q97. Secrets Manager vs SSM Parameter Store; KMS (CMKs, envelope encryption, key policies).

**Short answer (say this first, ~20–30 sec):** Both store configuration and secrets encrypted with KMS. Secrets Manager is built for secrets — automatic rotation with Lambda, native RDS integration, cross-Region replication — and it charges per secret. Parameter Store is cheaper, and free for standard parameters, good for config values and simple SecureString secrets without built-in rotation. KMS is the key service behind both; it uses envelope encryption, and access is controlled first by the key policy.

**Detailed explanation (how to explain it to the interviewer):**

| | Secrets Manager | SSM Parameter Store |
|---|---|---|
| Rotation | Built-in (RDS, Redshift, DocumentDB) + custom Lambda | No built-in rotation |
| Cost | Per secret per month + API calls (approx.) | Standard free; Advanced charged |
| Size | 64 KB | 4 KB standard, 8 KB advanced |
| Cross-Region replication | Yes | No |
| Resource policy / cross-account | Yes | Limited (advanced, shared via RAM) |
| Hierarchy | Names | Path hierarchy `/prod/app/db_url` |

- **In Kubernetes:** External Secrets Operator or Secrets Store CSI driver pull from either service with IRSA/Pod Identity, so secrets aren't in Git or Helm values.
- **KMS terms:** "CMK" is now called **KMS key**. Types: AWS owned, AWS managed (`aws/s3`), and **customer managed** (you control policy, rotation, deletion). Symmetric (AES-256) or asymmetric (RSA/ECC for signing). Multi-Region keys for DR.
- **Envelope encryption:** KMS keys never leave KMS and can encrypt only 4 KB directly. So `GenerateDataKey` returns a plaintext data key + encrypted copy; the app encrypts the data locally with the plaintext key, throws it away, and stores the encrypted data key next to the data. To decrypt, call KMS to decrypt the data key. Benefits: performance, no size limit, and only small calls to KMS.

```bash
aws kms generate-data-key --key-id alias/app-prod --key-spec AES_256
```

- **Key policy:** every KMS key must have one; IAM policies only work if the key policy allows the account (the default "Enable IAM policies" statement). Use **grants** for temporary delegation (EBS/RDS use them), `kms:ViaService` and encryption context conditions to narrow use.
- **Rotation:** automatic rotation for customer managed keys (configurable 90 days–7 years, default yearly); old key material is kept so old data still decrypts.
- **Deletion:** scheduled with a 7–30 day waiting period — disable first to test impact.

**Likely follow-ups:**
- *Secrets Manager rotation broke the app — why?* The app cached the old password; use the multi-user rotation strategy or have the app re-fetch on auth failure.
- *Can AWS read data encrypted with my KMS key?* Access is controlled by your key policy and logged in CloudTrail; for stronger separation use External Key Store or CloudHSM.

---

### Q98. ECR — lifecycle policies, image scanning, immutable tags, cross-account pulls, pull-through cache.

**Short answer (say this first, ~20–30 sec):** ECR is AWS's managed, private OCI registry with IAM-based access. I use lifecycle policies to delete old or untagged images and control cost, enhanced scanning with Amazon Inspector for continuous CVE detection, immutable tags so a released tag can never be overwritten, repository policies for cross-account pulls, and pull-through cache to mirror public registries like Docker Hub and avoid rate limits.

**Detailed explanation (how to explain it to the interviewer):**

- **Lifecycle policy example:**

```json
{
  "rules": [
    { "rulePriority": 1, "description": "Expire untagged after 7 days",
      "selection": { "tagStatus": "untagged", "countType": "sinceImagePushed", "countUnit": "days", "countNumber": 7 },
      "action": { "type": "expire" } },
    { "rulePriority": 2, "description": "Keep last 50 release images",
      "selection": { "tagStatus": "tagged", "tagPrefixList": ["v"], "countType": "imageCountMoreThan", "countNumber": 50 },
      "action": { "type": "expire" } }
  ]
}
```

- **Scanning:** basic scanning (on push, AWS-native CVE database, OS packages) vs **enhanced scanning** with Inspector — continuous re-scan when new CVEs appear, OS + language packages. Findings go to EventBridge/Security Hub so the pipeline or a gate can fail on CRITICAL.
- **Immutable tags:** `imageTagMutability=IMMUTABLE` — CI must produce unique tags (git SHA, build number). Newer option allows exclusions (e.g. keep `latest` mutable). Best practice is to deploy by digest.
- **Cross-account pull:** repository policy allows the consumer account/role `ecr:BatchGetImage`, `ecr:GetDownloadUrlForLayer`, `ecr:BatchCheckLayerAvailability`; the consumer's node/pod role needs the same plus `ecr:GetAuthorizationToken` (which is account-level, `Resource: *`). If repos use KMS encryption, the key policy too.
- **Replication:** cross-Region and cross-account replication rules for DR and low-latency pulls.
- **Pull-through cache:** rules for Docker Hub, Quay, GHCR, Kubernetes registry, ECR Public; Docker Hub/GHCR need credentials in Secrets Manager. Images are cached in your account and can be scanned.

```bash
aws ecr get-login-password --region ap-south-1 | docker login --username AWS \
  --password-stdin 111111111111.dkr.ecr.ap-south-1.amazonaws.com
aws ecr put-image-tag-mutability --repository-name app --image-tag-mutability IMMUTABLE
```

- **Signing:** AWS Signer with Notation, or Cosign; enforce with Kyverno/Gatekeeper admission policies in EKS.

**Likely follow-ups:**
- *EKS node gets 403 pulling from another account's ECR?* Check the repository policy trusts the node/pod role, and KMS key policy if CMK-encrypted.
- *Why not use `latest`?* It's mutable and not traceable; rollbacks and audits need a unique tag or digest.

---

### Q99. Lambda — basics, limits, cold starts, when to use Lambda vs containers.

**Short answer (say this first, ~20–30 sec):** Lambda runs code in response to events without managing servers; you pay per request and per millisecond of compute. Key limits are 15 minutes max run time, up to 10 GB memory with CPU scaling proportionally, up to 10 GB of /tmp, and payload limits for synchronous calls. Cold starts happen when a new execution environment is created; I reduce them with smaller packages, SnapStart or provisioned concurrency. I choose Lambda for event-driven, spiky, short tasks, and containers for long-running, steady or complex services.

**Detailed explanation (how to explain it to the interviewer):**

- **Limits to remember:**

| Item | Limit |
|---|---|
| Timeout | 15 minutes |
| Memory | 128 MB – 10,240 MB (up to ~6 vCPU) |
| Ephemeral storage `/tmp` | 512 MB default, up to 10 GB |
| Deployment package | 50 MB zipped direct upload, 250 MB unzipped; container image up to 10 GB |
| Sync payload | 6 MB request/response (streaming responses can be larger) |
| Concurrency | 1,000 per Region by default (soft limit) |

- **Invocation types:** synchronous (API Gateway, ALB), asynchronous (S3, SNS, EventBridge — with retries and destinations/DLQ), poll-based event source mappings (SQS, Kinesis, DynamoDB Streams, Kafka).
- **Cold starts:** init of runtime + your code. Worse with large packages, Java/.NET, and heavy init. Fixes: keep init lean, reuse connections outside the handler, **SnapStart** (Java, Python, .NET), **provisioned concurrency** for predictable latency. VPC-attached Lambda no longer has the big old ENI cold start penalty.
- **Concurrency controls:** reserved concurrency (cap and guarantee), provisioned concurrency (pre-warmed).
- **Security:** execution role with least privilege, secrets from Secrets Manager/Parameter Store extension, VPC only when it needs private resources (then it needs NAT/endpoints for AWS APIs).

| Choose Lambda | Choose containers (EKS/ECS/Fargate) |
|---|---|
| Event-driven glue, cron jobs, S3/queue processing | Long-running (> 15 min) or always-on services |
| Spiky or low traffic, scale to zero | Steady high traffic (cheaper per request) |
| Small team, minimal ops | Need custom runtime, GPUs, sidecars, full networking control |
| | Portability across clouds/on-prem |

- **Database connections:** many concurrent Lambdas can exhaust DB connections — use RDS Proxy.

**Likely follow-ups:**
- *Lambda processing SQS keeps reprocessing the same message?* Visibility timeout shorter than function timeout, or the batch fails as a whole — use partial batch responses and a DLQ.
- *Lambda vs Fargate?* Fargate has no 15-minute limit and runs any container, but no scale-to-zero per request and slower startup.

---

### Q100. SQS vs SNS vs EventBridge vs Kinesis — decoupling patterns.

**Short answer (say this first, ~20–30 sec):** SQS is a queue — one consumer group pulls messages, which buffers load and decouples producers from consumers. SNS is pub/sub — it pushes one message to many subscribers. EventBridge is an event bus with content-based routing rules, SaaS and AWS service events, schedules and archive/replay. Kinesis Data Streams is for ordered, high-throughput streaming where multiple consumers can replay data. A very common pattern is SNS or EventBridge fan-out into multiple SQS queues.

**Detailed explanation (how to explain it to the interviewer):**

| | SQS | SNS | EventBridge | Kinesis Data Streams |
|---|---|---|---|---|
| Model | Queue (pull) | Pub/sub (push) | Event bus + rules (push) | Stream / log (pull) |
| Consumers | One logical consumer per message | Many subscribers | Many targets per rule (up to 5) | Many consumers, each reads all |
| Ordering | FIFO queues | FIFO topics | No strict ordering | Per shard (partition key) |
| Retention | Up to 14 days | None (deliver or DLQ) | Archive & replay optional | 24 h default, up to 365 days |
| Filtering | — | Message attribute/body filter | Rich content-based patterns | Consumer side |
| Best for | Work queues, buffering, retries | Notifications, fan-out | Event-driven microservices, SaaS, cross-account | Clickstream, logs, real-time analytics |

- **SQS details:** standard (at-least-once, best-effort order, nearly unlimited throughput) vs FIFO (exactly-once processing, ordering by message group). Visibility timeout, long polling (`WaitTimeSeconds=20`), **DLQ with redrive policy**, delay queues, max message size 1 MiB (raised from 256 KB in 2025; larger payloads via the S3 pointer pattern).
- **Fan-out pattern:** Producer -> SNS topic / EventBridge bus -> separate SQS queue per service -> each service scales independently and failures don't affect others.
- **EventBridge:** schema registry, **Scheduler** (replaces many cron Lambdas), **Pipes** (source -> filter -> enrich -> target without code), cross-account buses.
- **Kinesis vs MSK:** Kinesis is serverless-ish and AWS-native; MSK if you need Kafka APIs/ecosystem. **Firehose** for delivery to S3/OpenSearch/Redshift without consumers.
- **Design tips:** make consumers **idempotent** (at-least-once delivery means duplicates), always configure DLQs and alarms on `ApproximateAgeOfOldestMessage`, and scale consumers on queue backlog (KEDA in Kubernetes).

```bash
aws sqs set-queue-attributes --queue-url https://sqs.ap-south-1.amazonaws.com/111111111111/orders \
  --attributes '{"RedrivePolicy":"{\"deadLetterTargetArn\":\"arn:aws:sqs:ap-south-1:111111111111:orders-dlq\",\"maxReceiveCount\":\"5\"}"}'
```

**Likely follow-ups:**
- *How to guarantee ordering and no duplicates?* SQS FIFO with message group IDs and deduplication IDs — but still design idempotent consumers.
- *GCP comparison?* Pub/Sub covers most of SQS + SNS + Kinesis use cases in one service; Eventarc is closest to EventBridge.
