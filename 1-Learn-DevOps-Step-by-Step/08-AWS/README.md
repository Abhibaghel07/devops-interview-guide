# 08 - AWS for DevOps (Cloud Fundamentals)

This module teaches the Amazon Web Services (AWS) knowledge that a DevOps engineer uses every day: identity and access, networking, compute, storage, databases, monitoring, security, containers, serverless, infrastructure as code, high availability, disaster recovery and cost control.

You can use it in two ways:

- **Learn from scratch** - read the concepts in order, then do the labs.
- **Revise for interviews** - read the cheat sheet, then practise the interview answers out loud.

---

## WARNING - Read this before you touch AWS

> **Set a billing alarm FIRST and delete resources after EVERY lab.**
>
> - AWS charges by the second, hour or GB. A forgotten NAT Gateway, load balancer, RDS database or EKS cluster can cost real money every day, even if you never use it.
> - The Free Tier does NOT cover everything. NAT Gateways, Elastic IPs that are not attached, EKS control planes and many other items are charged from the first hour. Public IPv4 addresses are also charged per hour.
> - Before Lab 1, create an **AWS Budget** with an email alert at a small amount (for example 5 USD) and enable **Free Tier usage alerts** in Billing preferences.
> - Every lab has a **Cleanup** section. Do it the same day. Then check the **Billing and Cost Management** console and **Tag Editor / Resource Explorer** to confirm nothing is left.
> - Never commit access keys to Git. Never use the root user for daily work.

---

## Prerequisites

| You should know | Where to learn it |
|-----------------|-------------------|
| Basic Linux commands (ssh, curl, systemctl, file permissions) | `../01-Linux/` |
| IP addresses, CIDR, DNS, HTTP, ports, TCP vs UDP | `../02-Networking/` |
| Basic shell or Python scripting | `../04-Scripting-Bash-Python/` |
| Docker images and containers (for ECR/ECS/EKS) | `../05-Docker/` |
| Kubernetes basics (for the EKS section) | `../07-Kubernetes/` |

You also need:

- An AWS account (a new account gets Free Tier offers; the exact offer changes over time, so read the current Free Tier page).
- A credit or debit card for sign-up.
- The AWS CLI v2 installed (`aws --version`) - or use **AWS CloudShell** in the console, which already has the CLI and needs no local setup.

---

## Time estimate

| Part | Beginner | Revision |
|------|----------|----------|
| 01-Concepts.md | 8 - 10 hours | 2 hours (skim) |
| 02-Labs-and-Practice.md | 12 - 16 hours | 3 hours (pick 3-4 labs) |
| 03-Cheat-Sheet.md | 1 hour | 30 minutes |
| 04-Interview-QA.md | 4 - 5 hours | 2 hours (say answers aloud) |
| **Total** | **about 25 - 32 hours** | **about 7 - 8 hours** |

---

## Files in this module

| # | File | What it contains |
|---|------|------------------|
| 1 | [01-Concepts.md](01-Concepts.md) | Every concept one at a time: simple words, how it works, example, why it matters |
| 2 | [02-Labs-and-Practice.md](02-Labs-and-Practice.md) | 12 hands-on labs with cleanup and "break it and fix it", 18 practice tasks, 5 challenges with solutions |
| 3 | [03-Cheat-Sheet.md](03-Cheat-Sheet.md) | One-page revision tables and quick math |
| 4 | [04-Interview-QA.md](04-Interview-QA.md) | 50 interview questions from easy to hard, including scenario and design questions |

---

## Beginner path (learn from scratch)

1. Read the warning above. Create the billing alarm (Lab 1) before anything else.
2. Read `01-Concepts.md` sections 1 to 4 (cloud basics, IAM).
3. Do Labs 1 and 2 (billing, IAM user with MFA, IAM role for EC2).
4. Read the VPC and EC2 sections. Do Labs 3 and 4.
5. Read storage, load balancing and Auto Scaling. Do Labs 5 and 6.
6. Read monitoring, databases, serverless and messaging. Do Labs 7 to 12.
7. Do the practice tasks, then the challenges.
8. Finish with the cheat sheet and the interview questions.

## Revision path (interview in a few days)

1. Read `03-Cheat-Sheet.md` twice.
2. Read `04-Interview-QA.md`. Cover the answer, say your own answer out loud, then compare.
3. Re-read only the concepts you got wrong in `01-Concepts.md`.
4. Practise the troubleshooting scenarios (private EC2 with no internet, ALB 502/503/504, S3 AccessDenied, SSH failure, high bill) until you can explain them step by step.
5. If you have time, do Lab 3 (custom VPC) and Lab 5 (ALB + Auto Scaling) once - interviewers love these topics.

---

## How this module connects to other topics

- **Networking** knowledge is used directly in VPC design.
- **Docker and Kubernetes** run on AWS through ECR, ECS and EKS.
- **Terraform** (next topic) is how most teams create AWS resources in real jobs. Learn the console first, then automate.
- **Monitoring and SRE** builds on CloudWatch, alarms and HA/DR thinking.

---

Previous: [../07-Kubernetes/](../07-Kubernetes/)

Next topic: [../09-Terraform-Ansible/](../09-Terraform-Ansible/)
