# 06 - CI/CD (Jenkins, GitHub Actions, GitLab CI) and DevSecOps

This module teaches you how code moves from a developer laptop to production in a safe, fast and repeatable way. You will learn the ideas behind CI/CD, the three most common tools (Jenkins, GitHub Actions and GitLab CI), how to add security checks to a pipeline (DevSecOps), how to release safely, and how to roll back when things go wrong.

The module is written for two kinds of readers:

- **Beginners** who have never built a pipeline before.
- **Interview candidates** who already know the basics and want a fast, structured revision.

---

## What you will learn

- What DevOps is and how DORA metrics measure delivery performance
- Continuous Integration vs Continuous Delivery vs Continuous Deployment
- Typical pipeline stages and the "build once, promote everywhere" rule
- Artifact versioning, immutable tags and artifact repositories (Nexus, Artifactory, Harbor, ECR, GHCR)
- Environments, approvals and promotion between dev, test, staging and production
- Jenkins: controller and agents, declarative vs scripted pipelines, Jenkinsfile structure, shared libraries, credentials, Kubernetes agents, hardening
- GitHub Actions: workflows, jobs, steps, runners, secrets, OIDC to cloud, reusable workflows, matrix builds, caching
- GitLab CI basics: `.gitlab-ci.yml`, stages, jobs, runners, rules, environments
- Testing strategy and quality gates (unit, integration, end-to-end, SonarQube)
- DevSecOps: SAST, SCA, DAST, secret scanning, image scanning, SBOM, signing with cosign, policy gates
- Deployment strategies: rolling, blue-green, canary, feature flags
- Rollback for applications and databases (Flyway, Liquibase, expand-contract)
- GitOps and Argo CD basics
- Making pipelines faster and troubleshooting failing pipelines

---

## Prerequisites

You should be comfortable with:

- Basic Linux commands and shell scripting (see `../01-Linux/` and `../04-Scripting-Bash-Python/`)
- Git basics: commit, branch, merge, pull request (see `../03-Git/`)
- Docker basics: Dockerfile, build, run, push (see `../05-Docker/`)

Tools you need for the labs (all free):

- A free GitHub account and a public repository
- Git, Docker Desktop or Docker Engine
- `kind` and `kubectl` (only for the Kubernetes and Argo CD labs)
- A text editor (VS Code or any other)

---

## Time estimate

| Activity | Beginner path | Revision path |
|---|---|---|
| Read `01-Concepts.md` | 5 - 6 hours | 1.5 hours (skim, focus on "Why it matters") |
| Labs in `02-Labs-and-Practice.md` | 8 - 12 hours | 2 - 3 hours (Labs 1, 3, 4, 6, 10) |
| Practice tasks and challenges | 4 - 6 hours | 1 - 2 hours (challenges only) |
| `03-Cheat-Sheet.md` | 30 minutes | 30 minutes |
| `04-Interview-QA.md` | 3 hours | 2 hours (say answers out loud) |
| **Total** | **about 20 - 28 hours** | **about 7 - 9 hours** |

---

## Two learning paths

### Path A - Beginner (learn from scratch)

1. Read `01-Concepts.md` from top to bottom. Do not skip the examples; type them out.
2. Do every lab in `02-Labs-and-Practice.md` in order. Each lab builds on the previous one.
3. Do the "Break it and fix it" part of every lab. This is where real learning happens.
4. Do at least 10 practice tasks and 2 challenges.
5. Read `03-Cheat-Sheet.md` and `04-Interview-QA.md` at the end.

### Path B - Revision (interview in a few days)

1. Read `03-Cheat-Sheet.md` first to see what you have forgotten.
2. Read only the concept sections you are weak on in `01-Concepts.md`.
3. Practice `04-Interview-QA.md` out loud. Time yourself: each answer should take 30 - 60 seconds.
4. Focus extra time on the scenario questions (pipeline is slow, deploy broke production, secret leaked, flaky tests, rollback with a database change).
5. If you have time, do Labs 1, 3, 4, 6 and 10 to have a real story to tell.

---

## Files in this module

| File | What it contains |
|---|---|
| [01-Concepts.md](01-Concepts.md) | Every concept explained one at a time, from basic to advanced, with examples |
| [02-Labs-and-Practice.md](02-Labs-and-Practice.md) | 12 hands-on labs, 15+ practice tasks and 5 challenges with solutions |
| [03-Cheat-Sheet.md](03-Cheat-Sheet.md) | One-page revision: checklists, skeletons, comparison tables |
| [04-Interview-QA.md](04-Interview-QA.md) | 46 interview questions with spoken answers, from easy to hard, including scenarios |

---

## Tips for success

- Use a **public** repository for the GitHub Actions labs. GitHub-hosted runners are free for public repositories.
- Never put real passwords or tokens in a repository, even in a test repository. Use secrets.
- Keep a short notes file of the errors you hit in the labs. These become great interview stories.
- When you answer interview questions, always connect the tool to the reason: speed, safety, or repeatability.

---

## Navigation

- Previous: [../05-Docker/](../05-Docker/)
- Next topic: [../07-Kubernetes/](../07-Kubernetes/)
