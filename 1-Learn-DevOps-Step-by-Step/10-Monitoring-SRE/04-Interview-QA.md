# 04 - Interview Questions and Answers: Monitoring, Observability and SRE

50 questions, from easy to hard. Questions 41-50 are scenarios.

**How to use:** read the question, cover the answer, say your own answer out loud (about 1 minute), then compare. The "Answer (say this)" part is written in first person so you can practise speaking it.

---

### Q1. What is monitoring and why do we need it?

**Answer (say this):** Monitoring is collecting and watching data about a system - like request rate, error rate, latency, CPU and disk - and alerting people when something goes outside normal limits. We need it for three main reasons. First, to detect problems before users report them, which reduces downtime. Second, to understand trends, for example traffic growth, so we can plan capacity. Third, to verify that changes like deployments did not make things worse. Without monitoring, a team is effectively flying blind and learns about outages from customers or social media, which is slow and damages trust.

**Key points:**
- Detect problems early (lower MTTD)
- Trends and capacity planning
- Verify changes and releases
- Basis for alerting, dashboards and SLOs

**Follow-up:** What do you monitor first for a new web service? - The four golden signals: latency, traffic, errors and saturation, plus an external uptime check.

---

### Q2. What is the difference between monitoring and observability?

**Answer (say this):** Monitoring tells me **that** something is wrong; observability helps me understand **why**. Monitoring is based on questions I know in advance, like "is CPU high?" or "is the error rate above 5 percent?", with predefined dashboards and alerts. Observability is a property of the system: how well I can understand its internal state from its outputs, even for problems I never predicted. That needs rich, connected telemetry - metrics, logs and traces with shared context such as trace IDs, service names and versions - so I can slice the data and ask new questions. In practice, monitoring is a part of observability, and I need both: monitoring to get alerted, observability to debug quickly.

**Key points:**
- Monitoring = known unknowns; observability = unknown unknowns
- Observability needs high-context, correlated data
- They complement each other

**Follow-up:** How do you make a system more observable? - Instrument it with OpenTelemetry, use structured logs with trace IDs, add useful labels like version and region, and link metrics, logs and traces in one tool.

---

### Q3. What are the three pillars of observability?

**Answer (say this):** The three pillars are metrics, logs and traces. Metrics are numeric values over time with labels, like requests per second; they are cheap to store and great for dashboards and alerts. Logs are timestamped records of events, ideally structured as JSON; they give the detailed context of what happened, but they are expensive at scale. Traces follow a single request across many services as a tree of spans, so they show where time is spent and which dependency failed. A typical debugging flow is: a metric alert fires, a trace shows which service is slow, and logs for that trace show the exact error. Some people also add profiling and events as extra pillars.

**Key points:**
- Metrics: cheap, aggregated, for alerts
- Logs: detailed, expensive
- Traces: request path and latency breakdown
- Correlate with shared IDs and labels

**Follow-up:** Which is the most important? - For alerting, metrics; for debugging, it depends. The real value comes from connecting all three.

---

### Q4. Explain the Prometheus metric types.

**Answer (say this):** There are four main types. A **counter** only goes up, or resets to zero when the process restarts - for example total requests. I always use `rate()` or `increase()` on counters. A **gauge** can go up and down, like memory usage or queue length. A **histogram** counts observations into buckets and also exposes a sum and a count, so I can calculate percentiles on the server with `histogram_quantile()`, and I can aggregate across instances. A **summary** calculates quantiles in the client, which is precise per instance, but you cannot correctly aggregate those quantiles across instances. That is why I usually prefer histograms. Newer Prometheus versions also support native histograms with dynamic buckets.

**Key points:**
- Counter: only up, use `rate()`
- Gauge: up and down
- Histogram: buckets, aggregatable, `histogram_quantile`
- Summary: client-side quantiles, not aggregatable

**Follow-up:** What is a common mistake with counters? - Using `rate()` after `sum()`. You must apply `rate()` first, then `sum()`, or counter resets from restarts break the result.

---

### Q5. What are the four golden signals?

**Answer (say this):** The four golden signals come from the Google SRE book and are the minimum I would monitor for any user-facing service. **Latency** is how long requests take, and I track successful and failed requests separately, because a fast error can make latency look good. **Traffic** is the demand, like requests per second. **Errors** is the rate of failed requests, including explicit 5xx and wrong or too-slow responses if the policy says so. **Saturation** is how "full" the service is - CPU, memory, connection pools, queue length - and it often warns me before a failure happens. If I can only build one dashboard for a service, it shows these four.

**Key points:**
- Latency, Traffic, Errors, Saturation
- Separate latency of success vs errors
- Saturation is a leading indicator

**Follow-up:** How do you measure saturation for a web app? - Look at the most constrained resource: thread or connection pool usage, queue depth, CPU throttling, or memory close to the container limit.

---

### Q6. What are the RED and USE methods, and when do you use each?

**Answer (say this):** RED is for **services**: Rate, Errors and Duration - requests per second, failed requests, and the latency distribution. It is perfect for microservices and APIs, and it gives every team the same standard dashboard. USE is for **resources**: Utilization, Saturation and Errors - for example CPU busy percent, run-queue length, and disk or network errors. I use USE for hosts, disks, network and databases at the infrastructure level. Together they cover the stack: RED tells me if users are affected, USE helps me find which resource is the bottleneck. The four golden signals are basically RED plus saturation.

**Key points:**
- RED = Rate, Errors, Duration (services)
- USE = Utilization, Saturation, Errors (resources)
- Use both: RED for symptoms, USE for causes

**Follow-up:** Give a USE example for a disk. - Utilization: percent time the disk is busy; saturation: I/O queue length or wait time; errors: device error count.

---

### Q7. Why do we use percentiles instead of averages for latency?

**Answer (say this):** Averages hide the bad experiences. If 99 requests take 10 milliseconds and one takes 10 seconds, the average is about 110 milliseconds, which looks fine, but one user waited 10 seconds. Percentiles show the distribution: p50 is the typical user, p95 and p99 show the unlucky users in the tail. At scale, the tail affects many real people, and in microservices one page often calls many backends, so the chance of hitting a slow backend is high. I also remember that you cannot average percentiles across servers; with Prometheus I aggregate histogram buckets first and then calculate the quantile.

**Key points:**
- Averages hide outliers
- p95/p99 = tail latency
- Fan-out makes tail latency more important
- Aggregate buckets, then `histogram_quantile`

**Follow-up:** Why not just use p100 (max)? - The max is very noisy and dominated by one-off events like GC pauses; p99 or p99.9 is a more stable target.

---

### Q8. Describe the Prometheus architecture.

**Answer (say this):** The center is the Prometheus server. It uses service discovery to find targets, for example from the Kubernetes API, then scrapes their `/metrics` HTTP endpoints at a fixed interval and stores samples in its local time series database. It also evaluates recording rules and alerting rules. Firing alerts go to Alertmanager, which deduplicates, groups, routes and silences them, and sends notifications to Slack, PagerDuty or email. Targets are either applications instrumented with a client library or exporters, like node-exporter, that translate other systems' stats. For short-lived batch jobs there is the Pushgateway. Grafana queries Prometheus with PromQL for dashboards. For long-term storage and a global view, we add Thanos or Mimir via remote write.

**Key points:**
- Server: service discovery, scrape, TSDB, rules, API
- Exporters and client libraries expose `/metrics`
- Alertmanager handles notifications
- Grafana for visualisation; Thanos/Mimir for scale

**Follow-up:** Where are alert rules evaluated? - In Prometheus. Alertmanager only receives firing alerts and handles notification logic.

---

### Q9. Why does Prometheus use a pull model? What about push?

**Answer (say this):** With pull, Prometheus decides when and what to scrape. That gives some nice properties: the `up` metric tells me automatically if a target is down, a misbehaving app cannot flood the server, I can open `/metrics` in a browser to debug, and I can run a second Prometheus for testing without changing the apps. The downsides are that targets must be reachable from Prometheus, which is hard across NAT or firewalls, and short-lived jobs may finish before they are scraped. For batch jobs I use the Pushgateway, but only for service-level batch results, not as a general push proxy. For other push needs I use Prometheus agent mode or the OpenTelemetry Collector with remote write or OTLP.

**Key points:**
- Pull gives free health checks (`up`) and control
- Problems: network reachability, short-lived jobs
- Pushgateway only for batch jobs
- Agent mode / remote write / OTLP for push-style setups

**Follow-up:** What is a risk of the Pushgateway? - It becomes a single point of failure and keeps old metrics forever unless you delete them, so a dead job can look alive.

---

### Q10. What is an exporter? Give examples.

**Answer (say this):** An exporter is a small program that reads metrics from a system that does not speak the Prometheus format, and exposes them on a `/metrics` endpoint for Prometheus to scrape. The most common is node-exporter for Linux host metrics like CPU, memory, disk and network on port 9100. Others are blackbox-exporter for probing HTTP, TCP, DNS and TLS from the outside, kube-state-metrics for the state of Kubernetes objects such as deployments and pods, cAdvisor for container resources, and database exporters for MySQL or PostgreSQL. For my own applications I do not use an exporter; I instrument the code directly with a Prometheus or OpenTelemetry client library.

**Key points:**
- Translator to Prometheus format
- node-exporter, blackbox, kube-state-metrics, cAdvisor, DB exporters
- Own apps: client library instrumentation

**Follow-up:** What is the difference between cAdvisor and kube-state-metrics? - cAdvisor measures actual resource usage of containers; kube-state-metrics reports desired and current state of Kubernetes objects from the API, like replica counts.

---

### Q11. How does Prometheus discover targets in Kubernetes?

**Answer (say this):** Prometheus has built-in Kubernetes service discovery. It talks to the Kubernetes API and can discover nodes, pods, services, endpoints, endpoint slices and ingresses. Each discovered target comes with metadata labels such as namespace, pod name and annotations. I then use relabel configs to keep only the targets I want and to copy useful metadata into labels. In most real clusters I use the Prometheus Operator, usually through the kube-prometheus-stack Helm chart. There I create a `ServiceMonitor` or `PodMonitor` object that selects services by label, and the operator generates the scrape config. A common mistake is that the ServiceMonitor is missing the label that the Prometheus resource selects, for example `release`, so nothing gets scraped.

**Key points:**
- `kubernetes_sd_configs` roles: node, pod, service, endpoints, ingress
- `__meta_*` labels + relabeling
- Operator: ServiceMonitor / PodMonitor / PrometheusRule
- Check selector labels and port names

**Follow-up:** How do you debug a missing target? - Check the Targets and Service Discovery pages in the Prometheus UI, the ServiceMonitor labels and namespace selector, and that the endpoint port name matches the Service.

---

### Q12. What is the difference between rate, irate and increase? Write a query for error rate and p95 latency.

**Answer (say this):** All three work on counters and handle resets. `rate()` gives the average per-second increase over the whole range, so it is smooth and best for alerts and most graphs. `irate()` uses only the last two samples, so it reacts fast but is very spiky - fine for zoomed-in graphs, bad for alerts. `increase()` gives the total increase over the range, which is basically rate times the window length. The range should be at least four times the scrape interval. For the error ratio I write `sum(rate(http_requests_total{code=~"5.."}[5m])) / sum(rate(http_requests_total[5m]))`. For p95 latency: `histogram_quantile(0.95, sum by (le) (rate(http_request_duration_seconds_bucket[5m])))` - keeping the `le` label is essential.

**Key points:**
- `rate`: smooth average, alerts
- `irate`: last two samples, spiky
- `increase`: total over window
- Rate first, then sum; keep `le` for quantiles

**Follow-up:** Why might `increase()` return a non-integer? - Prometheus extrapolates to the edges of the window, so the result is an estimate, not an exact count.

---

### Q13. What are recording rules and why use them?

**Answer (say this):** Recording rules pre-calculate PromQL expressions at regular intervals and store the result as new time series. I use them for three reasons. First, performance: heavy dashboard queries that aggregate thousands of series become a simple lookup, so dashboards load fast. Second, simpler and consistent alerts: for example, SLO burn-rate alerts reuse recorded error ratios over several windows. Third, federation and long-term storage: I can send only aggregated series to a global system. I follow the naming convention `level:metric:operations`, like `job:http_requests:rate5m`. I also validate them with `promtool check rules` in CI.

**Key points:**
- Pre-compute expensive queries
- Faster dashboards, simpler alerts
- Naming: `level:metric:operations`
- Validate with promtool

**Follow-up:** Any downside? - They add series and evaluation load, and a rule recorded with the wrong labels can hide detail, so record only what you need.

---

### Q14. What is cardinality and why is it a problem?

**Answer (say this):** Cardinality is the number of unique time series. Every unique combination of metric name and label values is a separate series. The total is roughly the product of the number of values of each label, so it grows very fast. High cardinality increases memory use, slows queries and can crash Prometheus with out-of-memory errors, and in hosted systems it increases cost a lot. The usual cause is an unbounded label like user ID, email, request ID or full URL path with IDs. To fix it, I remove those labels in code, use route templates like `/users/:id`, drop labels or metrics with `metric_relabel_configs`, set `sample_limit` on scrape jobs, and put high-cardinality details in logs or traces instead.

**Key points:**
- Series = product of label values
- Causes memory blow-up and slow queries
- Never use unbounded label values
- Find with TSDB status page; fix with relabeling and code changes

**Follow-up:** How do you find the worst metrics? - Use the Prometheus TSDB Status page or `topk(10, count by (__name__) ({__name__=~".+"}))`.

---

### Q15. What does Alertmanager do? Explain grouping, routing, inhibition and silences.

**Answer (say this):** Prometheus decides when an alert fires; Alertmanager decides who gets notified and how. It first deduplicates alerts, for example from two HA Prometheus replicas. **Grouping** combines related alerts into one notification using `group_by` labels like alertname and cluster, with `group_wait`, `group_interval` and `repeat_interval` controlling timing - so 100 failing pods become one message. **Routing** is a tree of matchers that sends alerts to receivers, for example `severity="page"` to PagerDuty and `team="db"` to the database channel. **Inhibition** mutes less important alerts when a more important one fires, like muting all service alerts when the whole cluster is unreachable. **Silences** are temporary mutes with an expiry and a comment, used for maintenance or known issues.

**Key points:**
- Dedup, group, route, inhibit, silence
- `group_by`, `group_wait`, `group_interval`, `repeat_interval`
- Routing tree with matchers and `continue`
- Run Alertmanager as a cluster for HA

**Follow-up:** Silence vs inhibition? - A silence is manual and time-limited; inhibition is an automatic rule based on another alert firing.

---

### Q16. How do you scale Prometheus and make it highly available?

**Answer (say this):** One Prometheus is a single node with local storage, so for HA I run two identical replicas scraping the same targets, and Alertmanager deduplicates their alerts. For scale, I split by function or cluster - typically one Prometheus per Kubernetes cluster - and shard very large jobs. For long-term retention and a global view across clusters, I use Thanos, Grafana Mimir, Cortex or VictoriaMetrics. Thanos uses a sidecar that uploads blocks to object storage plus a global querier; Mimir receives data via remote write. I keep alert evaluation as local as possible so alerts work even if the central system is down. And I control cardinality, because that is usually the real limit, not CPU.

**Key points:**
- HA pair + Alertmanager dedup
- Functional sharding per cluster/team
- Thanos/Mimir/Cortex/VictoriaMetrics for long-term + global
- External labels (`cluster`, `region`) and local alerting

**Follow-up:** What is federation? - A higher Prometheus scrapes selected, usually aggregated, series from lower ones via `/federate`. It is fine for aggregates, not for copying all data.

---

### Q17. What makes a good Grafana dashboard?

**Answer (say this):** A good dashboard answers a specific question fast. I start with an overview dashboard showing the golden signals and SLO status for each service, then link to drill-down dashboards per service and per resource. I put the most important panels at the top left, use consistent units and colors, and show percentiles rather than averages. I use template variables like environment, cluster and service so one dashboard works everywhere, and I use `$__rate_interval` in rate queries. Every dashboard has an owner and links to runbooks. I manage dashboards as code - JSON provisioning, Terraform or Jsonnet - so they are versioned and reviewed. And I delete dashboards nobody uses.

**Key points:**
- Overview -> drill-down structure
- Golden signals and SLOs first
- Variables, consistent units, percentiles
- Dashboards as code

**Follow-up:** Should you alert from Grafana or Prometheus? - Either works. Many teams keep alert rules in Prometheus or Mimir so they are versioned with the metrics and work without Grafana.

---

### Q18. What is structured logging and why is it important?

**Answer (say this):** Structured logging means writing logs as key-value data, usually JSON, instead of free text. Each line has consistent fields like timestamp, level, service, message, trace ID and request details. This makes logs easy to search, filter and aggregate - for example "all errors for order service in region X with duration over one second" - and lets me create log-based metrics. Including the trace ID connects logs to traces. In containers I log to standard output and let the platform collect the logs. I also make sure we never log secrets, tokens or personal data, and that we use log levels consistently so we can drop debug logs in production.

**Key points:**
- JSON key-value, consistent fields
- Easy query and aggregation
- Include `trace_id`
- Log to stdout; no secrets or personal data

**Follow-up:** How do you handle logs from a legacy app that writes plain text? - Parse them at the agent with a regex or multiline parser in Fluent Bit, and plan to move the app to structured logging.

---

### Q19. Compare the ELK stack with Grafana Loki. How do you manage log retention?

**Answer (say this):** ELK is Elasticsearch, Logstash and Kibana; often Fluent Bit or Fluentd replaces Logstash. Elasticsearch builds a full-text index on log content, so search is very powerful and fast, but it needs a lot of CPU, memory and disk. Loki indexes only a small set of labels, like namespace and app, and stores the log content compressed in object storage. It is much cheaper and simpler to operate, and searching works by selecting streams with labels and then filtering text, with LogQL. For retention, I set different periods per log type - for example debug a few days, application logs 2 to 4 weeks, audit logs a year or more - and use hot, warm and cold tiers, through ILM in Elasticsearch or the compactor retention in Loki.

**Key points:**
- ELK: full-text index, powerful, expensive
- Loki: label index, cheap, object storage
- Keep Loki labels low-cardinality
- Retention per log type; tiered storage

**Follow-up:** When would you choose Elasticsearch? - When you need heavy full-text search and analytics, such as security investigations, and can afford the cost.

---

### Q20. How do you collect logs in Kubernetes?

**Answer (say this):** Containers write to stdout and stderr, and the container runtime stores those logs on the node under `/var/log/containers`. Those files are deleted when the pod is removed, so I need a central system. The standard pattern is a log agent running as a DaemonSet on every node - usually Fluent Bit, or Grafana Alloy, Vector or the OpenTelemetry Collector. It tails the log files, parses them, enriches each record with Kubernetes metadata like namespace, pod and labels, filters out noise, and ships them to a backend such as Loki, Elasticsearch or a cloud log service. I configure buffering so logs survive backend outages, and I set resource limits on the agent. The sidecar pattern is used only for special cases, like apps that write only to files.

**Key points:**
- stdout/stderr -> node files -> DaemonSet agent
- Parse, enrich with Kubernetes metadata, filter, ship
- Buffering and backpressure
- Sidecar only for special cases

**Follow-up:** Fluent Bit vs Fluentd? - Fluent Bit is lightweight and written in C, ideal as a node agent; Fluentd is heavier with more plugins, often used as a central aggregator.

---

### Q21. What is distributed tracing? Explain spans, context propagation and sampling.

**Answer (say this):** Distributed tracing follows one request through all the services it touches. A **trace** has a unique trace ID and is made of **spans**; each span is one operation, like an HTTP call or a database query, with a start time, duration, attributes, status and a parent span. **Context propagation** passes the trace ID and parent span ID between services, usually in the W3C `traceparent` HTTP header, so the backend can build the full tree. Because tracing every request is expensive, we use **sampling**. Head sampling decides at the start, for example keep 10 percent. Tail sampling decides after the trace completes, so I can keep all errors and slow requests and only a small share of normal ones; this needs a collector that buffers spans.

**Key points:**
- Trace = tree of spans with one trace ID
- `traceparent` header for propagation
- Head vs tail sampling
- Shows which hop is slow

**Follow-up:** What breaks context propagation? - A service or proxy that does not forward the headers, or asynchronous work like queues where the context is not added to the message.

---

### Q22. What is OpenTelemetry and why use the OpenTelemetry Collector?

**Answer (say this):** OpenTelemetry is a CNCF open standard for generating and sending telemetry - traces, metrics and logs. It provides APIs, SDKs for many languages, auto-instrumentation agents, semantic conventions for attribute names, and a protocol called OTLP. The big benefit is vendor neutrality: I instrument the code once and can send the data to Jaeger, Tempo, Prometheus or any commercial tool. The Collector is a separate service with pipelines of receivers, processors and exporters. I use it to batch data, limit memory, add or remove attributes, remove sensitive data, do tail sampling, and send to one or more backends. It also means application config stays simple: apps send OTLP to a local collector, and I change backends without redeploying apps.

**Key points:**
- Standard APIs, SDKs, auto-instrumentation, OTLP
- Vendor-neutral, avoids lock-in
- Collector: receivers -> processors -> exporters
- Batching, filtering, tail sampling, multiple backends

**Follow-up:** Agent vs gateway Collector? - An agent runs next to the app (sidecar or DaemonSet) for local collection; a gateway is a central pool for heavy processing like tail sampling.

---

### Q23. What is synthetic monitoring and how is it different from real user monitoring?

**Answer (say this):** Synthetic monitoring uses scripts that act like users and run on a schedule from different locations - for example an HTTP check every minute, a TLS expiry check, or a browser script that logs in and adds an item to the cart. It is blackbox monitoring: it sees the system from outside, including DNS, CDN, load balancers and certificates. Its big advantage is that it works even when there is no real traffic, like at night, and it gives a consistent baseline. Real User Monitoring measures what actual users experience in their browsers or apps, such as page load time and JavaScript errors. It is more realistic but needs traffic. I use both: synthetics for fast detection and uptime SLIs, RUM for real experience.

**Key points:**
- Scripted, scheduled, from many locations
- Catches DNS/TLS/CDN issues and low-traffic outages
- RUM = real users' experience
- Tools: blackbox-exporter, Checkly, Grafana Synthetic Monitoring, Playwright

**Follow-up:** What is a risk of synthetic checks? - They only test the paths you script, and their traffic can pollute business metrics if it is not tagged.

---

### Q24. What makes a good alert?

**Answer (say this):** A good alert is urgent, actionable and tells me about real user impact. I page on **symptoms** - like high error rate, high latency, or fast SLO error-budget burn - not on causes like high CPU, because high CPU may not hurt anyone. Every alert has a clear summary, a severity, an owning team and a runbook link explaining what to check and how to mitigate. I use a `for` duration to avoid flapping, and I route non-urgent issues to tickets instead of the pager. I also test alert rules with `promtool` and review alerts regularly: if an alert fires and nobody needs to act, I change it or delete it. The goal is that every page is worth waking up for.

**Key points:**
- Symptom-based, actionable, urgent
- Severity, owner, runbook link
- `for` to avoid flapping
- Page vs ticket; regular review

**Follow-up:** Should you ever alert on causes? - Yes, as tickets or for things that will certainly cause impact soon, like a disk predicted to be full in four hours or a certificate expiring.

---

### Q25. What is alert fatigue and how do you reduce it?

**Answer (say this):** Alert fatigue happens when on-call engineers get so many alerts, many of them false or not actionable, that they start ignoring them - and then they miss the real incident. It also causes burnout. To reduce it, I first measure: which alerts fire most, and how many led to real action. Then I delete or downgrade alerts that are not actionable, move cause-based alerts to tickets or dashboards, and replace many threshold alerts with SLO burn-rate alerts. In Alertmanager I improve grouping and add inhibition rules, so one root cause produces one notification. I add `for` durations and fix flapping thresholds. Finally, I make it a habit: review pages every week and track pages per on-call shift.

**Key points:**
- Too many non-actionable alerts -> ignored alerts
- Measure, delete, downgrade
- SLO burn-rate alerts
- Grouping, inhibition, `for`
- Weekly review

**Follow-up:** What is a healthy number of pages? - A common guideline is at most about two incidents per 12-hour shift, so there is time to handle each one properly and do follow-up.

---

### Q26. What is SRE and how is it different from DevOps?

**Answer (say this):** SRE, Site Reliability Engineering, started at Google. It applies software engineering to operations: SREs automate operations work and use measurable goals to manage reliability. Core practices are SLOs and error budgets, limiting toil, blameless postmortems, on-call and incident response, and capacity planning. DevOps is a broader culture and set of practices about breaking down the wall between development and operations - shared ownership, automation, CI/CD and fast feedback. I see them as complementary: DevOps describes **what** we want, and SRE is one concrete **way** to implement it, with specific numbers and rules. A common phrase is "class SRE implements interface DevOps".

**Key points:**
- SRE = engineering approach to operations
- SLOs, error budgets, toil limits, postmortems
- DevOps = culture and practices
- Complementary, not competing

**Follow-up:** Does a company need a separate SRE team? - Not always. Some embed SRE practices in product teams; others have a central SRE team that sets standards and supports critical services.

---

### Q27. Explain SLI, SLO and SLA with an example.

**Answer (say this):** An **SLI** is a measurement of how users experience the service, best expressed as good events divided by valid events. For example, the percentage of checkout requests that return a non-5xx response in under 500 milliseconds. An **SLO** is the target for that SLI over a time window, like "99.9 percent of checkout requests are good over a rolling 28 days". It is an internal goal agreed between engineering and product. An **SLA** is an external contract with customers that includes consequences, like service credits, if it is missed - for example 99.5 percent monthly. The SLA is always looser than the SLO, so we get a warning and can react before we owe customers money. Think of pizza delivery: SLI is delivery time, SLO is "99 percent within 30 minutes", SLA is "late pizza is free".

**Key points:**
- SLI = measurement (good / valid)
- SLO = target + window
- SLA = contract + penalty, looser than SLO
- Measure close to the user

**Follow-up:** Why not set the SLO to 100 percent? - It is impossible and extremely expensive, users cannot tell the difference beyond a point, and it would leave no room for releases or change.

---

### Q28. How much downtime does 99.9 percent allow? How do dependencies affect availability?

**Answer (say this):** The formula is downtime equals one minus the SLO, times the window. For 99.9 percent over 30 days: 30 days is 43,200 minutes, times 0.001, equals 43.2 minutes a month, or about 8.76 hours a year. 99.99 percent is about 4.3 minutes a month, and 99.95 percent is about 21.6 minutes. Each extra nine is ten times less downtime and usually much more cost. For dependencies in series, availabilities multiply: if my service needs three dependencies at 99.9 percent each, the best I can get is about 99.7 percent. So I cannot promise more than my critical dependencies give me, unless I add redundancy, caching or graceful degradation. Independent redundant copies improve availability: two 99 percent replicas give 99.99 percent in theory.

**Key points:**
- Downtime = (1 - SLO) x window
- 99.9% = 43.2 min/30 days; 99.99% = 4.32 min
- Series: multiply; parallel: 1 - product of failure rates
- Hard dependencies limit your SLO

**Follow-up:** Why is the parallel number only theoretical? - Replicas often share failure causes, like the same bad deploy, region or config, so failures are not independent.

---

### Q29. What is an error budget and an error budget policy?

**Answer (say this):** The error budget is one minus the SLO - the amount of unreliability we are allowed in the window. With a 99.9 percent SLO and 10 million requests a month, we can fail 10,000 requests. The budget turns reliability into a shared, objective number: while we have budget, teams can ship features fast, run experiments and do risky maintenance; when the budget is spent, reliability work takes priority. The **error budget policy** is the written agreement, signed by engineering and product before any crisis, that says what happens at each level. For example: below 25 percent remaining, extra review for risky changes; budget exhausted, freeze feature releases except critical fixes until the SLI recovers; any single incident using more than 20 percent of the budget needs a postmortem.

**Key points:**
- Budget = 1 - SLO
- Balances speed vs stability
- Policy agreed in advance
- Freeze rules, postmortem triggers, escalation path

**Follow-up:** What if the budget is never used? - The SLO may be too loose, or the team is too cautious; you can ship faster or take more risks, or tighten the SLO if users need it.

---

### Q30. What are burn-rate alerts and why are multi-window alerts recommended?

**Answer (say this):** Burn rate is how fast we are using the error budget compared with the allowed speed. It is the current error ratio divided by one minus the SLO. A burn rate of 1 uses exactly the whole budget by the end of the window; a burn rate of 14.4 on a 30-day window uses 2 percent of the budget in one hour and would empty it in about two days. Simple threshold alerts are either too noisy or too slow. The Google SRE Workbook recommends multi-window, multi-burn-rate alerts: page if the burn rate is above 14.4 over both 1 hour and 5 minutes, or above 6 over 6 hours and 30 minutes; open a ticket for a burn rate of 1 over 3 days. The long window shows the problem is significant; the short window makes the alert stop quickly after the fix.

**Key points:**
- Burn rate = error ratio / (1 - SLO)
- 14.4 (1h & 5m), 6 (6h & 30m) page; 1 (3d & 6h) ticket
- High precision and fast reset
- Catches both fast outages and slow leaks

**Follow-up:** How do you implement it in Prometheus? - With recording rules for the error ratio over each window and an alert that combines them with `and` / `or`; tools like Sloth or Pyrra generate these rules.

---

### Q31. What is toil and how do you reduce it?

**Answer (say this):** Toil is operational work that is manual, repetitive, automatable, interrupt-driven, has no lasting value, and grows as the service grows. Examples are manually restarting a stuck process every night, resizing disks by hand, or processing routine access requests. Meetings and design work are not toil. Toil is dangerous because it scales with the business and leaves no time for engineering improvements, and it burns people out. To reduce it, I first measure it - for example by tagging tickets or doing short surveys. Then I prioritize by time spent and automate the biggest items, build self-service tools, and fix root causes, like fixing the memory leak instead of restarting. A common SRE target is to keep toil below 50 percent of the team's time.

**Key points:**
- Manual, repetitive, automatable, no lasting value, scales linearly
- Measure, prioritize, automate
- Fix root causes, self-service
- Cap at about 50 percent

**Follow-up:** Is all automation worth it? - No. I compare the time saved over a year with the cost to build and maintain it, and prioritize the most frequent or risky tasks.

---

### Q32. Explain MTTD, MTTA, MTTR and MTBF.

**Answer (say this):** These measure the incident lifecycle. MTTD, mean time to detect, is from the start of impact to when we know about it - improved by better SLIs, synthetic checks and burn-rate alerts. MTTA, mean time to acknowledge, is from the alert to a human responding - improved by good on-call routing and less noise. MTTR usually means mean time to recover or restore: from the start of impact until users are fine again - improved by runbooks, fast rollbacks, feature flags and automation. MTBF, mean time between failures, measures how often things break - improved by testing, design and redundancy. Availability is roughly MTBF divided by MTBF plus MTTR, and in my experience reducing MTTR is often the fastest way to improve availability. I always clarify which "R" a team means.

**Key points:**
- MTTD: detect; MTTA: acknowledge; MTTR: restore; MTBF: between failures
- Availability = MTBF / (MTBF + MTTR)
- Lower MTTR is often cheapest
- Define terms clearly

**Follow-up:** What are the limits of these averages? - Incidents are few and very different, so averages are noisy; I look at the distribution and at individual incidents too.

---

### Q33. What does a healthy on-call setup look like?

**Answer (say this):** A healthy on-call has a clear rotation, usually one week, with a primary and a secondary, and an escalation policy if no one acknowledges within a few minutes. If the team is in several time zones, follow-the-sun avoids night shifts. Every alert that pages is actionable and has a runbook, and the number of pages is low - roughly two incidents per shift at most. There is a handover at the end of each shift with open issues and noisy alerts, and a weekly review of all pages to fix or remove bad alerts. People are trained before joining the rotation, often by shadowing. On-call work is recognized with compensation or time off. And the developers who build a service share its on-call, so they feel the pain and fix it.

**Key points:**
- Rotation, primary/secondary, escalation
- Few, actionable pages with runbooks
- Handover and weekly review
- Training, compensation, shared ownership

**Follow-up:** How do you measure on-call health? - Pages per shift, percentage of night pages, percentage of actionable pages, MTTA, and regular surveys of the on-call engineers.

---

### Q34. How do you run incident management? What are the roles and severity levels?

**Answer (say this):** First I make sure incidents are declared early and given a severity - for example SEV1 for a critical outage affecting many users or revenue, SEV2 for major degradation, SEV3 for minor issues with a workaround. For SEV1 and SEV2 we assign roles. The **incident commander** coordinates, makes decisions and delegates, but does not debug. The **operations or technical lead** investigates and applies fixes. The **communications lead** updates the status page and stakeholders at regular intervals. A **scribe** records the timeline. We use one incident channel and a call. Our first priority is to **mitigate** - roll back, fail over, turn off a feature flag, scale up - and find the root cause later. After resolution we hold a blameless postmortem and track the action items.

**Key points:**
- Declare early, set severity
- IC, ops lead, comms lead, scribe
- Mitigate first, root cause later
- Regular communication, then postmortem

**Follow-up:** What should a status update contain? - The current impact, what we are doing now, and when the next update will be - in plain language, even if there is no news.

---

### Q35. What is a blameless postmortem? How do you use the 5 Whys?

**Answer (say this):** A postmortem is a written review after an incident that explains what happened, the impact, the timeline, the contributing factors, and the actions to prevent it or reduce its impact next time. Blameless means we assume people acted with good intentions based on the information they had, and we look for the system weaknesses that allowed the mistake - missing tests, unclear tooling, risky defaults - instead of punishing a person. That makes people share honest details, which leads to better fixes. The 5 Whys is a simple technique: start from the problem and keep asking "why" until you reach a process or system cause you can change. Real incidents usually have several causes, so I branch the analysis. Every action item must be specific, have an owner and a due date, and be tracked.

**Key points:**
- Summary, impact, timeline, causes, actions, lessons
- Focus on systems, not people
- 5 Whys, branched for multiple causes
- Owned, dated, tracked action items

**Follow-up:** What is a bad action item? - "Be more careful" - it is vague, depends on human memory and cannot be verified. A good one is "add a CI check that blocks X, owner Y, due date Z".

---

### Q36. How do you do capacity planning and load testing?

**Answer (say this):** For capacity planning I start with data: current peak usage of key resources and traffic, the growth trend, and known events like product launches or sales. Then I find the capacity of one unit with load tests - for example one pod handles 400 requests per second while staying within the latency SLO. Required capacity is peak demand divided by unit capacity, plus headroom, often 30 to 50 percent, plus redundancy so we survive losing a zone, N plus one. Autoscaling handles short-term changes, but I still plan quotas, database size and reservations. For load tests I use tools like k6, JMeter, Gatling or Locust, with thresholds based on the SLO, and I run different types: load, stress, spike and soak tests, in a production-like environment.

**Key points:**
- Measure usage, growth, events
- Unit capacity from load tests at SLO latency
- Headroom + N+1
- Load, stress, spike, soak tests with SLO thresholds

**Follow-up:** What does a soak test find? - Problems that appear over time, like memory leaks, connection leaks, growing queues or disk filling up.

---

### Q37. What is chaos engineering? How do you start safely?

**Answer (say this):** Chaos engineering is running controlled experiments that inject failures into a system to find weaknesses before they cause real outages. The process is: define the steady state using SLIs, form a hypothesis like "if one pod of the payment service is killed, the error rate stays below 0.1 percent", inject the failure, observe, and fix whatever surprised us. To start safely, I begin in staging with a small blast radius, have a clear abort plan, inform the people involved, and make sure monitoring is good enough to see the effect. Then I move carefully to production with limited scope. Typical experiments are killing pods, adding network latency, failing a dependency or a zone. Tools include Chaos Mesh, LitmusChaos, Gremlin and AWS Fault Injection Service. Game days test people and runbooks too.

**Key points:**
- Steady state, hypothesis, inject, observe, learn
- Small blast radius, abort plan
- Staging first, then production carefully
- Chaos Mesh, LitmusChaos, Gremlin, AWS FIS; game days

**Follow-up:** When should you not do chaos experiments? - When the system has no basic monitoring, no redundancy, or during known risky periods; fix the obvious gaps first.

---

### Q38. What is the difference between high availability and disaster recovery? Explain RTO and RPO.

**Answer (say this):** High availability is designing the system to keep running through common, small failures - a server, a pod or an availability zone - with redundancy, health checks, load balancing and automatic failover, so users barely notice. Disaster recovery is the plan to recover from big, rare events, like losing a whole region, major data corruption or ransomware. RTO, recovery time objective, is the maximum acceptable time to restore the service. RPO, recovery point objective, is the maximum acceptable data loss measured in time - if we back up every four hours, our RPO is up to four hours. These two numbers drive the DR strategy: backup and restore is cheap but slow, pilot light and warm standby are in the middle, and active-active multi-region is fastest and most expensive. And DR must be tested with real restores and drills.

**Key points:**
- HA: small, common failures, automatic
- DR: big, rare disasters, planned recovery
- RTO = time; RPO = data loss
- Backup/restore, pilot light, warm standby, active-active

**Follow-up:** Is replication a backup? - No. Replication copies deletions and corruption too; you still need point-in-time, immutable backups.

---

### Q39. How should retries work? Why exponential backoff and jitter?

**Answer (say this):** Retries help with transient failures like a brief network glitch or a 503, but they can make outages worse. First, every call needs a timeout, otherwise a retry never even starts. I only retry errors that are likely transient, never things like 400 or 401, and only idempotent operations - or I use idempotency keys, for example for payments. I use exponential backoff, so each wait is longer: 100, 200, 400 milliseconds, up to a cap, and a maximum of two or three attempts. I add jitter, a random part of the wait, so thousands of clients do not retry at the same moment and create a thundering herd. I also use a retry budget, limiting retries to about 10 percent of traffic, and retry at only one layer, because retries at every layer multiply the load.

**Key points:**
- Timeouts first
- Transient errors and idempotent operations only
- Exponential backoff + jitter + max attempts
- Retry budget; retry at one layer

**Follow-up:** What is a retry storm? - When a struggling service gets even more traffic because all clients retry, which turns a small slowdown into a full outage.

---

### Q40. Explain circuit breakers, rate limiting and graceful degradation.

**Answer (say this):** A **circuit breaker** protects callers from a failing dependency. In the closed state calls pass normally; if failures pass a threshold, it opens and calls fail fast or use a fallback without hitting the dependency; after a cool-down it goes half-open and lets a few test calls through to decide whether to close again. This stops cascading failures and gives the dependency time to recover. **Rate limiting** controls how many requests a client can send, often with a token bucket, and returns HTTP 429 with a Retry-After header; load shedding drops low-priority work when the whole service is overloaded. **Graceful degradation** keeps the core function working when a part fails - for example showing cached or generic recommendations instead of an error page, or turning off an expensive feature with a feature flag.

**Key points:**
- Circuit breaker: closed, open, half-open
- Rate limiting: token bucket, 429
- Load shedding: protect critical traffic
- Graceful degradation: fallbacks, caches, feature flags

**Follow-up:** Where do you implement circuit breakers? - In the client library, like Resilience4j or Polly, or in the service mesh, for example Envoy outlier detection in Istio.

---

## Scenario questions

### Q41. Scenario: At 2 a.m. you get paged because p99 latency of the API jumped from 200 ms to 3 seconds. What do you do?

**Answer (say this):** First I acknowledge the page and check user impact: are errors also rising, how much traffic is affected, is the SLO burning fast? If impact is significant I declare an incident. Then I ask "what changed?" - recent deploys, config changes, feature flags, traffic spikes, or a dependency incident. I look at the RED dashboard by endpoint, pod and zone to see if it is everywhere or localized. Then I check saturation: CPU throttling, memory, connection pools, database load. I open a few slow traces to see which span takes the time - often a database query or a downstream call. For mitigation: roll back a recent change, scale out, fail over, or disable the slow feature. Once latency is normal, I document the timeline and follow up with a postmortem.

**Key points:**
- Assess impact, declare if needed
- "What changed?"
- RED by dimension, then USE for saturation
- Traces to find the slow hop
- Mitigate first (rollback, scale, flag)

**Follow-up:** Latency is high only on one pod. Now what? - Remove it from the load balancer or delete it so it is recreated, then investigate the node (noisy neighbour, disk, network) for the root cause.

---

### Q42. Scenario: Right after a deployment, the 5xx error rate jumps from 0.1 percent to 8 percent. What do you do?

**Answer (say this):** The timing strongly suggests the deployment, so my first move is to mitigate: roll back to the previous version, or shift traffic away from the canary, without waiting for a full root cause. In Kubernetes that could be `kubectl rollout undo` or reverting in our GitOps tool. While the rollback runs, I communicate in the incident channel and watch the error rate drop. If it does not drop, the cause is something else - like a database migration that went out with the release or a dependency - and I widen the investigation. After recovery I look at logs and traces of the failing requests to find the bug. Then in the postmortem I ask why the pipeline did not catch it: missing tests, no canary with automatic analysis, or no SLO-based rollback.

**Key points:**
- Correlate with change; roll back first
- Communicate and verify recovery
- If rollback does not help, look elsewhere (migrations, config, dependencies)
- Improve pipeline: canary + automated analysis

**Follow-up:** What if the release included a database schema change that cannot be rolled back? - That is why we use backward-compatible "expand and contract" migrations, so the old code works with the new schema.

---

### Q43. Scenario: You receive 400 alerts in five minutes. How do you handle the alert storm now, and how do you prevent it?

**Answer (say this):** In the moment, I do not try to read every alert. I look for the common factor - the same cluster, zone, node or dependency - because a storm usually has one root cause, like a network problem, a DNS failure or a shared database. I check the highest-level symptoms first: SLO dashboards, external synthetic checks, and infrastructure status. I may add a temporary silence for the noisy duplicates so the team can focus, while keeping the key symptom alerts. After the incident, I fix the alerting: better `group_by` in Alertmanager so one cause sends one notification, inhibition rules so a cluster-down or node-down alert mutes the alerts that depend on it, fewer cause-based pages, and SLO-based alerts that page once per affected service.

**Key points:**
- Find the common factor, not every alert
- Check top-level symptoms
- Temporary silence for duplicates
- Prevent with grouping, inhibition, symptom-based alerts

**Follow-up:** How do you make sure silences do not hide new problems? - Use precise matchers, short durations, and a comment linking to the incident, and review active silences regularly.

---

### Q44. Scenario: A production node's disk is 100 percent full. What do you do?

**Answer (say this):** First I check what is affected - on a full disk, databases may stop writing, logs fail, and in Kubernetes the kubelet will evict pods because of disk pressure. To mitigate, I find what is using the space with `df -h` and `du -xh --max-depth=1` on the big mount, and free space safely: old logs, rotated files, unused container images with `crictl rmi --prune` or `docker image prune`, or temporary files. I check for deleted files still held open by a process with `lsof +L1`; restarting that process releases the space. If it is a volume, I may expand it. Then the root cause: missing log rotation, a debug log level, a runaway job, or a lack of retention. Finally I add a `predict_linear` alert that warns hours before it fills.

**Key points:**
- Assess impact (DB writes, evictions)
- `df`, `du`, `lsof +L1`
- Free space safely, expand volume
- Fix rotation/retention; add predictive alert

**Follow-up:** Why is a static "disk over 80 percent" alert not ideal? - Some disks sit at 85 percent safely for months while others fill from 50 to 100 percent in an hour; predicting time-to-full is more meaningful.

---

### Q45. Scenario: A whole cloud region goes down. How do you respond, and how should the system be designed for this?

**Answer (say this):** During the event I declare a SEV1, confirm the scope with the provider status page and our external synthetic checks, and decide quickly whether to fail over, following the DR runbook. Failover typically means shifting DNS or global load balancer traffic to the healthy region, promoting the replica database there, and scaling up capacity, while keeping customers informed on the status page. I am careful about data consistency and the RPO - some recent writes may be lost or need reconciling. For design, the right answer depends on the RTO and RPO the business needs: backups in another region at minimum, a warm standby or pilot light for faster recovery, or active-active for near-zero downtime. Most important, we test the failover regularly with drills; an untested DR plan usually fails.

**Key points:**
- SEV1, confirm scope, follow DR runbook
- Shift traffic, promote DB, scale, communicate
- Watch RPO and consistency
- Design by RTO/RPO; test with drills

**Follow-up:** What hidden single points of failure do teams forget? - Control planes in one region, a single DNS provider, CI/CD, secrets managers, container registries and monitoring itself.

---

### Q46. Scenario: Your team ignores alerts because most of them are noise. How do you fix this?

**Answer (say this):** I treat it as a reliability problem, because ignored alerts mean real incidents will be missed. First I collect data: every alert from the last month, how often it fired, and whether someone took action. Usually a few alerts make most of the noise. For each one I decide: delete it if nobody ever acts; downgrade it to a ticket or dashboard if it is a cause rather than a symptom; fix the threshold or add a `for` duration if it flaps. Then I introduce SLO burn-rate alerts for each user-facing service as the main paging signal. I make sure every remaining page has an owner and a runbook. Finally I set up a weekly on-call review where we look at all pages and keep improving, with a target like fewer than two pages per shift.

**Key points:**
- Measure noise and actionability
- Delete, downgrade, tune
- SLO burn-rate as main page
- Owner + runbook; weekly review

**Follow-up:** How do you convince people to delete alerts? - Show the data - zero actions taken in 30 days - and keep the signal on a dashboard so nothing is lost.

---

### Q47. Scenario: The error budget is used up halfway through the month, and the product team wants to release a big new feature tomorrow. What do you do?

**Answer (say this):** I would follow the error budget policy that we agreed with product in advance. Usually it says that when the budget is exhausted, feature releases pause, and only critical fixes and reliability work ship until the SLO recovers. I would explain this with data, not opinions: how much budget we spent, which incidents caused it, and what users experienced. Then I would work with the team on the reliability fixes that will reduce the risk, like fixing the top cause from the postmortems. If the business still believes the release is critical, for example a legal deadline, the policy should have an escalation path, and a senior leader can make an explicit, documented exception - ideally with extra safety like a canary, a feature flag, and people ready to roll back.

**Key points:**
- Follow the pre-agreed policy
- Use data, not opinions
- Focus on reliability work to recover
- Escalation path for exceptions, with extra safety

**Follow-up:** What if there is no policy? - Use this situation to create one with product and engineering leaders, so the next decision is not a negotiation during a crisis.

---

### Q48. Scenario: Prometheus keeps crashing with out-of-memory errors after a new service was added. What do you do?

**Answer (say this):** This is very likely a cardinality explosion. First, to restore monitoring, I may temporarily give Prometheus more memory or drop the new job's metrics with `metric_relabel_configs`. Then I check the TSDB Status page or run `topk(10, count by (__name__) ({__name__=~".+"}))` to find which metrics and labels have the most series. Common causes are labels with user IDs, request IDs, full URL paths with IDs, or error messages. I work with the service owners to fix the instrumentation: use route templates, remove unbounded labels, and move that detail to logs or traces. To prevent it in the future, I set `sample_limit` and label limits on scrape jobs, add an alert on `prometheus_tsdb_head_series` growth, and review new metrics in code reviews.

**Key points:**
- Suspect cardinality
- Stop the bleeding: drop metrics, more memory
- Find offenders with TSDB status / `count by (__name__)`
- Fix labels; add `sample_limit` and alerts

**Follow-up:** How do you monitor Prometheus itself? - With a second Prometheus or external meta-monitoring, plus a "Watchdog" alert that always fires so a missing notification shows that alerting is broken.

---

### Q49. Scenario: Users say the app is slow, but all dashboards are green. How do you investigate?

**Answer (say this):** I take it seriously - this usually means we are measuring the wrong thing or in the wrong place. First I get details: which users, which region, which action, which device or network. Then I check if our SLIs are measured close to the user. Server-side latency may look fine while the problem is in DNS, CDN, TLS, the load balancer, or the browser, for example a slow JavaScript bundle. I look at synthetic checks from different locations and real user monitoring if we have it. I also check if averages are hiding the tail, so I look at p99 and break the data down by region, customer or endpoint. Traces for that user's requests help. After finding the cause, I add the missing SLI or check so the dashboards reflect what users feel.

**Key points:**
- Green dashboards can measure the wrong thing
- Get specifics from users
- Measure closer to the user: synthetics, RUM, edge
- Check tails and break down by dimensions
- Add the missing SLI

**Follow-up:** What is "watermelon monitoring"? - Dashboards that are green on the outside but red inside: metrics look healthy while users suffer.

---

### Q50. Scenario: You join a team that has frequent outages, no SLOs and noisy alerts. What do you do in your first 90 days?

**Answer (say this):** In the first month I listen and measure: I read recent incident reports, join on-call, list the critical user journeys, and collect data on alerts, incidents and toil. I fix urgent gaps fast, like missing timeouts or a broken backup. In the second month I define SLIs and draft SLOs for the most important journeys with product, build simple golden-signal and SLO dashboards, replace the noisiest alerts with burn-rate alerts, and write runbooks for the remaining pages. I also introduce a light incident process with clear roles and blameless postmortems. In the third month I agree on an error budget policy, start tracking postmortem action items, automate the top toil, and add safer deploys like canaries and quick rollbacks. Throughout, I share progress with numbers: fewer pages, lower MTTR, SLO met.

**Key points:**
- Month 1: listen, measure, fix urgent gaps
- Month 2: SLIs/SLOs, dashboards, burn-rate alerts, runbooks, incident process
- Month 3: error budget policy, toil automation, safer deploys
- Show progress with data

**Follow-up:** What is the single most valuable first step? - Agreeing on SLOs for the top user journeys, because they decide what to alert on, what to fix first and when to slow down releases.

---

**Back to:** [README.md](README.md) | **Revise:** [03-Cheat-Sheet.md](03-Cheat-Sheet.md)
