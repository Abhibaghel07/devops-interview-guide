# 09 - Infrastructure as Code: Terraform and Ansible

This module teaches you how to describe servers, networks, and software setup as code, and how to answer interview questions about it. It covers **Terraform** (provisioning infrastructure) and **Ansible** (configuring servers), and how the two tools work together.

Previous: [../08-AWS/](../08-AWS/) | Next topic: [../10-Monitoring-SRE/](../10-Monitoring-SRE/)

---

## What you will learn

- What Infrastructure as Code (IaC) is and why teams use it
- Declarative vs imperative tools, provisioning vs configuration management
- Terraform: providers, resources, data sources, variables, locals, outputs
- Terraform workflow: `init`, `plan`, `apply`, `destroy`
- Terraform state: why it exists, remote backends, S3 with native locking (`use_lockfile`), state security
- Modules, `count` vs `for_each`, `lifecycle`, `depends_on`, dynamic blocks, functions
- Workspaces vs separate directories, `import` blocks, `moved` and `removed` blocks
- Drift detection, `-replace`, provider versions and the lock file
- CI/CD for Terraform: `fmt`, `validate`, `tflint`, `checkov`, plan on pull request, apply a saved plan, OIDC
- Secrets handling and `terraform test`
- Terraform vs CloudFormation vs Pulumi vs OpenTofu
- Terraform on bare metal and on-premises (vSphere, MAAS, DNS providers)
- Ansible: agentless architecture, inventory, ad-hoc commands, playbooks, modules, idempotency
- Ansible variables and precedence, facts, handlers, Jinja2 templates, roles and Galaxy
- Ansible Vault, `--check` and `--diff`, rolling updates with `serial`
- Using Terraform and Ansible together

---

## Prerequisites

| Area | What you need | Where to learn it |
|------|---------------|-------------------|
| Linux | Shell basics, SSH, packages, services | [../01-Linux/](../01-Linux/) |
| Networking | IP, ports, DNS, CIDR | [../02-Networking/](../02-Networking/) |
| Git | Clone, branch, commit, pull request | [../03-Git/](../03-Git/) |
| Docker | Run and stop containers | [../05-Docker/](../05-Docker/) |
| CI/CD | Pipeline stages, secrets in CI | [../06-CI-CD/](../06-CI-CD/) |
| AWS (optional) | IAM, S3, EC2, VPC basics | [../08-AWS/](../08-AWS/) |

**Software for the labs (all free):**

- Terraform 1.10 or newer (`terraform version`)
- Docker Engine or Docker Desktop
- Python 3.10+ and `pip install ansible-core` (2.16 or newer) or `pip install ansible`
- Optional: `tflint`, `checkov`, `kind`, an AWS free-tier account with the AWS CLI

---

## Time estimate

| Activity | Beginner | Revision |
|----------|----------|----------|
| Read 01-Concepts.md | 4-5 hours | 1 hour (skim headings and examples) |
| Do labs in 02-Labs-and-Practice.md | 8-10 hours | 2 hours (labs 3, 6, 7, 12) |
| Practice tasks and challenges | 4-6 hours | 1-2 hours |
| Cheat sheet | 30 minutes | 20 minutes |
| Interview Q&A | 3 hours | 1.5 hours (say answers out loud) |
| **Total** | **about 20-25 hours** | **about 6 hours** |

---

## Two learning paths

### Beginner path (learning from scratch)

1. Read [01-Concepts.md](01-Concepts.md) from top to bottom. Do not skip the "Example" blocks; type them yourself.
2. Do every lab in [02-Labs-and-Practice.md](02-Labs-and-Practice.md) in order. Always do the "Break it & fix it" part. Breaking things is how you learn.
3. Try the practice tasks. Only open the solutions after you try.
4. Read [03-Cheat-Sheet.md](03-Cheat-Sheet.md) and keep it open while you work.
5. Read [04-Interview-QA.md](04-Interview-QA.md). Practise saying the answers out loud.

### Revision path (interview in a few days)

1. Read [03-Cheat-Sheet.md](03-Cheat-Sheet.md) first.
2. Go through [04-Interview-QA.md](04-Interview-QA.md). Cover the answer, say your own answer, then compare.
3. For any weak question, jump to the matching heading in [01-Concepts.md](01-Concepts.md).
4. Redo labs on state, import/moved, drift, and Ansible rolling updates.
5. Do the 5 challenges at the end of the labs file without looking at the solutions.

---

## Files in this module

| File | What it contains |
|------|------------------|
| [01-Concepts.md](01-Concepts.md) | Every concept explained one at a time with simple words, how it works, an example, and why it matters |
| [02-Labs-and-Practice.md](02-Labs-and-Practice.md) | 12 hands-on labs (mostly free and local), 17 practice tasks, 5 challenges with solutions |
| [03-Cheat-Sheet.md](03-Cheat-Sheet.md) | One-page revision: commands, meta-arguments, key modules, comparison table, top 10 reminders |
| [04-Interview-QA.md](04-Interview-QA.md) | 50 interview questions from easy to hard, including real-world scenarios |

---

## Version notes

- Examples target **Terraform 1.10+** and **ansible-core 2.16+**.
- Terraform 1.10 added S3 native state locking with `use_lockfile = true`. DynamoDB locking is now deprecated for the S3 backend.
- `import` blocks need Terraform 1.5+, `removed` blocks need 1.7+, `terraform test` needs 1.6+ (mocking needs 1.7+).
- OpenTofu is an open-source fork of Terraform. Most of what you learn here also works in OpenTofu.

---

## Safety rules for cloud labs

- Always run `terraform destroy` at the end of a cloud lab.
- Set a billing alarm in your cloud account before you start.
- Never commit `*.tfstate`, `*.tfvars` with secrets, or Vault passwords to Git. A sample `.gitignore` is in Lab 1.

Previous: [../08-AWS/](../08-AWS/) | Next topic: [../10-Monitoring-SRE/](../10-Monitoring-SRE/)
