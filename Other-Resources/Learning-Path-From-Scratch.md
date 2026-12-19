# Learning Path: From Scratch to Interview-Ready



This page gives you the **weekly plan**. The full lessons (concepts, labs, cheat sheets and interview Q&A for each step) are in **[Learn DevOps Step by Step](../1-Learn-DevOps-Step-by-Step/)**. Follow topics 01 → 10 in order.



This repo is mainly interview Q&A. If you're **new to DevOps**, learn the basics first with the path below (about 12–16 weeks at 1–2 hours a day), then use the Q&A folders to revise.



**Rule:** for every topic, *read → do the lab → explain it out loud*. Reading alone doesn't work.



---



## Stage 0: Prerequisites (weeks 1–4)



| Topic | Learn | Lab (do it yourself) | Free resource |

|---|---|---|---|

| **Linux** | Files, permissions, processes, systemd, package managers, logs | Install Ubuntu (VM or WSL). Create users, `chmod`, run a service with `systemctl`, read logs with `journalctl` | [Linux Journey](https://linuxjourney.com/) |

| **Networking** | IP, subnets/CIDR, DNS, TCP vs UDP, HTTP/HTTPS, ports, load balancers | Use `dig`, `curl -v`, `ss -tulnp`, `traceroute`; calculate subnets by hand | [Cloudflare Learning Center](https://www.cloudflare.com/learning/) |

| **Git** | Commit, branch, merge, rebase, pull requests | Create a GitHub repo, make branches, open a PR, resolve a merge conflict | [Pro Git book](https://git-scm.com/book/en/v2) |

| **Scripting** | Bash basics, then Python basics | Write a script that checks disk usage and alerts above 80%, using `set -euo pipefail` | [Bash Guide](https://mywiki.wooledge.org/BashGuide), [Python tutorial](https://docs.python.org/3/tutorial/) |



Then read: [Linux & networking Q&A](Fundamentals/AWS-Interview-Questions-Bonus-Linux.md)



## Stage 1: Containers (weeks 5–6)

- **Learn:** images vs containers, Dockerfile, layers, volumes, networks, Docker Compose.

- **Lab:** containerise a small web app (Python/Node), use a multi-stage build, run as non-root, then run app + database with Compose.

- **Resource:** [Docker docs: Get started](https://docs.docker.com/get-started/)

- **Revise:** [DevOps Part 2](../2-Interview-Questions-by-Role/DevOps-Engineer/Part-2-Containers-K8s-IaC-Ops-Q51-100.md) (Docker questions)



## Stage 2: CI/CD (weeks 7–8)

- **Learn:** CI vs CD, pipeline stages, artifacts, image tags, quality gates, deployment strategies.

- **Lab:** a GitHub Actions workflow that tests your app, builds the image, and pushes it to a registry. Then do the same in Jenkins (run Jenkins in Docker).

- **Resources:** [GitHub Actions docs](https://docs.github.com/actions), [Jenkins pipeline docs](https://www.jenkins.io/doc/book/pipeline/)

- **Revise:** [DevOps Part 1](../2-Interview-Questions-by-Role/DevOps-Engineer/Part-1-CICD-Git-DevSecOps-Q1-50.md)



## Stage 3: Cloud, AWS (weeks 9–10)

- **Learn:** IAM, VPC (subnets, route tables, IGW/NAT, security groups), EC2, S3, load balancers, Auto Scaling, RDS, CloudWatch.

- **Lab (free tier, delete resources after):** build a VPC with public and private subnets, run an EC2 web server behind an ALB, store files in S3, set a CloudWatch alarm. **Set a billing alert first.**

- **Resources:** [AWS Skill Builder (free courses)](https://skillbuilder.aws/), [AWS docs](https://docs.aws.amazon.com/)

- **Revise:** [AWS DevOps Part 1](../2-Interview-Questions-by-Role/AWS-DevOps-Engineer/Part-1-AWS-Core-Q1-50.md), [Cloud Engineer Part 1](../2-Interview-Questions-by-Role/Cloud-Engineer/Part-1-Cloud-Fundamentals-Services-Q1-50.md)



## Stage 4: Infrastructure as Code (week 11)

- **Learn:** Terraform providers, resources, variables, state, modules, plan/apply; Ansible basics.

- **Lab:** recreate your Stage 3 VPC + EC2 with Terraform, use remote state in S3, then `terraform destroy`.

- **Resource:** [Terraform tutorials](https://developer.hashicorp.com/terraform/tutorials)

- **Revise:** [Terraform & IaC questions](200-Core-Questions/Part-6-Terraform-IaC.md)



## Stage 5: Kubernetes (weeks 12–14)

- **Learn:** architecture, Pods, Deployments, Services, Ingress, ConfigMaps/Secrets, probes, requests/limits, HPA, Helm.

- **Lab (free, local):** install [kind](https://kind.sigs.k8s.io/) or [minikube](https://minikube.sigs.k8s.io/). Deploy nginx, expose it with a Service, **break the readiness probe on purpose and fix it**, set a low memory limit and watch the pod get **OOMKilled**, scale with HPA, and package the app as a Helm chart.

- **Resources:** [Kubernetes docs: Tutorials](https://kubernetes.io/docs/tutorials/), [Helm docs](https://helm.sh/docs/)

- **Revise:** [Kubernetes Deep Dive](Fundamentals/Kubernetes-Deep-Dive-Interview.md), then [Core Parts 1–3](200-Core-Questions/)



## Stage 6: Monitoring & SRE (weeks 15–16)

- **Learn:** metrics, logs, traces; Prometheus and Grafana; SLI/SLO/SLA, error budgets; incident response.

- **Lab:** install kube-prometheus-stack with Helm on your kind cluster, build a Grafana dashboard, and create an alert that fires when your app returns errors.

- **Resources:** [Prometheus docs](https://prometheus.io/docs/introduction/overview/), [Google SRE book (free)](https://sre.google/sre-book/table-of-contents/)

- **Revise:** [SRE 8 terms, simply explained](Fundamentals/SRE-8-Terms-Simple-Explained.md), [SRE Part 1](../2-Interview-Questions-by-Role/SRE/Part-1-SRE-Principles-Observability-Incidents-Q1-50.md)



---



## Capstone project (put it on your GitHub and resume)

Build one project that uses everything:

1. A small app in Git, with a **Dockerfile**

2. **CI pipeline** (GitHub Actions): test → build → scan → push image

3. **Terraform** to create the cloud infrastructure (or a local kind cluster)

4. Deploy to **Kubernetes with Helm** (or Argo CD for GitOps)

5. **Prometheus + Grafana** dashboard and one alert

6. A README with an architecture diagram and what you learned



Being able to explain this project end to end is worth more in an interview than memorising 100 answers.



## Optional certifications (in this order)

AWS Certified Cloud Practitioner → AWS Solutions Architect – Associate → Certified Kubernetes Administrator (CKA) → HashiCorp Terraform Associate

