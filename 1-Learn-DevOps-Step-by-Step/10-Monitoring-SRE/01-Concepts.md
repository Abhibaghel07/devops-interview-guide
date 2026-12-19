# 01 - Concepts: Monitoring, Observability and SRE

Read this file from top to bottom. Each concept has four parts:

- **In simple words** - a short explanation with an everyday analogy
- **How it works** - the main facts
- **Example** - a query, config or formula
- **Why it matters / how it connects** - where it fits in the bigger picture

Concepts go from basic to advanced.

---

## Part A - Foundations

### Monitoring

**In simple words:** Monitoring is watching known numbers about your system and getting told when they go bad. It is like the dashboard in a car: speed, fuel and engine temperature, with a warning light when something is wrong.

**How it works:**
- You decide in advance what to measure (CPU, error rate, disk space).
- A tool collects these values regularly and stores them.
- You set thresholds; when a value crosses a threshold, an alert fires.
- Monitoring answers questions you already know to ask: "Is the disk full?"

**Example:**
```promql
# Alert idea: disk space below 10 percent
node_filesystem_avail_bytes{mountpoint="/"} / node_filesystem_size_bytes{mountpoint="/"} < 0.10
```

**Why it matters / how it connects:** Monitoring is the base layer. Without it you learn about outages from angry users. Observability, SLOs and alerting are all built on top of it.

### Observability

**In simple words:** Observability is how well you can understand what is happening inside a system just by looking at what it outputs. If monitoring is the car's warning light, observability is the mechanic's diagnostic computer that lets you ask any new question about the engine.

**How it works:**
- The system emits rich data: metrics, logs, traces (and sometimes profiles and events).
- Data has context: request IDs, user IDs, version, region, pod name.
- You can ask new questions you did not plan for: "Why are only Android users in one region slow after version 2.3?"
- Observability is a property of the system; monitoring is an activity you do.

**Example:** A trace shows a slow checkout request spent 1.8 seconds in a database call, and the log line for that span (linked by `trace_id`) shows a missing index warning.

**Why it matters / how it connects:** Modern systems (microservices, Kubernetes, cloud) fail in new, unknown ways. Dashboards of known metrics are not enough; you need data you can slice and connect.

### Monitoring vs observability

**In simple words:** Monitoring tells you **that** something is wrong. Observability helps you find out **why**.

**How it works:**

| Monitoring | Observability |
|------------|---------------|
| Known unknowns ("is CPU high?") | Unknown unknowns ("why is this user slow?") |
| Predefined dashboards and alerts | Free exploration and correlation |
| Mostly metrics | Metrics, logs, traces linked together |
| Answers "is it broken?" | Answers "what broke, where and why?" |

**Example:** Monitoring alert: "p99 latency > 1s". Observability workflow: open the latency graph, click an exemplar, jump to the slow trace, open the logs for the slow span.

**Why it matters / how it connects:** In interviews, say that you need both. Monitoring is part of observability, not a competitor.

### The three pillars: metrics, logs, traces

**In simple words:** Metrics are the numbers on the car dashboard, logs are the driver's diary, and traces are the GPS route showing every street a trip took.

**How it works:**

| Pillar | What it is | Good for | Cost | Example tool |
|--------|-----------|----------|------|--------------|
| Metrics | Numbers over time, with labels | Trends, alerts, dashboards | Cheap | Prometheus |
| Logs | Timestamped text or JSON events | Details, debugging, audit | Expensive at scale | Loki, Elasticsearch |
| Traces | The path of one request across services | Latency, dependencies | Medium (use sampling) | Jaeger, Tempo |

- Correlate them with shared labels and IDs (`service`, `trace_id`).
- A newer "fourth pillar" is continuous **profiling** (CPU and memory per function).

**Example:**
```text
Metric : http_requests_total{service="cart",code="500"} 42
Log    : {"level":"error","service":"cart","trace_id":"4bf92f35","msg":"db timeout"}
Trace  : trace_id=4bf92f35  frontend(20ms) -> cart(1900ms) -> postgres(1850ms)
```

**Why it matters / how it connects:** Typical flow: a **metric** alert fires, a **trace** shows which service is slow, **logs** show the exact error.

### Metric types

**In simple words:** Different kinds of numbers behave differently. A counter is like a car's odometer (only goes up), a gauge is like the fuel level (up and down).

**How it works:**
- **Counter:** only increases (or resets to 0 on restart). Example: total requests. Always use `rate()` or `increase()` on it.
- **Gauge:** goes up and down. Example: memory in use, queue length, temperature.
- **Histogram:** counts observations in buckets (`_bucket`, `_sum`, `_count`). Used for latency percentiles with `histogram_quantile()`. Can be aggregated across instances.
- **Summary:** calculates quantiles on the client. Cannot be aggregated across instances correctly. Prefer histograms in most cases.
- Prometheus also supports **native histograms** (newer, more efficient, dynamic buckets).

**Example:**
```text
# TYPE http_requests_total counter
http_requests_total{method="GET",code="200"} 1027
# TYPE process_resident_memory_bytes gauge
process_resident_memory_bytes 2.3e+07
# TYPE http_request_duration_seconds histogram
http_request_duration_seconds_bucket{le="0.1"} 900
http_request_duration_seconds_bucket{le="0.5"} 990
http_request_duration_seconds_bucket{le="+Inf"} 1000
http_request_duration_seconds_sum 75.3
http_request_duration_seconds_count 1000
```

**Why it matters / how it connects:** Using the wrong function on the wrong type is a common mistake (for example, `rate()` on a gauge). Interviewers often ask "histogram vs summary".

### Percentiles (p50, p95, p99)

**In simple words:** p99 latency of 800 ms means 99 out of 100 requests were faster than 800 ms. It is like saying "99 percent of pizzas arrived within 30 minutes".

**How it works:**
- Averages hide pain. If 99 requests take 10 ms and 1 takes 10 s, the average looks fine (about 110 ms) but one user waited 10 seconds.
- p50 = median (typical user), p95/p99 = tail (unlucky users).
- At high traffic, the tail affects many real people. A page that calls 10 backends is likely to hit at least one backend's p90.
- You cannot average percentiles across servers. Aggregate the histogram buckets first, then calculate the quantile.

**Example:**
```promql
histogram_quantile(0.99,
  sum by (le) (rate(http_request_duration_seconds_bucket[5m])))
```

**Why it matters / how it connects:** Latency SLOs and the "latency" golden signal use percentiles, not averages.

---

## Part B - What to measure

### The four golden signals

**In simple words:** Four numbers that tell you if a user-facing service is healthy, from the Google SRE book. Think of a restaurant: how long food takes (latency), how many customers (traffic), how many wrong orders (errors), and how full the kitchen is (saturation).

**How it works:**
- **Latency:** time to serve a request. Track successful and failed requests separately (a fast error is not a success).
- **Traffic:** demand on the system (requests per second, sessions, messages per second).
- **Errors:** rate of failed requests (explicit 5xx, wrong content, or too slow by policy).
- **Saturation:** how full the system is (CPU, memory, queue depth, thread pool). Often the first sign of future trouble.

**Example:**
```promql
# Traffic
sum(rate(http_requests_total[5m]))
# Errors (ratio)
sum(rate(http_requests_total{code=~"5.."}[5m])) / sum(rate(http_requests_total[5m]))
# Latency p95
histogram_quantile(0.95, sum by (le) (rate(http_request_duration_seconds_bucket[5m])))
# Saturation (CPU busy ratio per node)
1 - avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m]))
```

**Why it matters / how it connects:** If you can only measure four things, measure these. RED and USE are simpler variants for specific cases.

### The RED method

**In simple words:** For every **service** (something that handles requests), watch **R**ate, **E**rrors and **D**uration. Like a call center: calls per minute, dropped calls, call length.

**How it works:**
- **Rate:** requests per second.
- **Errors:** failed requests per second (or ratio).
- **Duration:** distribution of response time (percentiles).
- Best for request-driven services: APIs, microservices.
- Created by Tom Wilkie as a service-focused version of the golden signals.

**Example:** A Grafana row per service with three panels: `rate`, `error ratio`, `p50/p95/p99`.

**Why it matters / how it connects:** RED gives every team the same standard dashboard, so anyone on call can read any service.

### The USE method

**In simple words:** For every **resource** (CPU, disk, network, memory), check **U**tilization, **S**aturation and **E**rrors. Like checking a highway: how busy the lanes are, how long the traffic jam is, and how many accidents.

**How it works:**
- **Utilization:** percent of time the resource is busy (CPU 80 percent).
- **Saturation:** extra work waiting (run queue, swap, disk I/O queue).
- **Errors:** count of error events (disk errors, network drops).
- Best for infrastructure and hardware. Created by Brendan Gregg.

**Example:**
```promql
# CPU utilization
1 - avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m]))
# CPU saturation (load per CPU)
node_load1 / count by (instance) (node_cpu_seconds_total{mode="idle"})
# Network errors
rate(node_network_receive_errs_total[5m])
```

**Why it matters / how it connects:** Use RED for services and USE for the machines under them. Together they cover the whole stack.

### Golden signals vs RED vs USE

| Method | Focus | Signals | Use for |
|--------|-------|---------|---------|
| Four golden signals | User-facing services | Latency, Traffic, Errors, Saturation | General service health |
| RED | Request-driven services | Rate, Errors, Duration | Microservices, APIs |
| USE | Resources | Utilization, Saturation, Errors | CPU, memory, disk, network |

### Whitebox vs blackbox monitoring

**In simple words:** Whitebox is looking inside the engine (internal metrics). Blackbox is test-driving the car from outside, like a customer.

**How it works:**
- **Whitebox:** metrics exposed by the app or OS (`/metrics`, logs, traces). Shows causes.
- **Blackbox:** probes from outside (HTTP check, ping, DNS, TLS). Shows symptoms the user sees.
- Prometheus `blackbox_exporter` does blackbox probes.

**Example:**
```promql
probe_success{job="blackbox-http"} == 0
probe_ssl_earliest_cert_expiry - time() < 14 * 24 * 3600
```

**Why it matters / how it connects:** Blackbox catches problems whitebox misses (DNS, load balancer, certificate expiry). Synthetic monitoring is a form of blackbox monitoring.

---

## Part C - Prometheus

### What Prometheus is

**In simple words:** Prometheus is an open-source tool that regularly visits your services, writes down their numbers, stores them with timestamps, and lets you query and alert on them. Like a meter reader who visits every house every 15 seconds.

**How it works:**
- A CNCF graduated project, written in Go, single binary.
- Stores **time series**: a metric name + labels + a list of (timestamp, value) samples.
- Has its own query language: **PromQL**.
- Evaluates **alerting rules** and sends firing alerts to **Alertmanager**.
- Local storage (TSDB) is designed for short-to-medium retention (default 15 days). For long-term or global views use Thanos, Cortex, Mimir or VictoriaMetrics.

**Example:** A time series:
```text
http_requests_total{job="api", instance="10.0.0.5:8080", method="GET", code="200"}
```

**Why it matters / how it connects:** Prometheus is the default metrics system in Kubernetes and cloud-native setups. Most interview questions about monitoring touch it.

### Prometheus architecture

**In simple words:** Think of a newsroom: reporters (exporters) have facts, the editor (Prometheus server) goes and collects them, an archive stores them, and a phone operator (Alertmanager) calls the right person when there is breaking news.

**How it works:**
- **Prometheus server:** service discovery + scraper + TSDB + rule engine + HTTP API/UI (port 9090).
- **Targets / exporters:** expose metrics at an HTTP endpoint, usually `/metrics`.
- **Service discovery:** finds targets automatically (Kubernetes, EC2, Consul, files, DNS).
- **Pushgateway:** a holding place for short-lived batch jobs that end before they can be scraped.
- **Alertmanager:** receives alerts, groups, routes, silences and sends notifications (port 9093).
- **Grafana:** visualizes data using PromQL.
- **Remote write / remote read:** send data to long-term storage.

**Example:**
```text
 [app /metrics]   [node-exporter]   [blackbox]
        \               |              /
         \   (scrape: HTTP GET pull)  /
          v             v            v
       +-------------------------------+      +--------------+
       | Prometheus server             | ---> | Alertmanager | --> Slack / PagerDuty / email
       |  SD -> scrape -> TSDB -> rules|      +--------------+
       +-------------------------------+
                 |  PromQL
                 v
             [Grafana]
```

**Why it matters / how it connects:** Know each component and its role. "Draw the Prometheus architecture" is a very common question.

### The pull model

**In simple words:** Prometheus **pulls** (scrapes) metrics from targets, instead of targets pushing to it. Like a teacher who walks to each student to collect homework, so the teacher immediately knows who is absent.

**How it works:**
- Every `scrape_interval` (often 15s or 30s), Prometheus sends `GET /metrics` to each target.
- Each scrape creates the `up` metric: `1` if the scrape worked, `0` if it failed. This gives free health checks.
- Prometheus controls the load; a bad target cannot flood it.
- You can open `/metrics` in a browser to debug.
- **Downside:** targets must be reachable from Prometheus (hard behind NAT/firewalls), and short-lived jobs may finish before a scrape. Solutions: Pushgateway (for batch jobs), Prometheus agent mode with remote write, or OpenTelemetry Collector pushing via OTLP (newer Prometheus versions can receive OTLP).

**Example:**
```promql
up == 0            # all targets that are down right now
```

**Why it matters / how it connects:** "Pull vs push" is a classic interview question. Mention the `up` metric and the Pushgateway caveat (it should only be used for service-level batch jobs, not as a general push proxy).

### Exporters

**In simple words:** An exporter is a translator. It reads stats from something that does not speak Prometheus (Linux, MySQL, Nginx) and shows them in Prometheus format.

**How it works:**
- Runs next to the thing it monitors and exposes `/metrics`.
- Common exporters:

| Exporter | Monitors | Default port |
|----------|----------|--------------|
| node_exporter | Linux host (CPU, memory, disk, network) | 9100 |
| windows_exporter | Windows host | 9182 |
| blackbox_exporter | HTTP, TCP, ICMP, DNS probes | 9115 |
| cAdvisor | Container resource usage | 8080 |
| kube-state-metrics | Kubernetes object state (deployments, pods) | 8080 |
| mysqld_exporter / postgres_exporter | Databases | 9104 / 9187 |

- Your own apps should expose metrics directly using a **client library** (Go, Java, Python, Node.js) - this is called **instrumentation**.

**Example:**
```yaml
scrape_configs:
  - job_name: node
    static_configs:
      - targets: ["node-exporter:9100"]
```

**Why it matters / how it connects:** Exporters give you USE metrics for infrastructure; client libraries give you RED metrics for apps.

### Service discovery and relabeling

**In simple words:** In the cloud, servers come and go every minute. Service discovery is Prometheus reading the "phone book" (Kubernetes API, cloud API) to find who to scrape, instead of you writing IP addresses by hand.

**How it works:**
- Mechanisms: `kubernetes_sd_configs` (roles: node, pod, service, endpoints, endpointslice, ingress), `ec2_sd_configs`, `consul_sd_configs`, `file_sd_configs`, `dns_sd_configs`, `http_sd_configs`.
- Discovered targets come with `__meta_*` labels.
- **relabel_configs** (before scrape) filter targets and set labels. **metric_relabel_configs** (after scrape) drop or change series.
- In Kubernetes with the Prometheus Operator you use `ServiceMonitor` and `PodMonitor` objects instead of raw config.

**Example:**
```yaml
scrape_configs:
  - job_name: kubernetes-pods
    kubernetes_sd_configs:
      - role: pod
    relabel_configs:
      # keep only pods with annotation prometheus.io/scrape: "true"
      - source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_scrape]
        action: keep
        regex: "true"
      - source_labels: [__meta_kubernetes_namespace]
        target_label: namespace
      - source_labels: [__meta_kubernetes_pod_name]
        target_label: pod
```

```yaml
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: my-app
  labels:
    release: kube-prometheus-stack
spec:
  selector:
    matchLabels:
      app: my-app
  endpoints:
    - port: http
      path: /metrics
      interval: 30s
```

**Why it matters / how it connects:** Dynamic discovery is what makes Prometheus work in Kubernetes. A common real bug: the ServiceMonitor label does not match the operator's `serviceMonitorSelector`, so nothing is scraped.

### PromQL basics

**In simple words:** PromQL is the question language for Prometheus. You ask "how many errors per second in the last 5 minutes, per service?" and get a number or graph.

**How it works:**
- **Instant vector:** one value per series at one moment: `http_requests_total`.
- **Range vector:** a list of values over a time window: `http_requests_total[5m]`.
- **Scalar:** a single number. **String:** rarely used.
- **Label matchers:** `=`, `!=`, `=~` (regex), `!~`.
- **Functions:** `rate`, `irate`, `increase`, `histogram_quantile`, `avg_over_time`, `predict_linear`, `absent`, `delta`, `deriv`, `label_replace`.
- **Aggregations:** `sum`, `avg`, `min`, `max`, `count`, `topk`, `bottomk`, `quantile` with `by (...)` or `without (...)`.
- **Operators:** `+ - * / % ^`, comparisons `== != > < >= <=`, logical `and or unless`.
- **Offset and @:** `offset 1w` compares with last week.

**Example:**
```promql
# 1. Requests per second per service, over 5 minutes
sum by (service) (rate(http_requests_total[5m]))

# 2. Error ratio per service
sum by (service) (rate(http_requests_total{code=~"5.."}[5m]))
  /
sum by (service) (rate(http_requests_total[5m]))

# 3. p99 latency per service
histogram_quantile(0.99, sum by (le, service) (rate(http_request_duration_seconds_bucket[5m])))

# 4. Top 5 pods by memory
topk(5, sum by (pod) (container_memory_working_set_bytes{container!=""}))

# 5. Memory available percent per node
100 * node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes

# 6. Disk will be full within 4 hours (linear prediction over last 6h)
predict_linear(node_filesystem_avail_bytes{fstype!~"tmpfs|overlay"}[6h], 4 * 3600) < 0

# 7. Total requests in the last 24 hours
sum(increase(http_requests_total[24h]))

# 8. Traffic compared with same time last week
sum(rate(http_requests_total[5m])) / sum(rate(http_requests_total[5m] offset 1w))

# 9. Alert when a metric disappears
absent(up{job="api"})

# 10. Pods restarting
increase(kube_pod_container_status_restarts_total[1h]) > 3
```

**Why it matters / how it connects:** Every dashboard and alert is a PromQL expression. Interviewers often ask you to write a query for error rate or p95 latency.

### rate vs irate vs increase

**In simple words:** `rate` is your average speed over a trip, `irate` is the speed shown at this exact moment, and `increase` is how many kilometres you drove.

**How it works:**
- `rate(x[5m])`: per-second average increase over 5 minutes. Handles counter resets. Best for alerts and most graphs.
- `irate(x[5m])`: uses only the last two samples. Very spiky. Good for fast-moving zoomed-in graphs, bad for alerts.
- `increase(x[1h])`: total increase over the window (= `rate * seconds`). May show non-integer values due to extrapolation.
- Rule of thumb: range window should be at least 4x the scrape interval (with 15s scrape, use `[1m]` or more).
- Always apply `rate` **before** `sum` ("rate then sum"), otherwise counter resets break the math.

**Example:**
```promql
sum(rate(http_requests_total[5m]))      # correct
rate(sum(http_requests_total)[5m:])     # wrong idea - resets are hidden
```

**Why it matters / how it connects:** A classic trick question. Also explains why a restarted pod does not create a fake negative spike.

### Recording rules

**In simple words:** A recording rule pre-calculates a heavy query and saves the answer as a new metric. Like a shop that pre-packs popular orders so they are ready instantly.

**How it works:**
- Defined in rule files and evaluated every `evaluation_interval`.
- Results are stored as new time series, so dashboards load fast.
- Naming convention: `level:metric:operations`, for example `job:http_requests:rate5m`.
- Used heavily for SLO calculations and federation.

**Example:**
```yaml
groups:
  - name: http-recording-rules
    interval: 30s
    rules:
      - record: job:http_requests:rate5m
        expr: sum by (job) (rate(http_requests_total[5m]))
      - record: job:http_requests_errors:rate5m
        expr: sum by (job) (rate(http_requests_total{code=~"5.."}[5m]))
      - record: job:http_requests_error_ratio:rate5m
        expr: job:http_requests_errors:rate5m / job:http_requests:rate5m
```

**Why it matters / how it connects:** They make dashboards fast and alert rules simple. Burn-rate alerts usually depend on recording rules.

### Alerting rules

**In simple words:** An alerting rule is a PromQL condition plus a waiting time. If the condition stays true long enough, Prometheus raises the alarm.

**How it works:**
- `expr`: the PromQL condition.
- `for`: how long it must be true before firing (avoids flapping). The alert is **pending** during this time, then **firing**.
- `keep_firing_for`: keeps the alert firing for a while after the condition clears (reduces flapping).
- `labels`: such as `severity`, used by Alertmanager for routing.
- `annotations`: human text such as `summary`, `description`, `runbook_url`.

**Example:**
```yaml
groups:
  - name: api-alerts
    rules:
      - alert: HighErrorRate
        expr: job:http_requests_error_ratio:rate5m{job="api"} > 0.05
        for: 10m
        labels:
          severity: page
          team: payments
        annotations:
          summary: "High 5xx error rate on {{ $labels.job }}"
          description: "Error ratio is {{ $value | humanizePercentage }} for 10 minutes."
          runbook_url: "https://example.com/runbooks/high-error-rate"
```

**Why it matters / how it connects:** Prometheus decides **when** to alert; Alertmanager decides **who** gets told and **how**.

### Cardinality

**In simple words:** Cardinality is the number of unique time series. Each unique combination of labels is a new series. Adding a `user_id` label is like giving every customer their own filing cabinet - the office fills up fast.

**How it works:**
- Series count = product of unique values of each label. `method (5) x code (10) x path (50) x pod (20)` = 50,000 series for one metric.
- High cardinality causes high memory use, slow queries and Prometheus out-of-memory crashes.
- **Never** use unbounded values as labels: user IDs, emails, request IDs, full URLs with IDs, timestamps.
- Find offenders: Prometheus UI "TSDB Status" page, or query the top metrics.
- Fix: remove the label in code, use route templates (`/users/:id`), drop with `metric_relabel_configs`, set `sample_limit` per scrape job.
- Put high-cardinality details in logs and traces, not metrics.

**Example:**
```promql
# Top 10 metrics by number of series
topk(10, count by (__name__) ({__name__=~".+"}))
```
```yaml
metric_relabel_configs:
  - source_labels: [__name__]
    regex: "debug_.*"
    action: drop
  - regex: "user_id"
    action: labeldrop
```

**Why it matters / how it connects:** Cardinality explosion is the number one operational problem with Prometheus, and a favourite senior interview question.

### Long-term storage and scaling Prometheus

**In simple words:** One Prometheus is like one notebook - fine for a team, but a big company needs a library that joins many notebooks and keeps them for years.

**How it works:**
- Scale by **sharding** (each Prometheus scrapes a subset) and **functional split** (one per team or cluster).
- High availability: run two identical Prometheus replicas; Alertmanager deduplicates alerts.
- Long-term and global view: **Thanos** (sidecar + object storage + querier), **Grafana Mimir**, **Cortex**, **VictoriaMetrics**. They use `remote_write` or upload blocks to S3/GCS.
- **Federation:** a higher-level Prometheus scrapes aggregated series from lower ones (`/federate`). Use it for aggregates only.

**Example:**
```yaml
remote_write:
  - url: "https://mimir.example.com/api/v1/push"
```

**Why it matters / how it connects:** Shows you understand Prometheus limits. Expect "how would you monitor 50 Kubernetes clusters?"

---

## Part D - Alertmanager

### Alertmanager overview

**In simple words:** Alertmanager is the switchboard operator. Prometheus says "there is a fire", and Alertmanager decides who to call, groups similar calls together, and stays quiet when told to.

**How it works:**
- Receives alerts from one or more Prometheus servers.
- **Deduplicates** alerts from HA Prometheus pairs.
- **Groups** related alerts into one notification.
- **Routes** them with a tree of matchers to **receivers** (Slack, PagerDuty, Opsgenie, email, webhook, Microsoft Teams).
- **Inhibits** lower alerts when a higher one is firing.
- **Silences** alerts during maintenance.
- Runs as a cluster (gossip protocol) for HA.

### Routing

**In simple words:** Routing is like the mail room sorting letters by department label: payments alerts go to the payments team, critical ones go to the pager.

**How it works:**
- A tree starting at `route`. Each child route has `matchers`. The first matching child wins unless `continue: true`.
- Children inherit settings from the parent.

### Grouping

**In simple words:** Instead of 200 separate text messages for 200 broken pods, you get one message saying "200 pods broken in cluster X".

**How it works:**
- `group_by`: labels that define a group (for example `alertname`, `cluster`).
- `group_wait`: wait before sending the first notification for a new group (collect more alerts), for example 30s.
- `group_interval`: wait before sending updates about new alerts in an existing group, for example 5m.
- `repeat_interval`: re-send if still firing, for example 4h.

### Inhibition

**In simple words:** If the whole building has no power, you do not need separate alarms for every light bulb.

**How it works:**
- `inhibit_rules` mute **target** alerts when a **source** alert is firing and chosen labels are equal.
- Example: mute `warning` when a `critical` alert with the same `alertname` and `cluster` fires; mute all service alerts when `ClusterDown` fires.

### Silences

**In simple words:** A silence is a "do not disturb" sign with an end time, used during planned maintenance or while you work on a known issue.

**How it works:**
- Created in the Alertmanager UI or with `amtool`.
- Uses label matchers and has a start, an end, a creator and a comment.
- Alerts still fire in Prometheus but no notification is sent.

**Example (full Alertmanager config):**
```yaml
global:
  resolve_timeout: 5m

route:
  receiver: default-slack
  group_by: ["alertname", "cluster", "service"]
  group_wait: 30s
  group_interval: 5m
  repeat_interval: 4h
  routes:
    - matchers:
        - severity="page"
      receiver: pagerduty-oncall
      continue: true
    - matchers:
        - team="payments"
      receiver: payments-slack

receivers:
  - name: default-slack
    slack_configs:
      - api_url: "https://hooks.slack.com/services/REPLACE/ME"
        channel: "#alerts"
        send_resolved: true
  - name: payments-slack
    slack_configs:
      - api_url: "https://hooks.slack.com/services/REPLACE/ME"
        channel: "#payments-alerts"
  - name: pagerduty-oncall
    pagerduty_configs:
      - routing_key: "REPLACE_WITH_KEY"

inhibit_rules:
  - source_matchers:
      - severity="critical"
    target_matchers:
      - severity="warning"
    equal: ["alertname", "cluster"]
```

```bash
# Silence an alert for 2 hours with amtool
amtool silence add alertname="HighErrorRate" service="api" \
  --duration=2h --comment="Planned DB migration" \
  --alertmanager.url=http://localhost:9093
```

**Why it matters / how it connects:** Good routing, grouping and inhibition are the main tools against alert storms and alert fatigue.

---

## Part E - Visualization and logs

### Grafana dashboards

**In simple words:** Grafana turns numbers into pictures. It is the TV screen that shows what the cameras (Prometheus, Loki, Tempo) see.

**How it works:**
- Connects to many **data sources**: Prometheus, Loki, Tempo, Elasticsearch, CloudWatch, SQL databases.
- **Panels:** time series, stat, gauge, bar chart, table, heatmap, logs.
- **Variables** (templating): drop-downs like `$namespace`, `$service`, so one dashboard works for all services.
- **Provisioning:** define data sources and dashboards as files (dashboards as code), or with Terraform / Grafonnet / Jsonnet.
- **Grafana Alerting** can also alert, but many teams keep alerts in Prometheus rules.
- Good practice: one overview dashboard (golden signals), drill-down dashboards per service, link to runbooks, show SLO and error budget.

**Example:** Variable query and panel query:
```promql
# Variable "service" (type Query)
label_values(http_requests_total, service)

# Panel using the variable
sum by (code) (rate(http_requests_total{service="$service"}[$__rate_interval]))
```

**Why it matters / how it connects:** Dashboards are for humans during investigation; alerts are for telling humans to look. Avoid "dashboard walls" nobody reads.

### Structured logging

**In simple words:** Structured logs are written as key-value data (usually JSON), not free sentences. It is like a form with boxes instead of a handwritten letter - a computer can search it easily.

**How it works:**
- Each line has fields: `timestamp`, `level`, `service`, `message`, `trace_id`, `user_id`, `duration_ms`.
- Use consistent log levels: DEBUG, INFO, WARN, ERROR.
- Log to **stdout/stderr** in containers; let the platform collect logs.
- Include `trace_id` and `span_id` to link logs and traces.
- Never log secrets, passwords, tokens, or full card numbers. Mask personal data.

**Example:**
```json
{"ts":"2026-01-15T10:22:31Z","level":"error","service":"checkout","trace_id":"4bf92f3577b34da6a3ce929d0e0e4736","order_id":"A123","duration_ms":2034,"msg":"payment provider timeout"}
```

**Why it matters / how it connects:** Structured logs make search, filtering and log-based metrics possible. Free text logs are hard to query at scale.

### Log pipeline and Fluent Bit

**In simple words:** A log pipeline is like the city garbage system: collect from every house, sort it, and take it to the right place.

**How it works:**
- Stages: **collect** (read files or stdout) -> **parse** (JSON, regex) -> **enrich** (add Kubernetes labels) -> **filter** (drop noise) -> **ship** (to a backend) -> **store** -> **query**.
- **Fluent Bit:** lightweight agent in C, usually a Kubernetes DaemonSet, reads `/var/log/containers/*.log`.
- **Fluentd:** heavier, more plugins, often used as an aggregator.
- Others: Vector, Logstash, Promtail (now deprecated in favour of Grafana Alloy), OpenTelemetry Collector.
- Buffering protects against backend outages.

**Example (Fluent Bit YAML config):**
```yaml
pipeline:
  inputs:
    - name: tail
      path: /var/log/containers/*.log
      parser: cri
      tag: kube.*
  filters:
    - name: kubernetes
      match: kube.*
      merge_log: on
  outputs:
    - name: loki
      match: "*"
      host: loki
      port: 3100
      labels: job=fluent-bit, namespace=$kubernetes['namespace_name']
```

**Why it matters / how it connects:** In Kubernetes, pod logs disappear when the pod is deleted. A log agent ships them to central storage.

### ELK / EFK stack vs Loki

**In simple words:** Elasticsearch is like a library with a full index of every word in every book - great search, but expensive. Loki only indexes the labels on the book cover (like Prometheus) and reads the pages when you ask - much cheaper.

**How it works:**

| | ELK / EFK | Loki |
|-|-----------|------|
| Parts | Elasticsearch + Logstash (or Fluentd/Fluent Bit) + Kibana | Loki + agent (Alloy / Fluent Bit) + Grafana |
| Indexing | Full-text index of log content | Indexes only labels; content stored compressed in chunks |
| Cost | High CPU, RAM, disk | Low; uses object storage (S3, GCS) |
| Search | Very fast, rich full-text search | Fast by label, then grep-like filter |
| Query | KQL / Lucene / ES|QL | LogQL |

- OpenSearch is the open-source fork of Elasticsearch.
- Loki rule: keep labels low-cardinality (namespace, app, level), never `trace_id` as a label.

**Example (LogQL):**
```logql
{namespace="shop", app="checkout"} |= "timeout" | json | duration_ms > 1000

sum by (app) (rate({namespace="shop"} |= "error" [5m]))
```

**Why it matters / how it connects:** Choosing a log backend is a cost vs search-power trade-off. Common interview question.

### Log retention

**In simple words:** You cannot keep every log forever, just like you do not keep every receipt forever. Keep what you need, for as long as you need it.

**How it works:**
- Define retention per log type: debug logs 3-7 days, app logs 14-30 days, audit and security logs 1 year or more (depending on regulation).
- **Tiered storage:** hot (fast SSD, recent) -> warm -> cold/archive (object storage, cheap, slow).
- Elasticsearch uses **ILM** (index lifecycle management). Loki uses `retention_period` with the compactor. Cloud uses lifecycle policies (for example S3 to Glacier).
- Reduce volume: drop DEBUG in production, sample noisy logs, turn repeated logs into metrics.

**Example (Loki):**
```yaml
limits_config:
  retention_period: 744h   # 31 days
compactor:
  retention_enabled: true
  delete_request_store: s3
```

**Why it matters / how it connects:** Logs are often the largest observability cost. Retention also has legal and privacy requirements.

---

## Part F - Tracing and synthetic monitoring

### Distributed tracing

**In simple words:** A trace is the full journey of one request through many services, like a parcel tracking page showing every warehouse it passed and how long it stayed there.

**How it works:**
- **Trace:** the whole request, with a unique `trace_id`.
- **Span:** one unit of work (an HTTP call, a DB query) with start time, duration, attributes and status. Spans have parent-child relationships.
- **Context propagation:** the trace ID is passed between services in HTTP headers. The W3C standard header is `traceparent`.
- **Sampling:** keep only some traces to control cost. **Head sampling** decides at the start (for example 10 percent). **Tail sampling** decides after the trace ends (for example keep all errors and slow traces) - needs a collector that buffers.
- Visualized as a waterfall (Gantt) chart.

**Example:**
```text
traceparent: 00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01
             version-trace_id(32 hex)-parent_span_id(16 hex)-flags(01 = sampled)

trace 4bf92f35...  total 2.1s
 |- frontend  GET /checkout           2100ms
    |- cart   GetCart                   80ms
    |- payment Charge                 1950ms
       |- postgres SELECT ...         1900ms   <-- bottleneck
```

**Why it matters / how it connects:** In microservices, metrics show **that** latency is high; traces show **which** hop is slow.

### OpenTelemetry (OTel)

**In simple words:** OpenTelemetry is a universal plug standard for telemetry. You instrument your code once, and you can send the data to any backend, like a phone charger that works in any country with the right adapter.

**How it works:**
- A CNCF project: APIs, SDKs, auto-instrumentation agents, a wire protocol (**OTLP**, ports 4317 gRPC and 4318 HTTP) and the **OpenTelemetry Collector**.
- Covers traces, metrics and logs (profiles are being added).
- **Collector pipeline:** receivers -> processors (batch, memory_limiter, attributes, tail_sampling) -> exporters.
- **Semantic conventions:** standard attribute names (`service.name`, `http.request.method`, `http.response.status_code`).
- Vendor-neutral: avoids lock-in.

**Example (Collector config):**
```yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317
      http:
        endpoint: 0.0.0.0:4318
processors:
  memory_limiter:
    check_interval: 1s
    limit_percentage: 80
    spike_limit_percentage: 20
  batch: {}
exporters:
  otlp/jaeger:
    endpoint: jaeger:4317
    tls:
      insecure: true
  prometheus:
    endpoint: 0.0.0.0:8889
service:
  pipelines:
    traces:
      receivers: [otlp]
      processors: [memory_limiter, batch]
      exporters: [otlp/jaeger]
    metrics:
      receivers: [otlp]
      processors: [memory_limiter, batch]
      exporters: [prometheus]
```

**Why it matters / how it connects:** OTel is now the industry standard for instrumentation. Expect "what is OpenTelemetry and why use the Collector?"

### Jaeger and Tempo

**In simple words:** They are the storage and viewer for traces - the parcel tracking website.

**How it works:**
- **Jaeger:** CNCF graduated, UI to search traces, storage in Elasticsearch/OpenSearch, Cassandra, Badger or memory. Accepts OTLP natively. Jaeger v2 is built on the OpenTelemetry Collector.
- **Grafana Tempo:** stores traces cheaply in object storage, indexes very little, find traces via TraceQL or from logs/exemplars. Integrates with Grafana, Loki and Prometheus.
- **Exemplars:** a trace ID attached to a metric sample, so you can click from a latency spike in a graph straight to an example trace.
- Others: Zipkin, and commercial APM tools.

**Example (TraceQL):**
```text
{ resource.service.name = "checkout" && duration > 1s && status = error }
```

**Why it matters / how it connects:** Linking metrics -> traces -> logs is what makes observability fast in real incidents.

### Synthetic monitoring

**In simple words:** Synthetic monitoring is a robot customer that visits your site every minute from different cities, so you find problems even at 3 a.m. when no real users are online. Like a mystery shopper.

**How it works:**
- Scripted checks run on a schedule from many locations: HTTP uptime, DNS, TLS expiry, API flows, full browser journeys (login, add to cart, pay).
- Tools: Prometheus blackbox_exporter, Grafana Synthetic Monitoring, Checkly, Playwright scripts, cloud tools (CloudWatch Synthetics, Azure Application Insights availability tests).
- Complements **Real User Monitoring (RUM)**, which measures what real browsers see.
- Watch out: synthetic traffic should be tagged so it does not pollute business metrics.

**Example (blackbox_exporter module):**
```yaml
modules:
  http_2xx:
    prober: http
    timeout: 5s
    http:
      valid_status_codes: [200]
      method: GET
      fail_if_ssl: false
      fail_if_not_ssl: true
```

**Why it matters / how it connects:** It detects outages in low-traffic periods and from the user's point of view (DNS, CDN, certificates).

---

## Part G - Alerting

### Alerting best practices

**In simple words:** A good alert is like a good fire alarm: it rings only for real fires, it is loud enough to wake the right person, and the person knows what to do.

**How it works:**
- **Alert on symptoms, not causes.** Page on "users get errors" (high error rate, SLO burn), not on "CPU 90 percent". Causes go on dashboards or low-priority tickets.
- **Every page must be actionable and urgent.** If no one needs to act now, it is not a page.
- **Severity levels:** `page` (wake someone), `ticket` (fix in working hours), `info` (dashboard only).
- **Use `for:`** to avoid flapping on short spikes.
- **Every alert has a runbook link**, owner team and clear summary.
- **Route to the owning team**, group related alerts, use inhibition.
- **Review alerts regularly:** delete or fix alerts that are noisy or ignored.
- **Test alerts** (unit tests with `promtool test rules`).

**Example:**
```promql
# Symptom-based (good for paging)
job:http_requests_error_ratio:rate5m{job="api"} > 0.05
# Cause-based (better as a ticket or dashboard)
node_cpu_utilisation > 0.9
```

**Why it matters / how it connects:** Bad alerting causes alert fatigue, burnout and missed real incidents.

### Alert fatigue

**In simple words:** Alert fatigue is the "boy who cried wolf" problem. When alarms ring all the time for nothing, people stop listening and miss the real wolf.

**How it works:**
- Causes: too many alerts, false positives, non-actionable alerts, duplicates, thresholds too tight, no grouping.
- Signs: alerts acknowledged and ignored, many alerts auto-resolve in minutes, on-call engineers tired and unhappy.
- Fixes: delete alerts nobody acts on; move cause alerts to tickets; use SLO burn-rate alerts; add `for`; group and inhibit; track alert quality metrics (alerts per shift, percent actionable). A common target is at most about two incidents per 12-hour on-call shift.

**Example:** Find the noisiest alerts:
```promql
# Alerts that spent the most time firing in the last 7 days (number of samples while firing)
topk(10, sum by (alertname) (count_over_time(ALERTS{alertstate="firing"}[7d])))
```

**Why it matters / how it connects:** This is one of the main reasons SRE uses SLO-based alerting.

---

## Part H - Site Reliability Engineering

### What SRE is

**In simple words:** SRE is "what happens when you ask a software engineer to design an operations team" (a definition from Google, where SRE started). Instead of fixing servers by hand, SREs write software and set rules to keep services reliable.

**How it works:**
- Reliability is a **feature** and is measured with SLIs and SLOs.
- **Error budgets** balance speed of releases with stability.
- Cap operational work (**toil**) - a common target is at most 50 percent of an SRE's time; the rest is engineering.
- Blameless postmortems, automation, capacity planning, on-call, incident response.
- 100 percent reliability is the wrong target; it is too expensive and users cannot tell the difference beyond a point.

**Example:** An SRE team notices that 30 percent of their week goes to manual certificate renewals. They automate it with cert-manager, freeing time for engineering work.

**Why it matters / how it connects:** SRE turns "keep it up" into measurable goals and clear decisions.

### SRE vs DevOps

**In simple words:** DevOps is a culture and set of ideas ("break down the wall between Dev and Ops"). SRE is one concrete way to do it, with specific practices and numbers. Google says: "class SRE implements interface DevOps".

**How it works:**

| | DevOps | SRE |
|-|--------|-----|
| What | Culture, philosophy, practices | A job role and an engineering discipline |
| Focus | Speed of delivery, collaboration, CI/CD | Reliability, measured by SLOs |
| Failure | Accept failure, learn fast | Error budgets quantify how much failure is OK |
| Tools | CI/CD, IaC, automation | SLOs, error budgets, toil limits, postmortems |
| Who | Everyone | Often a dedicated team (or embedded SREs) |

**Example:** DevOps says "deploy small changes often". SRE adds "you can deploy as often as you like while the error budget is not spent".

**Why it matters / how it connects:** A very common interview question. Say they are complementary, not competing.

### SLI (Service Level Indicator)

**In simple words:** An SLI is a measurement of how well the service works for users. For a pizza shop: "percent of pizzas delivered within 30 minutes".

**How it works:**
- Best written as a ratio: **good events / valid events**, giving a number from 0 to 100 percent.
- Common SLIs: availability (successful requests), latency (requests faster than X), freshness (data updated within X), correctness, throughput, durability.
- Measure as close to the user as possible (load balancer logs, client side, synthetic checks), not just on the server.
- Decide what is "valid" (for example, exclude 4xx caused by the client).

**Example:**
```promql
# Availability SLI over 30 days
sum(rate(http_requests_total{job="api",code!~"5.."}[30d]))
  /
sum(rate(http_requests_total{job="api"}[30d]))

# Latency SLI: share of requests faster than 300 ms (needs a bucket with le="0.3")
sum(rate(http_request_duration_seconds_bucket{job="api",le="0.3"}[30d]))
  /
sum(rate(http_request_duration_seconds_count{job="api"}[30d]))
```

**Why it matters / how it connects:** SLIs are the base for SLOs, error budgets and burn-rate alerts.

### SLO (Service Level Objective)

**In simple words:** An SLO is your target for the SLI over a time window. The pizza shop says: "99 percent of pizzas arrive within 30 minutes, measured every 30 days."

**How it works:**
- Format: SLI + target + window. Example: "99.9 percent of HTTP requests succeed over a rolling 28 days."
- Rolling windows (last 28 or 30 days) are common; calendar windows match business reports.
- Set it at the level where users start to be unhappy, usually a bit below what you achieve today. Never 100 percent.
- Agree on it with product owners. Review it every quarter.
- Internal target, usually stricter than the SLA.

**Example:**
```yaml
# OpenSLO-style description (human-readable spec)
service: checkout-api
sli: ratio of non-5xx responses to all responses at the load balancer
objective: 99.9%
window: 28d rolling
```

**Why it matters / how it connects:** The SLO decides how much unreliability is acceptable - which is the error budget.

### SLA (Service Level Agreement)

**In simple words:** An SLA is a promise in a contract with a penalty. The pizza shop says: "if your pizza is late, it is free".

**How it works:**
- A legal/business agreement with customers. Breaking it costs money (service credits, refunds).
- Usually looser than the SLO, so you get a warning (SLO miss) before a penalty (SLA miss). Example: SLO 99.95 percent, SLA 99.9 percent.
- Written by business and legal teams with engineering input.

**Example:** "Monthly uptime 99.9 percent. If below, customer gets 10 percent credit; below 99.0 percent, 25 percent credit."

**Why it matters / how it connects:** Remember the order: **SLI** (what you measure) -> **SLO** (internal goal) -> **SLA** (external promise with consequences).

### Availability math (the "nines")

**In simple words:** Each extra "9" means 10 times less allowed downtime. Going from 99.9 to 99.99 percent is like going from "late once a month" to "late once a year".

**How it works:**
- Availability = uptime / total time, or good requests / total requests.
- Allowed downtime = (1 - SLO) x time window.

| Availability | Downtime per year | Per 30-day month | Per week | Per day |
|--------------|-------------------|------------------|----------|---------|
| 90% ("one nine") | 36.5 days | 72 hours | 16.8 hours | 2.4 hours |
| 99% | 3.65 days | 7.2 hours | 1.68 hours | 14.4 minutes |
| 99.5% | 1.83 days | 3.6 hours | 50.4 minutes | 7.2 minutes |
| 99.9% ("three nines") | 8.76 hours | 43.2 minutes | 10.1 minutes | 1.44 minutes |
| 99.95% | 4.38 hours | 21.6 minutes | 5.04 minutes | 43.2 seconds |
| 99.99% ("four nines") | 52.6 minutes | 4.32 minutes | 1.01 minutes | 8.64 seconds |
| 99.999% ("five nines") | 5.26 minutes | 25.9 seconds | 6.05 seconds | 0.86 seconds |

- **Serial dependencies multiply:** if service A (99.9%) needs B (99.9%) and C (99.9%), the best total is 0.999 x 0.999 x 0.999 = about 99.7%.
- **Parallel redundancy improves:** two independent replicas, each 99%, give 1 - (0.01 x 0.01) = 99.99% (only if failures are truly independent).

**Example:** SLO 99.9% over 30 days = 30 x 24 x 60 x 0.001 = **43.2 minutes** of allowed downtime.

**Why it matters / how it connects:** Interviewers ask you to calculate this. It also shows why each extra nine costs much more money and engineering.

### Error budget

**In simple words:** The error budget is the amount of failure you are allowed. If your SLO is 99.9 percent, you have 0.1 percent to "spend" - like a monthly mobile data allowance.

**How it works:**
- Error budget = 1 - SLO.
- Request-based: 99.9% SLO with 10 million requests per month = 10,000 failed requests allowed.
- Time-based: 99.9% over 30 days = 43.2 minutes.
- Spend it on: releases, experiments, planned maintenance, chaos tests.
- Remaining budget = 1 - (actual bad events / allowed bad events).

**Example:**
```text
SLO               = 99.9% over 30 days
Requests          = 50,000,000
Allowed failures  = 50,000,000 x 0.001 = 50,000
Actual failures   = 20,000
Budget consumed   = 20,000 / 50,000 = 40%
Budget remaining  = 60%
```
```promql
# Error budget remaining (1 = full, 0 = spent, negative = SLO broken)
1 - (
  (1 - (sum(rate(http_requests_total{job="api",code!~"5.."}[30d])) / sum(rate(http_requests_total{job="api"}[30d]))))
  / (1 - 0.999)
)
```

**Why it matters / how it connects:** It changes the argument "Dev wants speed, Ops wants stability" into a shared, objective number.

### Error budget policy

**In simple words:** The policy is the agreed rule for what happens when you overspend your budget - like "if you spend all your money this month, no restaurants until next month".

**How it works:**
- Written and signed by engineering, product and SRE **before** a crisis.
- Typical rules:
  - Budget healthy: release normally, experiments allowed.
  - Budget below 25 percent: extra care, smaller releases, more testing.
  - Budget exhausted: freeze feature releases (only bug fixes and reliability work) until the budget recovers; a postmortem is required if a single incident used more than, for example, 20 percent of the budget.
- Escalation path if teams disagree (for example, to a director or CTO).

**Example:**
```text
Error Budget Policy - checkout-api
- SLO: 99.9% availability, 28-day rolling window.
- If remaining budget < 0: feature freeze; only P0 fixes and reliability work ship.
- Freeze ends when the 28-day SLI is back above 99.9%.
- Any single incident consuming > 20% of budget requires a postmortem with at least one P0 action item.
- Disputes are escalated to the engineering head.
```

**Why it matters / how it connects:** An SLO without a policy is just a number. The policy gives it teeth.

### Burn rate and burn-rate alerts

**In simple words:** Burn rate is how fast you are spending your error budget. A burn rate of 1 means you will use exactly the whole budget by the end of the window. A burn rate of 10 is like spending your whole monthly salary in 3 days.

**How it works:**
- Burn rate = observed error ratio / allowed error ratio (1 - SLO).
- Time to exhaust budget = window / burn rate. With a 30-day window, burn rate 14.4 exhausts the budget in about 2 days; burn rate 1 in 30 days.
- **Multi-window, multi-burn-rate alerts** (from the Google SRE Workbook): alert when both a long window and a short window are burning fast. The long window proves it is significant; the short window makes the alert reset quickly after the fix.

| Severity | Long window | Short window | Burn rate | Budget used when it fires |
|----------|-------------|--------------|-----------|---------------------------|
| Page | 1 hour | 5 minutes | 14.4 | 2% |
| Page | 6 hours | 30 minutes | 6 | 5% |
| Ticket | 3 days | 6 hours | 1 | 10% |

- (Some teams add a 24h/2h window with burn rate 3 as a ticket.)
- Benefits: high precision (few false alarms), good recall, fast detection of big outages, and it still catches slow leaks.
- Tools that generate these rules: Sloth, Pyrra, OpenSLO, Google Cloud / Datadog SLO features.

**Example:**
```yaml
groups:
  - name: slo-recording
    rules:
      - record: job:slo_errors_per_request:ratio_rate5m
        expr: sum by (job) (rate(http_requests_total{code=~"5.."}[5m])) / sum by (job) (rate(http_requests_total[5m]))
      - record: job:slo_errors_per_request:ratio_rate30m
        expr: sum by (job) (rate(http_requests_total{code=~"5.."}[30m])) / sum by (job) (rate(http_requests_total[30m]))
      - record: job:slo_errors_per_request:ratio_rate1h
        expr: sum by (job) (rate(http_requests_total{code=~"5.."}[1h])) / sum by (job) (rate(http_requests_total[1h]))
      - record: job:slo_errors_per_request:ratio_rate6h
        expr: sum by (job) (rate(http_requests_total{code=~"5.."}[6h])) / sum by (job) (rate(http_requests_total[6h]))
  - name: slo-alerts
    rules:
      - alert: ErrorBudgetBurnFast
        expr: |
          (
            job:slo_errors_per_request:ratio_rate1h{job="api"} > (14.4 * 0.001)
            and
            job:slo_errors_per_request:ratio_rate5m{job="api"} > (14.4 * 0.001)
          )
          or
          (
            job:slo_errors_per_request:ratio_rate6h{job="api"} > (6 * 0.001)
            and
            job:slo_errors_per_request:ratio_rate30m{job="api"} > (6 * 0.001)
          )
        labels:
          severity: page
        annotations:
          summary: "api is burning its 99.9% error budget too fast"
          runbook_url: "https://example.com/runbooks/slo-burn"
```

**Why it matters / how it connects:** This is the modern, recommended way to page on SLOs and a key senior interview topic. It directly reduces alert fatigue.

### Toil

**In simple words:** Toil is boring, repeated manual work that a machine could do, like copying numbers from one spreadsheet to another every morning.

**How it works:**
- Google's definition: work that is **manual, repetitive, automatable, tactical (interrupt-driven), has no enduring value, and grows linearly with the service**.
- Not toil: meetings, planning, writing design docs (that is overhead or engineering).
- Measure it (surveys, ticket tags), cap it (for example, under 50 percent of time), and reduce it by automation, self-service and fixing root causes.

**Example:** Restarting a stuck worker by hand every night = toil. Fix: add a liveness probe and fix the memory leak.

**Why it matters / how it connects:** Too much toil burns people out and leaves no time to improve reliability.

### MTTD, MTTA, MTTR, MTBF

**In simple words:** These are stopwatch numbers for incidents. Think of a house fire: **MTTD** = how long until the smoke alarm rings, **MTTA** = how long until someone wakes up and responds, **MTTR** = how long until the fire is out and the house is usable again, **MTBF** = how long, on average, between fires.

**How it works:**

| Metric | Full name | Measures | Improve with |
|--------|-----------|----------|--------------|
| MTTD | Mean Time To Detect | Start of impact -> detection/alert | Better SLIs, synthetic checks, burn-rate alerts |
| MTTA | Mean Time To Acknowledge | Alert -> a human acknowledges | Good on-call setup, clear routing, less noise |
| MTTR | Mean Time To Recover / Restore (also Repair, Resolve) | Start of impact -> service restored | Runbooks, rollbacks, feature flags, automation |
| MTBF | Mean Time Between Failures | Average time between failures | Better testing, design, redundancy |

- Always define which "R" you mean; "Recover" (service restored) is most common in SRE.
- Availability is roughly MTBF / (MTBF + MTTR). Lowering MTTR is often cheaper than raising MTBF.
- MTTR is also related to the DORA metric "failed deployment recovery time".

**Example:**
```text
Incident started 10:00, alert fired 10:04, acknowledged 10:07, mitigated 10:30, fully resolved 11:15.
TTD = 4 min, TTA = 3 min, TTR (to mitigate/restore) = 30 min.
```

**Why it matters / how it connects:** These show whether your monitoring, on-call and incident process are improving.

### On-call

**In simple words:** On-call means being the person who answers the "fire phone" for a period of time, like a doctor on night duty.

**How it works:**
- **Rotation:** primary and secondary on-call, usually one week each; "follow-the-sun" across time zones avoids night shifts.
- **Tools:** PagerDuty, Opsgenie, Grafana OnCall/IRM, incident.io, Splunk On-Call.
- **Escalation policy:** if primary does not acknowledge in N minutes, page secondary, then the manager.
- **Healthy on-call:** few pages per shift, runbooks for every alert, handover notes, compensation or time off, a review of pages each week.
- People who build the service should share on-call ("you build it, you run it").

**Example:**
```text
Escalation: Primary (5 min to ack) -> Secondary (10 min) -> Team lead
Weekly handover: open incidents, noisy alerts, risky deploys planned.
```

**Why it matters / how it connects:** Bad on-call leads to burnout and slow responses (high MTTA).

---

## Part I - Incidents and learning

### Incident management

**In simple words:** An incident is any unplanned event that hurts or may hurt users. Incident management is the fire-brigade drill: clear roles, a fixed process, and calm communication.

**How it works:**
- **Severity levels** (example scale):

| Severity | Meaning | Example | Response |
|----------|---------|---------|----------|
| SEV1 / P1 | Critical, many users, revenue or data loss | Checkout down for all users | Page immediately, all hands, status page, exec updates |
| SEV2 / P2 | Major feature broken or big degradation | Search slow for 30% of users | Page on-call, incident channel |
| SEV3 / P3 | Minor, workaround exists | One report export failing | Ticket, fix in working hours |
| SEV4 / P4 | Cosmetic or no user impact | Typo in admin page | Backlog |

- **Roles** (based on the Incident Command System):
  - **Incident Commander (IC):** coordinates, decides, delegates. Does not debug.
  - **Operations / Tech lead:** investigates and applies fixes.
  - **Communications lead:** updates the status page and stakeholders on a fixed schedule.
  - **Scribe:** records the timeline.
- **Flow:** Detect -> Triage (declare severity) -> Mobilize (roles, channel, bridge) -> **Mitigate** -> Resolve -> Postmortem -> Follow up.
- **Mitigate first, root cause later:** stop the bleeding first (rollback, failover, feature flag off, scale up, block bad traffic). Find the deep root cause after users are safe.
- **Communication:** one incident channel, regular updates (for example every 30 minutes for SEV1) even when there is no news, plain language, state impact + current action + next update time.

**Example (status update):**
```text
[SEV1][Investigating] 10:20 UTC - Some customers cannot complete checkout (about 30% of attempts fail).
We have rolled back the 10:00 release and are watching error rates. Next update at 10:50 UTC.
```

**Why it matters / how it connects:** A clear process shortens MTTR and reduces confusion and stress.

### Blameless postmortems

**In simple words:** A postmortem is a written story of an incident so the whole team learns from it. "Blameless" means we ask "what in the system allowed this?" not "who made the mistake?" - like airline safety reviews.

**How it works:**
- Written for every SEV1/SEV2, budget-heavy incidents, or near misses worth learning from.
- Assume everyone acted with good intent based on the information they had.
- People who are not afraid of blame share details honestly, which makes the fixes better.
- Focus on contributing factors (complex systems rarely have a single root cause).
- Action items must be specific, owned, with a due date and tracked to done.
- Share widely and review in a meeting.

**Example (template):**
```markdown
# Postmortem: <title>   Date: <yyyy-mm-dd>   Severity: SEV2   Status: Final
## Summary            (2-3 sentences: what happened, impact, how it was fixed)
## Impact             (users affected, duration, SLO/error budget used, revenue)
## Timeline (UTC)     (detection, key decisions, mitigation, resolution)
## Root cause and contributing factors
## Detection          (how did we find out? could we have detected sooner?)
## Response and recovery (what went well, what went badly, where we got lucky)
## Action items       | Action | Type (prevent/detect/mitigate) | Owner | Due | Ticket |
## Lessons learned
```

**Why it matters / how it connects:** Postmortems turn incidents into improvements and feed back into SLOs, alerts and runbooks.

### The 5 Whys

**In simple words:** Keep asking "why?" until you reach a cause you can fix in the system - like a curious child.

**How it works:**
- Start with the problem, ask why, use the answer for the next "why".
- Stop when you reach a process or system cause, not a person.
- Limitation: real incidents have several causes; branch the 5 Whys or use a fishbone diagram.

**Example:**
```text
Problem: Checkout returned errors for 25 minutes.
1. Why? The checkout pods crashed with OutOfMemory.
2. Why? A new release loaded the full product catalog into memory.
3. Why? The code change was not tested with production-size data.
4. Why? The staging database has only 1% of production data.
5. Why? There is no process to refresh staging with anonymized production-size data.
Action: create a weekly anonymized data refresh; add memory alerts and a canary step that compares memory use.
```

**Why it matters / how it connects:** It moves the discussion from "who" to "what system change prevents this".

### Runbooks

**In simple words:** A runbook is a recipe card for a known problem: "if this alarm rings, do these steps".

**How it works:**
- Linked from every alert (`runbook_url` annotation).
- Contents: what the alert means, user impact, how to check (dashboards, queries, commands), how to mitigate, how to escalate, related links.
- Keep short and up to date; test during game days.
- Evolve: manual runbook -> scripted runbook -> fully automated remediation.

**Example:**
```markdown
# Runbook: HighErrorRate (api)
Meaning: More than 5% of api requests return 5xx for 10 minutes.
Impact: Users see failures when loading their dashboard.
Check:
1. Grafana "API Overview" -> which endpoints and pods?
2. Recent deploys: `kubectl rollout history deploy/api -n prod`
3. Logs: `{namespace="prod", app="api"} |= "error"`
Mitigate:
- If a deploy happened in the last hour: `kubectl rollout undo deploy/api -n prod`
- If database errors: check DB dashboard, follow DB runbook.
Escalate: #team-api, then database on-call.
```

**Why it matters / how it connects:** Runbooks reduce MTTR and make on-call less stressful for new team members.

---

## Part J - Planning and testing for reliability

### Capacity planning

**In simple words:** Capacity planning is making sure you have enough "seats" before the guests arrive, like a restaurant adding tables before a holiday.

**How it works:**
- Measure current usage and growth (organic growth + planned events like sales or launches).
- Find the limit of one unit (one pod handles 500 RPS at the SLO) with load tests.
- Required capacity = peak demand / capacity per unit, plus **headroom** (for example 30-50 percent) and **N+1 / N+2** redundancy (survive losing one zone).
- Use autoscaling (HPA, cluster autoscaler, Karpenter) for short-term changes, planning for long-term (quotas, reserved instances, database size).
- Forecast with `predict_linear` or trend analysis.

**Example:**
```text
Peak forecast = 12,000 RPS. One pod = 400 RPS at SLO latency.
Pods needed = 12,000 / 400 = 30. Add 30% headroom = 39. Across 3 zones, N+1 zone loss
-> each zone must handle 50% of traffic: 39 / 2 = 19.5 -> 20 pods per zone, 60 total.
```

**Why it matters / how it connects:** Saturation is a golden signal; capacity planning prevents it from becoming an outage.

### Load testing

**In simple words:** Load testing is a rehearsal before the big show - you send fake users to the system to see when it bends or breaks.

**How it works:**
- **Types:** smoke (tiny load, sanity), load (expected peak), stress (beyond peak until failure), spike (sudden jump), soak/endurance (normal load for hours, finds memory leaks), breakpoint (increase until it breaks).
- **Tools:** k6, JMeter, Gatling, Locust, Vegeta, Artillery.
- Define pass/fail **thresholds** from SLOs (p95 < 300 ms, errors < 1 percent).
- Test in a production-like environment, watch dashboards during the test, and run in CI for regressions.

**Example (k6):**
```javascript
import http from 'k6/http';
import { check, sleep } from 'k6';

export const options = {
  stages: [
    { duration: '1m', target: 50 },
    { duration: '3m', target: 50 },
    { duration: '1m', target: 0 },
  ],
  thresholds: {
    http_req_failed: ['rate<0.01'],
    http_req_duration: ['p(95)<300'],
  },
};

export default function () {
  const res = http.get('http://localhost:8080/');
  check(res, { 'status is 200': (r) => r.status === 200 });
  sleep(1);
}
```

**Why it matters / how it connects:** It gives real numbers for capacity planning and proves the system meets its SLO under load.

### Chaos engineering

**In simple words:** Chaos engineering is a fire drill for software: you break things on purpose, in a controlled way, to see if the system survives - better to find weak spots on a Tuesday afternoon than at 3 a.m. on Black Friday.

**How it works:**
- Steps: 1) define **steady state** (normal SLIs), 2) form a **hypothesis** ("if one pod dies, error rate stays under 0.1 percent"), 3) inject a fault, 4) observe, 5) learn and fix.
- Start small (**blast radius**), in staging, with an abort button; move to production carefully.
- Faults: kill pods/instances, add latency, drop packets, fill disk, fail a zone, break DNS, CPU stress.
- Tools: Chaos Mesh, LitmusChaos, Gremlin, AWS Fault Injection Service, Azure Chaos Studio, Chaos Monkey.
- **Game days:** planned team exercises that also test people, runbooks and alerts.

**Example (Chaos Mesh):**
```yaml
apiVersion: chaos-mesh.org/v1alpha1
kind: PodChaos
metadata:
  name: kill-one-api-pod
  namespace: chaos-testing
spec:
  action: pod-kill
  mode: one
  selector:
    namespaces: ["shop"]
    labelSelectors:
      app: api
```

**Why it matters / how it connects:** It verifies that HA, retries, alerts and runbooks actually work before a real failure.

### High availability (HA)

**In simple words:** High availability means no single broken part stops the service, like a plane with two engines.

**How it works:**
- Remove **single points of failure (SPOF)**: multiple replicas, multiple availability zones, load balancers, database replicas with automatic failover.
- Health checks and automatic failover; stateless app tiers; PodDisruptionBudgets and topology spread in Kubernetes.
- **Active-active** (all sites serve traffic) vs **active-passive** (standby takes over).
- Watch out for hidden shared dependencies (one DNS provider, one config service, one region).

**Example:**
```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: api-pdb
spec:
  minAvailable: 2
  selector:
    matchLabels:
      app: api
```

**Why it matters / how it connects:** HA protects against small, common failures (a node, a zone). DR protects against big, rare ones.

### Disaster recovery (DR), RTO and RPO

**In simple words:** DR is your plan for when the whole building burns down. **RTO** is how fast you must be open again. **RPO** is how much recent work you can afford to lose. If you back up your notebook every night, you can lose up to one day of notes (RPO = 24 hours).

**How it works:**
- **RTO (Recovery Time Objective):** maximum acceptable downtime after a disaster.
- **RPO (Recovery Point Objective):** maximum acceptable data loss, measured in time.
- DR strategies (cheapest/slowest to most expensive/fastest):

| Strategy | RTO | RPO | Cost |
|----------|-----|-----|------|
| Backup and restore | Hours to days | Hours | Low |
| Pilot light (core data replicated, servers off) | Tens of minutes to hours | Minutes | Medium-low |
| Warm standby (scaled-down copy running) | Minutes | Seconds to minutes | Medium-high |
| Multi-site active-active | Near zero | Near zero | High |

- Backups must be tested by **restoring** them. Follow the 3-2-1 rule (3 copies, 2 media types, 1 off-site), keep immutable copies against ransomware.
- Practise DR with regular drills.

**Example:** Database backups every 4 hours, restore takes 2 hours -> RPO = 4 hours, RTO is at least 2 hours plus detection and decision time.

**Why it matters / how it connects:** RTO and RPO decide the architecture and the budget. "We have backups" means nothing until a restore is tested.

---

## Part K - Reliability patterns

### Timeouts

**In simple words:** A timeout is deciding "if the pizza is not here in 45 minutes, I will cook something else" instead of waiting forever.

**How it works:**
- Every network call needs a timeout (connect + request). Without one, threads pile up and the caller fails too.
- Set from the dependency's latency (for example a bit above its p99).
- **Deadline propagation:** pass the remaining time budget down the call chain (gRPC deadlines) so inner calls do not keep working after the outer request has given up.

**Example:**
```python
import requests
resp = requests.get("https://api.example.com/items", timeout=(2, 5))  # 2s connect, 5s read
```

**Why it matters / how it connects:** Missing timeouts are a top cause of cascading failures.

### Retries with exponential backoff and jitter

**In simple words:** If a phone call fails, you try again - but you wait a bit longer each time, and not at the exact same moment as everybody else, so the line is not jammed.

**How it works:**
- Retry only **transient** errors (timeouts, 503, connection reset), not 400/401/404.
- Retry only **idempotent** operations, or use idempotency keys (for example for payments).
- **Exponential backoff:** wait 100 ms, 200 ms, 400 ms, 800 ms... with a maximum.
- **Jitter:** add randomness so thousands of clients do not retry at the same moment (thundering herd).
- Limit attempts (for example 3) and use a **retry budget** (retries max 10 percent of traffic). Retry at one layer only; retries at every layer multiply load.

**Example:**
```python
import random, time

def call_with_retry(fn, attempts=4, base=0.1, cap=2.0):
    for i in range(attempts):
        try:
            return fn()
        except TransientError:
            if i == attempts - 1:
                raise
            sleep = random.uniform(0, min(cap, base * (2 ** i)))  # "full jitter"
            time.sleep(sleep)
```

**Why it matters / how it connects:** Retries hide small glitches, but bad retries turn a small outage into a big one (retry storm).

### Circuit breaker

**In simple words:** Like the electrical breaker in your house: when there is a fault, it "trips" and stops the flow, protecting the rest of the house. After a while you try switching it back on.

**How it works:**
- **Closed:** calls flow normally; failures are counted.
- **Open:** after too many failures, calls fail fast (or use a fallback) without calling the dependency.
- **Half-open:** after a cool-down, a few test calls are allowed; success closes the breaker, failure opens it again.
- Libraries and tools: Resilience4j (Java), Polly (.NET), Envoy / Istio outlier detection.

**Example (Istio):**
```yaml
apiVersion: networking.istio.io/v1
kind: DestinationRule
metadata:
  name: payment
spec:
  host: payment.shop.svc.cluster.local
  trafficPolicy:
    connectionPool:
      http:
        http1MaxPendingRequests: 100
    outlierDetection:
      consecutive5xxErrors: 5
      interval: 10s
      baseEjectionTime: 30s
      maxEjectionPercent: 50
```

**Why it matters / how it connects:** It stops one sick dependency from taking down all its callers and gives it time to recover.

### Rate limiting and load shedding

**In simple words:** Rate limiting is the bouncer at a club door letting in only so many people per minute. Load shedding is politely turning people away when the club is full, so the people inside still have a good time.

**How it works:**
- Algorithms: **token bucket** (allows short bursts), leaky bucket, fixed window, sliding window.
- Apply per user, per API key, per IP, or globally. Return **HTTP 429** with a `Retry-After` header.
- **Load shedding:** when overloaded, drop low-priority requests first to protect critical ones.
- Places: API gateway, ingress (NGINX), service mesh, application.

**Example (ingress-nginx annotations):**
```yaml
metadata:
  annotations:
    nginx.ingress.kubernetes.io/limit-rps: "20"
    nginx.ingress.kubernetes.io/limit-burst-multiplier: "5"
```

**Why it matters / how it connects:** Protects the service from overload, abusive clients and retry storms.

### Graceful degradation

**In simple words:** When part of the system breaks, keep the core working with fewer features - like a restaurant that runs out of dessert but still serves main courses.

**How it works:**
- Return cached or default data when a non-critical dependency fails (for example, show generic recommendations).
- Use **feature flags** / kill switches to turn off expensive features under load.
- Make dependencies **soft** where possible (the page loads without the reviews widget).
- Related: **bulkheads** (separate pools of threads/connections so one bad dependency cannot use all of them), **fallbacks**, **static stability** (keep working with the last known good config).

**Example:**
```text
Recommendation service is down ->
  Product page shows "Popular items" from cache instead of personalized list.
  Checkout continues to work. SLI for checkout is not affected.
```

**Why it matters / how it connects:** Users get a slightly worse experience instead of an error page, which protects the SLO.

### Reliability patterns summary

| Pattern | Problem it solves | Watch out for |
|---------|-------------------|---------------|
| Timeout | Waiting forever, thread exhaustion | Too long = slow failure; too short = false failures |
| Retry + backoff + jitter | Transient failures | Retry storms; non-idempotent calls |
| Circuit breaker | Cascading failure from a sick dependency | Needs a fallback; tuning thresholds |
| Rate limiting | Overload, abuse | Fair limits per client; return 429 |
| Load shedding | Overload of the whole service | Decide what is low priority |
| Bulkhead | One dependency using all resources | More pools to manage |
| Graceful degradation | Total failure when part fails | Must be tested |
| Health checks + failover | Dead instances getting traffic | Liveness checks too strict can cause restart loops |

---

**Next:** practise everything in [02-Labs-and-Practice.md](02-Labs-and-Practice.md).
