# Networking for DevOps

Almost every DevOps problem is, at some point, a networking problem. A deployment fails because a port is closed. A service is "down" because DNS points to an old IP. A Kubernetes pod cannot reach a database because of a security group rule. This module teaches you the networking you need to build, run, and debug real systems, and to answer networking questions in interviews with confidence.

---

## What you will learn

By the end of this module you will be able to:

- Explain the OSI and TCP/IP models and use them to locate a problem ("is this a Layer 3 or Layer 7 issue?").
- Read and calculate IPv4 subnets and CIDR blocks by hand (for example, how many hosts are in a `/26`).
- Explain public vs private IPs, NAT, routing, the default gateway, ARP and MAC addresses.
- Compare TCP and UDP, describe the TCP 3-way handshake, and know common ports.
- Explain how DNS works end to end: record types, resolution flow, TTL and caching.
- Explain HTTP and HTTPS: methods, status codes, headers, keep-alive, HTTP/2 and HTTP/3 basics.
- Describe the TLS 1.3 handshake and how certificates and certificate chains work.
- Compare Layer 4 and Layer 7 load balancing, and explain reverse proxies (NGINX, HAProxy), forward proxies, CDNs and VPNs.
- Write basic firewall rules with `iptables` and understand stateful filtering.
- Walk through "what happens when you type a URL in the browser" in detail.
- Use troubleshooting tools: `ping`, `traceroute`, `mtr`, `dig`, `nslookup`, `curl -v`, `ss`, `netstat`, `nc`, `tcpdump`, `ip route`.
- Map all of this to the cloud (VPC, subnets, route tables, security groups, NACLs) and to Kubernetes (Services, kube-proxy, CoreDNS, Ingress, NetworkPolicy).

---

## Prerequisites

- Basic Linux command line: moving around directories, editing files, running commands with `sudo`. See [../01-Linux/](../01-Linux/).
- A Linux environment: a Linux machine, a virtual machine, or WSL2 on Windows.
- Docker installed (Docker Engine on Linux or Docker Desktop). Several labs use containers to build small networks safely on your own machine.
- No prior networking knowledge is required.

---

## Time estimate

| Path | Time |
|------|------|
| Beginner path (read everything, do all labs) | 12 to 16 hours, spread over 1 to 2 weeks |
| Quick revision path (before an interview) | 2 to 3 hours |
| Cheat sheet only (the night before) | 20 to 30 minutes |

---

## How to use this module

### Beginner path

1. Read [01-Concepts.md](01-Concepts.md) from top to bottom. Concepts are ordered from basic to advanced, so do not skip ahead.
2. After each group of concepts, do the matching lab in [02-Labs-and-Practice.md](02-Labs-and-Practice.md). Type the commands yourself; do not copy and paste everything.
3. Do the practice tasks, especially the CIDR calculations, until you can do them without a calculator.
4. Try the mini challenges before you open the solutions.
5. Read [04-Interview-QA.md](04-Interview-QA.md) and practise saying the answers aloud.
6. Keep [03-Cheat-Sheet.md](03-Cheat-Sheet.md) for later revision.

### Quick revision path

1. Read [03-Cheat-Sheet.md](03-Cheat-Sheet.md) first.
2. Go through [04-Interview-QA.md](04-Interview-QA.md). Cover the answer, say your own answer aloud, then compare.
3. For any question you could not answer well, jump to the related section in [01-Concepts.md](01-Concepts.md).
4. Do at least the CIDR practice tasks and one troubleshooting lab (Lab 4 and Lab 10 are good choices).

---

## Files in this module

| File | What it contains |
|------|------------------|
| [01-Concepts.md](01-Concepts.md) | Every concept explained one at a time, with simple words, how it works, examples, and DevOps connections. |
| [02-Labs-and-Practice.md](02-Labs-and-Practice.md) | Hands-on labs using Linux, WSL and Docker, plus practice tasks and mini challenges with solutions. |
| [03-Cheat-Sheet.md](03-Cheat-Sheet.md) | One-page revision: CIDR table, ports, status codes, DNS records, commands, troubleshooting flow. |
| [04-Interview-QA.md](04-Interview-QA.md) | Interview questions from easy to hard, including troubleshooting scenarios, with answers you can say aloud. |

---

## Navigation

- Previous: [../01-Linux/](../01-Linux/)
- Next topic: [../03-Git/](../03-Git/)

---

## Tips for learning networking

- Draw diagrams. Boxes for hosts, lines for links, arrows for packets. Networking becomes much easier when you can see it.
- Always ask "which layer is this?" A wrong DNS record (Layer 7 application data), a closed port (Layer 4), and a missing route (Layer 3) look similar to the user ("it does not work") but are fixed in very different places.
- Learn the tools by using them on healthy systems first. If you know what normal `dig` or `curl -v` output looks like, you will spot the problem quickly when something is broken.
- In interviews, structure your troubleshooting answers: start at the bottom (can I reach the host?) or the top (what does the error say?), and move one layer at a time.
