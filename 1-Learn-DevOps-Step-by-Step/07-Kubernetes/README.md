# 07 - Kubernetes

Kubernetes (often written "K8s") is the standard platform for running containers in production. It takes the containers you learned to build in the Docker module and runs them across many machines, keeps them healthy, scales them, and connects them to each other and to users.

This module teaches Kubernetes from zero and also works as a fast revision guide before interviews.

---

## What you will learn

- Why we need container orchestration at all
- The Kubernetes architecture: control plane and worker nodes (API server, etcd, scheduler, controller manager, kubelet, kube-proxy, container runtime, CNI/CSI/CRI)
- What happens when you run `kubectl apply`
- Workloads: Pods, ReplicaSets, Deployments, StatefulSets, DaemonSets, Jobs, CronJobs
- Networking: Services (ClusterIP, NodePort, LoadBalancer, Headless, ExternalName), Ingress, Gateway API, CoreDNS, NetworkPolicy
- Configuration: ConfigMaps, Secrets, labels, selectors, annotations, namespaces
- Resources: requests, limits, QoS classes, LimitRange, ResourceQuota
- Health: liveness, readiness and startup probes
- Releases: rolling updates, rollback, zero-downtime deployments
- Scaling: HPA, VPA, Cluster Autoscaler
- Scheduling: nodeSelector, affinity, taints and tolerations, topology spread, PodDisruptionBudget
- Storage: PersistentVolume, PersistentVolumeClaim, StorageClass
- Security: RBAC, ServiceAccounts, Pod Security Standards
- Ecosystem: Helm, CRDs and Operators
- Operations: managed Kubernetes (EKS, AKS, GKE) vs self-managed (kubeadm), upgrades, etcd backup
- Troubleshooting: CrashLoopBackOff, Pending, ImagePullBackOff, OOMKilled, Service unreachable, Node NotReady

---

## Prerequisites

You should be comfortable with:

- Linux command line basics (see `../01-Linux/`)
- Basic networking: IP, ports, DNS, HTTP (see `../02-Networking/`)
- Docker: images, containers, registries, Dockerfile (see `../05-Docker/`)
- YAML syntax (indentation, lists, maps)

Tools to install for the labs (all free):

- Docker Desktop or Docker Engine (or Podman)
- `kubectl` (Kubernetes CLI)
- `kind` (Kubernetes in Docker) or `minikube`
- `helm` (version 3)

---

## Time estimate

| Activity | Beginner path | Revision path |
|---|---|---|
| Read concepts (01) | 6 - 8 hours | 1.5 hours (skim headings and "In simple words") |
| Labs (02) | 8 - 12 hours | 2 hours (do labs 6, 7, 8, 11, 13) |
| Practice tasks and challenges | 4 - 6 hours | 1 hour (challenges only) |
| Cheat sheet (03) | 30 minutes | 20 minutes |
| Interview Q&A (04) | 3 - 4 hours | 1.5 hours (say answers out loud) |
| **Total** | **about 22 - 30 hours** | **about 6 hours** |

---

## Two ways to use this module

### Beginner path (learning from scratch)

1. Read [01-Concepts.md](01-Concepts.md) from top to bottom. Do not skip; each concept builds on the previous one.
2. After every 4 - 5 concepts, open [02-Labs-and-Practice.md](02-Labs-and-Practice.md) and do the matching lab.
3. Do the "Break it & fix it" part of every lab. Breaking things is how you learn to troubleshoot.
4. Do the practice tasks, then the challenges. Look at solutions only after you try.
5. Read [04-Interview-QA.md](04-Interview-QA.md) at the end and answer each question out loud before reading the answer.
6. Keep [03-Cheat-Sheet.md](03-Cheat-Sheet.md) open while working.

### Revision path (interview in a few days)

1. Read [03-Cheat-Sheet.md](03-Cheat-Sheet.md) first.
2. Go through [04-Interview-QA.md](04-Interview-QA.md). Cover the answer, say yours, then compare.
3. For any weak area, jump to that concept in [01-Concepts.md](01-Concepts.md).
4. Spend extra time on the troubleshooting scenarios. Interviewers love them.
5. Do the 5 challenges in [02-Labs-and-Practice.md](02-Labs-and-Practice.md) on a local cluster.

---

## Files in this module

| File | What it contains |
|---|---|
| [01-Concepts.md](01-Concepts.md) | Every concept explained one at a time, from basic to advanced, with YAML and kubectl examples |
| [02-Labs-and-Practice.md](02-Labs-and-Practice.md) | 15 hands-on labs on a free local cluster, practice tasks and challenges with solutions |
| [03-Cheat-Sheet.md](03-Cheat-Sheet.md) | One-page revision: commands, debugging flow, exit codes, tables, top 10 things to remember |
| [04-Interview-QA.md](04-Interview-QA.md) | 50+ interview questions with spoken answers, key points and follow-ups |

---

## Version note

Examples target Kubernetes 1.30 and newer. All `apiVersion` values used here are stable (GA) APIs:
`v1`, `apps/v1`, `batch/v1`, `networking.k8s.io/v1`, `autoscaling/v2`, `policy/v1`, `rbac.authorization.k8s.io/v1`, `storage.k8s.io/v1`, `gateway.networking.k8s.io/v1`.

---

## Navigation

- Previous: [../06-CI-CD/](../06-CI-CD/)
- Next topic: [../08-AWS/](../08-AWS/)
