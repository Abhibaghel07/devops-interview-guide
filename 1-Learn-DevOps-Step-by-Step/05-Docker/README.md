# Module 05: Docker and Containers

Containers are the basic building block of modern DevOps. Almost every CI/CD pipeline builds a container image, and almost every cloud platform (Kubernetes, ECS, Cloud Run, Azure Container Apps) runs containers. If you understand Docker well, Kubernetes becomes much easier.

This module teaches Docker from zero and also helps you revise quickly before an interview.

---

## What you will learn

- Why containers exist and what problem they solve
- Containers vs virtual machines
- How containers really work inside Linux: namespaces, cgroups, and overlay filesystems
- OCI standards and the Docker architecture (CLI, dockerd, containerd, runc)
- Images, containers, layers, and build cache
- Every important Dockerfile instruction, and the common "this vs that" pairs:
  - COPY vs ADD, CMD vs ENTRYPOINT, ENV vs ARG, exec form vs shell form
- PID 1, signals, and graceful shutdown
- Multi-stage builds and small, secure images (slim, distroless, non-root)
- Image scanning (Trivy), SBOM, and image signing
- Tags vs digests, and registries (Docker Hub, Amazon ECR, Harbor)
- Docker networking (bridge, host, none, overlay, user-defined networks and DNS)
- Storage (volumes, bind mounts, tmpfs)
- Resource limits, restart policies, logs, `docker exec`, `docker inspect`
- Docker Compose (v2) and BuildKit
- How to debug broken containers
- Alternatives (containerd/nerdctl, Podman) and how all of this leads to Kubernetes

---

## Prerequisites

- Basic Linux command line (see `../01-Linux/`): files, permissions, processes, `ps`, `kill`
- Basic networking (see `../02-Networking/`): IP, ports, DNS
- Basic Git (see `../03-Git/`)
- A machine with one of:
  - Docker Desktop (Windows / macOS / Linux), or
  - Docker Engine on Linux (Ubuntu, Debian, Fedora, etc.), or
  - A free online playground (search for "Play with Docker")
- Optional: Trivy installed for the security lab (or run it as a container, shown in the labs)

Check your setup:

```bash
docker version
docker compose version
docker run --rm hello-world
```

---

## Time estimate

| Path | Time |
|------|------|
| Beginner (read concepts + do all labs + practice tasks) | 12 to 16 hours, spread over 1 to 2 weeks |
| Revision (cheat sheet + interview Q&A + 3 labs) | 3 to 4 hours |
| Last-minute revision (cheat sheet + "10 things" list) | 30 minutes |

---

## Suggested paths

### Beginner path (learning from scratch)

1. Read `01-Concepts.md` from top to bottom. Do not skip the "How containers work" section.
2. After each group of concepts, do the matching lab in `02-Labs-and-Practice.md`:
   - Basics -> Lab 1, Lab 2
   - Dockerfile and images -> Lab 3, Lab 4, Lab 5
   - Storage and networking -> Lab 6, Lab 7
   - Compose -> Lab 8
   - Security -> Lab 9
   - Debugging and limits -> Lab 10, Lab 11, Lab 12
3. Do the practice tasks and at least 3 challenges.
4. Read `04-Interview-QA.md`. Try to answer each question out loud before reading the answer.
5. Keep `03-Cheat-Sheet.md` open as a reference.

### Revision path (interview in a few days)

1. Read `03-Cheat-Sheet.md` first.
2. Go through `04-Interview-QA.md`. Mark the questions you cannot answer well.
3. For each weak question, jump to the matching section in `01-Concepts.md`.
4. Redo these labs quickly: Lab 4 (multi-stage), Lab 7 (networks), Lab 11 (debugging).
5. Read "10 things to remember before an interview" at the end of the cheat sheet, on the day of the interview.

---

## Files in this module

| File | What it contains |
|------|------------------|
| [01-Concepts.md](01-Concepts.md) | Every concept explained one at a time, from basic to advanced |
| [02-Labs-and-Practice.md](02-Labs-and-Practice.md) | 12 hands-on labs, practice tasks, and challenges with solutions |
| [03-Cheat-Sheet.md](03-Cheat-Sheet.md) | One-page revision: commands, checklists, comparison tables |
| [04-Interview-QA.md](04-Interview-QA.md) | Interview questions with spoken-style answers, easy to hard, plus troubleshooting scenarios |

---

## How this module connects to others

- **Linux**: containers are just Linux processes with isolation. Your Linux knowledge (processes, signals, permissions, filesystems) applies directly.
- **Networking**: Docker networks use Linux bridges, virtual ethernet pairs, iptables/nftables, and an embedded DNS server.
- **CI/CD**: pipelines build, scan, tag, sign, and push images. You will see this in the next module.
- **Kubernetes**: Kubernetes runs OCI images through containerd. Pods, volumes, probes, resource limits, and Services are all built on ideas you learn here.
- **Cloud**: Amazon ECR, ECS, and EKS all depend on container images.

---

## Navigation

- Previous: [../04-Scripting-Bash-Python/](../04-Scripting-Bash-Python/)
- Next topic: [../06-CI-CD/](../06-CI-CD/)
