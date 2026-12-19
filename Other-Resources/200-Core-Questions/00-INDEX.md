# 200 Core DevOps Interview Questions: Index

Every answer follows the same shape so you can speak it naturally:
1. **Short answer.** Say this first, in 20–30 seconds.
2. **Detailed explanation.** Use it when the interviewer says "go deeper" or "how exactly?"
3. **Likely follow-ups.** Be ready for the next question.

Anything in [brackets] is a placeholder: replace it with your own real experience, or skip it. Never claim experience you don't have.

| Part | File | Questions | Priority |
|---|---|---|---|
| 1 | [Part-1-Kubernetes-Core.md](Part-1-Kubernetes-Core.md) | Q1–Q25: architecture, workloads, Services, probes, scaling, scheduling | High |
| 2 | [Part-2-Kubernetes-Troubleshooting-Admin.md](Part-2-Kubernetes-Troubleshooting-Admin.md) | Q26–Q50: CrashLoop, Pending, NotReady, etcd, upgrades, kubectl | High |
| 3 | [Part-3-Kubernetes-Networking-Security-EKS-Helm.md](Part-3-Kubernetes-Networking-Security-EKS-Helm.md) | Q51–Q75: CNI, NetworkPolicy, RBAC, EKS, storage, Helm, GitOps | High |
| 4 | [Part-4-AWS-Core-Services.md](Part-4-AWS-Core-Services.md) | Q76–Q100: IAM, VPC, EC2, S3, ELB, ASG, RDS, Route 53 | High |
| 5 | [Part-5-AWS-Scenarios-Migration-DR.md](Part-5-AWS-Scenarios-Migration-DR.md) | Q101–Q125: troubleshooting scenarios, migration, DR, cost | High |
| 6 | [Part-6-Terraform-IaC.md](Part-6-Terraform-IaC.md) | Q126–Q150: Terraform, CloudFormation, StackSets | Medium |
| 7 | [Part-7-CICD-Jenkins-Git-Docker.md](Part-7-CICD-Jenkins-Git-Docker.md) | Q151–Q175: pipelines, shared libraries, Git, Docker | Medium |
| 8 | [Part-8-Linux-Networking-SRE-Behavioral.md](Part-8-Linux-Networking-SRE-Behavioral.md) | Q176–Q200: Linux, networking, SRE, behavioral/HR | High |

## Short on time? The 12 most-asked questions
1. Q193: Tell me about yourself (template)
2. Q1 / Q2: Kubernetes architecture; what happens on `kubectl apply`
3. Q26 / Q27: how you debug a failing pod; CrashLoopBackOff
4. Q29: pod stuck in Pending
5. Q13 / Q15: probes; zero-downtime deployments
6. Q11: requests, limits and QoS classes
7. Q7: Kubernetes Services
8. Q80: production VPC design
9. Q101 / Q103: private EC2 can't reach the internet; ALB 502/503/504
10. Q128 / Q139: Terraform state; Terraform CI workflow
11. Q151: walk me through your CI/CD pipeline
12. Q188: SLI/SLO/SLA and error budgets

## Rules for the interview
- **Say the command.** "I'd run `kubectl describe pod` and check the Events…"
- **Structure:** short answer first, then ask "Should I go deeper?"
- **If you don't know:** "I haven't done that in production, but here's how I'd approach it…"
- **Bring up production concerns without being asked:** multi-AZ, PDBs, probes, RBAC, monitoring, rollback.
- **Helm note:** `--atomic` is the Helm 3 flag; Helm 4 renamed it `--rollback-on-failure`.
- Helm templates (`{{ }}`) and CloudFormation short tags (`!Ref`, `!GetAtt`) in snippets are correct for those tools even though they aren't plain YAML.
