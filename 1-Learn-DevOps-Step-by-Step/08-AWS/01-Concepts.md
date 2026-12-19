# AWS for DevOps - Concepts

Read this file from top to bottom. Each concept has the same four parts:

- **In simple words** - a short explanation with an analogy.
- **How it works** - the important mechanics.
- **Example** - AWS CLI commands or JSON you can read and try.
- **Why it matters / how it connects** - why a DevOps engineer cares.

The CLI examples assume AWS CLI v2 and a configured profile (`aws configure` or `aws configure sso`). Replace IDs like `vpc-0abc...` with your own.

## Table of contents

1. Cloud basics: cloud computing, IaaS/PaaS/SaaS, deployment models, shared responsibility, global infrastructure
2. Identity: root user, IAM users, groups, roles, policies, evaluation logic, STS, least privilege, MFA, Identity Center, Organizations and SCPs
3. Networking: VPC, CIDR, subnets, route tables, IGW, NAT, security groups, NACLs, VPC endpoints, peering, Transit Gateway, Flow Logs
4. Compute: EC2, instance types, purchasing options, AMIs, user data, key pairs and SSM, instance profiles, metadata (IMDSv2)
5. Storage: EBS, EFS, S3 (classes, lifecycle, versioning, security, encryption)
6. Load balancing and scaling: ELB, ALB, NLB, target groups and health checks, Auto Scaling
7. Databases: RDS, Multi-AZ, read replicas, Aurora, DynamoDB
8. DNS and edge: Route 53, CloudFront
9. Observability and governance: CloudWatch, CloudTrail, AWS Config
10. Secrets and encryption: KMS, Secrets Manager, Parameter Store
11. Containers: ECR, ECS, Fargate, EKS
12. Serverless and messaging: Lambda, API Gateway, SQS, SNS, EventBridge
13. Infrastructure as code: CloudFormation
14. Architecture: Well-Architected Framework, HA, DR (RTO/RPO), cost optimisation, billing alerts
15. Troubleshooting patterns
16. AWS vs Azure vs GCP mapping

---

## 1. Cloud basics

### Cloud computing

**In simple words:** Cloud computing means renting computers, storage and services over the internet instead of buying them. It is like using electricity from the grid instead of building your own power plant - you pay for what you use.

**How it works:**
- The provider owns data centres, hardware, power and network.
- You create resources (servers, databases, storage) through a web console, a CLI or an API, in minutes.
- Billing is pay-as-you-go: per second, per hour, per GB or per request.
- Key benefits: no upfront hardware cost, elasticity (scale up and down), global reach, managed services, speed of experimentation.

**Example:**
```bash
# Ask AWS who you are - the first command to run after configuring the CLI
aws sts get-caller-identity
```

**Why it matters / how it connects:** DevOps is about delivering software fast and safely. The cloud makes infrastructure programmable, so you can create, test and destroy environments with code (CloudFormation, Terraform) inside CI/CD pipelines.

### IaaS, PaaS and SaaS (service models)

**In simple words:** These describe how much the provider manages for you. Think of pizza: IaaS is buying ingredients and cooking at home, PaaS is ordering delivery and eating at home, SaaS is eating at the restaurant.

**How it works:**
- **IaaS (Infrastructure as a Service):** you get virtual machines, networks and disks. You manage the OS, patches, runtime and app. AWS examples: EC2, EBS, VPC.
- **PaaS (Platform as a Service):** you give your code; the platform runs it. You do not manage servers. AWS examples: Elastic Beanstalk, RDS (managed DB), Lambda (often called FaaS), ECS on Fargate.
- **SaaS (Software as a Service):** a finished application used through a browser. Examples: email services, Amazon WorkMail, Amazon Chime.
- Moving from IaaS to SaaS: less control, less operational work.

**Example:**
```text
Run a PostgreSQL database:
  IaaS  -> launch EC2, install PostgreSQL, patch it, back it up yourself
  PaaS  -> create an RDS PostgreSQL instance; AWS patches and backs it up
```

**Why it matters / how it connects:** Choosing the right model is a trade-off between control and operational effort. Interviewers often ask "would you run this on EC2 or use a managed service?" - the usual good answer is "managed, unless there is a specific reason not to".

### Cloud deployment models

**In simple words:** This is about where the cloud lives: public (shared provider), private (your own data centre) or hybrid (both connected).

**How it works:**
- **Public cloud:** AWS, Azure, GCP. Resources run on the provider's hardware.
- **Private cloud:** virtualised infrastructure in your own data centre (for example VMware, OpenStack).
- **Hybrid cloud:** on-premises connected to the public cloud using VPN or AWS Direct Connect. AWS Outposts puts AWS hardware in your data centre.
- **Multi-cloud:** using more than one public cloud provider.

**Example:**
```text
Hybrid: on-prem data centre --(Site-to-Site VPN or Direct Connect)--> AWS VPC
```

**Why it matters / how it connects:** Many companies are hybrid during migrations. You will need VPN, Direct Connect and Transit Gateway knowledge to connect them.

### Shared responsibility model

**In simple words:** AWS secures the cloud itself; you secure what you put in the cloud. Like renting an apartment: the landlord secures the building, you lock your own door.

**How it works:**
- **AWS is responsible for "security OF the cloud":** physical data centres, hardware, the global network, the hypervisor, and the software of managed services.
- **You are responsible for "security IN the cloud":** IAM users and permissions, data and encryption choices, security group and NACL rules, the guest OS on EC2 (patches), application code, and client-side configuration.
- The line moves with the service type: for EC2 you patch the OS; for RDS AWS patches the DB engine (you choose the maintenance window); for Lambda AWS manages the runtime and OS, you manage code and permissions.
- For S3, AWS secures the storage, but if you make a bucket public, that is your responsibility.

**Example:**
```text
EC2 instance hacked because SSH was open to 0.0.0.0/0 with a weak password
  -> customer responsibility (security group + OS configuration)
Hardware disk failure in a data centre
  -> AWS responsibility
```

**Why it matters / how it connects:** Almost every security interview question touches this model. Most real cloud breaches come from customer misconfiguration (public buckets, leaked keys, open ports), not from AWS.

### Regions, Availability Zones and edge locations

**In simple words:** A Region is a geographic area (for example Frankfurt). An Availability Zone (AZ) is one or more separate data centres inside that Region. Edge locations are small sites near users for caching and DNS.

**How it works:**
- Each Region has at least 3 AZs (with very few historic exceptions). AZs have separate power, cooling and network, and are connected with low-latency links.
- Region names look like `eu-central-1`; AZ names look like `eu-central-1a`. AZ letter names are mapped differently per account; the **AZ ID** (for example `euc1-az2`) is the same for everyone.
- Most services are regional (EC2, VPC, RDS). Some are global (IAM, Route 53, CloudFront, Organizations).
- Choose a Region by: data residency law, latency to users, service availability, and price.
- **Local Zones** and **Wavelength Zones** bring compute closer to specific cities or 5G networks.

**Example:**
```bash
aws ec2 describe-regions --query "Regions[].RegionName" --output text
aws ec2 describe-availability-zones --region eu-central-1 \
  --query "AvailabilityZones[].[ZoneName,ZoneId]" --output table
```

**Why it matters / how it connects:** High availability on AWS means "spread across at least two AZs". Disaster recovery often means "copy to another Region". Every architecture answer should mention AZs.

---

## 2. Identity and Access Management (IAM)

### Root user

**In simple words:** The root user is the email address that created the AWS account. It has unlimited power, like the master key to a building.

**How it works:**
- Root can do everything, including closing the account and changing billing settings. IAM policies cannot restrict the root user in its own account (only SCPs from AWS Organizations can limit member-account root users).
- Best practice: enable MFA on root, do not create root access keys, use root only for the few tasks that require it (for example changing account settings, some billing tasks).
- AWS Organizations now supports **centralised root access management**, so member accounts can have no root credentials at all.

**Example:**
```text
Console -> top right account name -> Security credentials -> Assign MFA device
```

**Why it matters / how it connects:** Leaked root credentials mean total account loss. "Lock down root" is the first item in every AWS security checklist.

### IAM users and groups

**In simple words:** An IAM user is an identity for one person or application with long-term credentials. A group is a collection of users that share the same permissions, like a team badge.

**How it works:**
- A user can have a console password and/or access keys (access key ID + secret access key).
- Groups hold policies; users inherit them. Groups cannot be nested and cannot be used as a principal in a policy.
- Modern best practice: for humans, prefer **IAM Identity Center (SSO)** with temporary credentials instead of IAM users. For workloads, use **roles** instead of access keys.
- Rotate any remaining access keys and remove unused ones (use the IAM credential report and "last used" info).

**Example:**
```bash
aws iam create-group --group-name Developers
aws iam attach-group-policy --group-name Developers \
  --policy-arn arn:aws:iam::aws:policy/ReadOnlyAccess
aws iam create-user --user-name dev-user-1
aws iam add-user-to-group --user-name dev-user-1 --group-name Developers
```

**Why it matters / how it connects:** Managing permissions per group, not per user, keeps access consistent and easy to audit.

### IAM roles

**In simple words:** A role is an identity with permissions but no password or long-term keys. Someone or something "puts on" the role for a short time, like a visitor badge that expires.

**How it works:**
- A role has two policies: a **trust policy** (WHO can assume it) and **permissions policies** (WHAT it can do).
- When assumed, STS returns temporary credentials (access key, secret key, session token) that expire (15 minutes to 12 hours, depending on settings).
- Common uses: EC2 instance roles, Lambda execution roles, ECS task roles, cross-account access, CI/CD pipelines using OIDC (for example GitHub Actions to AWS without stored keys), and federation from a corporate identity provider.
- **Service-linked roles** are created and managed by AWS services themselves.

**Example (trust policy that lets EC2 assume the role):**
```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": { "Service": "ec2.amazonaws.com" },
    "Action": "sts:AssumeRole"
  }]
}
```
```bash
aws iam create-role --role-name app-ec2-role \
  --assume-role-policy-document file://trust-ec2.json
aws iam attach-role-policy --role-name app-ec2-role \
  --policy-arn arn:aws:iam::aws:policy/AmazonS3ReadOnlyAccess
```

**Why it matters / how it connects:** Roles remove the need to store secrets. "Never put access keys on an EC2 instance or in a pipeline - use a role" is a standard interview answer.

### IAM policies

**In simple words:** A policy is a JSON document that lists what is allowed or denied. It is like a rule book attached to an identity or a resource.

**How it works:**
- Main elements: `Effect` (Allow/Deny), `Action` (for example `s3:GetObject`), `Resource` (ARN), optional `Condition` (for example source IP, MFA present, tags), and for resource-based policies `Principal`.
- **Identity-based policies:** attached to users, groups or roles. Can be AWS managed, customer managed, or inline.
- **Resource-based policies:** attached to a resource, for example S3 bucket policy, SQS queue policy, KMS key policy, Lambda resource policy. They include a `Principal`.
- **Permissions boundaries:** the maximum permissions an identity-based policy can grant to a user or role.
- **SCPs (Service Control Policies)** and **RCPs (Resource Control Policies)** in AWS Organizations: guardrails that set the maximum for whole accounts.
- **Session policies:** passed when assuming a role to reduce permissions for that session.

**Example (read objects only under one prefix, only with MFA):**
```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Sid": "ReadReports",
    "Effect": "Allow",
    "Action": ["s3:GetObject"],
    "Resource": "arn:aws:s3:::my-company-reports/finance/*",
    "Condition": { "Bool": { "aws:MultiFactorAuthPresent": "true" } }
  }]
}
```

**Why it matters / how it connects:** Writing and reading policies is a daily DevOps task. Most "AccessDenied" problems are solved by reading the policies carefully.

### Policy evaluation logic

**In simple words:** AWS starts by saying "no" to everything. A request is allowed only if something allows it and nothing denies it. An explicit "Deny" always wins.

**How it works:**
1. **Default: implicit deny.**
2. **Explicit Deny** in any applicable policy (SCP, RCP, resource policy, identity policy, boundary, session policy) -> request denied. Stop.
3. **Organizations SCPs/RCPs** must allow the action (if they exist for the account).
4. **Resource-based policy** may allow it.
5. **Identity-based policy** must allow it (for same-account access, an allow in either the identity policy or the resource policy is usually enough).
6. **Permissions boundary** and **session policy** must also allow it, if present.
- **Cross-account access:** BOTH sides must allow - the identity policy in account A AND the resource policy (or role trust) in account B.

**Example:**
```bash
# Test a policy decision without making the real call
aws iam simulate-principal-policy \
  --policy-source-arn arn:aws:iam::111122223333:role/app-ec2-role \
  --action-names s3:PutObject \
  --resource-arns arn:aws:s3:::my-bucket/file.txt
```

**Why it matters / how it connects:** This is a classic interview question. It also explains real failures: a user with `AdministratorAccess` can still be denied by an SCP or a bucket policy Deny.

### AWS STS (Security Token Service)

**In simple words:** STS is the ticket office that gives out short-lived credentials. You show who you are, and it gives you a temporary key.

**How it works:**
- `AssumeRole` - assume a role in the same or another account.
- `AssumeRoleWithWebIdentity` - assume a role using an OIDC token (used by EKS IRSA, GitHub Actions, and other CI systems).
- `AssumeRoleWithSAML` - federation from a corporate identity provider.
- `GetSessionToken` - get temporary credentials for an IAM user, often with MFA.
- `GetCallerIdentity` - "who am I?" - works even with no permissions.
- Temporary credentials have three parts: access key ID (starts with `ASIA`), secret key, session token.

**Example:**
```bash
aws sts assume-role \
  --role-arn arn:aws:iam::444455556666:role/DeployRole \
  --role-session-name pipeline-run-42
# Returns AccessKeyId, SecretAccessKey, SessionToken, Expiration
```

**Why it matters / how it connects:** Cross-account deployments, CI/CD without static keys, and EKS pod permissions all rely on STS.

### Least privilege

**In simple words:** Give each person or service only the permissions it needs, and nothing more. A cleaner gets a key to the office, not to the safe.

**How it works:**
- Start small and add permissions when needed, not the other way around.
- Scope by action, resource ARN and conditions (tags, source VPC, MFA, time).
- Use **IAM Access Analyzer** to generate policies from CloudTrail activity, find unused access, and find resources shared outside your account.
- Review "last accessed" data and remove unused permissions.
- Separate environments into different AWS accounts (dev, test, prod).

**Example:**
```json
{
  "Effect": "Allow",
  "Action": ["dynamodb:GetItem", "dynamodb:PutItem"],
  "Resource": "arn:aws:dynamodb:eu-central-1:111122223333:table/orders"
}
```
instead of `"Action": "dynamodb:*", "Resource": "*"`.

**Why it matters / how it connects:** Least privilege limits the "blast radius" if credentials leak. It is a core idea in the Security pillar of the Well-Architected Framework.

### MFA (Multi-Factor Authentication)

**In simple words:** MFA means you need two things to log in: something you know (password) and something you have (phone app or security key).

**How it works:**
- Supported: passkeys and FIDO2 security keys, virtual authenticator apps (TOTP), and hardware TOTP tokens.
- You can register multiple MFA devices per user (up to 8).
- AWS now requires MFA for root users in most account types.
- Policies can require MFA with the condition `aws:MultiFactorAuthPresent`.

**Example (deny everything unless MFA is used, except managing own MFA):**
```json
{
  "Sid": "DenyAllExceptListedIfNoMFA",
  "Effect": "Deny",
  "NotAction": ["iam:CreateVirtualMFADevice", "iam:EnableMFADevice",
                "iam:ListMFADevices", "iam:GetUser", "sts:GetSessionToken"],
  "Resource": "*",
  "Condition": { "BoolIfExists": { "aws:MultiFactorAuthPresent": "false" } }
}
```

**Why it matters / how it connects:** Stolen passwords are common. MFA stops most account takeovers.

### IAM Identity Center and AWS Organizations

**In simple words:** Organizations groups many AWS accounts under one management account. Identity Center gives people one login (SSO) to all those accounts.

**How it works:**
- **Organizations:** accounts are placed in Organizational Units (OUs). Consolidated billing combines usage for volume discounts.
- **SCPs** set the maximum permissions for accounts in an OU (for example "deny leaving allowed Regions", "deny disabling CloudTrail"). SCPs do not grant permissions.
- **Identity Center:** users come from its own directory or an external IdP (Microsoft Entra ID, Okta, and others). Permission sets become roles in each account.
- **Control Tower** sets up a multi-account "landing zone" with guardrails automatically.

**Example:**
```bash
aws configure sso          # sets up a profile that uses Identity Center
aws sso login --profile dev
aws s3 ls --profile dev
```

**Why it matters / how it connects:** Real companies use many accounts. Knowing SCPs and SSO shows you understand enterprise AWS, not only a single account.

---

## 3. Networking (VPC)

### VPC (Virtual Private Cloud)

**In simple words:** A VPC is your own private network inside AWS. Think of it as a fenced plot of land where you decide the roads and gates.

**How it works:**
- A VPC belongs to one Region and spans all its AZs.
- You choose an IPv4 CIDR block (between /16 and /28), for example `10.0.0.0/16`. You can add secondary CIDRs and IPv6.
- Each Region has a **default VPC** with public subnets in every AZ - fine for learning, not for production.
- Inside the VPC you create subnets, route tables, gateways, security groups and NACLs.

**Example:**
```bash
aws ec2 create-vpc --cidr-block 10.0.0.0/16 \
  --tag-specifications 'ResourceType=vpc,Tags=[{Key=Name,Value=lab-vpc}]'
```

**Why it matters / how it connects:** Almost everything (EC2, RDS, EKS, Lambda in VPC, load balancers) lives in a VPC. Bad VPC design is hard to fix later.

### CIDR and IP planning

**In simple words:** CIDR notation (like `10.0.0.0/16`) says how big a network is. The number after the slash is how many bits are fixed; a smaller number means a bigger network.

**How it works:**
- Number of addresses = 2^(32 - prefix). `/16` = 65,536, `/24` = 256, `/28` = 16.
- AWS reserves **5 addresses in every subnet**: the network address (.0), VPC router (.1), DNS (.2), reserved for future use (.3), and the last address (broadcast, not supported). So a `/24` gives 251 usable IPs.
- Use private ranges (RFC 1918): `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`.
- Do not overlap CIDRs with other VPCs or on-prem networks you may connect later (peering and TGW do not work with overlapping ranges).
- **Amazon VPC IPAM** helps plan and track IP ranges across accounts.

**Example:**
```text
VPC        10.0.0.0/16
  public-a   10.0.1.0/24   (251 usable)
  public-b   10.0.2.0/24
  private-a  10.0.11.0/24
  private-b  10.0.12.0/24
```

**Why it matters / how it connects:** EKS pods take VPC IPs, so small subnets can run out of addresses. Overlapping ranges block future connectivity.

### Subnets (public and private)

**In simple words:** A subnet is a smaller piece of the VPC inside ONE Availability Zone. "Public" or "private" depends only on its route table.

**How it works:**
- A subnet lives in exactly one AZ. For HA, create subnets in at least two AZs.
- **Public subnet:** its route table has `0.0.0.0/0 -> Internet Gateway`. Instances also need a public IP or Elastic IP to be reached from the internet.
- **Private subnet:** no route to the IGW. Outbound internet (if needed) goes through a NAT Gateway.
- Typical three-tier design: public subnets (load balancers, NAT), private app subnets (EC2, containers), private data subnets (RDS, caches).

**Example:**
```bash
aws ec2 create-subnet --vpc-id vpc-0abc123 --cidr-block 10.0.1.0/24 \
  --availability-zone eu-central-1a
aws ec2 modify-subnet-attribute --subnet-id subnet-0pub1 --map-public-ip-on-launch
```

**Why it matters / how it connects:** Keeping servers and databases in private subnets is a basic security control.

### Route tables

**In simple words:** A route table is a list of signposts: "to reach this address range, go this way".

**How it works:**
- Every VPC has a main route table. Each subnet is associated with exactly one route table (the main one if you do not choose).
- Every route table has a `local` route for the VPC CIDR; it cannot be removed. All subnets in a VPC can reach each other by default (if SGs/NACLs allow).
- Targets include: Internet Gateway, NAT Gateway, VPC peering connection, Transit Gateway, Virtual Private Gateway, Gateway VPC endpoints, network interfaces.
- The most specific route (longest prefix) wins.

**Example:**
```bash
aws ec2 create-route-table --vpc-id vpc-0abc123
aws ec2 create-route --route-table-id rtb-0pub --destination-cidr-block 0.0.0.0/0 \
  --gateway-id igw-0abc123
aws ec2 associate-route-table --route-table-id rtb-0pub --subnet-id subnet-0pub1
```

**Why it matters / how it connects:** Most "cannot connect" problems in a VPC are route table problems. Always check routes first.

### Internet Gateway (IGW)

**In simple words:** The IGW is the front door between your VPC and the internet.

**How it works:**
- One IGW per VPC. It is highly available and scales automatically; no bandwidth limits to manage.
- It allows inbound and outbound traffic for resources with public IPs, and performs 1:1 NAT between the private IP and the public IP.
- Needed for: public subnets, and for NAT Gateways (the NAT sits in a public subnet).
- **Egress-only Internet Gateway** is the IPv6 version for outbound-only traffic.

**Example:**
```bash
aws ec2 create-internet-gateway
aws ec2 attach-internet-gateway --internet-gateway-id igw-0abc123 --vpc-id vpc-0abc123
```

**Why it matters / how it connects:** Without an IGW and a route to it, nothing in the VPC can reach the internet directly.

### NAT Gateway

**In simple words:** A NAT Gateway lets servers in private subnets go OUT to the internet (for updates, APIs) while blocking anyone on the internet from starting a connection IN. Like a one-way door.

**How it works:**
- Placed in a **public subnet** with an Elastic IP. Private route tables point `0.0.0.0/0 -> nat-xxxx`.
- Managed and scalable, but **zonal**: for HA, create one NAT Gateway per AZ and route each private subnet to the NAT in its own AZ. (AWS also introduced a regional NAT Gateway option that spans AZs - check current docs for your Region.)
- Charged per hour plus per GB processed - a common source of unexpected cost.
- Older alternative: a NAT instance (an EC2 you manage). Cheaper for labs, but you manage HA and must disable source/destination check.
- To reduce NAT cost for AWS services, use VPC endpoints (S3, DynamoDB, ECR and others).

**Example:**
```bash
aws ec2 allocate-address --domain vpc
aws ec2 create-nat-gateway --subnet-id subnet-0pub1 --allocation-id eipalloc-0abc
aws ec2 create-route --route-table-id rtb-0priv --destination-cidr-block 0.0.0.0/0 \
  --nat-gateway-id nat-0abc123
```

**Why it matters / how it connects:** "Private EC2 cannot reach the internet" is the most common VPC troubleshooting question. The answer usually involves the NAT Gateway and route tables.

### Security groups (SG)

**In simple words:** A security group is a firewall attached to a network interface (for example an EC2 instance). It is **stateful**: if a request is allowed in, the reply is automatically allowed out.

**How it works:**
- **Allow rules only** - there are no deny rules. Anything not allowed is blocked.
- Default: all inbound denied, all outbound allowed.
- Stateful: return traffic is allowed automatically.
- Rules can reference CIDRs, prefix lists, or **other security groups** (for example "allow 5432 from the app SG").
- All rules are evaluated together (no order).
- Applies at the ENI/instance level; up to 5 SGs per ENI by default.

**Example:**
```bash
aws ec2 create-security-group --group-name web-sg --description "web" --vpc-id vpc-0abc123
aws ec2 authorize-security-group-ingress --group-id sg-0web \
  --protocol tcp --port 80 --cidr 0.0.0.0/0
# DB only accepts traffic from the app tier SG
aws ec2 authorize-security-group-ingress --group-id sg-0db \
  --protocol tcp --port 5432 --source-group sg-0app
```

**Why it matters / how it connects:** SGs are the main network control you will touch daily. Referencing SGs instead of IPs keeps rules correct when instances scale.

### Network ACLs (NACL)

**In simple words:** A NACL is a firewall at the subnet border. It is **stateless**: you must allow both the request and the reply explicitly.

**How it works:**
- Has **allow and deny** rules, evaluated **in number order**, lowest first; the first match wins.
- Default NACL allows all in and out. A new custom NACL denies all until you add rules.
- Stateless: for inbound HTTP on port 80, you must also allow outbound **ephemeral ports** (1024-65535) for the response.
- Applies to all instances in the subnet. One NACL per subnet.
- Useful for blocking a specific bad IP range (SGs cannot deny).

**Example:**
```bash
aws ec2 create-network-acl-entry --network-acl-id acl-0abc --ingress \
  --rule-number 90 --protocol tcp --port-range From=0,To=65535 \
  --cidr-block 203.0.113.0/24 --rule-action deny
```

**Why it matters / how it connects:** "SG vs NACL" is one of the most asked AWS questions. Forgetting ephemeral ports in a NACL is a classic cause of timeouts.

### VPC endpoints (Gateway and Interface / PrivateLink)

**In simple words:** A VPC endpoint lets your private resources talk to AWS services without going over the internet or through a NAT Gateway. Like a private tunnel from your house to the shop.

**How it works:**
- **Gateway endpoints:** only for **S3 and DynamoDB**. Added as a route in the route table. No hourly charge.
- **Interface endpoints (AWS PrivateLink):** an ENI with a private IP in your subnet, for many services (ECR, SSM, Secrets Manager, CloudWatch, STS, KMS and more). Charged per hour per AZ and per GB. Private DNS makes the normal service name resolve to the private IP.
- **Endpoint policies** can restrict what can be done through the endpoint (for example only your buckets).
- Bucket policies can require `aws:SourceVpce` so data is only reachable via your endpoint.

**Example:**
```bash
aws ec2 create-vpc-endpoint --vpc-id vpc-0abc123 --vpc-endpoint-type Gateway \
  --service-name com.amazonaws.eu-central-1.s3 --route-table-ids rtb-0priv
```

**Why it matters / how it connects:** Endpoints improve security (traffic stays on the AWS network) and reduce NAT data-processing cost. Private EKS clusters need several interface endpoints.

### VPC peering and Transit Gateway

**In simple words:** VPC peering is a direct cable between two VPCs. Transit Gateway (TGW) is a central hub (router) that connects many VPCs and on-prem networks.

**How it works:**
- **Peering:** one-to-one, works across accounts and Regions, no overlapping CIDRs, **not transitive** (A-B and B-C does not mean A-C). You must add routes on both sides and allow traffic in SGs.
- For many VPCs, peering becomes a "mesh" that is hard to manage (n x (n-1) / 2 connections).
- **Transit Gateway:** hub-and-spoke. Attach VPCs, VPNs and Direct Connect. Supports route tables for segmentation (for example prod cannot talk to dev). Transitive routing through the hub. Charged per attachment hour and per GB.
- **PrivateLink** is another option when you only want to expose one service, not a whole network.
- **Site-to-Site VPN** (over the internet, encrypted) and **Direct Connect** (private dedicated line) connect on-prem.

**Example:**
```bash
aws ec2 create-vpc-peering-connection --vpc-id vpc-0aaa --peer-vpc-id vpc-0bbb
aws ec2 accept-vpc-peering-connection --vpc-peering-connection-id pcx-0abc
aws ec2 create-route --route-table-id rtb-0aaa --destination-cidr-block 10.1.0.0/16 \
  --vpc-peering-connection-id pcx-0abc
```

**Why it matters / how it connects:** Multi-account and hybrid networks are common in real jobs. Interviewers test whether you know peering is not transitive and when to choose TGW.

### VPC Flow Logs and Reachability Analyzer

**In simple words:** Flow Logs record which network connections were accepted or rejected. Reachability Analyzer checks if a path between two resources should work, without sending traffic.

**How it works:**
- Flow Logs can be enabled on a VPC, subnet or ENI and sent to CloudWatch Logs, S3 or Firehose.
- Each record shows source/destination IP and port, protocol, bytes, and `ACCEPT` or `REJECT`.
- They do not show packet content.
- Reachability Analyzer reads route tables, SGs, NACLs and gateways and tells you which component blocks the path.

**Example:**
```bash
aws ec2 create-flow-logs --resource-type VPC --resource-ids vpc-0abc123 \
  --traffic-type REJECT --log-destination-type s3 \
  --log-destination arn:aws:s3:::my-flow-logs-bucket
```

**Why it matters / how it connects:** These are the first tools to use when debugging connectivity.

---

## 4. Compute (EC2)

### EC2 (Elastic Compute Cloud)

**In simple words:** EC2 gives you virtual servers ("instances") in minutes. It is like renting a computer by the second.

**How it works:**
- You choose: AMI (OS image), instance type (CPU/RAM), VPC subnet, security groups, key pair or SSM access, storage (EBS), IAM role, and user data.
- Instance states: pending, running, stopping, stopped, terminated. You pay compute only while running (EBS is charged even when stopped).
- Linux instances are billed per second (minimum 60 seconds); some OS types are billed per hour.
- Stop/start usually moves the instance to new hardware and changes the public IPv4 address (unless you use an Elastic IP). Reboot keeps the same host.
- **Placement groups:** cluster (low latency, one AZ), spread (separate hardware, max 7 per AZ), partition (big distributed systems like Kafka/HDFS).

**Example:**
```bash
aws ec2 run-instances --image-id ami-0abcdef1234567890 --instance-type t3.micro \
  --subnet-id subnet-0pub1 --security-group-ids sg-0web \
  --iam-instance-profile Name=app-ec2-profile \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=web-1}]'
```

**Why it matters / how it connects:** EC2 is the base of IaaS. Even managed services (ECS, EKS nodes, Beanstalk) often run on EC2 underneath.

### Instance types and families

**In simple words:** Instance types are T-shirt sizes for servers. The family tells you what the server is good at; the size tells you how big it is.

**How it works:**
- Name format: `m7g.large` = family `m`, generation `7`, attribute `g` (Graviton/ARM), size `large`.
- Families: **T** burstable general purpose (CPU credits), **M** general purpose, **C** compute optimised, **R/X** memory optimised, **I/D** storage optimised, **P/G/Inf/Trn** accelerated (GPU or ML chips).
- Attributes: `g` = AWS Graviton (ARM, usually better price-performance), `a` = AMD, `i` = Intel, `d` = local NVMe disk, `n` = higher network.
- T instances in "unlimited" mode can cost extra if CPU stays high for a long time.

**Example:**
```bash
aws ec2 describe-instance-types --instance-types t3.micro m7g.large \
  --query "InstanceTypes[].[InstanceType,VCpuInfo.DefaultVCpus,MemoryInfo.SizeInMiB]" \
  --output table
```

**Why it matters / how it connects:** Right-sizing is the first cost optimisation. Switching to Graviton is a common quick win if your software runs on ARM.

### EC2 purchasing options

**In simple words:** You can pay full price with no commitment, get a discount for promising to use AWS for 1 or 3 years, or bid for spare capacity that can be taken back.

**How it works:**
- **On-Demand:** no commitment, highest price. Good for short or unpredictable workloads.
- **Savings Plans:** commit to a dollar amount per hour for 1 or 3 years. **Compute Savings Plans** are flexible across family, Region, OS, and also apply to Fargate and Lambda. **EC2 Instance Savings Plans** are cheaper but tied to a family in a Region.
- **Reserved Instances (RIs):** older model, commit to an instance configuration for 1 or 3 years. Standard vs Convertible. Savings Plans are usually preferred today.
- **Spot Instances:** use spare capacity at a large discount (often up to about 90% off), but AWS can reclaim with a **2-minute warning**. Good for stateless, fault-tolerant, batch, CI runners, and containers.
- **Dedicated Hosts:** a physical server for you (needed for some per-socket licences). **Dedicated Instances:** hardware not shared with other customers.
- **Capacity Reservations:** reserve capacity in an AZ (no discount by itself; can combine with Savings Plans).

**Example:**
```bash
aws ec2 run-instances --image-id ami-0abc --instance-type m7g.large \
  --instance-market-options 'MarketType=spot'
```

**Why it matters / how it connects:** Cost questions are common. A typical good answer: "baseline on Savings Plans, peaks on On-Demand, fault-tolerant work on Spot".

### AMI (Amazon Machine Image)

**In simple words:** An AMI is a template for a server: the OS plus any software you installed. Like a photo of a hard disk you can copy to make new identical servers.

**How it works:**
- Contains EBS snapshots of the root (and other) volumes, launch permissions, and block device mapping.
- AMIs are **regional**; copy them to other Regions for DR.
- Sources: AWS (Amazon Linux 2023, Ubuntu, Windows), AWS Marketplace, community, or your own.
- **"Golden AMI"** pattern: bake an image with patches and agents using **EC2 Image Builder** or Packer, then launch identical instances quickly.
- Use SSM public parameters to always find the latest official AMI ID.

**Example:**
```bash
# Latest Amazon Linux 2023 AMI ID from SSM Parameter Store
aws ssm get-parameter \
  --name /aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64 \
  --query Parameter.Value --output text
aws ec2 create-image --instance-id i-0abc123 --name web-golden-2026-01
```

**Why it matters / how it connects:** Immutable infrastructure: instead of patching servers in place, build a new AMI and replace instances via Auto Scaling instance refresh.

### User data

**In simple words:** User data is a script you give to an instance that runs automatically on first boot. Like a to-do list taped to a new computer.

**How it works:**
- Runs as root via **cloud-init** on Linux (or EC2Launch on Windows), by default only on the **first boot**.
- Max 16 KB (raw, before base64 encoding). Can be a shell script (starts with `#!/bin/bash`) or cloud-init config.
- Logs on Linux: `/var/log/cloud-init-output.log`.
- Do not put secrets in user data - anyone with `ec2:DescribeInstanceAttribute` can read it. Fetch secrets at runtime from Secrets Manager using the instance role.

**Example:**
```bash
#!/bin/bash
dnf install -y nginx
echo "<h1>Hello from $(hostname -f)</h1>" > /usr/share/nginx/html/index.html
systemctl enable --now nginx
```

**Why it matters / how it connects:** User data is the simplest bootstrapping method for Auto Scaling Groups and launch templates.

### Key pairs, SSH and Session Manager

**In simple words:** A key pair is a public/private key used to log in with SSH. Session Manager is a safer way to get a shell without opening any ports.

**How it works:**
- AWS stores the public key; you keep the private key (`.pem`). Default users: `ec2-user` (Amazon Linux), `ubuntu` (Ubuntu).
- SSH needs: port 22 open in the SG and NACL, a public IP or a bastion/VPN, correct key and username, and correct key file permissions (`chmod 400`).
- **EC2 Instance Connect** pushes a temporary key for 60 seconds. **EC2 Instance Connect Endpoint** lets you reach private instances without a bastion.
- **SSM Session Manager:** needs the SSM Agent (preinstalled on Amazon Linux and recent Ubuntu AMIs), an instance role with `AmazonSSMManagedInstanceCore`, and outbound HTTPS to SSM (via NAT or VPC endpoints). No port 22, no keys, and sessions can be logged.

**Example:**
```bash
chmod 400 lab-key.pem
ssh -i lab-key.pem ec2-user@203.0.113.10
aws ssm start-session --target i-0abc123
```

**Why it matters / how it connects:** Removing SSH (port 22) and using Session Manager is a modern security best practice and common interview point.

### Instance profiles

**In simple words:** An instance profile is the container that attaches an IAM role to an EC2 instance. The app on the instance then gets temporary credentials automatically.

**How it works:**
- In the console, creating an EC2 role also creates an instance profile with the same name. In the CLI you create both and link them.
- One role per instance profile, one instance profile per instance (you can replace it on a running instance).
- AWS SDKs and the CLI automatically fetch credentials from the instance metadata service and refresh them before they expire.

**Example:**
```bash
aws iam create-instance-profile --instance-profile-name app-ec2-profile
aws iam add-role-to-instance-profile --instance-profile-name app-ec2-profile \
  --role-name app-ec2-role
aws ec2 associate-iam-instance-profile --instance-id i-0abc123 \
  --iam-instance-profile Name=app-ec2-profile
```

**Why it matters / how it connects:** This is how you avoid access keys on servers. Same idea exists for ECS task roles and EKS Pod Identity / IRSA.

### Instance metadata (IMDSv2)

**In simple words:** The instance metadata service is a local web address (`169.254.169.254`) where an instance can ask "who am I?" and get its role credentials.

**How it works:**
- Gives instance ID, AZ, IPs, user data, and temporary IAM credentials.
- **IMDSv2** requires a session token obtained with a PUT request. It protects against SSRF attacks that could steal credentials. New instance types and Amazon Linux 2023 default to IMDSv2; enforce it everywhere ("HttpTokens=required").
- The hop limit controls access from containers (set to 2 if containers on the host need IMDS).

**Example:**
```bash
TOKEN=$(curl -s -X PUT "http://169.254.169.254/latest/api/token" \
  -H "X-aws-ec2-metadata-token-ttl-seconds: 21600")
curl -s -H "X-aws-ec2-metadata-token: $TOKEN" \
  http://169.254.169.254/latest/meta-data/placement/availability-zone
aws ec2 modify-instance-metadata-options --instance-id i-0abc123 --http-tokens required
```

**Why it matters / how it connects:** Several well-known breaches used SSRF to read IMDSv1 credentials. Enforcing IMDSv2 is a standard hardening step.

---

## 5. Storage

### EBS (Elastic Block Store)

**In simple words:** EBS is a virtual hard disk for an EC2 instance. It lives in one AZ and keeps data when the instance stops.

**How it works:**
- AZ-scoped: a volume can only attach to instances in the same AZ. To move it, take a **snapshot** (stored in S3, regional) and create a new volume in another AZ.
- Volume types: **gp3** (general SSD, default choice; set IOPS and throughput independently), **gp2** (older; IOPS grow with size), **io2 Block Express** (highest IOPS, critical DBs), **st1** (throughput HDD, big sequential data), **sc1** (cold HDD, cheapest).
- Usually attached to one instance; io1/io2 support Multi-Attach for special clustered cases.
- Encryption with KMS: encrypts data at rest, in transit to the instance, and snapshots. You can enable "encryption by default" per Region.
- **Instance store** is different: physical disk on the host, very fast, but data is lost when the instance stops or fails.
- Snapshots are incremental. **Data Lifecycle Manager** or **AWS Backup** automate them.

**Example:**
```bash
aws ec2 create-volume --availability-zone eu-central-1a --size 20 --volume-type gp3 --encrypted
aws ec2 create-snapshot --volume-id vol-0abc123 --description "before upgrade"
aws ec2 enable-ebs-encryption-by-default
```

**Why it matters / how it connects:** Understanding EBS AZ scope explains why a stateful app cannot simply move to another AZ, and why snapshots are part of DR.

### EFS (Elastic File System)

**In simple words:** EFS is a shared network folder (NFS) that many Linux instances can use at the same time, across AZs.

**How it works:**
- NFS v4 protocol, Linux only. For Windows use **FSx for Windows File Server**.
- Regional (data stored across multiple AZs) or One Zone (cheaper).
- Grows and shrinks automatically; you pay per GB used. Storage classes: Standard, Infrequent Access, Archive, with lifecycle policies.
- Mount targets in each AZ; SG must allow NFS port 2049.
- Throughput modes: Elastic (recommended default), Provisioned, Bursting.

**Example:**
```bash
sudo dnf install -y amazon-efs-utils
sudo mount -t efs -o tls fs-0abc123:/ /mnt/shared
```

**Why it matters / how it connects:** Useful for shared content across Auto Scaling instances or as persistent volumes in EKS/ECS (EFS CSI driver).

### S3 (Simple Storage Service) basics

**In simple words:** S3 stores files ("objects") in containers called buckets, and you access them over HTTPS. It is like an unlimited online storage locker.

**How it works:**
- Object storage, not a file system. Each object has a key (name), data (up to 5 TB) and metadata. Use multipart upload for large files (recommended above about 100 MB).
- Bucket names are globally unique; buckets live in one Region.
- Durability is designed for 11 nines (99.999999999%). Availability depends on the storage class.
- Strong read-after-write consistency for all operations.
- Access through API, CLI, SDK, pre-signed URLs, or static website hosting.
- **Pre-signed URLs** give temporary access to a private object without making it public.

**Example:**
```bash
aws s3 mb s3://my-unique-bucket-2026-lab
aws s3 cp ./report.pdf s3://my-unique-bucket-2026-lab/reports/
aws s3 presign s3://my-unique-bucket-2026-lab/reports/report.pdf --expires-in 3600
```

**Why it matters / how it connects:** S3 is everywhere in DevOps: artifacts, Terraform state, logs, backups, static websites, data lakes.

### S3 storage classes

**In simple words:** Storage classes are price levels. Data you use often costs more to store but is cheap to read; archive data is cheap to store but costs more or takes longer to read.

**How it works:**
- **S3 Standard:** frequent access, multi-AZ, no retrieval fee.
- **S3 Intelligent-Tiering:** moves objects between tiers automatically based on access; small monitoring fee per object. Good when the pattern is unknown.
- **S3 Standard-IA:** infrequent access, retrieval fee, 30-day minimum, multi-AZ.
- **S3 One Zone-IA:** like Standard-IA but one AZ; for re-creatable data.
- **S3 Glacier Instant Retrieval:** archive with millisecond access, 90-day minimum.
- **S3 Glacier Flexible Retrieval:** minutes to hours, 90-day minimum.
- **S3 Glacier Deep Archive:** cheapest, retrieval in hours (up to about 12-48), 180-day minimum.
- **S3 Express One Zone:** very low latency, single AZ, directory buckets, for high-performance workloads.

**Example:**
```bash
aws s3 cp ./old-logs.tar.gz s3://my-bucket/archive/ --storage-class DEEP_ARCHIVE
```

**Why it matters / how it connects:** Choosing classes and lifecycle rules is a major cost lever for logs and backups.

### S3 lifecycle rules

**In simple words:** Lifecycle rules move or delete objects automatically as they get older, like a cleaner who archives old papers and shreds very old ones.

**How it works:**
- **Transition actions:** move to cheaper classes after N days.
- **Expiration actions:** delete objects after N days.
- Can target prefixes or tags; can handle **noncurrent versions** and **incomplete multipart uploads**.
- Watch minimum storage durations and small-object rules (objects smaller than 128 KB are not transitioned by default).

**Example (`lifecycle.json`):**
```json
{
  "Rules": [{
    "ID": "logs-rule",
    "Filter": { "Prefix": "logs/" },
    "Status": "Enabled",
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
```bash
aws s3api put-bucket-lifecycle-configuration --bucket my-bucket \
  --lifecycle-configuration file://lifecycle.json
```

**Why it matters / how it connects:** Without lifecycle rules, log buckets grow forever and the bill grows with them.

### S3 versioning and replication

**In simple words:** Versioning keeps every old copy of an object, so you can undo deletes and overwrites. Replication copies objects to another bucket automatically.

**How it works:**
- Versioning states: unversioned (default), enabled, suspended. Once enabled, it cannot go back to unversioned.
- A delete without a version ID adds a **delete marker**; the old versions remain (and you pay for them).
- **MFA Delete** (root only, via CLI) adds protection for version deletes.
- **Object Lock** (WORM - write once read many) protects objects from deletion for a retention period; modes: Governance and Compliance.
- **Replication:** Cross-Region (CRR) or Same-Region (SRR). Requires versioning on both buckets. Existing objects need **S3 Batch Replication**.

**Example:**
```bash
aws s3api put-bucket-versioning --bucket my-bucket \
  --versioning-configuration Status=Enabled
aws s3api list-object-versions --bucket my-bucket --prefix index.html
```

**Why it matters / how it connects:** Versioning plus replication and Object Lock protect against accidental deletion and ransomware - key for DR.

### S3 security

**In simple words:** S3 buckets are private by default. You open access carefully with policies, and you keep "Block Public Access" on unless you really need a public website.

**How it works:**
- **Block Public Access (BPA):** on by default for new buckets; can be set at the account level. Overrides any public policy.
- **Bucket policies** (resource-based JSON) control who can access the bucket, including other accounts.
- **Object Ownership "Bucket owner enforced"** (default) disables ACLs. Use policies instead of ACLs.
- **IAM policies** for users and roles in your account.
- **Access Points** simplify access for many teams on shared buckets.
- Conditions: `aws:SecureTransport` (force HTTPS), `aws:SourceVpce`, `aws:PrincipalOrgID`.
- For CloudFront, use **Origin Access Control (OAC)** so the bucket stays private.
- AccessDenied can also come from KMS key permissions, SCPs, VPC endpoint policies, or Object Ownership problems.

**Example (deny non-HTTPS requests):**
```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Sid": "DenyInsecureTransport",
    "Effect": "Deny",
    "Principal": "*",
    "Action": "s3:*",
    "Resource": ["arn:aws:s3:::my-bucket", "arn:aws:s3:::my-bucket/*"],
    "Condition": { "Bool": { "aws:SecureTransport": "false" } }
  }]
}
```

**Why it matters / how it connects:** Public buckets are among the most common real data leaks. "Keep BPA on, use least-privilege bucket policies and OAC" is the expected answer.

### S3 encryption

**In simple words:** Encryption scrambles data so only someone with the key can read it. S3 encrypts all new objects by default.

**How it works:**
- **SSE-S3** (default since 2023): AWS-managed keys, AES-256, no extra cost.
- **SSE-KMS:** keys in KMS; gives key policies, audit in CloudTrail, and separation of duties. Use **S3 Bucket Keys** to reduce KMS request cost.
- **DSSE-KMS:** dual-layer encryption for strict compliance.
- **SSE-C:** you provide the key with every request (AWS does not store it). AWS is restricting SSE-C for new buckets by default, so check current settings.
- **Client-side encryption:** you encrypt before upload.
- **In transit:** HTTPS (TLS); enforce with the `aws:SecureTransport` condition.
- With SSE-KMS, the caller needs both S3 permission AND `kms:Decrypt` / `kms:GenerateDataKey` on the key.

**Example:**
```bash
aws s3api put-bucket-encryption --bucket my-bucket --server-side-encryption-configuration \
'{"Rules":[{"ApplyServerSideEncryptionByDefault":{"SSEAlgorithm":"aws:kms","KMSMasterKeyID":"alias/app-data"},"BucketKeyEnabled":true}]}'
```

**Why it matters / how it connects:** Compliance standards require encryption at rest and in transit. KMS permissions are a common hidden cause of S3 AccessDenied.

---

## 6. Load balancing and scaling

### Elastic Load Balancing (ELB)

**In simple words:** A load balancer is a receptionist that spreads incoming visitors across many servers and stops sending visitors to servers that are sick.

**How it works:**
- Types: **Application Load Balancer (ALB)** - layer 7 HTTP/HTTPS/gRPC; **Network Load Balancer (NLB)** - layer 4 TCP/UDP/TLS; **Gateway Load Balancer (GWLB)** - for inline security appliances (firewalls); **Classic Load Balancer** - legacy, do not use for new work.
- Spans multiple AZs (you choose subnets). Internet-facing (in public subnets) or internal.
- Sends traffic to **target groups**; checks target health with **health checks**.
- Integrates with ACM (free public TLS certificates), WAF (ALB), Auto Scaling, ECS and EKS.
- **Cross-zone load balancing:** on by default for ALB; off by default for NLB (charges apply for cross-AZ data on NLB when enabled).
- Connection draining is called **deregistration delay** (default 300 seconds).

**Example:**
```bash
aws elbv2 create-load-balancer --name web-alb --type application \
  --subnets subnet-0pub1 subnet-0pub2 --security-groups sg-0alb
```

**Why it matters / how it connects:** Load balancers give high availability, zero-downtime deployments (blue/green, rolling) and TLS termination.

### ALB vs NLB

**In simple words:** ALB understands web requests (URLs, headers). NLB just moves TCP/UDP packets very fast and does not look inside.

**How it works:**
- **ALB (layer 7):** routing by host (`api.example.com`), path (`/images/*`), headers, query strings, HTTP method; redirects (HTTP to HTTPS); fixed responses; authentication with Cognito/OIDC; WebSockets and HTTP/2, gRPC; targets: instances, IPs, Lambda. Has security groups. DNS name only (IPs change).
- **NLB (layer 4):** TCP, UDP, TLS; millions of requests per second with very low latency; **static IP per AZ** (or Elastic IPs); preserves client source IP; good for non-HTTP protocols, PrivateLink services, and when clients need fixed IPs. Targets: instances, IPs, and an ALB. NLB now supports security groups too.
- ALB adds `X-Forwarded-For` header to show the client IP; NLB preserves the IP itself.

**Example:**
```bash
# ALB rule: send /api/* to the api target group
aws elbv2 create-rule --listener-arn arn:aws:elasticloadbalancing:...:listener/app/web-alb/... \
  --priority 10 --conditions Field=path-pattern,Values='/api/*' \
  --actions Type=forward,TargetGroupArn=arn:aws:elasticloadbalancing:...:targetgroup/api-tg/...
```

**Why it matters / how it connects:** "Which load balancer would you use and why?" is a common design question.

### Target groups and health checks

**In simple words:** A target group is the list of servers behind the load balancer. Health checks are regular "are you OK?" calls to each one.

**How it works:**
- Target types: `instance`, `ip` (used by Fargate/EKS pods), `lambda`, `alb` (for NLB).
- Health check settings: protocol, path (for example `/health`), port, interval, timeout, healthy/unhealthy thresholds, success codes (for example `200-399`).
- Unhealthy targets get no traffic. If ALL targets are unhealthy, the ALB "fails open" and sends traffic to all of them.
- Auto Scaling can use ELB health checks to replace unhealthy instances.
- Target SG must allow traffic from the load balancer SG on the app port and health check port.

**Example:**
```bash
aws elbv2 create-target-group --name web-tg --protocol HTTP --port 80 --vpc-id vpc-0abc123 \
  --health-check-path /health --matcher HttpCode=200
aws elbv2 describe-target-health --target-group-arn arn:aws:elasticloadbalancing:...:targetgroup/web-tg/...
```

**Why it matters / how it connects:** Wrong health check path or blocked SG is the number one cause of "all targets unhealthy" and 502/503 errors.

### Auto Scaling Groups (ASG)

**In simple words:** An ASG keeps the right number of EC2 instances running. It adds servers when busy, removes them when quiet, and replaces broken ones.

**How it works:**
- Uses a **launch template** (AMI, type, SG, user data, IAM profile). Launch configurations are legacy.
- Settings: minimum, desired, maximum capacity; subnets in multiple AZs.
- **Scaling policies:** target tracking (for example keep average CPU at 50% or ALB requests per target at 1000) - recommended; step scaling; simple scaling; scheduled scaling; predictive scaling (machine learning on history).
- Health checks: EC2 status (default) and optionally ELB health checks.
- **Instance refresh** rolls out a new launch template version gradually.
- **Mixed instances policy** combines On-Demand and Spot across several instance types.
- **Lifecycle hooks** pause launch/terminate to run custom actions (for example drain, register in a CMDB).
- Cooldown / warm-up prevent scaling too fast.

**Example:**
```bash
aws autoscaling create-auto-scaling-group --auto-scaling-group-name web-asg \
  --launch-template LaunchTemplateName=web-lt,Version='$Latest' \
  --min-size 2 --max-size 6 --desired-capacity 2 \
  --vpc-zone-identifier "subnet-0priv1,subnet-0priv2" \
  --target-group-arns arn:aws:elasticloadbalancing:...:targetgroup/web-tg/... \
  --health-check-type ELB --health-check-grace-period 120

aws autoscaling put-scaling-policy --auto-scaling-group-name web-asg \
  --policy-name cpu50 --policy-type TargetTrackingScaling \
  --target-tracking-configuration '{"PredefinedMetricSpecification":{"PredefinedMetricType":"ASGAverageCPUUtilization"},"TargetValue":50.0}'
```

**Why it matters / how it connects:** ALB + ASG across two or more AZs is the classic highly available, self-healing, elastic web architecture.

---

## 7. Databases

### RDS (Relational Database Service)

**In simple words:** RDS runs a SQL database for you. AWS handles installs, patches, backups and failover; you handle schema, queries and sizing.

**How it works:**
- Engines: MySQL, PostgreSQL, MariaDB, Oracle, SQL Server, Db2, and **Aurora** (AWS cloud-native MySQL/PostgreSQL compatible).
- Runs in a **DB subnet group** (private subnets in at least two AZs). Do not make it publicly accessible.
- **Automated backups:** daily snapshot + transaction logs, retention 1-35 days, enabling **point-in-time restore** (restores create a new instance).
- **Manual snapshots** stay until you delete them; can be copied to other Regions/accounts.
- Storage autoscaling, encryption at rest with KMS (must be chosen at creation; to encrypt an existing unencrypted DB, snapshot, copy with encryption, restore).
- No SSH/OS access (except RDS Custom).
- **RDS Proxy** pools connections (useful with Lambda).
- Credentials can be managed in Secrets Manager with automatic rotation.

**Example:**
```bash
aws rds create-db-instance --db-instance-identifier app-db --engine postgres \
  --db-instance-class db.t4g.micro --allocated-storage 20 \
  --master-username dbadmin --manage-master-user-password \
  --db-subnet-group-name app-db-subnets --vpc-security-group-ids sg-0db \
  --no-publicly-accessible --backup-retention-period 7 --storage-encrypted
```

**Why it matters / how it connects:** Managed databases reduce operational work. DevOps engineers own backups, HA settings, parameter groups, and connectivity.

### RDS Multi-AZ vs read replicas

**In simple words:** Multi-AZ is a standby copy for **availability** - it takes over if the main one fails. Read replicas are copies for **scaling reads** - your app can send SELECT queries to them.

**How it works:**
- **Multi-AZ (instance deployment):** synchronous replication to one standby in another AZ. Standby cannot serve reads. Automatic failover (usually 1-2 minutes) by flipping the DNS endpoint - the app keeps the same endpoint. Used also during maintenance to reduce downtime.
- **Multi-AZ DB cluster** (MySQL/PostgreSQL): one writer and two readable standbys in three AZs, faster failover (often under 35 seconds).
- **Read replicas:** **asynchronous** replication (some lag). Each has its own endpoint; your app must send reads to them. Up to 15 for MySQL/PostgreSQL/MariaDB. Can be in another Region (cross-Region replica for DR). Can be **promoted** to a standalone DB (manual).
- **Aurora:** storage is shared and replicated 6 ways across 3 AZs; up to 15 Aurora replicas that also act as failover targets; reader endpoint load-balances reads; **Aurora Global Database** for cross-Region DR with typically under 1 second of lag; **Aurora Serverless v2** scales capacity automatically.

**Example:**
```bash
aws rds modify-db-instance --db-instance-identifier app-db --multi-az --apply-immediately
aws rds create-db-instance-read-replica --db-instance-identifier app-db-replica-1 \
  --source-db-instance-identifier app-db
aws rds reboot-db-instance --db-instance-identifier app-db --force-failover   # test failover
```

**Why it matters / how it connects:** One of the most common interview questions. Remember: Multi-AZ = HA (sync, standby), replicas = read scaling (async, readable), cross-Region replica = DR.

### DynamoDB basics

**In simple words:** DynamoDB is a fully managed NoSQL key-value and document database that gives fast responses at any scale, with no servers to manage.

**How it works:**
- Tables contain items (rows) with attributes. Each table needs a **primary key**: partition key alone, or partition key + sort key.
- Choose a partition key with many distinct values to spread load and avoid "hot partitions".
- **Capacity modes:** On-Demand (pay per request; good default for unknown traffic) or Provisioned (set RCU/WCU, with auto scaling; cheaper for steady load).
- Indexes: **GSI** (different partition key, can be added any time), **LSI** (same partition key, different sort key, created only with the table).
- Reads are eventually consistent by default; strongly consistent reads are optional (in the same Region).
- Features: TTL (auto-delete old items), Streams (change events to Lambda), Global Tables (multi-Region active-active), point-in-time recovery, DAX (in-memory cache), transactions.
- Used for Terraform state locking in the past; Terraform now supports native S3 locking.

**Example:**
```bash
aws dynamodb create-table --table-name orders \
  --attribute-definitions AttributeName=customerId,AttributeType=S AttributeName=orderId,AttributeType=S \
  --key-schema AttributeName=customerId,KeyType=HASH AttributeName=orderId,KeyType=RANGE \
  --billing-mode PAY_PER_REQUEST
aws dynamodb put-item --table-name orders \
  --item '{"customerId":{"S":"c-1"},"orderId":{"S":"o-100"},"total":{"N":"25"}}'
```

**Why it matters / how it connects:** Common for serverless apps with Lambda. Interviewers ask when to pick DynamoDB vs RDS: DynamoDB for known access patterns and huge scale; RDS for complex queries, joins and transactions.

### Caching with ElastiCache (short note)

**In simple words:** ElastiCache is managed Redis/Valkey or Memcached - an in-memory store that makes reads very fast.

**How it works:**
- Use for session storage, caching DB query results, leaderboards, rate limiting.
- Redis/Valkey supports replication, Multi-AZ failover, persistence; Memcached is simple and multi-threaded without persistence.
- A serverless option scales automatically.

**Example:**
```text
App -> check cache -> hit: return; miss: read RDS, write to cache with TTL, return
```

**Why it matters / how it connects:** Caching reduces DB load and cost, and is a common answer in "the database is slow" scenarios.

---

## 8. DNS and edge

### Route 53

**In simple words:** Route 53 is AWS's DNS service. It turns names like `app.example.com` into IP addresses and can send users to healthy or nearby servers.

**How it works:**
- **Hosted zones:** public (internet) or private (inside VPCs).
- Records: A, AAAA, CNAME, MX, TXT, NS, SOA, and **Alias** (AWS-specific; points to ELB, CloudFront, S3 website, API Gateway, and works at the zone apex like `example.com`; queries to AWS resources via alias are free).
- **Routing policies:** Simple, Weighted (canary, blue/green), Latency-based, Failover (active-passive with health checks), Geolocation, Geoproximity, Multivalue answer, IP-based.
- **Health checks** monitor endpoints and drive failover.
- TTL controls caching; lower TTL before a migration.
- Also a domain registrar; **Route 53 Resolver** handles hybrid DNS (inbound/outbound endpoints) and DNS Firewall.

**Example:**
```json
{
  "Changes": [{
    "Action": "UPSERT",
    "ResourceRecordSet": {
      "Name": "app.example.com",
      "Type": "A",
      "AliasTarget": {
        "HostedZoneId": "Z215JYRZR1TBD5",
        "DNSName": "web-alb-123456.eu-central-1.elb.amazonaws.com",
        "EvaluateTargetHealth": true
      }
    }
  }]
}
```
```bash
aws route53 change-resource-record-sets --hosted-zone-id Z0123456789 --change-batch file://record.json
```
(The alias `HostedZoneId` must be the load balancer's own zone ID for its Region; get it from `aws elbv2 describe-load-balancers`.)

**Why it matters / how it connects:** DNS is part of every deployment, blue/green switch and DR failover.

### CloudFront (CDN)

**In simple words:** CloudFront caches your content in edge locations around the world so users get it from a nearby place, faster.

**How it works:**
- Origins: S3 (with OAC), ALB, API Gateway, any HTTP server.
- Cache behaviours per path, TTLs, cache policies; invalidations to clear cache.
- Free TLS with ACM (certificate must be in `us-east-1` for CloudFront).
- Integrates with **AWS WAF** and **Shield** for DDoS protection.
- CloudFront Functions and Lambda@Edge run small code at the edge.

**Example:**
```bash
aws cloudfront create-invalidation --distribution-id E1ABCDEF --paths "/index.html" "/assets/*"
```

**Why it matters / how it connects:** Standard front door for static sites and global apps; also reduces load and data transfer cost from origins.

---

## 9. Observability and governance

### CloudWatch

**In simple words:** CloudWatch is the AWS monitoring service. It collects numbers (metrics), text (logs) and sends alerts (alarms). Like the dashboard and warning lights in a car.

**How it works:**
- **Metrics:** most services send metrics automatically (EC2 CPU, ALB request count, RDS connections). EC2 basic monitoring is every 5 minutes; detailed is every 1 minute (extra cost). Memory and disk usage are NOT collected by default - install the **CloudWatch agent**.
- **Custom metrics** from your app via `PutMetricData` or the Embedded Metric Format in logs.
- **Logs:** log groups and log streams; set **retention** (default is never expire - a cost trap). **Logs Insights** queries logs. **Metric filters** turn log patterns into metrics. **Subscription filters** stream logs to Lambda/Firehose/OpenSearch.
- **Alarms:** states OK, ALARM, INSUFFICIENT_DATA. Actions: SNS notification, Auto Scaling, EC2 stop/reboot/recover, Systems Manager. **Composite alarms** combine alarms to reduce noise.
- **Dashboards**, **Synthetics canaries** (scripted checks), **Container Insights**, **Application Signals**, **X-Ray** tracing.

**Example:**
```bash
aws cloudwatch put-metric-alarm --alarm-name web-high-cpu \
  --namespace AWS/EC2 --metric-name CPUUtilization --statistic Average \
  --dimensions Name=AutoScalingGroupName,Value=web-asg \
  --period 300 --evaluation-periods 2 --threshold 80 --comparison-operator GreaterThanThreshold \
  --alarm-actions arn:aws:sns:eu-central-1:111122223333:ops-alerts
aws logs put-retention-policy --log-group-name /app/web --retention-in-days 30
```

**Why it matters / how it connects:** You cannot operate what you cannot see. Alarms connect to SNS for on-call and to Auto Scaling for elasticity.

### CloudTrail

**In simple words:** CloudTrail records who did what, when and from where in your AWS account. It is the security camera for API calls.

**How it works:**
- Records management events (create, delete, modify - for example `RunInstances`, `DeleteBucket`) by default for 90 days in **Event history** (free, per Region).
- Create a **trail** to store events long-term in S3 (and optionally CloudWatch Logs). Use an **organization trail**, multi-Region, with **log file validation** and KMS encryption.
- **Data events** (S3 object-level, Lambda invoke, DynamoDB item) are optional and charged.
- **CloudTrail Lake** stores events and lets you query with SQL. **Insights** detects unusual API activity.
- Each event shows `userIdentity`, `eventName`, `eventSource`, `sourceIPAddress`, `errorCode` (for example `AccessDenied`).

**Example:**
```bash
aws cloudtrail lookup-events \
  --lookup-attributes AttributeKey=EventName,AttributeValue=TerminateInstances \
  --max-results 5
```

**Why it matters / how it connects:** Security investigations, audits and "who deleted my resource?" questions are answered with CloudTrail. Protect trails with SCPs so attackers cannot disable them.

### AWS Config

**In simple words:** AWS Config records the configuration history of your resources and checks them against rules. It answers "what did this look like last week?" and "is it compliant?".

**How it works:**
- Configuration recorder takes snapshots of resource settings and relationships.
- **Config rules:** AWS managed (for example `s3-bucket-public-read-prohibited`, `encrypted-volumes`, `restricted-ssh`) or custom (Lambda or Guard).
- **Conformance packs** bundle rules (for example CIS benchmarks).
- **Remediation** with Systems Manager Automation documents.
- **Aggregators** combine data across accounts and Regions.
- Charged per configuration item recorded and per rule evaluation.

**Example:**
```bash
aws configservice describe-compliance-by-config-rule --compliance-types NON_COMPLIANT
```

**Why it matters / how it connects:** Remember the difference: **CloudWatch = performance**, **CloudTrail = who did what (API activity)**, **Config = what the resource configuration is and was**.

### Other security services (short overview)

**In simple words:** AWS has managed services that find threats and bad settings for you.

**How it works:**
- **GuardDuty:** threat detection from CloudTrail, VPC Flow Logs, DNS logs, EKS audit logs, and more.
- **Security Hub:** central place for findings and best-practice checks.
- **Inspector:** vulnerability scanning for EC2, ECR images and Lambda.
- **Macie:** finds sensitive data (PII) in S3.
- **WAF:** web application firewall for ALB, CloudFront, API Gateway. **Shield:** DDoS protection (Standard is free and automatic).
- **Trusted Advisor:** checks for cost, security, fault tolerance, limits.

**Example:**
```bash
aws guardduty create-detector --enable
```

**Why it matters / how it connects:** Interviewers like candidates who know there is a managed service before building something custom.

---

## 10. Secrets and encryption

### KMS (Key Management Service)

**In simple words:** KMS creates and protects encryption keys. Keys never leave KMS in plain form; services ask KMS to encrypt or decrypt for them.

**How it works:**
- **AWS managed keys** (`aws/s3`, `aws/ebs`) - created by services, limited control.
- **Customer managed keys (CMK)** - you control the key policy, rotation (automatic yearly, or a custom period), and can disable/schedule deletion (7-30 day waiting period).
- **Key policy** is the main access control for a key; IAM policies work only if the key policy allows the account to use IAM.
- **Envelope encryption:** KMS generates a data key; data is encrypted locally with the data key; the data key itself is encrypted with the KMS key and stored next to the data. Needed because direct KMS Encrypt is limited to 4 KB.
- Symmetric (default, AES-256) and asymmetric keys; multi-Region keys for DR.
- All key usage is logged in CloudTrail.
- **CloudHSM** gives single-tenant hardware security modules if required by compliance.

**Example:**
```bash
aws kms create-key --description "app data key"
aws kms create-alias --alias-name alias/app-data --target-key-id 1234abcd-12ab-34cd-56ef-1234567890ab
aws kms encrypt --key-id alias/app-data --plaintext fileb://secret.txt \
  --query CiphertextBlob --output text
```

**Why it matters / how it connects:** EBS, S3, RDS, Secrets Manager and many more use KMS. Missing KMS permissions cause confusing AccessDenied errors.

### Secrets Manager

**In simple words:** Secrets Manager stores passwords, API keys and tokens safely and can change (rotate) them automatically.

**How it works:**
- Secrets are encrypted with KMS. Access controlled with IAM and resource policies.
- **Automatic rotation** using Lambda (built-in for RDS, Aurora, Redshift, DocumentDB; custom for others). RDS can manage its master password in Secrets Manager directly.
- Versioning with staging labels (`AWSCURRENT`, `AWSPREVIOUS`).
- Cross-Region replication of secrets for DR.
- Charged per secret per month plus API calls.
- Integrations: ECS task definitions, EKS (Secrets Store CSI driver, External Secrets Operator), Lambda extension for caching.

**Example:**
```bash
aws secretsmanager create-secret --name prod/app/db \
  --secret-string '{"username":"app","password":"REPLACE_ME"}'
aws secretsmanager get-secret-value --secret-id prod/app/db --query SecretString --output text
```

**Why it matters / how it connects:** Hard-coded passwords in code, images or user data are a serious risk. Fetch secrets at runtime with a role.

### Systems Manager Parameter Store

**In simple words:** Parameter Store is a simple key-value store for configuration and secrets, organised like folders (`/prod/app/db_host`).

**How it works:**
- Types: `String`, `StringList`, `SecureString` (encrypted with KMS).
- **Standard** tier is free (up to 10,000 parameters, 4 KB each); **Advanced** tier costs money and supports larger values and policies (expiry).
- Hierarchies let you read all parameters under a path. Versioning is included.
- No built-in rotation (unlike Secrets Manager).
- Public parameters from AWS (for example latest AMI IDs).

**Example:**
```bash
aws ssm put-parameter --name /prod/app/log_level --type String --value INFO
aws ssm put-parameter --name /prod/app/api_key --type SecureString --value 'REPLACE_ME'
aws ssm get-parameters-by-path --path /prod/app --with-decryption
```

**Why it matters / how it connects:** Common question: "Secrets Manager or Parameter Store?" Answer: Parameter Store for config and simple secrets at low cost; Secrets Manager when you need rotation, cross-Region replication or larger secrets.

### Systems Manager (other features, short)

**In simple words:** Systems Manager (SSM) is a toolbox for operating servers at scale.

**How it works:**
- **Session Manager** (shell access without SSH), **Run Command** (run a script on many instances), **Patch Manager**, **State Manager**, **Automation** runbooks, **Inventory**, **Fleet Manager**.
- Requires SSM Agent + instance role `AmazonSSMManagedInstanceCore` + network path to SSM endpoints.

**Example:**
```bash
aws ssm send-command --document-name AWS-RunShellScript \
  --targets Key=tag:Env,Values=dev --parameters 'commands=["uptime"]'
```

**Why it matters / how it connects:** Replaces many custom scripts and bastion hosts.

---

## 11. Containers

### ECR (Elastic Container Registry)

**In simple words:** ECR is a private Docker image registry managed by AWS, like a private Docker Hub.

**How it works:**
- Repositories per image; images are identified by tag or digest.
- Authentication with IAM: `aws ecr get-login-password`.
- **Image scanning** (basic, or enhanced with Inspector), **lifecycle policies** to delete old images, **tag immutability**, encryption with KMS, cross-Region/cross-account replication.
- **Pull-through cache** for public registries (Docker Hub, GHCR, Quay) to avoid rate limits.
- **ECR Public** for public images.

**Example:**
```bash
aws ecr create-repository --repository-name web-app --image-tag-mutability IMMUTABLE \
  --image-scanning-configuration scanOnPush=true
aws ecr get-login-password --region eu-central-1 | \
  docker login --username AWS --password-stdin 111122223333.dkr.ecr.eu-central-1.amazonaws.com
docker tag web-app:1.0 111122223333.dkr.ecr.eu-central-1.amazonaws.com/web-app:1.0
docker push 111122223333.dkr.ecr.eu-central-1.amazonaws.com/web-app:1.0
```

**Why it matters / how it connects:** CI pipelines build images and push to ECR; ECS, EKS and Lambda pull from it.

### ECS and Fargate

**In simple words:** ECS is AWS's own container orchestrator. Fargate is a "serverless" way to run containers, so you do not manage any EC2 servers.

**How it works:**
- **Task definition:** a JSON blueprint (image, CPU, memory, ports, env vars, secrets, log config, **task role** for app permissions, **execution role** for pulling images and reading secrets).
- **Task:** a running copy. **Service:** keeps N tasks running, integrates with ALB/NLB, and supports rolling or blue/green deployments (native, or with CodeDeploy).
- **Cluster:** a logical group. **Launch types / capacity providers:** EC2 (you manage instances), Fargate, Fargate Spot. **ECS Managed Instances** lets AWS manage the EC2 capacity for you.
- Networking mode `awsvpc` gives each task its own ENI and SG.
- **Service Connect** for service-to-service discovery.

**Example:**
```bash
aws ecs create-cluster --cluster-name lab
aws ecs register-task-definition --cli-input-json file://taskdef.json
aws ecs create-service --cluster lab --service-name web --task-definition web:1 \
  --desired-count 2 --launch-type FARGATE \
  --network-configuration 'awsvpcConfiguration={subnets=[subnet-0priv1,subnet-0priv2],securityGroups=[sg-0app],assignPublicIp=DISABLED}'
```

**Why it matters / how it connects:** ECS on Fargate is often the simplest production container platform on AWS when you do not need Kubernetes.

### EKS (Elastic Kubernetes Service)

**In simple words:** EKS is managed Kubernetes. AWS runs the control plane (API server, etcd); you run your workloads with normal `kubectl`.

**How it works:**
- The control plane runs across multiple AZs and is charged per cluster hour (higher price for versions in extended support).
- Data plane options: **managed node groups** (EC2 managed by EKS), self-managed nodes, **Fargate** profiles, **Karpenter** (fast, flexible node autoscaling), or **EKS Auto Mode** (AWS manages nodes, networking and storage add-ons).
- **VPC CNI:** pods get real VPC IP addresses - plan subnet sizes.
- Pod permissions: **EKS Pod Identity** (newer, simpler) or **IRSA** (IAM Roles for Service Accounts via OIDC).
- Cluster access: **access entries** (newer) or the older `aws-auth` ConfigMap.
- Add-ons: CoreDNS, kube-proxy, VPC CNI, EBS CSI driver, AWS Load Balancer Controller (creates ALB/NLB from Ingress/Service).
- Kubernetes versions have standard and extended support periods - plan regular upgrades.

**Example:**
```bash
aws eks update-kubeconfig --name lab-cluster --region eu-central-1
kubectl get nodes
eksctl create cluster --name lab-cluster --region eu-central-1 --nodes 2   # costs money
```

**Why it matters / how it connects:** Connects the Kubernetes module to AWS. Choose EKS when you need the Kubernetes ecosystem or portability; ECS when you want simplicity.

---

## 12. Serverless and messaging

### Lambda

**In simple words:** Lambda runs your code only when an event happens, and you pay only for the time it runs. No servers to manage.

**How it works:**
- Runtimes: Python, Node.js, Java, .NET, Ruby, custom runtimes, or container images (up to 10 GB).
- Limits to remember: max **15 minutes** per run; memory 128 MB to 10,240 MB (CPU scales with memory); `/tmp` 512 MB to 10 GB; payload 6 MB synchronous.
- Triggers: API Gateway, ALB, S3 events, SQS, SNS, EventBridge, DynamoDB Streams, Kinesis, schedules.
- **Execution role** gives permissions; **resource-based policy** allows other services to invoke it.
- **Cold starts:** first call after idle initialises the environment. Reduce with smaller packages, **Provisioned Concurrency**, or **SnapStart** (Java, Python, .NET).
- **Concurrency:** account default quota (commonly 1,000 per Region, can be raised); reserved concurrency limits or guarantees a function.
- Can run inside a VPC to reach private resources (needs NAT or endpoints for internet/AWS services).
- Invocation types: synchronous, asynchronous (retries, destinations, DLQ), event source mapping (polls SQS/Kinesis/DynamoDB).
- Logs go to CloudWatch Logs automatically.

**Example:**
```python
# lambda_function.py
import json
def lambda_handler(event, context):
    return {"statusCode": 200, "body": json.dumps({"message": "hello"})}
```
```bash
aws lambda invoke --function-name hello --payload '{}' --cli-binary-format raw-in-base64-out out.json
```

**Why it matters / how it connects:** Lambda is great for glue code and automation: auto-tagging, cleanup jobs, reacting to S3 uploads, ChatOps alerts.

### API Gateway

**In simple words:** API Gateway is a managed front door for APIs. It receives HTTP requests and passes them to Lambda or other backends.

**How it works:**
- **HTTP API** (cheaper, simpler, good default), **REST API** (more features: usage plans, API keys, request validation, caching), **WebSocket API**.
- Auth: IAM, Cognito, JWT authorizers, Lambda authorizers.
- Throttling, stages (dev/prod), custom domains with ACM, CORS.
- Integration timeout default 29 seconds (can be raised for REST APIs in some cases).

**Example:**
```bash
aws apigatewayv2 create-api --name hello-api --protocol-type HTTP \
  --target arn:aws:lambda:eu-central-1:111122223333:function:hello
```

**Why it matters / how it connects:** Lambda + API Gateway + DynamoDB is the classic serverless web backend.

### SQS (Simple Queue Service)

**In simple words:** SQS is a message queue. One part of the system puts messages in, another takes them out later. Like a ticket queue at a bakery - it lets the producer and consumer work at different speeds.

**How it works:**
- **Standard queue:** nearly unlimited throughput, at-least-once delivery, best-effort ordering (duplicates possible - make consumers idempotent).
- **FIFO queue:** exactly-once processing and strict order per message group; lower throughput (high-throughput mode available).
- Consumers poll (use **long polling** with `WaitTimeSeconds` up to 20 to reduce cost).
- **Visibility timeout:** after a consumer receives a message, it is hidden for this time; if not deleted, it reappears. Set it longer than processing time.
- **Dead-letter queue (DLQ):** after `maxReceiveCount` failures, messages move there for inspection; redrive back when fixed.
- Retention 1 minute to 14 days (default 4 days). Message size up to 1 MiB (larger with S3 extended client).
- Scale workers on `ApproximateNumberOfMessagesVisible` or backlog per instance.

**Example:**
```bash
aws sqs create-queue --queue-name orders --attributes VisibilityTimeout=60
aws sqs send-message --queue-url https://sqs.eu-central-1.amazonaws.com/111122223333/orders --message-body "order-100"
aws sqs receive-message --queue-url https://sqs.eu-central-1.amazonaws.com/111122223333/orders --wait-time-seconds 20
```

**Why it matters / how it connects:** Queues decouple services, absorb traffic spikes and make systems more resilient.

### SNS (Simple Notification Service)

**In simple words:** SNS is a publish/subscribe service. You publish one message to a topic and SNS pushes it to all subscribers. Like a loudspeaker announcement.

**How it works:**
- Subscribers: SQS, Lambda, HTTP/S, email, SMS, mobile push, Firehose.
- **Fan-out pattern:** SNS topic -> multiple SQS queues, so each consumer gets its own copy.
- **Message filtering** policies so subscribers receive only relevant messages.
- Standard and FIFO topics.
- Push-based (SQS is pull-based).

**Example:**
```bash
aws sns create-topic --name ops-alerts
aws sns subscribe --topic-arn arn:aws:sns:eu-central-1:111122223333:ops-alerts \
  --protocol email --notification-endpoint ops-team@example.com
aws sns publish --topic-arn arn:aws:sns:eu-central-1:111122223333:ops-alerts --message "test"
```

**Why it matters / how it connects:** CloudWatch alarms and budgets send notifications through SNS.

### EventBridge

**In simple words:** EventBridge is an event router. Events come in from AWS services, your apps or SaaS partners, and rules send matching events to targets.

**How it works:**
- **Event buses:** default bus (AWS service events), custom buses, partner buses.
- **Rules** with event patterns (JSON matching) -> targets (Lambda, SQS, SNS, Step Functions, ECS tasks, API destinations, other buses).
- **EventBridge Scheduler** for cron/one-time schedules (preferred over old scheduled rules).
- **Pipes** connect a source to a target with filtering and enrichment.
- Archive and replay events; schema registry.

**Example (rule pattern: EC2 instance stopped):**
```json
{
  "source": ["aws.ec2"],
  "detail-type": ["EC2 Instance State-change Notification"],
  "detail": { "state": ["stopped"] }
}
```
```bash
aws events put-rule --name ec2-stopped --event-pattern file://pattern.json
aws events put-targets --rule ec2-stopped --targets Id=1,Arn=arn:aws:sns:eu-central-1:111122223333:ops-alerts
```

**Why it matters / how it connects:** EventBridge powers event-driven automation: auto-remediation, notifications, and scheduled jobs. SQS = queue (one consumer group pulls), SNS = fan-out push, EventBridge = content-based routing with many sources.

---

## 13. Infrastructure as code

### CloudFormation basics

**In simple words:** CloudFormation creates AWS resources from a text template (YAML or JSON). You describe what you want; AWS builds it, updates it and deletes it as one unit called a stack.

**How it works:**
- Template sections: `AWSTemplateFormatVersion`, `Description`, `Parameters`, `Mappings`, `Conditions`, `Resources` (the only required section), `Outputs`.
- Intrinsic functions: `!Ref`, `!GetAtt`, `!Sub`, `!Join`, `!If`, `!ImportValue`.
- **Stack:** a deployed template. **Change sets:** preview changes before applying. **Drift detection:** finds manual changes made outside CloudFormation.
- Rollback on failure by default. `DeletionPolicy: Retain` or `Snapshot` protects data on delete. Stack policies and termination protection prevent accidents.
- **StackSets** deploy to many accounts and Regions. **Nested stacks** and **modules** reuse code.
- **AWS CDK** lets you write infrastructure in TypeScript/Python/Java and generates CloudFormation. **AWS SAM** is a shorthand for serverless.
- Terraform is the multi-cloud alternative (next module).

**Example (`bucket.yaml`):**
```yaml
AWSTemplateFormatVersion: "2010-09-09"
Description: Versioned, encrypted S3 bucket
Parameters:
  Env:
    Type: String
    AllowedValues: [dev, prod]
Resources:
  LogsBucket:
    Type: AWS::S3::Bucket
    DeletionPolicy: Retain
    Properties:
      VersioningConfiguration:
        Status: Enabled
      BucketEncryption:
        ServerSideEncryptionConfiguration:
          - ServerSideEncryptionByDefault:
              SSEAlgorithm: AES256
      PublicAccessBlockConfiguration:
        BlockPublicAcls: true
        BlockPublicPolicy: true
        IgnorePublicAcls: true
        RestrictPublicBuckets: true
      Tags:
        - Key: Env
          Value: !Ref Env
Outputs:
  BucketName:
    Value: !Ref LogsBucket
```
```bash
aws cloudformation deploy --template-file bucket.yaml --stack-name logs-dev \
  --parameter-overrides Env=dev
aws cloudformation detect-stack-drift --stack-name logs-dev
aws cloudformation delete-stack --stack-name logs-dev
```

**Why it matters / how it connects:** Infrastructure as code gives repeatable, reviewable, version-controlled environments - a core DevOps practice. Clicking in the console does not scale.

---

## 14. Architecture, reliability and cost

### AWS Well-Architected Framework

**In simple words:** The Well-Architected Framework is AWS's checklist of good design, organised into six areas called pillars.

**How it works:**
1. **Operational Excellence:** automate operations, IaC, small frequent changes, runbooks, learn from failures.
2. **Security:** strong identity (least privilege), traceability (logs), security at all layers, encryption, prepare for incidents.
3. **Reliability:** recover from failure automatically, scale horizontally, test recovery, manage change, stop guessing capacity.
4. **Performance Efficiency:** right resource types, serverless where possible, experiment, go global in minutes.
5. **Cost Optimization:** pay only for what you need, measure, use managed services, right-size, use the right pricing model.
6. **Sustainability:** reduce energy and resource use (efficient instances such as Graviton, high utilisation, delete unused data).
- The **Well-Architected Tool** in the console runs a review and gives an improvement plan. **Lenses** exist for serverless, containers, SaaS, and more.

**Example:**
```text
Review finding: "Single EC2 instance in one AZ" -> Reliability risk
Improvement: ALB + Auto Scaling Group across 2+ AZs, RDS Multi-AZ
```

**Why it matters / how it connects:** Design interview answers sound strong when you structure them by pillars: "for security I would..., for reliability I would...".

### High availability (HA) and fault tolerance

**In simple words:** High availability means the system keeps working when one part fails. Fault tolerance means users do not even notice the failure.

**How it works:**
- Remove single points of failure: at least 2 AZs for everything (subnets, ASG, ALB, NAT per AZ, RDS Multi-AZ).
- Stateless app servers; store state in managed services (RDS, DynamoDB, ElastiCache, S3).
- Health checks + automatic replacement (ASG, ECS services, Kubernetes).
- Loose coupling with queues (SQS) so a slow component does not break others.
- Graceful degradation, retries with exponential backoff and jitter, timeouts, circuit breakers.
- Know **service quotas** and request increases before big events.
- Availability numbers: 99.9% is about 8.8 hours downtime per year; 99.99% is about 52.6 minutes per year.

**Example:**
```text
Route 53 -> ALB (3 AZs) -> ASG (min 3, one per AZ) -> RDS Multi-AZ + ElastiCache
```

**Why it matters / how it connects:** The base of every reliable architecture and many design interview questions.

### Disaster recovery (DR): RTO and RPO

**In simple words:** **RTO** (Recovery Time Objective) is how long you can be down. **RPO** (Recovery Point Objective) is how much data you can lose, measured in time. A DR strategy is chosen to meet both, at an acceptable cost.

**How it works (four strategies, cheapest to most expensive):**
1. **Backup and restore:** back up data (AWS Backup, snapshots, S3 replication) to another Region; rebuild everything with IaC after a disaster. RPO/RTO: hours. Lowest cost.
2. **Pilot light:** core data is replicated live (for example cross-Region read replica); app servers are off or minimal. Scale up on disaster. RPO: minutes; RTO: tens of minutes.
3. **Warm standby:** a smaller but fully working copy runs in the DR Region. Scale up and switch DNS. RPO: seconds to minutes; RTO: minutes.
4. **Multi-site active/active:** full capacity in two or more Regions serving traffic (DynamoDB Global Tables, Aurora Global Database, Route 53 latency/failover routing). RPO near zero; RTO near zero. Highest cost and complexity.
- Tools: **AWS Backup** (central backup policies, cross-Region and cross-account copies, vault lock), **AWS Elastic Disaster Recovery** (block-level replication of servers), Route 53 failover, **Application Recovery Controller**.
- Test DR regularly (game days). An untested DR plan is only a hope.

**Example:**
```bash
aws rds create-db-instance-read-replica --db-instance-identifier app-db-dr \
  --source-db-instance-identifier arn:aws:rds:eu-central-1:111122223333:db:app-db \
  --region eu-west-1      # pilot light database in another Region
```

**Why it matters / how it connects:** Very common senior question. Always start with business requirements (RTO/RPO and budget), then choose the strategy.

### Cost optimisation

**In simple words:** Cost optimisation means paying only for what gives value: the right size, the right pricing model, and turning off what you do not use.

**How it works:**
- **Visibility:** Cost Explorer, Cost and Usage Reports (CUR 2.0 / Data Exports), **cost allocation tags** (for example `Team`, `Env`, `Project`), Cost Anomaly Detection.
- **Right-size:** Compute Optimizer recommendations; reduce oversized instances and volumes.
- **Pricing models:** Savings Plans for steady baseline, Spot for fault-tolerant work.
- **Turn off idle:** schedule dev/test to stop at night and weekends (Instance Scheduler, Lambda + EventBridge).
- **Storage:** gp2 -> gp3, S3 lifecycle and Intelligent-Tiering, delete old snapshots and unattached EBS volumes, set CloudWatch Logs retention.
- **Network:** data transfer out to the internet and cross-AZ traffic cost money; NAT Gateway processing is a common surprise; use VPC gateway endpoints for S3/DynamoDB; use CloudFront.
- **Unused public IPv4 addresses** and idle load balancers cost money.
- **Architecture:** serverless and managed services for spiky workloads; Graviton for better price-performance.

**Example:**
```bash
# Find unattached EBS volumes (paying for nothing)
aws ec2 describe-volumes --filters Name=status,Values=available \
  --query "Volumes[].[VolumeId,Size,CreateTime]" --output table
# Cost by service for one month
aws ce get-cost-and-usage --time-period Start=2026-01-01,End=2026-02-01 \
  --granularity MONTHLY --metrics UnblendedCost --group-by Type=DIMENSION,Key=SERVICE
```

**Why it matters / how it connects:** FinOps is part of DevOps. Interviewers often ask "the bill doubled, what do you do?".

### Billing alerts and budgets

**In simple words:** A budget sends you an email when spending reaches a limit you choose, before the bill becomes a surprise.

**How it works:**
- **AWS Budgets:** cost, usage, Savings Plans and RI budgets; alerts on actual or **forecasted** spend; **budget actions** can apply an IAM/SCP policy or stop instances automatically.
- **CloudWatch billing alarm:** uses the `EstimatedCharges` metric, available only in **us-east-1**; first enable "Receive Billing Alerts" in Billing preferences.
- **Free Tier usage alerts** email you when you approach Free Tier limits.
- **Cost Anomaly Detection** uses machine learning to find unusual spend.
- Billing data is not real-time (updates several times a day), so alerts can be delayed.

**Example:**
```bash
aws budgets create-budget --account-id 111122223333 \
  --budget '{"BudgetName":"monthly-5usd","BudgetLimit":{"Amount":"5","Unit":"USD"},"TimeUnit":"MONTHLY","BudgetType":"COST"}' \
  --notifications-with-subscribers '[{"Notification":{"NotificationType":"ACTUAL","ComparisonOperator":"GREATER_THAN","Threshold":80,"ThresholdType":"PERCENTAGE"},"Subscribers":[{"SubscriptionType":"EMAIL","Address":"you@example.com"}]}]'
```

**Why it matters / how it connects:** The first thing to do in any new account - personal or company.

### Service quotas

**In simple words:** Quotas (limits) are maximum numbers AWS allows per account and Region, for example how many vCPUs of On-Demand instances you can run.

**How it works:**
- View and request increases in the **Service Quotas** console.
- Common quotas: On-Demand vCPUs per instance family group, Elastic IPs (5 per Region by default), VPCs per Region (5 by default), Lambda concurrency.
- Some are hard limits (cannot be changed), most are soft.
- CloudWatch can alarm on quota usage.

**Example:**
```bash
aws service-quotas get-service-quota --service-code ec2 --quota-code L-1216C47A
```

**Why it matters / how it connects:** Scaling events and DR failovers fail if quotas are too low in the target Region.

---

## 15. Troubleshooting patterns

### Private EC2 cannot reach the internet

**In simple words:** An instance in a private subnet cannot download updates. Follow the path of the packet from the instance to the internet.

**How it works (check in order):**
1. Private subnet route table: does it have `0.0.0.0/0 -> nat-xxxx`? Is the subnet associated with that table?
2. NAT Gateway: state `available`? Is it in a **public** subnet? Does it have an Elastic IP (public NAT)?
3. Public subnet route table (where NAT lives): `0.0.0.0/0 -> igw-xxxx`? Is the IGW attached to the VPC?
4. Security group outbound rules: allow 443/80 (default allows all)?
5. NACLs on both subnets: allow outbound 443 and inbound ephemeral ports 1024-65535 (and the reverse for the NAT subnet)?
6. DNS: VPC `enableDnsSupport` on? Can it resolve names?
7. Use Reachability Analyzer and VPC Flow Logs (look for `REJECT`).
- If only AWS services are needed (S3, ECR, SSM), use VPC endpoints instead of NAT.

**Example:**
```bash
aws ec2 describe-route-tables --filters Name=association.subnet-id,Values=subnet-0priv1 \
  --query "RouteTables[].Routes[]"
aws ec2 describe-nat-gateways --query "NatGateways[].[NatGatewayId,State,SubnetId]"
```

**Why it matters / how it connects:** The most popular AWS networking interview scenario.

### ALB returns 502, 503 or 504

**In simple words:** The error code tells you where the problem is. 5xx from the ALB itself means the ALB could not get a good answer from the targets.

**How it works:**
- **502 Bad Gateway:** the target sent an invalid response or closed the connection. Causes: app crashed, wrong port, target closed keep-alive earlier than the ALB (set app keep-alive timeout **greater** than ALB idle timeout, default 60 s), malformed headers, TLS problem to target, Lambda returned an invalid response.
- **503 Service Unavailable:** no healthy targets registered in the target group, or no target group for the rule. Check target health, health check path/port, SG from ALB to targets, ASG capacity.
- **504 Gateway Timeout:** the target did not respond within the ALB idle timeout. Causes: slow app or DB, target SG/NACL blocking (connection never established), instance overloaded, idle timeout too low for long requests.
- Check the CloudWatch metrics `HTTPCode_ELB_5XX_Count` vs `HTTPCode_Target_5XX_Count`: ELB 5xx means the load balancer generated it; Target 5xx means your app returned it.
- Enable **ALB access logs** (to S3) to see `target_status_code`, `elb_status_code` and processing times.

**Example:**
```bash
aws elbv2 describe-target-health --target-group-arn arn:aws:elasticloadbalancing:...:targetgroup/web-tg/... \
  --query "TargetHealthDescriptions[].[Target.Id,TargetHealth.State,TargetHealth.Reason]"
```

**Why it matters / how it connects:** Shows you can debug systematically across load balancer, network and application layers.

### S3 AccessDenied

**In simple words:** S3 says "Access Denied". Many different policies can cause this, so check each layer.

**How it works (checklist):**
1. **Who am I?** `aws sts get-caller-identity` - is it the expected role/profile?
2. **Identity policy:** does it allow the action (`s3:GetObject` uses `bucket/*`; `s3:ListBucket` uses the bucket ARN without `/*`)?
3. **Bucket policy:** any explicit `Deny` (for example `aws:SourceVpce`, `aws:SecureTransport`, `aws:PrincipalOrgID`)?
4. **Block Public Access:** blocks anonymous/public access even if the bucket policy allows it.
5. **KMS:** if SSE-KMS, does the caller have `kms:Decrypt` (read) or `kms:GenerateDataKey` (write) and does the key policy allow it?
6. **Object ownership / ACLs:** objects uploaded by another account with ACLs enabled may not be owned by the bucket owner.
7. **SCPs/RCPs, permissions boundaries, session policies:** can deny even if IAM allows.
8. **VPC endpoint policy:** may restrict which buckets are reachable.
9. **Object does not exist:** without `s3:ListBucket`, S3 returns 403 instead of 404.
- Use CloudTrail (data events) and IAM Policy Simulator; error messages now often say which policy type denied the request.

**Example:**
```bash
aws sts get-caller-identity
aws s3api get-bucket-policy --bucket my-bucket
aws s3api get-public-access-block --bucket my-bucket
aws s3api head-object --bucket my-bucket --key reports/report.pdf
```

**Why it matters / how it connects:** Tests deep understanding of IAM policy evaluation.

### SSH to EC2 fails

**In simple words:** You cannot log in. The message (timeout vs permission denied) tells you whether it is the network or the login.

**How it works:**
- **Connection timed out** = network problem: SG inbound port 22 from your IP? NACL allows 22 in and ephemeral ports out? Instance in a public subnet with a route to IGW? Has a public IP? Are you using the right IP (changes after stop/start)? Corporate firewall blocking port 22? Instance running and status checks passing?
- **Permission denied (publickey)** = login problem: wrong username (`ec2-user`, `ubuntu`, `admin`), wrong key, key file permissions too open (`chmod 400`), `authorized_keys` changed.
- **Connection refused** = host reachable but sshd not running or listening on another port.
- Recovery: use **SSM Session Manager**, **EC2 Serial Console**, or **EC2 Instance Connect**; in the worst case, stop the instance, detach the root volume, fix it on another instance, and re-attach.

**Example:**
```bash
ssh -v -i lab-key.pem ec2-user@203.0.113.10       # verbose output shows where it fails
aws ec2 describe-instance-status --instance-ids i-0abc123
aws ec2 get-console-output --instance-id i-0abc123 --latest --output text
```

**Why it matters / how it connects:** Very common first-round question; tests networking + Linux basics.

### Unexpectedly high AWS bill

**In simple words:** The bill is much higher than expected. Find out which service, which Region and which resource, then stop the leak and prevent it next time.

**How it works:**
1. **Cost Explorer:** group by Service, then by Region, Usage Type, and tag. Compare with last month.
2. Check **all Regions** - forgotten resources or attacker-created instances (for example crypto mining) often sit in Regions you do not use.
3. Common causes: NAT Gateway data processing, data transfer out, idle load balancers, unattached EBS volumes and old snapshots, oversized RDS, EKS clusters left running, CloudWatch Logs with no retention, S3 without lifecycle, public IPv4 addresses, runaway Lambda or log loops, leaked access keys.
4. If you suspect compromise: check CloudTrail for unknown `RunInstances` or `CreateUser`, rotate/deactivate keys, contact AWS Support.
5. Prevent: Budgets with forecast alerts, Cost Anomaly Detection, tagging policies, SCPs to deny unused Regions and large instance types, scheduled shutdown of dev.

**Example:**
```bash
aws ce get-cost-and-usage --time-period Start=2026-01-01,End=2026-01-20 --granularity DAILY \
  --metrics UnblendedCost --group-by Type=DIMENSION,Key=SERVICE
```

**Why it matters / how it connects:** Real-world FinOps skill and a common scenario question.

---

## 16. AWS vs Azure vs GCP mapping

**In simple words:** The three big clouds have similar services with different names. If you learn the concept once, you can map it to any provider.

| Category | AWS | Azure | Google Cloud |
|----------|-----|-------|--------------|
| Virtual machines | EC2 | Virtual Machines | Compute Engine |
| Autoscaling VMs | Auto Scaling Groups | VM Scale Sets | Managed Instance Groups |
| Private network | VPC | Virtual Network (VNet) | VPC (global) |
| Firewall at instance | Security Group | Network Security Group (NSG) | VPC firewall rules |
| L7 load balancer | ALB | Application Gateway / Front Door | External Application Load Balancer |
| L4 load balancer | NLB | Azure Load Balancer | Network Load Balancer |
| Object storage | S3 | Blob Storage | Cloud Storage |
| Block storage | EBS | Managed Disks | Persistent Disk / Hyperdisk |
| File storage | EFS | Azure Files | Filestore |
| Relational DB | RDS / Aurora | Azure SQL Database / Database for PostgreSQL and MySQL | Cloud SQL / AlloyDB |
| NoSQL key-value | DynamoDB | Cosmos DB | Firestore / Bigtable |
| DNS | Route 53 | Azure DNS | Cloud DNS |
| CDN | CloudFront | Azure Front Door / CDN | Cloud CDN |
| Identity and access | IAM | Microsoft Entra ID + Azure RBAC | Cloud IAM |
| Keys / secrets | KMS / Secrets Manager | Key Vault | Cloud KMS / Secret Manager |
| Monitoring and logs | CloudWatch | Azure Monitor / Log Analytics | Cloud Monitoring / Cloud Logging |
| Audit log | CloudTrail | Activity Log | Cloud Audit Logs |
| Container registry | ECR | Azure Container Registry | Artifact Registry |
| Managed Kubernetes | EKS | AKS | GKE |
| Serverless containers | ECS on Fargate / App Runner | Azure Container Apps / Container Instances | Cloud Run |
| Functions | Lambda | Azure Functions | Cloud Run functions |
| Queue | SQS | Queue Storage / Service Bus | Pub/Sub (also Cloud Tasks) |
| Pub/sub | SNS | Service Bus topics / Event Grid | Pub/Sub |
| Event router | EventBridge | Event Grid | Eventarc |
| Infrastructure as code | CloudFormation / CDK | ARM templates / Bicep | Infrastructure Manager (Terraform based) |
| Hybrid private link | Direct Connect | ExpressRoute | Cloud Interconnect |
| Network hub | Transit Gateway | Virtual WAN / hub VNet | Network Connectivity Center |
| Account grouping | Organizations (accounts, OUs) | Management groups / subscriptions | Organization / folders / projects |

**Why it matters / how it connects:** Many jobs are multi-cloud. Saying "this is like VPC in AWS, VNet in Azure" shows you understand concepts, not only names. Note: a GCP VPC is global, while an AWS VPC and an Azure VNet are regional.

---

Next: practise everything in [02-Labs-and-Practice.md](02-Labs-and-Practice.md).
