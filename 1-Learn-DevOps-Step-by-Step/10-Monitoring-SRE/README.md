# Module 10: Monitoring, Observability and SRE



This module teaches you how to **see** what your systems are doing, how to **get alerted** when something is wrong, and how to **run reliable services** using Site Reliability Engineering (SRE) ideas. It is the last topic module in the learning path.



You will learn the theory (metrics, logs, traces, SLOs, error budgets, incidents) and practise it with free, local tools (Docker Compose, kind, Prometheus, Grafana, Loki, OpenTelemetry, k6).



---



## What you will learn



- Monitoring vs observability, and the three pillars: metrics, logs, traces

- The four golden signals, the RED method and the USE method

- Prometheus: architecture, pull model, exporters, service discovery, PromQL, recording rules, cardinality

- Alertmanager: routing, grouping, inhibition, silences

- Grafana dashboards and variables

- Logging: structured logs, Fluent Bit, ELK and Loki, retention

- OpenTelemetry and distributed tracing (Jaeger, Tempo)

- Synthetic monitoring and alerting best practices (and how to avoid alert fatigue)

- SRE basics: SLI, SLO, SLA, availability math, error budgets, burn-rate alerts, toil

- MTTD, MTTA, MTTR, MTBF, on-call and incident management

- Blameless postmortems, 5 Whys, runbooks

- Capacity planning, load testing, chaos engineering

- High availability and disaster recovery (RTO, RPO)

- Reliability patterns: retries with backoff, timeouts, circuit breakers, rate limiting, graceful degradation



---



## Prerequisites



| You should know | Why |

|-----------------|-----|

| Linux command line basics | You will run commands and read logs |

| Docker and Docker Compose | Most labs run in containers |

| Kubernetes basics (pods, services, Helm) | One lab uses kind and Helm |

| Basic HTTP (status codes, latency) | Golden signals and SLOs are built on these |

| Basic YAML | Prometheus, Alertmanager and Fluent Bit use YAML |



Tools for the labs (all free): Docker Desktop or Docker Engine, `kind`, `kubectl`, `helm`, `curl`, and optionally `k6` (it can also run inside Docker).



---



## Time estimate



| Part | Beginner | Revision |

|------|----------|----------|

| 01-Concepts | 5-6 hours | 1.5 hours |

| 02-Labs-and-Practice | 8-10 hours | 2 hours (pick 3-4 labs) |

| 03-Cheat-Sheet | 30 minutes | 20 minutes |

| 04-Interview-QA | 3 hours | 1.5 hours |

| **Total** | **about 17-20 hours** | **about 5 hours** |



---



## Two ways to use this module



### Beginner path (learning from scratch)



1. Read [01-Concepts.md](01-Concepts.md) from top to bottom. Do not skip; concepts build on each other.

2. Do labs 1 to 6 in [02-Labs-and-Practice.md](02-Labs-and-Practice.md) (Prometheus, PromQL, Grafana, alerts, app metrics).

3. Read the SRE half of the concepts again, then do labs 7 to 12.

4. Try the practice tasks and at least two challenges.

5. Read [04-Interview-QA.md](04-Interview-QA.md) and say the answers out loud.

6. Keep [03-Cheat-Sheet.md](03-Cheat-Sheet.md) for quick review.



### Revision path (interview next week)



1. Read [03-Cheat-Sheet.md](03-Cheat-Sheet.md) first.

2. Go through [04-Interview-QA.md](04-Interview-QA.md). Cover the answer, say yours, then compare.

3. For any weak area, jump to the matching section in [01-Concepts.md](01-Concepts.md).

4. Do Lab 1 (Prometheus + Grafana) and Lab 9 (SLO and error budget) so you can talk from real experience.

5. Practise the scenario questions (latency spike, alert storm, region outage) with a timer: 2 minutes each.



---



## Files in this module



| File | What it contains |

|------|------------------|

| [01-Concepts.md](01-Concepts.md) | Every concept explained simply, with examples, from basic to advanced |

| [02-Labs-and-Practice.md](02-Labs-and-Practice.md) | 12 hands-on labs, practice tasks and challenges with solutions |

| [03-Cheat-Sheet.md](03-Cheat-Sheet.md) | One-page revision: tables, PromQL, incident flow, templates |

| [04-Interview-QA.md](04-Interview-QA.md) | 50 interview questions with spoken answers, from easy to hard |



---



## Navigation



- **Previous:** [../09-Terraform-Ansible/](../09-Terraform-Ansible/)

- **You finished the path - now revise with [Interview Questions by Role](../../2-Interview-Questions-by-Role/) and practise with [../../3-Mock-Interviews-and-Practice/](../../3-Mock-Interviews-and-Practice/).**

