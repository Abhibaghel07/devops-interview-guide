# AWS for DevOps - Interview Questions and Answers

50 questions, from easy to hard. The last part contains scenario and design questions.

How to use this file:
1. Read the question. Cover the answer.
2. Say your own answer out loud (about 1 minute).
3. Compare with **Answer (say this)** and the **Key points**.
4. Practise the **Follow-up** - interviewers almost always ask one.

| Range | Level |
|-------|-------|
| Q1 - Q14 | Basic |
| Q15 - Q30 | Intermediate |
| Q31 - Q38 | Advanced |
| Q39 - Q50 | Scenarios and design |

---

### Q1. What is cloud computing, and what are IaaS, PaaS and SaaS?

**Answer (say this):** Cloud computing means renting compute, storage and services over the internet on demand, paying only for what I use, instead of buying hardware. The service models describe how much the provider manages. With IaaS, like EC2, I get virtual machines and networks, and I manage the operating system, patches and the application. With PaaS, like Elastic Beanstalk or RDS, the provider manages the platform and I focus on my code or data. With SaaS, I simply use a finished application in the browser. Moving from IaaS to SaaS, I get less control but also much less operational work, so I usually prefer the most managed option that still meets the requirements.

**Key points:**
- Pay-as-you-go, elastic, global, fast to provision.
- IaaS: EC2, EBS, VPC. PaaS: Beanstalk, RDS, Lambda (FaaS). SaaS: ready applications.
- Trade-off: control vs operational effort.

**Follow-up:** Is Lambda IaaS or PaaS? It is usually called FaaS, a form of serverless PaaS, because AWS manages servers, OS and runtime and I only manage code and configuration.

---

### Q2. Explain the AWS shared responsibility model.

**Answer (say this):** The shared responsibility model splits security work between AWS and the customer. AWS is responsible for security of the cloud: the physical data centres, hardware, the global network and the virtualisation layer. I am responsible for security in the cloud: who has access through IAM, how my data is encrypted, my security group and network rules, and the guest operating system if I use EC2. The line moves with the service. On EC2 I patch the OS; on RDS AWS patches the database engine; on Lambda AWS manages even the runtime. Most real cloud incidents, like public S3 buckets or leaked keys, are on the customer side, so I take my part seriously.

**Key points:**
- AWS: physical, hardware, network, hypervisor, managed service software.
- Customer: IAM, data, encryption choices, SG/NACL, OS patching on EC2, app code.
- More managed service = less customer responsibility.

**Follow-up:** Who is responsible if an S3 bucket is made public by mistake? The customer, because bucket configuration and access policies are customer responsibilities.

---

### Q3. What is the difference between a Region, an Availability Zone and an edge location?

**Answer (say this):** A Region is a separate geographic area, like Frankfurt or Northern Virginia, and it is fully isolated from other Regions. Each Region has at least three Availability Zones. An AZ is one or more data centres with independent power, cooling and networking, connected to the other AZs with low-latency links. Edge locations are smaller sites in many cities used by CloudFront and Route 53 to serve content and DNS close to users. For high availability I spread resources across at least two AZs, and for disaster recovery I copy data to a second Region. I choose a Region based on data residency rules, latency to users, service availability and price.

**Key points:**
- Region > AZ > data centre; edge locations for CDN and DNS.
- HA = multi-AZ; DR = multi-Region.
- AZ names map differently per account; AZ IDs are consistent.

**Follow-up:** Are IAM and Route 53 regional? No, they are global services, while EC2, VPC and RDS are regional.

---

### Q4. What is the difference between an IAM user, a group and a role?

**Answer (say this):** An IAM user is an identity for one person or application with long-term credentials, such as a password or access keys. A group is a collection of users so I can attach permissions once and every member gets them; groups cannot be nested or assumed. A role is an identity with permissions but no long-term credentials. A trusted entity, like an EC2 instance, a Lambda function, a user from another account, or a CI pipeline through OIDC, assumes the role and gets temporary credentials from STS. In modern setups I use IAM Identity Center for people and roles for workloads, and I avoid IAM users with access keys wherever possible.

**Key points:**
- User = long-term credentials; group = permission container for users; role = temporary credentials.
- Role has a trust policy (who) and permission policies (what).
- Prefer Identity Center for humans, roles for machines.

**Follow-up:** Can a role be added to a group? No. Groups contain only users; roles are assumed directly.

---

### Q5. What is an IAM policy, and what types of policies exist?

**Answer (say this):** An IAM policy is a JSON document that says which actions are allowed or denied on which resources, optionally under conditions. Each statement has an Effect, Action, Resource and maybe a Condition. Identity-based policies attach to users, groups or roles and can be AWS managed, customer managed or inline. Resource-based policies attach to resources like S3 buckets, SQS queues, KMS keys or Lambda functions, and they include a Principal. There are also guardrails: permissions boundaries limit the maximum permissions of a user or role, Service Control Policies and Resource Control Policies limit whole accounts in AWS Organizations, and session policies limit a single assumed-role session.

**Key points:**
- Elements: Effect, Action, Resource, Condition, Principal (resource-based).
- Identity-based vs resource-based.
- Boundaries, SCPs, RCPs and session policies only limit; they never grant.

**Follow-up:** When would you use an inline policy? Rarely - only when the permission must be strictly tied to one identity and deleted with it; customer managed policies are easier to reuse and version.

---

### Q6. What is MFA, and why should the root user never be used daily?

**Answer (say this):** MFA means multi-factor authentication: besides a password, the user must prove they have something, like a passkey, a security key or an authenticator app. It stops most account takeovers from stolen passwords. The root user is the original account owner and has unlimited power, including closing the account, and normal IAM policies cannot restrict it. So I enable MFA on root, never create root access keys, store the credentials safely, and use root only for the few tasks that require it. For daily work I use Identity Center or an IAM identity with MFA and least-privilege permissions.

**Key points:**
- MFA types: passkeys/FIDO2 keys, authenticator apps, hardware TOTP.
- Root: MFA on, no access keys, only for root-only tasks.
- Policies can require MFA with `aws:MultiFactorAuthPresent`.

**Follow-up:** How do you prevent a member account root user from doing damage in an organization? Use SCPs and centralised root access management in AWS Organizations to restrict or remove member-account root credentials.

---

### Q7. What is a VPC, and what is the difference between a public and a private subnet?

**Answer (say this):** A VPC is my own logically isolated network in an AWS Region, with an IP range I choose, like 10.0.0.0/16. Inside it I create subnets, and each subnet lives in exactly one Availability Zone. The difference between public and private is only the route table. A public subnet has a route 0.0.0.0/0 to an Internet Gateway, so instances with a public IP can be reached from the internet. A private subnet has no route to the Internet Gateway; if instances need outbound internet, the route points to a NAT Gateway in a public subnet. I put load balancers in public subnets and application servers and databases in private subnets.

**Key points:**
- VPC is regional; subnet is in one AZ.
- Public = route to IGW (plus a public IP on the instance).
- Private outbound = NAT Gateway or VPC endpoints.

**Follow-up:** Does a public subnet make every instance public? No, the instance also needs a public or Elastic IP, and security groups must allow the traffic.

---

### Q8. What is an Internet Gateway, and what is a NAT Gateway?

**Answer (say this):** An Internet Gateway is attached to the VPC and allows two-way communication between the internet and resources that have public IP addresses. It is highly available and has no bandwidth to manage. A NAT Gateway lets instances in private subnets start outbound connections to the internet, for example to download patches, while blocking inbound connections started from the internet. The NAT Gateway sits in a public subnet with an Elastic IP, and the private route table points 0.0.0.0/0 to it. A NAT Gateway is zonal, so for high availability I create one per AZ. It also charges per hour and per GB processed, so I use VPC endpoints for S3 or ECR traffic to reduce cost.

**Key points:**
- IGW: one per VPC, two-way, for public IPs.
- NAT GW: outbound only, lives in public subnet, needs EIP (public NAT).
- One NAT per AZ for HA; watch data processing cost.

**Follow-up:** What is a NAT instance? An EC2 instance configured to do NAT; it is cheaper but I must manage its availability, scaling, and disable the source/destination check.

---

### Q9. What is the difference between a security group and a network ACL?

**Answer (say this):** A security group is a stateful firewall attached to a network interface, so to an instance, a load balancer or a database. It has only allow rules, all rules are evaluated together, and return traffic is allowed automatically. It can also reference other security groups, which is great for tiers. A network ACL works at the subnet level and is stateless, so I must allow the return traffic explicitly, usually the ephemeral ports 1024 to 65535. NACLs support both allow and deny rules and are evaluated in number order, first match wins. In practice I use security groups as the main control and NACLs as an extra layer, for example to block a malicious IP range.

**Key points:**
- SG: instance level, stateful, allow only, all rules evaluated.
- NACL: subnet level, stateless, allow + deny, ordered rules.
- Forgetting ephemeral ports in NACLs causes timeouts.

**Follow-up:** How do you block one specific IP address? With a NACL deny rule (or AWS WAF for HTTP traffic), because security groups cannot deny.

---

### Q10. What is EC2, and what is an AMI?

**Answer (say this):** EC2 is the AWS service for virtual servers, called instances. When I launch one, I choose an AMI, an instance type, a subnet, security groups, storage, an IAM role and optional user data. An AMI, Amazon Machine Image, is the template for the instance: the operating system and any pre-installed software, stored as EBS snapshots plus metadata. AMIs are regional, so I copy them to other Regions for DR. In good practice I build "golden" AMIs with EC2 Image Builder or Packer that already contain patches and agents, and I roll them out with Auto Scaling instance refresh instead of patching servers by hand.

**Key points:**
- EC2 = virtual machines billed per second (Linux).
- AMI = OS + software template; regional; copyable.
- Golden AMI + instance refresh = immutable infrastructure.

**Follow-up:** How do you always get the latest Amazon Linux AMI ID? Read the SSM public parameter, for example `/aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64`.

---

### Q11. What is user data in EC2?

**Answer (say this):** User data is a script or cloud-init configuration that I pass to an instance at launch, and it runs automatically, as root, on the first boot. I use it to bootstrap servers: install packages, pull the application, start services and register with monitoring. It is limited to 16 KB, and the output on Linux is in /var/log/cloud-init-output.log, which is the first place I look when bootstrapping fails. I never put secrets in user data, because anyone with permission to describe instance attributes can read it. Instead, the script uses the instance role to fetch secrets from Secrets Manager or Parameter Store at runtime.

**Key points:**
- Runs once at first boot by default, as root, via cloud-init.
- 16 KB limit; logs in `/var/log/cloud-init-output.log`.
- No secrets in user data.

**Follow-up:** How do you make user data run on every boot? Use a cloud-init configuration with `cloud_final_modules` set to always run scripts, or better, use a systemd service; but for repeatable builds, bake an AMI instead.

---

### Q12. What is S3, and what are the main storage classes?

**Answer (say this):** S3 is object storage. I store objects, which are files with metadata, in buckets, and access them over HTTPS. It is designed for eleven nines of durability, scales without limits, and has strong read-after-write consistency. Storage classes trade storage price against access cost and speed. Standard is for frequently used data. Intelligent-Tiering moves data automatically when the access pattern is unknown. Standard-IA and One Zone-IA are for infrequent access with a retrieval fee. The Glacier classes, Instant Retrieval, Flexible Retrieval and Deep Archive, are for archives, with longer minimum storage durations and slower or more expensive retrieval. Lifecycle rules move data between classes automatically.

**Key points:**
- Objects up to 5 TB in buckets; globally unique names; regional.
- Standard, Intelligent-Tiering, Standard-IA, One Zone-IA, Glacier IR/Flexible/Deep Archive, Express One Zone.
- Minimum durations: IA 30 days, Glacier 90, Deep Archive 180.

**Follow-up:** Which class for logs that are read in the first week and kept for 7 years for compliance? Standard first, then lifecycle to Standard-IA or Glacier, and finally Deep Archive, with expiration after 7 years.

---

### Q13. What is the difference between EBS, EFS and S3?

**Answer (say this):** EBS is block storage, like a virtual hard disk attached to one EC2 instance in one Availability Zone. It is used for boot volumes and databases that need low latency. EFS is a managed NFS file system that many Linux instances can mount at the same time, across AZs, and it grows automatically. It fits shared content or shared persistent volumes for containers. S3 is object storage accessed through an API over HTTPS, not mounted as a normal disk, with virtually unlimited capacity and very low cost per GB. It is ideal for backups, artifacts, logs, static websites and data lakes. So the choice depends on access pattern: one server disk, shared file system, or API-based objects.

**Key points:**
- EBS: block, single AZ, usually one instance, snapshots to move.
- EFS: NFS, multi-AZ, many instances, Linux only (FSx for Windows).
- S3: object, API, regional, cheapest per GB.

**Follow-up:** How do you move an EBS volume to another AZ? Take a snapshot, then create a new volume from the snapshot in the target AZ.

---

### Q14. What do CloudWatch, CloudTrail and AWS Config each do?

**Answer (say this):** They answer three different questions. CloudWatch answers "how is my system performing?": it collects metrics and logs, and alarms can notify me through SNS or trigger Auto Scaling. CloudTrail answers "who did what, when and from where?": it records API calls in the account, which I use for security investigations and audits. AWS Config answers "what does this resource's configuration look like, how did it change, and is it compliant?": it records configuration history and evaluates rules, like "no security group may allow SSH from anywhere", with optional automatic remediation. In a well-run account all three are enabled, ideally organization-wide and centralised in a logging account.

**Key points:**
- CloudWatch = performance and operations.
- CloudTrail = API audit trail; 90 days free event history; trails for long term.
- Config = configuration history + compliance rules.

**Follow-up:** Does CloudTrail log S3 object reads by default? No, those are data events, which must be enabled on a trail and are charged separately.

---

### Q15. How does AWS evaluate IAM policies when a request is made?

**Answer (say this):** AWS starts from an implicit deny, so nothing is allowed by default. It then collects all policies that apply: SCPs and RCPs from Organizations, resource-based policies, identity-based policies, permissions boundaries and session policies. If any of them contains an explicit Deny that matches, the request is denied immediately, and nothing can override that. If there is no Deny, the request needs an Allow, and every guardrail that exists, such as an SCP or a permissions boundary, must also allow it. For cross-account access, both sides must allow: the identity policy in the caller's account and the resource policy or role trust in the target account.

**Key points:**
- Default deny -> explicit Deny wins -> need Allow.
- SCPs, RCPs, boundaries and session policies only restrict.
- Cross-account = both accounts must allow.

**Follow-up:** A user has AdministratorAccess but still gets AccessDenied. Why? An explicit Deny somewhere, for example an SCP, a bucket policy, a permissions boundary, or a KMS key policy that does not allow the user.

---

### Q16. What is STS, and when do you use temporary credentials?

**Answer (say this):** STS, the Security Token Service, issues temporary credentials made of an access key, a secret key and a session token, which expire after a set time. I use them whenever possible instead of long-term access keys. Common cases are an EC2 instance or Lambda function using its role, cross-account access with AssumeRole, CI/CD pipelines using AssumeRoleWithWebIdentity through OIDC so no secrets are stored in the pipeline, EKS pods using Pod Identity or IRSA, and federated users from a corporate identity provider. Because the credentials expire, a leak has a limited impact. I also use sts get-caller-identity as my first debugging command to confirm who I am.

**Key points:**
- AssumeRole, AssumeRoleWithWebIdentity, AssumeRoleWithSAML, GetSessionToken.
- Temporary keys start with `ASIA` and include a session token.
- Short-lived credentials reduce blast radius.

**Follow-up:** How does GitHub Actions deploy to AWS without stored keys? GitHub issues an OIDC token, AWS trusts the GitHub OIDC provider in a role trust policy with conditions on the repository and branch, and the job calls AssumeRoleWithWebIdentity.

---

### Q17. How do you give an EC2 instance access to S3 securely?

**Answer (say this):** I create an IAM role with a trust policy that allows the EC2 service to assume it, and attach a least-privilege policy, for example only s3:GetObject on one bucket prefix. Then I attach the role to the instance through an instance profile. The AWS SDK or CLI on the instance automatically gets temporary credentials from the instance metadata service and refreshes them. I never copy access keys onto the server. I also enforce IMDSv2 so credentials cannot be stolen through simple SSRF attacks, and if the bucket uses SSE-KMS, I give the role kms:Decrypt on that key. For extra control, the bucket policy can restrict access to that role or to a VPC endpoint.

**Key points:**
- Role + instance profile, no access keys.
- Least privilege on specific bucket/prefix.
- IMDSv2 required; KMS permissions if SSE-KMS.

**Follow-up:** Can you change the role of a running instance? Yes, you can associate or replace the instance profile without stopping the instance.

---

### Q18. What is least privilege, and how do you implement it in AWS?

**Answer (say this):** Least privilege means each identity gets only the permissions it needs to do its job, and nothing more. In AWS I implement it by starting with minimal policies and adding permissions when needed, scoping actions and resources precisely, and using conditions like tags, source VPC or MFA. I use IAM Access Analyzer to generate policies from real CloudTrail activity, to find unused roles and permissions, and to detect resources shared outside the account. I separate environments into different accounts, use SCPs as guardrails, and use permissions boundaries when developers can create their own roles. Finally, I review access regularly and remove unused keys and roles.

**Key points:**
- Specific actions, resource ARNs, conditions.
- Access Analyzer: policy generation, unused access, external access.
- Multi-account + SCPs + permissions boundaries.

**Follow-up:** What is a permissions boundary used for? It sets the maximum permissions for a role or user, so you can let developers create roles without letting them escalate beyond the boundary.

---

### Q19. What are VPC endpoints, and what is the difference between gateway and interface endpoints?

**Answer (say this):** VPC endpoints let resources in my VPC reach AWS services privately, without an Internet Gateway or NAT Gateway, so traffic stays on the AWS network. Gateway endpoints exist only for S3 and DynamoDB. They are added as a target in route tables and have no hourly charge. Interface endpoints use AWS PrivateLink: they create elastic network interfaces with private IPs in my subnets for services like ECR, SSM, Secrets Manager, STS or CloudWatch, and they cost per hour per AZ plus per GB. With private DNS enabled, the normal service hostname resolves to the private IP. I can attach endpoint policies and use aws:SourceVpce in bucket policies to lock down access.

**Key points:**
- Gateway: S3 and DynamoDB, route table, free.
- Interface: PrivateLink ENIs, many services, paid, SG attached.
- Improves security and reduces NAT cost.

**Follow-up:** Which endpoints does a private EKS or ECS cluster need without NAT? Typically ECR API, ECR DKR, S3 gateway (for image layers), STS, CloudWatch Logs, and for EKS also EC2 and Elastic Load Balancing endpoints as needed.

---

### Q20. What is the difference between VPC peering and Transit Gateway?

**Answer (say this):** VPC peering is a direct, private connection between two VPCs, in the same or different accounts and Regions. It is simple and has no hourly charge, but it is not transitive: if A peers with B and B peers with C, A still cannot reach C. CIDRs cannot overlap, and with many VPCs a full mesh becomes hard to manage. Transit Gateway is a regional hub router. I attach VPCs, VPN connections and Direct Connect to it, and it routes between them, with route tables to segment traffic, for example keeping prod and dev apart. It costs per attachment and per GB. I use peering for a few VPCs and Transit Gateway for many VPCs or hybrid networks.

**Key points:**
- Peering: 1:1, not transitive, no overlapping CIDRs.
- TGW: hub-and-spoke, transitive, route tables for segmentation.
- PrivateLink when you only need to expose one service.

**Follow-up:** How many peering connections for a full mesh of 10 VPCs? n x (n-1) / 2 = 45, which is why TGW is preferred at that scale.

---

### Q21. What are the EC2 purchasing options, and when do you use each?

**Answer (say this):** On-Demand has no commitment and the highest price, so I use it for short, unpredictable or new workloads. Savings Plans give a big discount in exchange for committing to a dollar amount per hour for one or three years; Compute Savings Plans are flexible across instance families, Regions, Fargate and Lambda. Reserved Instances are the older commitment model tied to a configuration. Spot Instances use spare capacity with very large discounts but can be interrupted with a two-minute warning, so they fit stateless, fault-tolerant work like batch jobs, CI runners or container nodes. Dedicated Hosts are for licensing or compliance needs. A typical mix is Savings Plans for the baseline, On-Demand for peaks, and Spot for flexible work.

**Key points:**
- On-Demand, Savings Plans, RIs, Spot, Dedicated Hosts/Instances, Capacity Reservations.
- Spot: 2-minute interruption notice.
- Commit only to the steady baseline.

**Follow-up:** How do you handle a Spot interruption? Listen for the interruption notice via EventBridge or instance metadata, drain work, use ASG with multiple instance types and capacity rebalancing, and keep the workload stateless.

---

### Q22. What is the difference between an ALB and an NLB?

**Answer (say this):** An Application Load Balancer works at layer 7. It understands HTTP, HTTPS, HTTP/2, gRPC and WebSockets, so it can route by host name, path, headers or query string, do redirects, authenticate users with OIDC, and integrate with AWS WAF. It is the default choice for web applications and microservices. A Network Load Balancer works at layer 4 with TCP, UDP and TLS. It handles millions of requests per second with very low latency, gives a static IP per AZ or Elastic IPs, preserves the client source IP, and is used for non-HTTP protocols, when clients need fixed IPs, or to expose a service through PrivateLink. I can also put an ALB behind an NLB if I need both.

**Key points:**
- ALB: L7, content-based routing, WAF, Lambda targets.
- NLB: L4, static IPs, extreme performance, PrivateLink.
- GWLB for third-party firewall appliances.

**Follow-up:** How does the backend see the real client IP behind an ALB? From the `X-Forwarded-For` header.

---

### Q23. How does an Auto Scaling Group work, and what scaling policies exist?

**Answer (say this):** An Auto Scaling Group keeps a number of EC2 instances between a minimum and maximum, using a launch template that defines the AMI, instance type, security groups, IAM role and user data. It spreads instances across the AZs I select and replaces unhealthy ones, using EC2 or load balancer health checks. For scaling, target tracking is my default: for example keep average CPU at 50 percent or requests per target at a fixed value, and the ASG adds or removes instances to stay there. There is also step scaling for different actions at different thresholds, scheduled scaling for known patterns, and predictive scaling that uses history. Instance refresh rolls out new launch template versions safely.

**Key points:**
- Launch template, min/desired/max, multi-AZ.
- Target tracking, step, scheduled, predictive.
- ELB health checks, lifecycle hooks, instance refresh, mixed instances with Spot.

**Follow-up:** Why use ELB health checks instead of EC2 health checks? EC2 checks only see if the VM is running; ELB checks see if the application actually answers, so broken apps get replaced.

---

### Q24. What is the difference between RDS Multi-AZ and read replicas?

**Answer (say this):** Multi-AZ is for high availability. RDS keeps a synchronous standby in another AZ, and if the primary fails or during maintenance, it fails over automatically by changing the DNS of the same endpoint, usually within one or two minutes. The standby in the classic setup does not serve reads. Read replicas are for scaling reads. They use asynchronous replication, so there can be some lag, each one has its own endpoint, and my application must send read queries to them. A replica can be in another Region, which also helps disaster recovery, and it can be promoted to a standalone database. Aurora combines both ideas, because its replicas are readable and are also failover targets.

**Key points:**
- Multi-AZ: sync, HA, automatic failover, same endpoint.
- Replica: async, readable, own endpoint, manual promotion, cross-Region possible.
- Multi-AZ DB cluster has two readable standbys.

**Follow-up:** Does Multi-AZ help if someone runs a bad DELETE query? No, the delete is replicated synchronously; you need point-in-time restore or backups.

---

### Q25. What is S3 versioning, and how do lifecycle rules help?

**Answer (say this):** Versioning keeps every version of an object in a bucket. If someone overwrites a file, the old version remains, and if someone deletes it without a version ID, S3 only adds a delete marker, so I can recover. Once enabled, versioning can be suspended but not removed. The downside is that old versions cost money, so I combine it with lifecycle rules. Lifecycle rules transition objects to cheaper storage classes after some days, expire current objects, delete noncurrent versions after a period, and abort incomplete multipart uploads. Versioning is also required for replication, and with Object Lock it protects backups against ransomware.

**Key points:**
- Delete marker instead of real delete; restore by removing marker or copying old version.
- Lifecycle: transitions, expiration, noncurrent version expiration, abort multipart.
- Required for CRR/SRR; Object Lock for WORM.

**Follow-up:** How do you protect versions from being permanently deleted? Use Object Lock in compliance or governance mode, MFA Delete, and restrictive bucket policies denying `s3:DeleteObjectVersion`.

---

### Q26. How do you secure an S3 bucket?

**Answer (say this):** First, I keep Block Public Access on at the account and bucket level, which is the default now, and keep ACLs disabled with Bucket owner enforced. I grant access with least-privilege IAM policies and bucket policies, using conditions such as aws:SecureTransport to force HTTPS, aws:SourceVpce to allow only my VPC endpoint, or aws:PrincipalOrgID to limit to my organization. I encrypt data, by default with SSE-S3 or with SSE-KMS when I need key control and auditing. I enable versioning, and Object Lock for critical backups. For public websites I use CloudFront with Origin Access Control instead of a public bucket. Finally, I monitor with CloudTrail data events, Macie, Access Analyzer and Config rules.

**Key points:**
- BPA on, ACLs off, least-privilege policies.
- Encryption at rest (SSE-S3/SSE-KMS) and in transit (HTTPS).
- Versioning, Object Lock, CloudFront OAC, monitoring.

**Follow-up:** How do you share one object temporarily with an external user? Generate a pre-signed URL with a short expiry.

---

### Q27. What is KMS, and what is envelope encryption?

**Answer (say this):** KMS is the AWS Key Management Service. It creates and stores encryption keys in hardware security modules, and the keys never leave KMS unencrypted. Services like S3, EBS, RDS and Secrets Manager call KMS to encrypt and decrypt, and every use is logged in CloudTrail. Access is controlled mainly by the key policy, plus IAM. Envelope encryption is how large data is encrypted: KMS generates a data key, the service encrypts the data locally with the plaintext data key, then stores the data key encrypted by the KMS key next to the data, and throws away the plaintext key. To decrypt, it asks KMS to decrypt the data key first. This is fast and avoids sending large data to KMS.

**Key points:**
- AWS managed keys vs customer managed keys.
- Key policy is the primary control; automatic rotation available.
- Envelope encryption: data key encrypts data, KMS key encrypts data key.

**Follow-up:** What happens if you delete a KMS key? After the 7-30 day waiting period, all data encrypted with it becomes unrecoverable, so you usually disable a key instead of deleting it.

---

### Q28. Secrets Manager or Parameter Store - which do you choose?

**Answer (say this):** Both store values securely and integrate with IAM and KMS. Parameter Store is part of Systems Manager. The standard tier is free, it supports a folder-like hierarchy and SecureString values, and it is great for configuration and simple secrets. Secrets Manager is built for secrets: it supports automatic rotation with Lambda, native rotation for RDS and Aurora, cross-Region replication, and larger values, but it costs per secret per month. So I use Parameter Store for configuration like feature flags, endpoints and simple keys, and Secrets Manager for database passwords and credentials that must be rotated. In both cases applications read them at runtime with an IAM role.

**Key points:**
- Parameter Store: cheap/free, hierarchy, no native rotation.
- Secrets Manager: rotation, replication, paid.
- Never hard-code secrets in code, images or user data.

**Follow-up:** How do ECS tasks get secrets? The task definition references Secrets Manager or Parameter Store ARNs in the `secrets` section, and the task execution role needs permission to read them.

---

### Q29. What is the difference between ECS, Fargate and EKS?

**Answer (say this):** ECS is AWS's own container orchestrator. It is simple, deeply integrated with IAM, load balancers and CloudWatch, and uses task definitions and services. EKS is managed Kubernetes: AWS runs the control plane, and I use standard Kubernetes tools, manifests, Helm and the wider ecosystem. Fargate is not an orchestrator but a compute engine: it runs containers without me managing EC2 instances, and it works with both ECS and EKS. I choose ECS with Fargate when a team wants the simplest container platform on AWS. I choose EKS when the team already knows Kubernetes, needs portability, or needs ecosystem tools like operators, service meshes or Karpenter.

**Key points:**
- ECS: AWS-native, simpler. EKS: Kubernetes, portable, more complex, control plane fee.
- Fargate: serverless compute for ECS/EKS; EC2 launch type for more control/cost.
- Images come from ECR.

**Follow-up:** What is the difference between the ECS task role and the execution role? The execution role is used by the ECS agent to pull images and fetch secrets and send logs; the task role is used by the application code to call AWS APIs.

---

### Q30. What is Lambda, and what are its main limits and challenges?

**Answer (say this):** Lambda runs code in response to events without servers to manage, and I pay only for requests and execution time. It is triggered by API Gateway, S3 events, SQS, EventBridge, DynamoDB Streams and many others. The main limits are a maximum of 15 minutes per invocation, memory up to about 10 GB with CPU scaling with memory, payload limits, and a regional concurrency quota. Challenges include cold starts, which I reduce with smaller packages, Provisioned Concurrency or SnapStart; VPC networking when the function needs private resources; and database connection storms, which RDS Proxy helps with. Observability comes from CloudWatch Logs, metrics and X-Ray tracing.

**Key points:**
- Event-driven, pay per use, auto-scaling.
- 15 minutes max, memory 128 MB - 10 GB, concurrency quota.
- Cold starts, VPC access, idempotency, DLQs/destinations for async failures.

**Follow-up:** When should you not use Lambda? For long-running jobs over 15 minutes, steady high-throughput workloads where containers are cheaper, or workloads needing special hardware or persistent connections.

---

### Q31. Compare SQS, SNS and EventBridge. When do you use each?

**Answer (say this):** SQS is a message queue. Producers put messages in, and consumers poll and delete them, so it decouples services and absorbs traffic spikes. Standard queues give high throughput with at-least-once delivery, and FIFO queues give ordering and exactly-once processing. I always add a dead-letter queue. SNS is publish-subscribe: one message to a topic is pushed to many subscribers like SQS queues, Lambda, HTTP endpoints or email. The common fan-out pattern is SNS to several SQS queues. EventBridge is an event bus with content-based routing rules. It receives events from AWS services, my apps and SaaS partners, and routes matching events to many targets. It also has a scheduler and pipes.

**Key points:**
- SQS: pull, buffering, DLQ, visibility timeout.
- SNS: push, fan-out, filtering.
- EventBridge: rules on event content, AWS service events, scheduler.

**Follow-up:** A message is processed twice from a Standard queue. Why, and what do you do? Standard queues are at-least-once, and the visibility timeout may expire before processing ends; make consumers idempotent and set the visibility timeout longer than processing time.

---

### Q32. Explain Route 53 routing policies and alias records.

**Answer (say this):** Route 53 is the AWS DNS service, and routing policies decide which answer is returned. Simple returns one record. Weighted splits traffic by percentage, which I use for canary or blue-green releases. Latency-based sends users to the Region with the lowest latency. Failover sends traffic to a secondary when health checks show the primary is down, which is used for disaster recovery. Geolocation and geoproximity route by user location, multivalue returns several healthy IPs, and IP-based routing uses the client's network. An alias record is an AWS extension that points a name to AWS resources like an ALB, CloudFront or S3 website. It works at the zone apex, follows IP changes automatically, and queries to AWS resources are free.

**Key points:**
- Simple, weighted, latency, failover, geolocation, geoproximity, multivalue, IP-based.
- Health checks drive failover.
- Alias vs CNAME: alias works at apex and is free for AWS targets.

**Follow-up:** Why lower the TTL before a migration? So clients and resolvers pick up the new record quickly when you switch.

---

### Q33. When would you choose DynamoDB instead of RDS, and what makes a good partition key?

**Answer (say this):** I choose DynamoDB when I know my access patterns in advance, need consistent single-digit millisecond performance at very large scale, and want a fully serverless database with no instances to manage, for example sessions, user profiles, IoT data or a shopping cart. I choose RDS or Aurora when I need complex queries, joins, flexible reporting or strong relational constraints. In DynamoDB, data is spread across partitions by the partition key, so a good key has many distinct values and spreads traffic evenly, like a user ID or order ID. A bad key, like a status value or today's date, creates hot partitions and throttling. I design tables around queries and use GSIs for additional access patterns.

**Key points:**
- DynamoDB: key-value/document, serverless, scales massively, known access patterns.
- RDS: SQL, joins, ad-hoc queries.
- High-cardinality partition key; GSI vs LSI; On-Demand vs Provisioned.

**Follow-up:** How do you get multi-Region active-active with DynamoDB? Use Global Tables, which replicate writes between Regions.

---

### Q34. What is CloudFormation, and how do you manage changes safely?

**Answer (say this):** CloudFormation is AWS's infrastructure as code service. I describe resources in a YAML or JSON template, and CloudFormation creates them as a stack, tracks dependencies, and rolls back automatically if something fails. To change things safely, I store templates in Git and review them in pull requests. Before applying, I create a change set to see exactly which resources will be added, modified or replaced, because some property changes replace a resource, such as a database. I protect important data with DeletionPolicy Retain or Snapshot, use stack policies and termination protection, and run drift detection to find manual changes. For many accounts I use StackSets, and for developer productivity I may use CDK, which generates CloudFormation.

**Key points:**
- Template -> stack; parameters, outputs, intrinsic functions.
- Change sets, rollback, DeletionPolicy, drift detection.
- StackSets, nested stacks, CDK, SAM.

**Follow-up:** CloudFormation or Terraform? CloudFormation is native, free and manages state for you; Terraform is multi-cloud with a big provider ecosystem, but you must manage its state file securely.

---

### Q35. What are the six pillars of the AWS Well-Architected Framework?

**Answer (say this):** The six pillars are Operational Excellence, Security, Reliability, Performance Efficiency, Cost Optimization and Sustainability. Operational Excellence is about automation, infrastructure as code, small frequent changes and learning from incidents. Security covers strong identity, least privilege, traceability, encryption and incident readiness. Reliability is about recovering automatically from failure, scaling horizontally and testing recovery. Performance Efficiency means choosing the right resource types and using managed or serverless services. Cost Optimization means paying only for what brings value and measuring spend. Sustainability means reducing the environmental impact, for example with efficient instances and higher utilisation. I use these pillars to structure design answers and reviews with the Well-Architected Tool.

**Key points:**
- OE, Security, Reliability, Performance Efficiency, Cost Optimization, Sustainability.
- Well-Architected Tool and lenses.
- Trade-offs between pillars are normal.

**Follow-up:** Give an example of a trade-off between pillars. Multi-Region active-active improves reliability but increases cost and operational complexity.

---

### Q36. Explain RTO, RPO and the four AWS disaster recovery strategies.

**Answer (say this):** RTO, recovery time objective, is the maximum acceptable downtime. RPO, recovery point objective, is the maximum acceptable data loss measured in time. I always start by getting these numbers and the budget from the business. The cheapest strategy is backup and restore: backups are copied to another Region, and I rebuild with infrastructure as code, so RTO and RPO are in hours. Pilot light keeps data replicated live, like a cross-Region read replica, but app servers are off, giving minutes of RPO and tens of minutes of RTO. Warm standby runs a small but complete copy that I scale up. Multi-site active-active serves traffic from multiple Regions with near-zero RTO and RPO, at the highest cost.

**Key points:**
- RTO = time; RPO = data.
- Backup/restore -> pilot light -> warm standby -> active/active (cost and speed increase).
- Test DR regularly; AWS Backup, Elastic Disaster Recovery, Route 53 failover.

**Follow-up:** Why is IaC important for DR? It lets you rebuild the environment in another Region quickly and identically, which directly lowers RTO.

---

### Q37. Why do companies use multiple AWS accounts, and how do you govern them?

**Answer (say this):** Separate accounts give the strongest isolation boundary in AWS. They separate environments like dev and prod, limit the blast radius of mistakes or breaches, make cost tracking clear, and help with quotas and compliance. I manage them with AWS Organizations, grouping accounts into organizational units. I apply Service Control Policies as guardrails, for example deny disabling CloudTrail, deny unused Regions, or deny leaving the organization. People log in through IAM Identity Center with permission sets instead of IAM users. Logging is centralised in a log archive account with an organization trail, and security tools like GuardDuty and Security Hub are managed from a delegated admin account. Control Tower can set this landing zone up automatically.

**Key points:**
- Isolation, blast radius, billing, quotas.
- Organizations, OUs, SCPs/RCPs, Identity Center.
- Central logging and security accounts; Control Tower.

**Follow-up:** Do SCPs grant permissions? No, they only set the maximum allowed; IAM policies inside the account must still grant access.

---

### Q38. How do you optimise AWS costs and avoid billing surprises?

**Answer (say this):** First I make cost visible: budgets with actual and forecasted alerts, Cost Anomaly Detection, Cost Explorer, and cost allocation tags enforced by tag policies so every resource has an owner. Then I right-size using Compute Optimizer, move to Graviton where possible, and switch gp2 volumes to gp3. I buy Savings Plans for the steady baseline and use Spot for fault-tolerant work. I turn off dev and test environments outside working hours, and delete idle resources like unattached volumes, old snapshots, unused Elastic IPs and idle load balancers. For storage I use S3 lifecycle and Intelligent-Tiering and set log retention. For networking I watch NAT Gateway and data transfer costs and use VPC endpoints and CloudFront.

**Key points:**
- Visibility: Budgets, Anomaly Detection, tags, CUR.
- Right-size, Graviton, gp3, Savings Plans, Spot, schedules.
- Delete idle, lifecycle, log retention, NAT and data transfer.

**Follow-up:** Why must the CloudWatch billing alarm be in us-east-1? Because the `EstimatedCharges` billing metric is only published in the us-east-1 Region.

---

## Scenario and design questions

---

### Q39. Scenario: An EC2 instance in a private subnet cannot reach the internet. How do you troubleshoot?

**Answer (say this):** I follow the packet path step by step. First, I check the route table actually associated with the private subnet, because subnets often stay on the main route table by mistake. It needs 0.0.0.0/0 pointing to a NAT Gateway. Then I check that the NAT Gateway is available, sits in a public subnet, and has an Elastic IP. Next I check the public subnet's route table has 0.0.0.0/0 to an attached Internet Gateway. Then I check security group outbound rules and NACLs on both subnets, especially the ephemeral port range for return traffic. I also check DNS resolution. To confirm, I use Reachability Analyzer and VPC Flow Logs looking for REJECT records.

**Key points:**
- Route table association -> NAT state/subnet/EIP -> IGW route -> SG -> NACL -> DNS.
- Reachability Analyzer and Flow Logs.
- For AWS services only, use VPC endpoints instead of NAT.

**Follow-up:** The instance only needs to pull images from ECR. What would you do instead of NAT? Create ECR API and DKR interface endpoints and an S3 gateway endpoint, plus CloudWatch Logs if needed, and remove the dependency on NAT.

---

### Q40. Scenario: Users get 502, 503 or 504 errors from an Application Load Balancer. How do you debug each?

**Answer (say this):** First I check CloudWatch to see if errors are ELB 5xx, generated by the load balancer, or target 5xx, returned by my application. For 503, the ALB has no healthy targets, so I check target health, the health check path and port, the security group from the ALB to the targets, and whether the Auto Scaling Group has capacity. For 502, the target returned an invalid response or closed the connection: often the app crashed, listens on the wrong port, or its keep-alive timeout is shorter than the ALB idle timeout. For 504, the target did not answer in time, so I look for slow application or database queries, overloaded instances, or network rules blocking the connection. ALB access logs show the details for each request.

**Key points:**
- 502 bad response/connection closed; 503 no healthy targets; 504 timeout.
- `HTTPCode_ELB_5XX_Count` vs `HTTPCode_Target_5XX_Count`.
- Access logs, target health reasons, app logs.

**Follow-up:** What does it mean if all targets are unhealthy but traffic still arrives? The ALB fails open and routes to all targets when none are healthy, so the health check itself might be wrong.

---

### Q41. Scenario: An application gets AccessDenied when reading from S3. How do you troubleshoot?

**Answer (say this):** I start by confirming the identity with sts get-caller-identity, because often the app uses a different role or profile than expected. Then I check the identity policy: GetObject must be allowed on the bucket ARN with slash star, and ListBucket on the bucket itself. Next I check the bucket policy for explicit Deny statements, such as conditions on VPC endpoint, HTTPS or organization ID. If the bucket uses SSE-KMS, the role also needs kms:Decrypt and the key policy must allow it. I also consider SCPs, permissions boundaries, VPC endpoint policies, and object ownership if another account uploaded the object. Finally, a missing object returns 403 instead of 404 when ListBucket is not allowed. CloudTrail and the error message usually show which policy denied it.

**Key points:**
- Who am I -> IAM -> bucket policy Deny -> BPA -> KMS -> SCP/boundary -> endpoint policy -> ownership.
- Object ARN vs bucket ARN.
- 403 can mean "not found" without ListBucket.

**Follow-up:** How would you test a policy change without risk? Use the IAM Policy Simulator or `simulate-principal-policy`, and IAM Access Analyzer policy validation.

---

### Q42. Scenario: You cannot SSH into an EC2 instance. What do you check?

**Answer (say this):** The error tells me where to look. If the connection times out, it is a network problem: I check the security group allows port 22 from my IP, the NACL allows 22 inbound and ephemeral ports outbound, the subnet has a route to the Internet Gateway, the instance has a public IP, and I am using the current IP because it changes after stop and start. I also check instance status checks. If I get permission denied, it is authentication: the wrong username, like ec2-user or ubuntu, the wrong key, or key file permissions that are too open. If the connection is refused, sshd is not running. To recover, I use Session Manager, EC2 Instance Connect or the serial console. In production, I prefer Session Manager with no port 22 at all.

**Key points:**
- Timeout = network; permission denied = key/user; refused = sshd.
- `ssh -v`, status checks, console output.
- Session Manager removes the need for SSH.

**Follow-up:** You lost the private key. How do you get access? Use Session Manager if the agent and role are present; otherwise stop the instance, attach its root volume to another instance, add a new public key to `authorized_keys`, and re-attach.

---

### Q43. Scenario: The monthly AWS bill suddenly doubled. What do you do?

**Answer (say this):** I open Cost Explorer with daily granularity and group by service, then by Region and usage type, to find exactly what grew and when. I check every Region, because unknown EC2 instances in a Region we do not use may mean compromised credentials. In that case I check CloudTrail for the principal who created them, disable its keys, terminate the resources, and involve security and AWS Support. If it is not an attack, common causes are NAT Gateway data processing, data transfer out, a forgotten test environment or EKS cluster, oversized databases, logs without retention, or a Lambda or logging loop. After fixing it, I add prevention: budgets with forecasted alerts, anomaly detection, mandatory tags, SCPs denying unused Regions, and automatic shutdown of dev.

**Key points:**
- Cost Explorer: service -> Region -> usage type -> tag.
- Consider compromise; CloudTrail.
- Prevention: budgets, anomaly detection, tags, SCPs, schedules.

**Follow-up:** How do you find which team caused the cost? Use enforced cost allocation tags such as `Team` and `Project` and group Cost Explorer by tag.

---

### Q44. Scenario: An AWS access key was pushed to a public Git repository. What do you do?

**Answer (say this):** I treat it as an active incident, because bots scan public repositories within minutes. First, I deactivate the access key immediately and then delete it, and create a new one only if really needed, ideally replacing it with a role. Next, I check CloudTrail for every action done with that key ID: new users, keys, roles, instances in any Region, changes to policies, or data access. I remove anything the attacker created and rotate any other secrets that might be exposed. I also follow any AWS notification about the exposed key. Then I clean the Git history, though the key must be considered compromised anyway. Finally, I prevent repeats with secret scanning, pre-commit hooks, and OIDC-based roles instead of long-term keys.

**Key points:**
- Deactivate key first, then investigate with CloudTrail.
- Check all Regions and IAM changes; remove persistence.
- Prevention: no long-term keys, secret scanning, OIDC.

**Follow-up:** How do you find the IAM user that owns an access key? Run `aws iam get-access-key-last-used --access-key-id <id>` or search CloudTrail for the key ID.

---

### Q45. Design: Build a highly available, secure three-tier web application on AWS.

**Answer (say this):** I would use a VPC across three Availability Zones with public, private application and private data subnets. Users reach the app through Route 53 and CloudFront with AWS WAF, then an internet-facing Application Load Balancer in the public subnets with an ACM certificate. The application runs in an Auto Scaling Group or on ECS Fargate in private subnets, stateless, with target tracking scaling. The database is RDS or Aurora Multi-AZ in data subnets, with a security group that only allows the app tier, and ElastiCache for sessions and caching. Static files go to S3 behind CloudFront with OAC. Outbound traffic uses NAT Gateways per AZ and VPC endpoints. Secrets are in Secrets Manager, everything is encrypted with KMS, monitored with CloudWatch, and built with infrastructure as code.

**Key points:**
- Multi-AZ at every tier; stateless app tier.
- SG chaining: ALB -> app -> DB; private subnets for app and data.
- WAF, ACM, KMS, Secrets Manager, CloudWatch, IaC, backups.

**Follow-up:** How would you make it survive a full Region outage? Add a second Region using pilot light or warm standby, Aurora Global Database or cross-Region replicas, S3 CRR, and Route 53 failover routing.

---

### Q46. Scenario: During a traffic spike the website becomes very slow. How do you find and fix the bottleneck?

**Answer (say this):** I look at metrics layer by layer. At the ALB I check request count, target response time and 5xx errors. At the compute layer I check CPU, memory through the CloudWatch agent, and whether the Auto Scaling Group reached its maximum or is scaling too slowly. At the database I check CPU, connections, read and write latency, and Performance Insights for slow queries. Often the database is the bottleneck. Short-term fixes are raising the ASG maximum, scaling up the database, or adding read replicas. Longer-term fixes are caching with ElastiCache or CloudFront, query and index optimisation, connection pooling with RDS Proxy, queues to absorb write spikes, and scheduled or predictive scaling before known events.

**Key points:**
- Metrics: ALB -> app -> DB; traces with X-Ray.
- ASG limits, warm-up, quotas.
- Cache, read replicas, RDS Proxy, SQS buffering, pre-scaling.

**Follow-up:** Why might Auto Scaling not help? If the bottleneck is the database, adding more app servers only adds more connections and load to the database.

---

### Q47. Design: How do you deploy a new version with zero downtime on AWS?

**Answer (say this):** It depends on the platform, but the ideas are the same: rolling, blue-green or canary deployments, with health checks and automatic rollback. For EC2, I build a new AMI or launch template version and use Auto Scaling instance refresh with a minimum healthy percentage, so instances are replaced gradually behind the ALB. For blue-green, I create a second target group or environment, test it, then shift traffic using ALB weighted target groups or Route 53 weighted records, and switch back quickly if metrics get worse. For ECS, CodeDeploy or ECS native blue-green deployments shift traffic with alarms. For Lambda, aliases with weighted traffic give canary releases. Database changes must be backward compatible so both versions work during the switch.

**Key points:**
- Rolling (instance refresh), blue-green (two target groups), canary (weights).
- Health checks + CloudWatch alarms for automatic rollback.
- Backward-compatible database migrations; connection draining.

**Follow-up:** Why can DNS-based blue-green be slow to roll back? Clients and resolvers cache DNS according to TTL, so traffic moves gradually; ALB weighted target groups switch faster.

---

### Q48. Design: How do you set up a secure CI/CD pipeline that deploys to multiple AWS accounts?

**Answer (say this):** I keep build tooling in a separate tools or CI account, and dev, staging and prod in their own accounts. The pipeline authenticates with OIDC, for example from GitHub Actions or GitLab, to assume a role in the tools account, with a trust policy restricted to the specific repository and branch. That role can assume a deployment role in each target account, and each deployment role has least-privilege permissions for that environment. No long-term access keys are stored anywhere. Artifacts and images go to S3 and ECR with scanning and immutable tags. Infrastructure changes run through CloudFormation or Terraform with a plan or change set review, and production needs manual approval. Everything is logged in CloudTrail.

**Key points:**
- OIDC federation, no stored keys.
- Cross-account deployment roles, least privilege per environment.
- Image scanning, immutable artifacts, approvals, audit.

**Follow-up:** How do you stop a feature branch from deploying to production? Add a condition on the `sub` claim in the production role's trust policy so only the main branch or a protected environment can assume it.

---

### Q49. Design: Build a serverless pipeline that processes images uploaded by users.

**Answer (say this):** Users get a pre-signed URL from an API built with API Gateway and Lambda, so they upload directly to a private S3 bucket without the file passing through my servers. The S3 upload creates an event, which I send to an SQS queue, either directly or through EventBridge. A Lambda function consumes the queue, creates thumbnails, and writes them to an output bucket, and stores metadata in DynamoDB. The queue buffers spikes and retries failures, and after a few failed attempts messages go to a dead-letter queue with an alarm. Functions use least-privilege roles, buckets are encrypted with Block Public Access on, and images are served through CloudFront with OAC. For multi-step workflows, I would use Step Functions.

**Key points:**
- Pre-signed URL upload -> S3 event -> SQS -> Lambda -> S3 + DynamoDB.
- DLQ, idempotency, reserved concurrency to protect downstream.
- CloudFront OAC for delivery; Step Functions for orchestration.

**Follow-up:** Why put SQS between S3 and Lambda instead of invoking Lambda directly? SQS adds buffering, controlled concurrency, batch processing and a clear retry and DLQ path, which makes the system more resilient during spikes.

---

### Q50. Design: How do you enforce security and compliance guardrails across 50+ AWS accounts?

**Answer (say this):** I build a landing zone with AWS Organizations, often through Control Tower. Preventive controls come first: SCPs that deny disabling CloudTrail, GuardDuty or Config, deny unused Regions, deny root user actions, and require encryption; RCPs to restrict who outside the organization can access resources; and account-level S3 Block Public Access. Detective controls come next: an organization trail to a locked log archive account, AWS Config with conformance packs aggregated centrally, Security Hub and GuardDuty with a delegated administrator, and IAM Access Analyzer. Then responsive controls: EventBridge rules and Systems Manager Automation to auto-remediate findings, like closing an open SSH security group. All of it is deployed as code with StackSets or Terraform, and new accounts get it automatically.

**Key points:**
- Preventive (SCPs, RCPs, BPA), detective (CloudTrail, Config, Security Hub, GuardDuty), responsive (auto-remediation).
- Central log archive and security accounts.
- Everything as code; Control Tower account factory.

**Follow-up:** How do you roll out a new SCP without breaking production? Test it on a sandbox OU first, check CloudTrail for actions it would block, then apply gradually to wider OUs.
