# 03 - Cheat Sheet: Monitoring, Observability and SRE

One-page revision. Read it the day before the interview.

---

## Core definitions

| Term | One-line meaning |
|------|------------------|
| Monitoring | Watching known metrics and alerting on known failure modes ("is it broken?") |
| Observability | Ability to understand internal state from outputs; ask new questions ("why is it broken?") |
| Metrics / Logs / Traces | Numbers over time / timestamped events / path of one request across services |
| SLI | A measurement of user experience: good events / valid events |
| SLO | Target for an SLI over a window: "99.9% of requests succeed over 28 days" |
| SLA | Contract with customers with penalties; looser than the SLO |
| Error budget | 1 - SLO; the allowed amount of failure |
| Burn rate | Error ratio / (1 - SLO); 1 = budget lasts exactly the window |
| Toil | Manual, repetitive, automatable, no lasting value, grows with scale |
| RTO / RPO | Max acceptable downtime / max acceptable data loss (in time) |

---

## Availability math

Allowed downtime = (1 - SLO) x window.

| Availability | Per year | Per 30 days | Per week | Per day |
|--------------|----------|-------------|----------|---------|
| 99% | 3.65 days | 7.2 h | 1.68 h | 14.4 min |
| 99.5% | 1.83 days | 3.6 h | 50.4 min | 7.2 min |
| 99.9% | 8.76 h | 43.2 min | 10.1 min | 1.44 min |
| 99.95% | 4.38 h | 21.6 min | 5.04 min | 43.2 s |
| 99.99% | 52.6 min | 4.32 min | 1.01 min | 8.64 s |
| 99.999% | 5.26 min | 25.9 s | 6.05 s | 0.86 s |

- **Series:** A x B x C (three 99.9% services = 99.7%).
- **Parallel (independent):** 1 - (1 - A) x (1 - B) (two 99% replicas = 99.99%).
- **Availability (time-based):** MTBF / (MTBF + MTTR).
- **Error budget (requests):** total requests x (1 - SLO). 10M requests at 99.9% = 10,000 allowed failures.

---

## Burn-rate alert table (30-day SLO)

| Severity | Long window | Short window | Burn rate | Budget used at fire | Budget gone in |
|----------|-------------|--------------|-----------|---------------------|----------------|
| Page | 1h | 5m | 14.4 | 2% | about 2 days |
| Page | 6h | 30m | 6 | 5% | 5 days |
| Ticket | 3d | 6h | 1 | 10% | 30 days |

Rule: fire only when **both** windows are above `burn_rate x (1 - SLO)`.

---

## What to measure

| Method | For | Signals |
|--------|-----|---------|
| Four golden signals | User-facing services | **Latency**, **Traffic**, **Errors**, **Saturation** |
| RED | Request-driven services | **Rate**, **Errors**, **Duration** |
| USE | Resources (CPU, disk, network, memory) | **Utilization**, **Saturation**, **Errors** |

| Metric type | Behaviour | Use with |
|-------------|-----------|----------|
| Counter | Only goes up (resets on restart) | `rate()`, `increase()` |
| Gauge | Up and down | Direct value, `avg_over_time()`, `deriv()` |
| Histogram | Buckets + sum + count; aggregatable | `histogram_quantile()` |
| Summary | Client-side quantiles; not aggregatable | Single-instance only |

---

## Prometheus quick facts

- Pull model: scrapes `GET /metrics` every `scrape_interval`; `up` = 1/0 per target.
- Components: server (SD, scrape, TSDB, rules, UI :9090), exporters, Pushgateway (batch jobs), Alertmanager (:9093), Grafana (:3000).
- Ports: node_exporter 9100, blackbox 9115, Pushgateway 9091.
- Reload config: `curl -X POST localhost:9090/-/reload` (needs `--web.enable-lifecycle`) or send `SIGHUP`.
- Validate: `promtool check config`, `promtool check rules`, `promtool test rules`, `amtool check-config`.
- Kubernetes: Prometheus Operator CRDs `ServiceMonitor`, `PodMonitor`, `PrometheusRule`, `Alertmanager`.
- Scale/long-term: Thanos, Mimir, Cortex, VictoriaMetrics; `remote_write`; federation for aggregates.
- Cardinality: never label with user IDs, emails, request IDs, raw URLs.

---

## PromQL snippets

```promql
# Targets down
up == 0

# Request rate per service
sum by (service) (rate(http_requests_total[5m]))

# Error ratio
sum(rate(http_requests_total{code=~"5.."}[5m])) / sum(rate(http_requests_total[5m]))

# p95 latency (keep le!)
histogram_quantile(0.95, sum by (le) (rate(http_request_duration_seconds_bucket[5m])))

# Share of requests under 300 ms (latency SLI)
sum(rate(http_request_duration_seconds_bucket{le="0.3"}[5m])) / sum(rate(http_request_duration_seconds_count[5m]))

# CPU busy % per node
100 * (1 - avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])))

# Memory available %
100 * node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes

# Disk full in 4h
predict_linear(node_filesystem_avail_bytes{fstype!~"tmpfs|overlay"}[6h], 4 * 3600) < 0

# Top 5 pods by memory
topk(5, sum by (pod) (container_memory_working_set_bytes{container!=""}))

# Crash-looping containers
increase(kube_pod_container_status_restarts_total[1h]) > 3

# Metric is missing
absent(up{job="api"})

# Week-over-week traffic
sum(rate(http_requests_total[5m])) / sum(rate(http_requests_total[5m] offset 1w))

# Highest-cardinality metrics
topk(10, count by (__name__) ({__name__=~".+"}))

# Burn rate (SLO 99.9%)
(sum(rate(http_requests_total{code=~"5.."}[1h])) / sum(rate(http_requests_total[1h]))) / 0.001
```

Remember: **rate then sum**; range window at least **4x scrape interval**; `rate` for alerts, `irate` for zoomed graphs.

---

## Alertmanager in 30 seconds

```yaml
route:
  receiver: default
  group_by: ["alertname", "cluster"]
  group_wait: 30s        # wait to batch the first notification
  group_interval: 5m     # wait before sending updates for a group
  repeat_interval: 4h    # resend if still firing
  routes:
    - matchers: ['severity="page"']
      receiver: pager
inhibit_rules:
  - source_matchers: ['severity="critical"']
    target_matchers: ['severity="warning"']
    equal: ["alertname", "cluster"]
receivers:
  - name: default
  - name: pager
```

| Feature | Purpose |
|---------|---------|
| Deduplication | One alert from HA Prometheus pair |
| Grouping | Many alerts -> one notification |
| Routing | Right team, right channel |
| Inhibition | Mute symptoms when the cause alert fires |
| Silences | Temporary mute (maintenance), with expiry and comment |

**Good alert:** symptom-based, urgent, actionable, has owner + runbook + `for:`, tested.

---

## Logs and traces

| | ELK/EFK | Loki |
|-|---------|------|
| Index | Full text | Labels only |
| Cost | High | Low (object storage) |
| Query | KQL / Lucene | LogQL |

- Structured JSON logs to stdout; include `trace_id`; never log secrets.
- Agents: Fluent Bit (light, DaemonSet), Fluentd, Vector, Grafana Alloy, OTel Collector.
- Retention: hot -> warm -> cold; debug days, app weeks, audit a year+.
- Tracing: trace = tree of spans; context in W3C `traceparent` header; head sampling vs tail sampling.
- OpenTelemetry: SDK + auto-instrumentation + OTLP (4317 gRPC / 4318 HTTP) + Collector (receivers -> processors -> exporters).
- Backends: Jaeger (UI 16686), Tempo (object storage, TraceQL), exemplars link metrics -> traces.

---

## Incident response flow

```text
 DETECT ---> TRIAGE ---> MOBILIZE ---> MITIGATE ---> RESOLVE ---> POSTMORTEM ---> FOLLOW UP
 alert/     severity    IC, ops lead,  rollback,     root cause   blameless,      track action
 report     SEV1-4      comms, scribe  failover,     fix, verify  5 Whys,         items to done
                        channel+bridge flag off,                  timeline
                                       scale, block
```

- **Mitigate first**, find the root cause later.
- **IC coordinates, does not debug.**
- Updates on a fixed schedule (SEV1: every 15-30 min): impact, current action, next update time.
- Ask first: "What changed?" (deploys, config, traffic, dependencies).

| Metric | From -> To |
|--------|-----------|
| MTTD | Impact start -> detected |
| MTTA | Alert -> acknowledged |
| MTTR | Impact start -> restored |
| MTBF | Failure -> next failure |

---

## Postmortem template

```markdown
# Postmortem: <title>
Date | Severity | Status (Draft/Final) | Authors

## Summary          - what happened, impact, how it was fixed (3 sentences)
## Impact           - users affected, duration, error budget used, business impact
## Timeline (UTC)   - start, detection, ack, key decisions, mitigation, resolution
## Root cause and contributing factors
## Detection        - how found? how to find sooner?
## What went well / what went badly / where we got lucky
## Action items     | Action | Type (prevent/detect/mitigate) | Owner | Due | Ticket |
## Lessons learned
```

Blameless: ask "what allowed this to happen?", not "who did it?". Action items must be specific, owned and dated.

---

## Reliability patterns

| Pattern | Solves | Key detail |
|---------|--------|-----------|
| Timeout | Hanging calls, thread exhaustion | Every network call; propagate deadlines |
| Retry + exponential backoff + jitter | Transient errors | Idempotent only; max attempts; retry budget; one layer |
| Circuit breaker | Cascading failure | Closed -> Open -> Half-open |
| Rate limiting | Overload, abuse | Token bucket; HTTP 429 + `Retry-After` |
| Load shedding | Total overload | Drop low-priority work first |
| Bulkhead | One dependency using all resources | Separate pools |
| Graceful degradation | Partial failure -> full outage | Cache, defaults, feature flags |
| Redundancy + health checks | Single point of failure | Multi-AZ, PDBs, failover |

| DR strategy | RTO | RPO | Cost |
|-------------|-----|-----|------|
| Backup and restore | Hours-days | Hours | Low |
| Pilot light | Tens of min-hours | Minutes | Medium-low |
| Warm standby | Minutes | Seconds-minutes | Medium-high |
| Active-active | ~0 | ~0 | High |

Testing reliability: load test (k6, JMeter, Gatling, Locust) -> capacity plan (peak / per-unit capacity + headroom + N+1) -> chaos engineering (steady state, hypothesis, small blast radius, Chaos Mesh / LitmusChaos / AWS FIS).

---

## 10 things to remember before an interview

1. Monitoring tells you **that** something is wrong; observability helps you find **why**. You need both.
2. Know the formulas: error budget = 1 - SLO; burn rate = error ratio / (1 - SLO); 99.9% = 43.2 min per 30 days.
3. SLI -> SLO -> SLA. The SLA is looser than the SLO. Never target 100 percent.
4. Page on **symptoms** (SLO burn, error rate, latency), not causes (CPU). Every page needs a runbook.
5. Prometheus pulls; `up` is free health; Pushgateway only for batch jobs; use `rate()` on counters, **rate then sum**.
6. Histograms over summaries; percentiles over averages; never average percentiles.
7. Cardinality kills Prometheus and Loki - no user IDs or request IDs in labels.
8. In an incident: **mitigate first**, clear roles (IC does not debug), regular communication, "what changed?".
9. Postmortems are **blameless**, with specific owned action items; use 5 Whys but expect multiple causes.
10. Reliability patterns work together: timeouts + retries with backoff and jitter + circuit breakers + rate limits + graceful degradation.
