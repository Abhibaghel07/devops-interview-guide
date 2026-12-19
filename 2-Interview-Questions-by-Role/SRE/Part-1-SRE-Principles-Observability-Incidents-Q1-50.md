# SRE — Part 1: SRE Principles, Observability & Incident Management (Q1–Q50)

> **How to use:** Read the "Answer (say this)" part out loud until you can say it in 30–60 seconds without reading.
> Use "Key points" only when the interviewer goes deeper, and keep one follow-up ready for each question.

---

### Q1. What is Site Reliability Engineering (SRE)?
**Answer (say this, 30–60 sec):** SRE is a way of running production systems where we treat operations as a software problem. Google started it. An SRE team uses engineering, automation and data to keep services reliable, while still allowing the product team to ship features fast. The main tools are SLOs, error budgets, monitoring, incident response and removing manual work, which we call toil. Think of it like a hospital: doctors do not only treat patients, they also measure health, prevent illness and write clear procedures for emergencies.

**Key points / details:**
- Origin: Ben Treynor Sloss at Google, about 2003: "what happens when you ask a software engineer to design an operations function."
- Reliability is measured from the user's point of view, not from server uptime.
- 100% reliability is the wrong target; it is expensive and slows releases.
- Google guideline: SREs should spend at most about 50% of time on ops work (tickets, on-call, toil); the rest on engineering.
- Core practices: SLIs/SLOs, error budgets, monitoring and alerting, incident management, blameless postmortems, capacity planning, release engineering.

**Follow-up:** *You have a DevOps title, not SRE. That is SRE work: incident response, learning from failure and removing toil.

---

### Q2. What is the difference between SRE and DevOps?
**Answer (say this, 30–60 sec):** DevOps is a culture and a set of ideas: break the wall between development and operations, automate, share ownership and release in small steps. SRE is one concrete way to implement those ideas, with specific practices like SLOs, error budgets and a toil limit. Google says "class SRE implements interface DevOps." Simple analogy: DevOps is the idea of "eat healthy"; SRE is a specific diet plan with numbers and rules.

**Key points / details:**
- DevOps focus: CI/CD, collaboration, fast feedback, infrastructure as code.
- SRE focus: reliability measured by SLOs, error budgets to balance speed and stability, incident management, toil reduction.
- DevOps says "accept failure is normal"; SRE quantifies it with an error budget.
- DevOps says "measure everything"; SRE defines which measurements matter (SLIs).
- In many companies the roles overlap; DevOps engineers often own pipelines, SREs often own production reliability.

**Follow-up:** *Which part of your DevOps work is closest to SRE?* Being the escalation point for deployment failures and doing RCA with preventive fixes. Building shared Jenkins libraries was also toil reduction, which is a core SRE principle.

---

### Q3. What are the core principles of SRE according to Google?
**Answer (say this, 30–60 sec):** The main principles are: accept risk and do not aim for 100%; define reliability with SLOs; use error budgets to decide between features and stability; eliminate toil with automation; monitor what the user feels; automate releases and keep them simple; and learn from incidents with blameless postmortems. Like a car service plan: you do not try to make the car never break, you plan checks, measure key signals and fix the causes of breakdowns.

**Key points / details:**
- Embracing risk: each extra "nine" costs much more; pick the reliability users actually need.
- Service Level Objectives: the agreed target that drives decisions.
- Eliminating toil: cap ops work around 50%, automate the rest.
- Monitoring distributed systems: alert on symptoms, use the four golden signals.
- Release engineering: hermetic, repeatable builds and progressive rollouts.
- Simplicity: less complexity means fewer failure modes.
- Blameless postmortem culture: fix systems, not people.

**Follow-up:** *Which principle is hardest to apply in banking?* "Embracing risk," because business often asks for 100%. I would explain the cost of each nine and agree on an SLO based on real user impact and regulatory needs.

---

### Q4. What is the difference between SLI, SLO and SLA?
**Answer (say this, 30–60 sec):** An SLI is a measurement, for example "percentage of requests that succeeded." An SLO is the internal target for that measurement, for example "99.9% success over 30 days." An SLA is a contract with the customer that has penalties, like money back, if we miss it. The SLA is usually looser than the SLO so we get a warning before we break the contract. Analogy: SLI is your car's speedometer reading, SLO is "I want to drive under 100," SLA is the legal speed limit with a fine.

**Key points / details:**
- SLI formula: good events / valid events x 100.
- SLO = SLI target + time window, e.g. 99.9% over a rolling 28 or 30 days.
- SLA = SLO + business consequence (credits, penalties); owned by business/legal.
- Rule: SLA target < SLO target (e.g. SLA 99.5%, SLO 99.9%).
- Not every service needs an SLA; every important service should have an SLO.

**Follow-up:** *Who sets the SLO?* It is agreed together by product owners, developers and SRE, based on user needs and historical data, and reviewed regularly.

---

### Q5. How do you choose good SLIs for a service?
**Answer (say this, 30–60 sec):** I start from the user journey and ask: what does the user care about? For a request-based API, usually availability and latency. For a data pipeline, freshness and correctness. For storage, durability. I prefer to measure as close to the user as possible, like at the load balancer, and I keep only a few SLIs per service. Analogy: for a food delivery, the customer cares about "did it arrive" and "was it on time," not how fast the chef chopped onions.

**Key points / details:**
- Request/response: availability (non-5xx / total), latency (% of requests under X ms), quality.
- Pipelines/batch: freshness (data updated within X minutes), coverage, correctness.
- Storage: durability, throughput.
- Measurement points: load balancer logs, server metrics, synthetic probes, client-side (RUM); each has trade-offs.
- Use percentiles or thresholds, not averages; averages hide slow users.
- Keep 1–3 SLIs per critical user journey.

**Follow-up:** *Why not use CPU as an SLI?* CPU is a cause, not a user symptom. The user can be happy at 90% CPU and unhappy at 20%. CPU is useful for capacity planning, not for SLOs.

---

### Q6. How do you write a good SLO? Give an example.
**Answer (say this, 30–60 sec):** A good SLO has four parts: the SLI, the target, the time window, and what counts as a valid event. For example: "99.9% of payment API requests, measured at the load balancer, return a non-5xx response within 300 milliseconds, over a rolling 30-day window." I base the target on historical data and user needs, not on wishes. I also write it down, get agreement from product and dev, and review it every quarter. Analogy: like a train timetable promise: "95% of trains arrive within 5 minutes of schedule, measured monthly."

**Key points / details:**
- Template: "X% of [valid events] are [good] over [window]."
- Example latency SLO: 99% of requests < 300 ms, 99.9% < 1 s (multiple thresholds).
- Rolling windows (28/30 days) are better for alerting; calendar windows suit reporting.
- Exclude invalid events, e.g. health checks or 4xx caused by client errors (decide explicitly).
- Start slightly below current performance, then tighten.
- Document owner, error budget policy and review date.

**Follow-up:** *What if you always meet the SLO with a huge margin?* Then the SLO may be too loose, or we are over-investing in reliability. We can tighten it or use the extra budget to release faster.

---

### Q7. Explain availability "nines." How much downtime does 99.9% allow?
**Answer (say this, 30–60 sec):** Each "nine" reduces allowed downtime by ten times. 99.9% means about 43 minutes of downtime per 30-day month, or about 8.8 hours per year. 99.99% means only about 4.3 minutes per month, which is hard to achieve without automated failover because a human cannot even log in and fix things that fast. Analogy: each extra nine is like asking a shop that closes 1 hour a week to close only 6 minutes, then only 36 seconds.

**Key points / details:**

| Availability | Per day | Per week | Per 30-day month | Per year |
|---|---|---|---|---|
| 99% | 14.4 min | 1.68 h | 7.2 h | 3.65 days |
| 99.9% | 1.44 min | 10.1 min | 43.2 min | 8.76 h |
| 99.95% | 43.2 s | 5.04 min | 21.6 min | 4.38 h |
| 99.99% | 8.64 s | 1.01 min | 4.32 min | 52.6 min |

- Formula: allowed downtime = (1 − SLO) x window.
- Serial dependencies multiply: two services at 99.9% each give about 99.8% combined (0.999 x 0.999).
- Redundant parallel components: 1 − (1 − A)^n, e.g. two 99% replicas give 99.99% if failures are independent.

**Follow-up:** *Your service depends on three 99.9% services. What can you promise?* At most about 99.7% (0.999^3), unless I add retries, caching or fallbacks to reduce the impact of dependency failures.

---

### Q8. What is an error budget?
**Answer (say this, 30–60 sec):** The error budget is the amount of unreliability we are allowed: 100% minus the SLO. If the SLO is 99.9%, the budget is 0.1%, about 43 minutes per month, or 1 failed request in 1,000. While we have budget left, the team can release features and take risks. When the budget is used up, we slow down and focus on reliability. It turns the old "dev wants speed, ops wants stability" fight into a shared, data-based decision. Analogy: like a monthly mobile data plan; use it freely, but when it runs out, you stop streaming videos.

**Key points / details:**
- Error budget = (1 − SLO) x total valid events or time.
- Example: 10 million requests/month at 99.9% = 10,000 allowed failures.
- Budget is consumed by outages, bad releases, dependency failures and planned maintenance (if counted).
- Remaining budget = allowed failures − actual failures.
- Gives an objective rule for release velocity versus reliability work.

**Follow-up:** *Does planned maintenance consume the error budget?* If users feel it, yes, it should count. Some teams exclude announced maintenance windows, but that must be written in the SLO definition.

---

### Q9. What is an error budget policy and what should it contain?
**Answer (say this, 30–60 sec):** An error budget policy is a written agreement that says what happens when the budget is low or used up. For example: if we burn more than the budget in 30 days, we freeze non-critical releases, and the team works on reliability fixes until we are back within SLO. It is signed off by product, dev and SRE leadership, so nobody argues during a crisis. Analogy: like a family rule, "if we overspend this month, no restaurant dinners until we are back on budget."

**Key points / details:**
- Triggers: budget exhausted, or a single incident consumed more than e.g. 20% of budget (common example in the Google workbook).
- Actions: feature freeze except security/critical fixes, mandatory postmortem, reliability items get top priority.
- Exit criteria: back within SLO over the rolling window.
- Escalation path: who decides if teams disagree (e.g. CTO).
- Exceptions: dependency outages outside our control may be handled differently.
- Review the policy at least yearly.

**Follow-up:** *What if the business refuses a release freeze?* The policy must be agreed in advance with leadership. If they override it, that is a conscious business decision and should be recorded, which is still better than an informal argument.

---

### Q10. What is burn rate?
**Answer (say this, 30–60 sec):** Burn rate is how fast we are using the error budget compared with the normal speed. A burn rate of 1 means that at this speed we will use exactly the full budget by the end of the SLO window. A burn rate of 10 means we will finish the whole month's budget in about 3 days. We use burn rate for alerting because it tells us urgency, not just "errors exist." Analogy: like fuel consumption; if you burn fuel 10 times faster than planned, you will be stranded long before the destination.

**Key points / details:**
- Burn rate = observed error rate / (1 − SLO).
- Example: SLO 99.9% (budget 0.1%), current error rate 1.44% → burn rate 14.4.
- Time to exhaust budget = SLO window / burn rate (30 days / 14.4 ≈ 2 days).
- Budget consumed = burn rate x (alert window / SLO window). 14.4 x (1 h / 720 h) = 2%.
- PromQL idea: `(sum(rate(http_requests_total{code=~"5.."}[1h])) / sum(rate(http_requests_total[1h]))) / 0.001`.

**Follow-up:** *Why not just alert when error rate > 0.1%?* That fires on every small spike and pages too often. Burn rate with a window alerts only when budget is being consumed at a meaningful speed.

---

### Q11. What are multi-window, multi-burn-rate alerts?
**Answer (say this, 30–60 sec):** This is the recommended way to alert on SLOs from the Google SRE Workbook. We use a long window to check that the problem is significant and a short window to check it is still happening now. For example, page if the burn rate is above 14.4 over the last 1 hour and also over the last 5 minutes. We combine several such pairs: fast burn pages a human, slow burn creates a ticket. This gives good detection, few false alarms and fast reset after recovery. Analogy: a smoke alarm that rings only if there is a lot of smoke and it is still smoky right now.

**Key points / details:**
- Common pairs for a 30-day SLO:
  - Page: burn 14.4, long 1 h, short 5 m (2% budget spent).
  - Page: burn 6, long 6 h, short 30 m (5% budget spent).
  - Ticket: burn 1, long 3 d, short 6 h (10% budget spent).
- Short window is usually 1/12 of the long window.
- Example rule: `job:slo_errors_per_request:ratio_rate1h > (14.4*0.001) and job:slo_errors_per_request:ratio_rate5m > (14.4*0.001)`.
- Use recording rules for each window to keep queries cheap.
- Tools: Sloth, Pyrra, or Grafana SLO generate these rules.

**Follow-up:** *Why add the short window?* Without it, the alert stays firing for up to an hour after the problem is fixed, because the 1 h average stays high. The short window makes the alert reset quickly.

---

### Q12. What is toil?
**Answer (say this, 30–60 sec):** Toil is operational work that is manual, repetitive, automatable, tactical, has no lasting value, and grows as the service grows. Examples are manually restarting a service, copying artifacts between servers, or running the same deployment steps by hand every release. Not all ops work is toil; incident analysis or designing automation is real engineering. Analogy: toil is washing dishes by hand every day; buying a dishwasher is engineering.

**Key points / details:**
- Google's six characteristics: manual, repetitive, automatable, tactical (interrupt-driven), no enduring value, scales linearly with service size.
- Overhead (meetings, HR) is not toil; it is separate.
- Too much toil causes burnout, slow career growth and more human errors.
- Target: keep toil under about 50% of an SRE's time.
- Some toil is acceptable short term; eliminate what is frequent and costly.


---

### Q13. How do you measure and reduce toil?
**Answer (say this, 30–60 sec):** First I measure it: the team logs time spent on tickets, manual tasks and on-call interrupts for a few weeks, and we tag tickets as toil. Then I rank tasks by frequency multiplied by time, and by risk of human error. I automate the top items first, often with scripts, pipelines or self-service tools, and I check that the time really went down. Analogy: before fixing your budget, you first write down where your money goes each month.

**Key points / details:**
- Measure: time tracking, ticket labels, on-call interrupt counts, surveys.
- Prioritize: cost = frequency x duration x people; add risk of mistakes.
- Reduce: automation (scripts, Jenkins shared libraries, Ansible), self-service portals, auto-remediation, fixing root causes so the task is no longer needed.
- Check the "xkcd time" trade-off: automation should save more time than it costs to build and maintain.
- Track toil percentage per quarter as a team metric.

**Follow-up:** *When would you not automate a task?* When it is rare, low risk and the automation would be complex to build and maintain. Sometimes a clear runbook is enough.

---

### Q14. Explain MTTD, MTTA, MTTR and MTBF.
**Answer (say this, 30–60 sec):** These are incident timing metrics. MTTD is mean time to detect: how long from the problem starting until we notice it. MTTA is mean time to acknowledge: from alert to a person saying "I am on it." MTTR is mean time to repair or restore: until the service is working again. MTBF is mean time between failures: how long the system runs normally between incidents. We want MTTD, MTTA and MTTR low and MTBF high. Analogy: a house fire; how fast the alarm rings, how fast firefighters respond, how fast the fire is out, and how long until the next fire.

**Key points / details:**
- MTTD = average (detection time − start time). Improved by better alerts and synthetic checks.
- MTTA = average (ack time − alert time). Improved by on-call setup and paging tools.
- MTTR = average (restore time − start time). Improved by runbooks, rollbacks, feature flags.
- MTBF = total uptime / number of failures. Improved by RCA, testing, safer changes.
- "R" can mean repair, recover, restore or resolve; define it clearly.
- Averages hide outliers; also look at median and worst cases.

[Add any MTTR improvement only if you measured it.]

---

### Q15. What are the four golden signals?
**Answer (say this, 30–60 sec):** From the Google SRE book, the four golden signals for a user-facing service are latency, traffic, errors and saturation. Latency is how long requests take. Traffic is how much demand there is, like requests per second. Errors is the rate of failed requests. Saturation is how full the system is, like CPU, memory, or queue length. If you can monitor only four things, monitor these. Analogy: for a restaurant: how long customers wait, how many customers come, how many orders go wrong, and how full the kitchen is.

**Key points / details:**
- Latency: separate successful and failed request latency; a fast error is still an error.
- Traffic: HTTP RPS, transactions per second, sessions.
- Errors: explicit (5xx), implicit (200 with wrong content), policy (slower than SLO).
- Saturation: the most constrained resource; often a leading indicator (e.g. disk will fill in 4 hours).
- Use percentiles (p50, p95, p99) for latency, not averages.

**Follow-up:** *Which signal predicts problems before users notice?* Saturation, because queues and resources usually fill up before latency and errors rise.

---

### Q16. What is the RED method?
**Answer (say this, 30–60 sec):** RED was proposed by Tom Wilkie for request-driven services like microservices. It stands for Rate, Errors and Duration. Rate is requests per second, Errors is failed requests per second, and Duration is the distribution of request latency. It is a simple, consistent dashboard for every service, so any on-call engineer can read any service. Analogy: like checking a shop counter: how many customers per minute, how many leave unhappy, and how long each one waits.

**Key points / details:**
- Rate: `sum(rate(http_requests_total[5m])) by (service)`.
- Errors: `sum(rate(http_requests_total{code=~"5.."}[5m])) by (service)`.
- Duration: `histogram_quantile(0.95, sum(rate(http_request_duration_seconds_bucket[5m])) by (le, service))`.
- Good for services; not ideal for infrastructure resources (use USE there).
- Maps closely to three of the four golden signals (missing saturation).

**Follow-up:** *Why is RED good for microservices?* Every service exposes the same three metrics, so dashboards and alerts can be templated and reused across hundreds of services.

---

### Q17. What is the USE method?
**Answer (say this, 30–60 sec):** USE was created by Brendan Gregg for analysing resources like CPU, memory, disk and network. For every resource you check Utilization, Saturation and Errors. Utilization is how busy it is, saturation is how much work is waiting, and errors are error events like disk or network errors. It is a checklist that helps find performance bottlenecks quickly. Analogy: for a road: how full the road is, how long the traffic jam is, and how many accidents happened.

**Key points / details:**
- CPU: utilization (% busy), saturation (run queue length, load average), errors (rare).
- Memory: utilization (used %), saturation (swapping, OOM kills), errors (ECC).
- Disk: utilization (% busy time), saturation (I/O wait, queue depth), errors.
- Network: utilization (bandwidth %), saturation (drops, retransmits), errors (interface errors).
- Node exporter example: `1 - avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m]))`.
- RED for services, USE for resources; use both together.

**Follow-up:** *Can utilization be low while users are slow?* Yes, an average over one minute can hide short bursts, or the bottleneck is a different resource like a lock or connection pool. That is why we also check saturation.

---

### Q18. What is the difference between metrics, logs and traces?
**Answer (say this, 30–60 sec):** These are the three pillars of observability. Metrics are numbers over time, like requests per second or CPU; cheap to store and great for alerts and dashboards. Logs are detailed text or JSON records of events; good for understanding exactly what happened. Traces follow one request across many services, showing where time is spent. I use metrics to know something is wrong, traces to find where, and logs to find why. Analogy: metrics are your car's dashboard, traces are the GPS route history, logs are the mechanic's detailed notes.

**Key points / details:**
- Metrics: aggregated, low cost, low detail; Prometheus, CloudWatch.
- Logs: high detail, high volume and cost; Splunk, ELK, Loki.
- Traces: request-scoped, spans with timing; Jaeger, Tempo, OpenTelemetry.
- Correlate them: put trace_id in logs, use exemplars to link metrics to traces.
- Observability means you can answer new questions without shipping new code.

**Follow-up:** *Which tools did you use?* From my experience: Prometheus and Grafana for metrics and dashboards, CloudWatch for AWS resources, and Splunk for log search during incidents.

---

### Q19. How does Prometheus work? Explain the pull model.
**Answer (say this, 30–60 sec):** Prometheus is an open-source time-series monitoring system. It pulls, or "scrapes," metrics over HTTP from targets at a fixed interval, usually every 15 or 30 seconds, from an endpoint like /metrics. It stores the data in its local time-series database, evaluates alerting and recording rules, and sends alerts to Alertmanager. Targets are found by service discovery, for example Kubernetes, EC2 or Consul. Analogy: like a teacher taking attendance by calling each student, instead of waiting for students to report.

**Key points / details:**
- Components: Prometheus server (scraper + TSDB + rule engine), exporters, Alertmanager, Pushgateway, service discovery.
- Pull benefits: Prometheus knows if a target is down (`up == 0`), easy to run locally, central control of scrape rate.
- Push via Pushgateway only for short-lived batch jobs.
- Data model: metric name + labels, e.g. `http_requests_total{method="GET",code="200"}`.
- Metric types: counter, gauge, histogram, summary.
- Local storage is single-node; default retention 15 days.

**Follow-up:** *What if targets are behind a firewall and can't be scraped?* Run Prometheus inside that network and federate or remote-write to a central store, or use an agent mode that remote-writes outward.

---

### Q20. What are Prometheus exporters? Give examples.
**Answer (say this, 30–60 sec):** An exporter is a small program that collects metrics from a system that does not speak Prometheus format and exposes them on a /metrics endpoint. For example, node_exporter for Linux host metrics, blackbox_exporter for probing HTTP, TCP or DNS endpoints from outside, and exporters for MySQL, PostgreSQL, Redis or JMX for Java apps. For our own applications, we use client libraries to expose metrics directly. Analogy: an exporter is a translator who converts one language into the language Prometheus understands.

**Key points / details:**
- node_exporter: CPU, memory, disk, filesystem, network (port 9100).
- blackbox_exporter: synthetic probes (HTTP status, SSL expiry, latency).
- kube-state-metrics: Kubernetes object state (deployments, pods); cAdvisor for containers.
- jmx_exporter: Java/JVM metrics (heap, GC, threads).
- Database exporters: mysqld_exporter, postgres_exporter, redis_exporter.
- Client libraries (Go, Java, Python) for custom business metrics, e.g. `payments_processed_total`.

**Follow-up:** *How do you monitor SSL certificate expiry?* Using blackbox_exporter with `probe_ssl_earliest_cert_expiry - time() < 86400 * 14` to alert 14 days before expiry.

---

### Q21. Write a PromQL query for error rate.
**Answer (say this, 30–60 sec):** The error rate is failed requests divided by total requests. Because request counts are counters that only go up, I use the rate function over a window, for example 5 minutes, to get per-second rates, and then divide 5xx requests by all requests. I usually aggregate by service or job so it is readable. Analogy: like counting how many of the last 100 parcels arrived broken, rather than counting all broken parcels since the company opened.

**Key points / details:**
- Error ratio:
  ```promql
  sum by (service) (rate(http_requests_total{code=~"5.."}[5m]))
  /
  sum by (service) (rate(http_requests_total[5m]))
  ```
- Availability SLI = 1 − error ratio.
- `rate()` handles counter resets (restarts); use it only on counters.
- Window should be at least 4x the scrape interval to be stable.
- Alert example: `expr: <error ratio> > 0.05` with `for: 5m`.
- `irate()` is for fast-moving graphs, not alerts.

**Follow-up:** *Why aggregate with sum before dividing?* If you divide per pod, some pods with very little traffic show 100% error from one request. Summing first gives the true overall ratio.

---

### Q22. How do you calculate p95 latency in Prometheus?
**Answer (say this, 30–60 sec):** I use a histogram metric, which stores counts of requests in latency buckets, and then use histogram_quantile. For example, histogram_quantile of 0.95 over the rate of the bucket metric, summed by the le label. That gives the latency under which 95% of requests finish. p95 is better than average because average hides the slow users. Analogy: average salary in a room changes a lot if one billionaire walks in; percentiles show what most people really experience.

**Key points / details:**
- Query:
  ```promql
  histogram_quantile(0.95,
    sum by (le, service) (rate(http_request_duration_seconds_bucket[5m])))
  ```
- Always keep `le` in the `by` clause.
- Accuracy depends on bucket boundaries; put buckets around your SLO threshold (e.g. 0.1, 0.25, 0.3, 0.5, 1).
- Histograms can be aggregated across pods; summaries cannot be aggregated correctly.
- For a latency SLO, the ratio form is more accurate: `rate(..._bucket{le="0.3"}[5m]) / rate(..._count[5m])`.
- Native histograms (newer Prometheus) give better resolution.

**Follow-up:** *Histogram or summary?* Histogram in most cases, because it is aggregatable and quantiles are computed at query time. Summary is precise per instance but cannot be combined across instances.

---

### Q23. What are recording rules and why use them?
**Answer (say this, 30–60 sec):** A recording rule pre-computes an expensive PromQL expression at a regular interval and saves the result as a new time series. Dashboards and alerts then query that new series, which is much faster and cheaper. It is very useful for SLO calculations over long windows and for dashboards that many people open. Analogy: like preparing a weekly summary report once, instead of every manager recalculating it from raw data each time.

**Key points / details:**
- Example:
  ```yaml
  groups:
  - name: slo
    rules:
    - record: job:http_errors:ratio_rate5m
      expr: sum by (job) (rate(http_requests_total{code=~"5.."}[5m]))
            / sum by (job) (rate(http_requests_total[5m]))
  ```
- Naming convention: `level:metric:operations`.
- Reduces query load and dashboard latency; required for multi-window burn-rate alerts.
- Also useful to reduce cardinality before remote-writing to long-term storage.
- Validate with `promtool check rules`.

**Follow-up:** *Any downside?* They add new series and storage, and changes are not backfilled automatically, so history starts from when the rule was created.

---

### Q24. What is high cardinality and why is it a problem in Prometheus?
**Answer (say this, 30–60 sec):** Cardinality is the number of unique time series, which is every unique combination of metric name and label values. If we add labels like user ID, request ID or full URL path, the number of series explodes into millions. Prometheus then uses a lot of memory, queries become slow, and the server can crash. Analogy: like a library creating a new shelf for every single reader instead of every book category.

**Key points / details:**
- Series count = product of distinct values of each label.
- Bad labels: user_id, session_id, email, raw URL with IDs, timestamps, error messages.
- Good labels: service, method, status code, normalized route (`/users/{id}`).
- Find offenders: `topk(10, count by (__name__)({__name__=~".+"}))`, or the TSDB status page in the UI.
- Fix: drop or relabel with `metric_relabel_configs`, aggregate via recording rules, set `sample_limit` per scrape.
- Put high-cardinality detail in logs or traces instead.

**Follow-up:** *How do you protect Prometheus from a team that adds a bad label?* Set `sample_limit` and `label_limit` in scrape configs, alert on `prometheus_tsdb_head_series` growth, and review metrics in code review.

---

### Q25. How does Alertmanager routing and grouping work?
**Answer (say this, 30–60 sec):** Prometheus evaluates alert rules and sends firing alerts to Alertmanager. Alertmanager decides who gets notified and how. It uses a routing tree that matches labels, like team or severity, and sends to receivers such as PagerDuty, Slack, email or Opsgenie. It also groups related alerts into one notification, so 50 pods failing give one message instead of 50. Analogy: like a hospital reception desk that sends each patient to the right department and does not call the doctor 50 times for the same accident.

**Key points / details:**
- Example:
  ```yaml
  route:
    receiver: default-slack
    group_by: [alertname, service]
    group_wait: 30s
    group_interval: 5m
    repeat_interval: 4h
    routes:
    - matchers: [severity="critical"]
      receiver: pagerduty-oncall
    - matchers: [team="payments"]
      receiver: payments-slack
  ```
- `group_wait`: wait before first notification to collect related alerts.
- `group_interval`: wait before sending updates for a group.
- `repeat_interval`: re-notify if still firing.
- Run Alertmanager in a cluster (gossip) for high availability; Prometheus sends to all instances, they deduplicate.

**Follow-up:** *What does `continue: true` do?* It lets an alert match more routes after the first match, for example to both page on-call and post to a team Slack channel.

---

### Q26. What are inhibition and silences in Alertmanager?
**Answer (say this, 30–60 sec):** Inhibition automatically suppresses some alerts when another, more important alert is firing. For example, if a whole data centre or cluster is down, we do not need hundreds of "service down" alerts from inside it. A silence is a manual, time-limited mute based on label matchers, used during planned maintenance or while a known issue is being fixed. Analogy: inhibition is like not reporting each broken window when the whole house is on fire; a silence is like muting your phone during a meeting.

**Key points / details:**
- Inhibit rule:
  ```yaml
  inhibit_rules:
  - source_matchers: [severity="critical", alertname="ClusterDown"]
    target_matchers: [severity="warning"]
    equal: [cluster]
  ```
- `equal` ensures only alerts from the same cluster are suppressed.
- Silences: created in UI or with `amtool silence add alertname=X --duration=2h --comment="maintenance"`.
- Always add an author, comment and expiry; never create permanent silences.
- Review active silences in handover; a forgotten silence hides real incidents.

**Follow-up:** *Silence versus removing the alert?* A silence is temporary. If an alert is always silenced, it is not actionable and should be fixed or deleted.

---

### Q27. How do you scale Prometheus for long-term storage and high availability? (Thanos, Mimir)
**Answer (say this, 30–60 sec):** A single Prometheus is limited to one machine's storage and memory, and has short retention. For HA, we run two identical Prometheus replicas. For a global view and long-term storage, we use Thanos or Grafana Mimir. Thanos adds a sidecar that uploads blocks to object storage like S3 and a querier that combines data from all Prometheus servers and deduplicates replicas. Mimir receives data by remote_write and is a horizontally scalable, multi-tenant store. Analogy: Prometheus is a local notebook; Thanos or Mimir is the central library that keeps all notebooks for years.

**Key points / details:**
- Thanos components: Sidecar, Store Gateway, Querier, Compactor (downsampling), Ruler, optional Receive.
- Mimir: remote_write ingest, distributors, ingesters, object storage, multi-tenancy, PromQL compatible.
- Deduplication uses external labels like `replica="a"`/`"b"`.
- Downsampling (5m, 1h) makes long-range queries fast.
- Alternatives: Cortex, VictoriaMetrics, Amazon Managed Service for Prometheus.
- Trade-off: Thanos sidecar is simpler to add; Mimir is better for large central platforms.

**Follow-up:** *Where should alerts be evaluated?* Usually in each local Prometheus, so alerting still works if the central system is down; global alerts can use Thanos Ruler or Mimir ruler.

---

### Q28. How do you design a good Grafana dashboard?
**Answer (say this, 30–60 sec):** A good dashboard answers a question quickly: "Is my service healthy, and if not, where is the problem?" I put the SLO status and golden signals at the top, then drill-down panels below, like per-endpoint latency, dependencies and resources. I use variables for environment and service so one dashboard works for all, and I keep panels few and clear. Analogy: like a car dashboard; speed and warning lights in front, detailed engine data only when the mechanic needs it.

**Key points / details:**
- Layout: overview row (SLO, error budget remaining, RED), then details (USE, dependencies).
- Template variables: `$env`, `$service`, `$instance`.
- Use percentiles and rates, consistent units, and thresholds coloured to SLO.
- Annotations for deployments, so you can see if a release caused a change.
- Dashboards as code: JSON in Git, provisioning, Grafonnet or Terraform.
- Link alerts to the relevant dashboard and runbook.
- Avoid "wall of graphs" that nobody understands.

**Follow-up:** *What did you build in Grafana?* From my experience, I used Prometheus and Grafana for application and infrastructure dashboards. [Describe one real dashboard, e.g. deployment or service health, only if true.]

---

### Q29. What is structured logging and why is it important?
**Answer (say this, 30–60 sec):** Structured logging means writing logs in a machine-readable format, usually JSON, with fixed fields like timestamp, level, service, message, trace_id and user context, instead of free text. It makes logs easy to search, filter and aggregate, and lets us link logs to traces. Free-text logs need complex regex parsing that breaks easily. Analogy: like a form with labelled boxes instead of a handwritten letter; much faster to find the information you need.

**Key points / details:**
- Example:
  ```json
  {"ts":"2026-01-10T10:15:02Z","level":"error","service":"payments",
   "trace_id":"4bf92f35","msg":"card authorisation timeout","duration_ms":3012}
  ```
- Use consistent field names across services (e.g. ECS or OpenTelemetry semantic conventions).
- Use log levels correctly: DEBUG, INFO, WARN, ERROR.
- Never log secrets, passwords, full card numbers or personal data; mask them (PCI DSS matters in banking).
- Use UTC timestamps in ISO 8601.
- Include correlation IDs for request tracking.

**Follow-up:** *How do you handle sensitive data in logs in a bank?* Mask at the source in the logging library, add filters in the log pipeline as a second layer, and restrict access to log indexes by role.

---

### Q30. How does a log pipeline work? Explain Fluent Bit, ELK and Loki.
**Answer (say this, 30–60 sec):** A log pipeline has collection, processing, storage and search. In Kubernetes, Fluent Bit runs as a DaemonSet on each node, reads container log files, adds metadata like pod and namespace, parses and filters, then ships logs to a backend. ELK means Elasticsearch for storage and full-text index, Logstash for processing, and Kibana for search and dashboards. Loki, from Grafana, indexes only labels, not full text, so it is cheaper, and you search with LogQL in Grafana. Analogy: Fluent Bit is the postman, Elasticsearch or Loki is the post office storage, and Kibana or Grafana is the search counter.

**Key points / details:**
- Fluent Bit: lightweight (C), inputs (tail), filters (kubernetes, parser, modify), outputs (es, loki, splunk, cloudwatch, s3).
- Fluentd: heavier (Ruby), more plugins; often used as aggregator.
- Elasticsearch: powerful full-text search, but high storage and memory cost.
- Loki: label index + compressed chunks in object storage; query `{app="payments"} |= "timeout" | json | duration_ms > 1000`.
- Splunk: commercial, strong search (SPL), common in banks.
- Add buffering (filesystem buffer) to avoid losing logs when backend is slow.

**Follow-up:** *When choose Loki over Elasticsearch?* When cost matters and you mostly filter by labels and time, then grep; Elasticsearch is better for heavy full-text search and analytics.

---

### Q31. How do you decide log retention and control logging cost?
**Answer (say this, 30–60 sec):** Retention depends on three things: how long engineers need logs for troubleshooting, what compliance requires, and cost. I usually keep recent logs in fast, searchable storage, for example 7 to 30 days, and move older logs to cheap storage like S3 with lifecycle rules for audit needs. To control cost, I reduce noisy logs, drop debug logs in production, and sample very high-volume logs. Analogy: like keeping this month's bills on your desk and older bills in a box in the storeroom.

**Key points / details:**
- Tiers: hot (fast search), warm, cold/archive (S3 Glacier, compressed).
- Elasticsearch: Index Lifecycle Management (ILM) to roll over and delete indices.
- Loki: `retention_period` in the compactor; CloudWatch: per log group retention; Splunk: index retention settings.
- Compliance in financial services can require multi-year retention for audit logs; check with the compliance team, do not guess.
- Cost levers: log levels, drop health-check logs, sampling, convert repeated logs into metrics.
- Monitor ingestion volume per service and alert on sudden spikes.

**Follow-up:** *Audit logs versus application logs?* Audit logs (who did what) often need longer, immutable retention; application debug logs usually need only short retention.

---

### Q32. What is distributed tracing? Explain traces and spans.
**Answer (say this, 30–60 sec):** Distributed tracing follows a single request as it travels through many services. A trace is the whole journey, and it is made of spans. Each span is one operation, like an HTTP call or a database query, with a start time, duration, status and attributes. A trace ID is passed between services in headers, so all spans can be joined into one tree. This shows exactly which service made the request slow or failed. Analogy: like a parcel tracking number that shows every warehouse the parcel passed through and how long it stayed.

**Key points / details:**
- Trace ID: shared by all spans of one request; span ID and parent span ID form the tree.
- Context propagation: W3C `traceparent` header (e.g. `00-<trace-id>-<span-id>-01`).
- Span attributes: http.method, http.status_code, db.statement, service.name.
- Backends: Jaeger, Grafana Tempo, Zipkin, AWS X-Ray, commercial APMs.
- Use cases: latency breakdown, dependency maps, finding the failing hop.
- Put trace_id in logs to jump from a trace to its logs.

**Follow-up:** *What breaks tracing most often?* Lost context propagation, for example a service or message queue that does not forward the trace headers, so the trace is split into pieces.

---

### Q33. What is OpenTelemetry?
**Answer (say this, 30–60 sec):** OpenTelemetry, or OTel, is a CNCF open standard and set of tools to generate, collect and export telemetry: traces, metrics and logs. It gives vendor-neutral APIs and SDKs for many languages, plus auto-instrumentation, so we instrument code once and can send data to any backend like Jaeger, Tempo, Prometheus or a commercial tool. The OpenTelemetry Collector receives, processes and exports the data. Analogy: like a universal power adapter; your device works in any country without changing the device.

**Key points / details:**
- Signals: traces (stable), metrics (stable), logs (stable in most SDKs).
- Protocol: OTLP over gRPC (4317) or HTTP (4318).
- Collector pipeline: receivers → processors (batch, memory_limiter, attributes, tail_sampling) → exporters.
- Deploy collector as agent (DaemonSet/sidecar) and/or gateway.
- Auto-instrumentation: Java agent, Python, Node.js; Kubernetes Operator can inject it.
- Semantic conventions standardise attribute names.

**Follow-up:** *Why use a Collector instead of exporting directly from apps?* It centralises config, batching, retries, sampling and secret handling, and lets you change backends without changing application code.

---

### Q34. What is trace sampling? Head-based versus tail-based?
**Answer (say this, 30–60 sec):** Storing every trace is expensive at high traffic, so we keep only a sample. Head-based sampling decides at the start of the request, for example keep 10% randomly; it is simple and cheap but may drop the rare error traces we need. Tail-based sampling decides after the trace is complete, so we can keep all errors and slow requests and only a small percentage of normal ones; it is smarter but needs more memory in the collector. Analogy: head-based is checking every tenth car at a toll gate; tail-based is reviewing the camera footage later and keeping only the accidents.

**Key points / details:**
- Head-based: `TraceIdRatioBased` sampler, `parentbased_traceidratio` keeps decisions consistent across services.
- Tail-based: OTel Collector `tail_sampling` processor with policies (status_code=ERROR, latency > 1s, probabilistic 5%).
- Tail sampling needs all spans of a trace on the same collector (load-balancing exporter by trace ID).
- Metrics should be computed before sampling (e.g. spanmetrics connector), so RED numbers remain accurate.
- Trade-off: cost versus visibility of rare events.

**Follow-up:** *Can sampling affect SLO measurement?* Yes, so do not compute SLOs from sampled traces; use metrics or load balancer logs for SLIs.

---

### Q35. What is synthetic monitoring and how is it different from real user monitoring?
**Answer (say this, 30–60 sec):** Synthetic monitoring runs scripted checks from outside, on a schedule, that act like a user: open the login page, call an API, or complete a test transaction. It finds problems even when there is no real traffic, like at night. Real user monitoring, or RUM, measures what real users actually experience in their browsers or apps. Synthetic is consistent and proactive; RUM shows real-world variety like slow networks. Analogy: synthetic is a mystery shopper visiting the store every hour; RUM is collecting feedback from every real customer.

**Key points / details:**
- Tools: Prometheus blackbox_exporter, CloudWatch Synthetics canaries, Grafana Synthetic Monitoring, Datadog/Pingdom.
- Check types: HTTP status/latency, SSL expiry, DNS, TCP, multi-step browser flows.
- Run from multiple regions to detect regional issues and avoid false alarms (alert when 2+ locations fail).
- In banking, use dedicated test accounts and test transactions that never move real money.
- Great for MTTD and for SLIs on low-traffic services.

**Follow-up:** *Example blackbox alert?* `probe_success{job="blackbox-http"} == 0` for 2 minutes from at least two probe locations.

---

### Q36. What is alert fatigue and how do you make alerts actionable?
**Answer (say this, 30–60 sec):** Alert fatigue happens when on-call engineers get too many alerts, many of them false or not important. People start ignoring them, and then a real incident is missed. To fix it, every alert that pages a human must be urgent, real and need human action, and it must have a runbook. Anything else becomes a ticket, a dashboard, or gets deleted. I review alerts regularly and remove or tune noisy ones. Analogy: the boy who cried wolf; after many false alarms, nobody comes when the wolf is real.

**Key points / details:**
- Good alert test: Is it user-impacting? Is it urgent? Can I act on it? Is it new information?
- Prefer SLO burn-rate alerts over many threshold alerts.
- Use `for:` durations, grouping and inhibition to cut duplicates.
- Every alert has severity, owner, dashboard link and runbook URL in annotations.
- Track: pages per shift, percentage actionable, false positive rate; Google suggests at most about 2 incidents per 12-hour shift.
- Hold weekly or monthly alert review meetings.

**Follow-up:** *How do you decide to delete an alert?* If in the last month it fired but nobody took action, or the action was always "ignore," it is noise; I delete it or turn it into a ticket-level alert.

---

### Q37. What is the difference between symptom-based and cause-based alerting?
**Answer (say this, 30–60 sec):** Symptom-based alerts fire on what users feel: high error rate, high latency, or SLO burn. Cause-based alerts fire on internal reasons: high CPU, a pod restart, or disk 80% full. SRE recommends paging on symptoms, because one symptom alert covers many possible causes and it always means real impact. Cause-based signals are still useful, but as tickets or dashboard information, except when they predict a certain outage, like a disk filling in two hours. Analogy: a doctor is called when the patient has a high fever, not every time one blood value changes a little.

**Key points / details:**
- Page on: SLO burn rate, error ratio, latency percentile, synthetic check failures.
- Ticket on: CPU high, single pod restart, certificate expiring in 14 days.
- Exception: predictive saturation alerts, e.g. `predict_linear(node_filesystem_avail_bytes[6h], 4*3600) < 0`.
- Causes are for debugging; symptoms are for paging.
- Reduces alert count and catches unknown failure modes.

**Follow-up:** *Is "pod restarted" ever a page?* Only if it causes user impact, which a symptom alert will already catch. CrashLoopBackOff of a critical service with no redundancy might be a page.

---

### Q38. What are on-call best practices?
**Answer (say this, 30–60 sec):** Good on-call is sustainable and well prepared. There should be a clear rotation with a primary and secondary, and enough people so nobody is on-call too often. Every alert needs a runbook, and new people shadow before going primary. There should be a handover at shift change, a clear escalation path, and fair compensation or time off after a hard night. After the rotation, we review alerts and incidents to improve. Analogy: like a fire station shift system; trained crew, clear handover, equipment ready, and rest after a big fire.

**Key points / details:**
- Rotation: weekly or follow-the-sun; at least 6–8 engineers for a single-site 24x7 rotation (Google guideline).
- Primary + secondary, with escalation to team lead or SME after a set time (e.g. 15 minutes unacknowledged).
- Tools: PagerDuty, Opsgenie, with phone/SMS/app paging.
- Handover notes: open incidents, active silences, risky changes planned.
- Ack target (e.g. 5 minutes) for critical pages.
- Limit pages per shift; track on-call load and burnout.

[Add rotation details, tools and an example night only if true.]

---

### Q39. How do you define incident severity levels?
**Answer (say this, 30–60 sec):** Severity levels tell everyone how serious an incident is and what response is needed. A common scale is SEV1 to SEV4. SEV1 is a critical outage: many users affected, money or data at risk, all hands and leadership informed immediately. SEV2 is major impact on part of users or a key feature. SEV3 is minor, with a workaround. SEV4 is low impact, handled in normal working hours. The definitions must be clear and based on user and business impact, so nobody wastes time debating. Analogy: like hospital triage colours: red is immediate, green can wait.

**Key points / details:**

| Level | Example | Response |
|---|---|---|
| SEV1 | Payments down for all customers | Page immediately, IC, exec updates every 30 min, status page |
| SEV2 | One region or major feature degraded | Page, IC, updates every 60 min |
| SEV3 | Minor feature broken, workaround exists | Business hours, ticket |
| SEV4 | Cosmetic, no user impact | Backlog |

- Criteria: users affected, revenue/transaction impact, data loss/security, regulatory reporting needs.
- When unsure, declare higher; you can downgrade later.
- Postmortem required for SEV1/SEV2.

**Follow-up:** *Who decides the severity?* The first responder declares an initial level, and the incident commander can adjust it as the impact becomes clear.

---

### Q40. What does an incident commander do?
**Answer (say this, 30–60 sec):** The incident commander, or IC, leads and coordinates the response; they do not usually fix the problem themselves. The IC sets priorities, assigns roles like operations lead and communications lead, makes decisions such as rollback or failover, keeps a timeline, and makes sure updates go out on time. This keeps engineers focused on fixing, and avoids chaos where everyone does the same thing. Analogy: like the conductor of an orchestra; they do not play an instrument, but everyone plays together because of them.

**Key points / details:**
- Based on Incident Command System (ICS), used by Google, PagerDuty and others.
- Roles: IC, Ops/Tech lead (hands on keyboard), Communications lead, Scribe, Subject Matter Experts.
- IC duties: declare incident, open war room/channel, assign roles, track actions, decide escalation, declare resolved.
- Hands off IC role clearly if shift changes ("I am handing IC to X").
- Keep a single source of truth: incident channel and document.
- Calls the postmortem and owner after resolution.

**Follow-up:** *Should the most senior engineer be IC?* Not necessarily. The best expert is often more useful fixing the problem; the IC needs coordination and communication skills.

---

### Q41. How do you handle communication during an incident? What is the role of a status page?
**Answer (say this, 30–60 sec):** Communication must be regular, clear and from one owner. Internally we use a dedicated incident channel and post updates at fixed intervals: what is impacted, what we know, what we are doing, and next update time. Externally, a status page tells customers there is a known issue, so the support team is not flooded with calls. In banking, there may also be regulatory or client notification rules. Analogy: like airport announcements during a delay: "flight delayed, reason, next update in 30 minutes."

**Key points / details:**
- Update template: Impact, Current status, Actions in progress, Next update at [time].
- Separate channels: technical war room versus stakeholder updates.
- Status page tools: Atlassian Statuspage, Instatus, or internal pages; states: Investigating, Identified, Monitoring, Resolved.
- Use simple language, no internal jargon or blame; do not guess root cause publicly.
- Update even when there is no news ("still investigating, next update 15:30").
- Host the status page outside your main infrastructure.

**Follow-up:** *Why fixed update intervals?* Stakeholders stop interrupting engineers to ask for status, because they know when the next update will come.

---

### Q42. Why "mitigate first, root cause later"?
**Answer (say this, 30–60 sec):** During an incident, the first goal is to stop user impact as fast as possible, not to understand everything. So we use quick, safe actions: roll back the last deployment, fail over to another region, scale up, disable a feature flag, or restart a stuck component. Once users are fine, we can investigate the root cause calmly, with evidence saved. Debugging live while customers suffer increases MTTR. Analogy: if a pipe bursts at home, you first close the main water valve, then you find out why the pipe broke.

**Key points / details:**
- Common mitigations: rollback, feature flag off, traffic shift/failover, scale out, rate limit, block bad client, restart.
- Ask first: "What changed recently?" Most incidents follow a change.
- Preserve evidence before restarting: logs, heap/thread dumps, metrics snapshot, screenshots.
- Rollback must be fast and tested; prefer immutable artifacts.
- Record each action with time in the incident timeline.
- After mitigation, move to "Monitoring," then resolve and plan the postmortem.

**Follow-up:** *When is rollback not possible?* When a database schema or data migration is not backward compatible. That is why we use expand-and-contract migrations and roll forward with a fix if needed.

---

### Q43. Walk me through how you handle a production incident from alert to closure.
**Answer (say this, 30–60 sec):** First I acknowledge the alert quickly and check the impact on users using dashboards and SLOs. If it is real, I declare an incident with a severity and open a channel, and bring in the right people or an incident commander. Then I check what changed recently, such as a deployment or config change, and mitigate first, often with a rollback. I post regular updates. After the service is stable, I monitor, close the incident, and lead or join the RCA and postmortem, with action items to prevent repeat. Analogy: like an ambulance team: arrive, assess, stabilise the patient, take to hospital, then the doctors find the root cause.

**Key points / details:**
- Steps: Detect → Acknowledge → Triage/Assess impact → Declare and assign roles → Mitigate → Communicate → Resolve → Postmortem → Follow up.
- Triage questions: Who is affected? Since when? What changed? Is it getting worse?
- Tools: Grafana/Prometheus for symptoms, Splunk/CloudWatch logs for errors, Jenkins history for recent deployments.
- Close only after metrics confirm recovery.

**Follow-up:** *What if you cannot find the cause quickly?* Escalate early to SMEs, keep mitigating (failover, scale, feature flags), and keep communicating. Escalating is not a weakness; delaying is the risk.

---

### Q44. What is a blameless postmortem?
**Answer (say this, 30–60 sec):** A blameless postmortem is a written review after an incident that focuses on what happened and why the system allowed it, not on who made a mistake. We assume people acted with the best information they had at that time. If people fear blame, they hide information, and the same problem happens again. The output is a shared learning document and concrete action items. Analogy: aviation investigations; they look at why the cockpit design and process led to the error, so all pilots fly safer.

**Key points / details:**
- Trigger: SEV1/SEV2, error budget breach, data loss, on-call intervention, or a near miss worth learning from.
- Write within a few days while memory is fresh; review in a meeting; publish widely.
- Language: "the deploy pipeline allowed an untested config," not "Ravi pushed a bad config."
- Blameless does not mean no accountability; owners still own action items.
- Celebrate good postmortems; share them across teams.

**Follow-up:** *Did you do RCAs?* Yes.

---

### Q45. What does a good postmortem template contain?
**Answer (say this, 30–60 sec):** A good postmortem has a short summary, the impact with numbers, a detailed timeline, the root cause and contributing factors, how it was detected and mitigated, what went well, what went wrong, where we got lucky, and action items with owners and due dates. It should be easy for someone outside the team to understand. Analogy: like a police accident report: what happened, when, why, damage, and what changes will prevent the next accident.

**Key points / details:**
- Header: title, date, severity, authors, status, incident duration.
- Summary: 2–3 sentences.
- Impact: users affected, failed transactions, error budget consumed, SLA impact.
- Timeline (UTC): first bad event, detection, ack, key actions, mitigation, resolution.
- Root cause and trigger; contributing factors (process, tooling, monitoring gaps).
- Detection: how found, how could it be found sooner (MTTD).
- Lessons: what went well / poorly / lucky.
- Action items table: action, type (prevent/detect/mitigate), owner, priority, ticket, due date.

**Follow-up:** *What is the difference between the trigger and the root cause?* The trigger is the event that started it, like a deploy; the root cause is the underlying weakness, like no config validation in the pipeline.

---

### Q46. Explain the 5 Whys technique and its limitations.
**Answer (say this, 30–60 sec):** The 5 Whys is a simple RCA method: you ask "why" repeatedly, usually about five times, to go from the visible symptom to a deeper cause. For example: payments failed, why? The database ran out of connections. Why? A new release opened connections without closing them. Why? The code review missed it. Why? No load test in the pipeline. Why? Load tests were not part of the release standard. The fix is at that deeper level. Analogy: like a child asking "why" again and again until you reach the real reason.

**Key points / details:**
- Strengths: simple, fast, gets past the obvious "human error."
- Limitations: complex systems have multiple causes, not a single chain; result depends on who asks; can stop too early or lead to blame.
- Better: combine with a fishbone diagram, or ask "how" and "what made this possible" for each contributing factor.
- Never stop at "human error"; ask why the system allowed it.
- Each "why" should be backed by evidence (logs, metrics, timeline).

**Follow-up:** *What if the answer is "someone made a mistake"?* Then ask why the system made the mistake easy and the impact large, for example no validation, no guardrail, or no canary. The fix is a system change.

---

### Q47. How do you make sure postmortem action items actually get done?
**Answer (say this, 30–60 sec):** Every action item must be specific, have one owner, a priority and a due date, and be tracked as a ticket in the normal backlog, like Jira, not only in the document. We review open postmortem items in a weekly or monthly reliability meeting, and leadership sees the status. The error budget policy can also force priority when reliability is poor. Analogy: like a doctor's prescription; it only helps if you actually buy the medicine and take it on schedule.

**Key points / details:**
- SMART actions: "add config schema validation to the Jenkins deploy stage" not "be more careful."
- Classify: prevent, detect, mitigate, process.
- Link tickets to the postmortem; label them (e.g. `postmortem`, `SEV1`).
- Avoid too many items; choose the few that give the most risk reduction.

**Follow-up:** *What if an action item is too big?* Split it, deliver a quick interim mitigation first, and schedule the long-term fix with a clear owner.

---

### Q48. What is a runbook and what makes a good one?
**Answer (say this, 30–60 sec):** A runbook is a step-by-step guide for handling a specific alert or operational task. It tells the on-call engineer what the alert means, how to check impact, how to diagnose, how to mitigate, and when and to whom to escalate. A good runbook is short, tested, kept up to date, and linked directly from the alert. It lets any trained engineer respond at 3 a.m. without guessing. Analogy: like the emergency instruction card in an aircraft seat pocket.

**Key points / details:**
- Sections: alert description, impact, dashboards/log queries, diagnosis steps, mitigation steps, verification, escalation contacts, related links.
- Store in a wiki or Git (runbooks as code) and link via alert annotation `runbook_url`.
- Use copy-paste commands with placeholders; avoid vague steps like "check the server."
- Review after each incident where the runbook was used or missing.
- Test runbooks in game days or drills.

**Follow-up:** *How do you keep runbooks from getting outdated?* Make "update runbook" a standard postmortem action, review them in on-call handover, and give each runbook an owner and last-reviewed date.

---

### Q49. What is runbook automation and auto-remediation? What are the risks?
**Answer (say this, 30–60 sec):** Runbook automation means turning the manual steps of a runbook into scripts or jobs that a person can run with one click, or that run automatically when an alert fires. For example, clearing a full disk of old logs, restarting a stuck worker, or scaling out when a queue grows. It reduces MTTR and toil and removes human typing mistakes. The risk is that automation can hide real problems or make an outage worse if it loops, so it needs limits and logging. Analogy: like an automatic sprinkler system; great for small fires, but you still need to know why the fire started.

**Key points / details:**
- Maturity path: documented runbook → script → one-click job (Jenkins, Rundeck, AWS SSM Automation) → automatic trigger → fix the root cause permanently.
- Triggers: Alertmanager webhook, CloudWatch alarm → Lambda/SSM, Kubernetes operators and probes.
- Safety: rate limits, max retries, blast-radius limits (one node at a time), dry-run mode, audit logs, notify humans.
- Always create a ticket when auto-remediation runs, so recurring issues are visible.
- From my experience, wrapping repeated deployment steps in shared Jenkins libraries is the same idea: tested, reusable automation instead of manual steps.

**Follow-up:** *When should you not auto-remediate?* When the action is destructive or irreversible, like deleting data or failing over a database, or when the cause is not well understood. Keep a human in the loop there.

---

### Q50. How is change management linked to incidents, and how do you make changes safer?
**Answer (say this, 30–60 sec):** A large share of production incidents is caused by changes: deployments, config changes and infrastructure updates. So change management is one of the best ways to improve reliability. But heavy manual approval boards slow teams and do not always reduce failures. The SRE approach is to make changes small, automated, tested and progressive, with canary or blue-green releases, quick rollback, and automatic tracking of every change so on-call can see "what changed" during an incident. In banking, we keep the audit trail and approvals that regulators need, but automate them in the pipeline. Analogy: like changing a tyre on a moving bus; you do it carefully, one wheel at a time, with a spare ready.

**Key points / details:**
- DORA metrics: change failure rate, deployment frequency, lead time, and time to restore service.
- Safer changes: small batches, CI tests, canary/blue-green, feature flags, automated rollback on SLO burn.
- Change freeze during peak periods or when the error budget is exhausted.
- Record changes as Grafana annotations and in the ITSM tool (e.g. ServiceNow change tickets) for correlation.
- Postmortems should check: was the change tested, reviewed, and rolled out progressively?
- From my experience, being the escalation point for deployment failures showed me that standard, shared pipeline steps reduce the variation that causes failed changes.

**Follow-up:** *How do you balance CAB approvals with fast delivery?* Use pre-approved "standard changes" for low-risk, automated pipeline deployments with evidence attached automatically, and keep full CAB review only for high-risk changes.

