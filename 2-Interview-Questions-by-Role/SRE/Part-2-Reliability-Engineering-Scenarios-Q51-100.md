# SRE — Part 2: Reliability Engineering, Troubleshooting, Scenarios & Behavioral (Q51–Q100)

> **How to use:** Read the "Answer" part out loud until you can say it in 30–60 seconds without looking.
> Use "Key points" only when the interviewer goes deeper; the "Follow-up" prepares you for the next question.
> Values in [brackets] are placeholders — replace them with your real numbers or remove them; never invent figures.

---

### Q51. How do you do capacity planning and forecasting for a service?

**Answer (say this, 30–60 sec):** I start with the demand side and the supply side. Demand is the business driver, like requests per second, users or transactions, and how it grows over time. Supply is how much one instance or node can handle before latency breaks the SLO — I find that number with a load test, not a guess. Then I forecast: take the historical trend, add known events like a sale or month-end batch, and keep headroom so we can lose one AZ or one node and still be fine. I review it every quarter. It is like planning a wedding hall: count guests, know how many fit per table, and keep a few spare tables.

**Key points / details:**
- Formula: `instances needed = peak RPS / safe RPS per instance`, then add N+1 (or N+AZ) redundancy.
- Target utilisation, e.g. keep CPU at about 60–70% at peak so there is room for spikes and failover.
- Forecast with trend + seasonality (Prometheus `predict_linear()`, simple linear regression, or Holt-Winters).
- Plan for lead time: on-prem hardware takes weeks; cloud quotas and reserved instances also need time.
- Watch the bottleneck that is not CPU: DB connections, IOPS, network bandwidth, licences, IP addresses in subnets.

**Follow-up:** *How do you predict when a disk will be full?* — I use `predict_linear(node_filesystem_avail_bytes[6h], 4*3600) < 0` in Prometheus to alert when the disk will be full within four hours.

---

### Q52. What is the difference between load, stress, soak and spike testing?

**Answer (say this, 30–60 sec):** All four put traffic on the system, but they answer different questions. A load test checks the expected peak — can we meet the SLO at normal busy traffic? A stress test pushes beyond the peak until something breaks, so we learn the breaking point and how it fails. A soak test runs normal load for many hours to find slow problems like memory leaks or connection leaks. A spike test sends a sudden jump in traffic to see if autoscaling and queues react in time. Think of a bridge: load test is normal traffic, stress test is adding trucks until it bends, soak test is traffic for a whole week, spike test is a parade arriving at once.

**Key points / details:**
- Load: expected peak, pass/fail against SLO (for example p95 < [X] ms, errors < [Y]%).
- Stress: find the knee of the latency curve and check it fails gracefully (429/503, not crash).
- Soak: 8–24+ hours; watch memory, file descriptors, DB connections, disk growth, GC time.
- Spike: 5–10x jump in seconds; checks HPA, cluster autoscaler, cold starts, connection pools.
- Test in a production-like environment with production-like data size; otherwise results lie.
- Also measure the system's dependencies, not just the service you are testing.

**Follow-up:** *Which one finds a memory leak?* — The soak test, because a leak only shows after hours of steady traffic as a slow rising memory line.

---

### Q53. How would you run a load test with k6, JMeter or Locust?

**Answer (say this, 30–60 sec):** First I define the goal: target RPS, the user journey, and the pass criteria from the SLO. Then I pick the tool. k6 is my first choice for engineers because scripts are JavaScript, it is light and easy to put in CI. JMeter is older, GUI-based, and good for complex protocols and teams that already use it. Locust is Python, good if the team knows Python and needs custom user behaviour. I ramp up slowly, watch both the client results and the server dashboards, and make sure the load generator itself is not the bottleneck. It is like testing a car on a dyno — you must also check the dyno is strong enough.

**Key points / details:**
- k6 example: `stages: [{duration:'5m', target:200}, {duration:'20m', target:200}, {duration:'5m', target:0}]` with `thresholds: { http_req_duration: ['p(95)<300'], http_req_failed: ['rate<0.01'] }`.
- Run k6 in CI so a pipeline fails if thresholds break (performance regression gate).
- JMeter: run in non-GUI mode for real tests: `jmeter -n -t plan.jmx -l results.jtl`.
- Locust: `locust -f locustfile.py --headless -u 500 -r 50 --host https://api`; distributed with master/workers.
- Use an open model (fixed arrival rate) to avoid "coordinated omission" hiding latency.
- Use realistic data, think time, and auth tokens; warm caches the same way production does.

**Follow-up:** *What is coordinated omission?* — When a closed-loop tool waits for slow responses before sending the next request, it sends less load exactly when the system is slow, so measured latency looks better than reality; arrival-rate executors fix this.

---

### Q54. How do you approach performance tuning of a slow service?

**Answer (say this, 30–60 sec):** I never tune by guessing. First I measure where the time goes. I use the RED method for the service — rate, errors, duration — and the USE method for resources — utilisation, saturation, errors. Tracing shows me which span is slow: the code, the database, or a downstream call. Then I fix the biggest bottleneck first, change one thing at a time, and measure again with the same load test. Common wins are slow queries, missing indexes, too-small connection pools, chatty calls, and wrong JVM or container limits. It is like fixing traffic: find the one blocked junction, not repaint the whole road.

**Key points / details:**
- RED for request-driven services; USE (Brendan Gregg) for CPU, memory, disk, network.
- Tools: distributed tracing (Jaeger/Tempo/X-Ray), profilers (async-profiler, pprof, py-spy), flame graphs.
- Linux quick check: `uptime`, `vmstat 1`, `mpstat -P ALL 1`, `iostat -xz 1`, `free -m`, `sar -n DEV 1`, `top`.
- Database: `EXPLAIN ANALYZE`, slow query log, index usage, N+1 query patterns.
- Container: CPU throttling from low limits (`container_cpu_cfs_throttled_periods_total`), JVM heap vs container memory.
- Caching, batching, async processing and compression are common design-level fixes.

**Follow-up:** *What is a flame graph?* — A visual of sampled stack traces where width shows how much CPU time a function uses, so the widest boxes are where to optimise.

---

### Q55. What is chaos engineering and what are its principles?

**Answer (say this, 30–60 sec):** Chaos engineering means running careful, planned experiments that inject failure, to prove the system survives it before a real failure happens. The principles are: define the steady state using a business metric, like successful orders per minute; make a hypothesis that the steady state will continue during the failure; inject real-world events like killing a pod, adding latency or losing a zone; keep the blast radius small with a stop button; and automate the experiments so they run regularly. It is not random breaking — it is science. It is like a fire drill: planned, safe, and you learn where the exits are blocked.

**Key points / details:**
- Steady state = measurable output (SLI), not "CPU looks normal".
- Hypothesis example: "If one of three payment pods dies, error rate stays below 0.1%."
- Start in staging, then a small slice of production; have abort conditions tied to SLO alarms.
- Typical faults: pod/node kill, network latency/loss, DNS failure, CPU/memory pressure, AZ loss, dependency down.
- Prerequisites: good observability, on-call ready, rollback ready, stakeholders informed.
- Output: action items (missing retries, wrong timeouts, single points of failure) tracked like postmortem items.

**Follow-up:** *When should you NOT run chaos experiments?* — When the system has no basic observability or known unfixed weaknesses, or during a freeze or ongoing incident; fix the known problems first.

---

### Q56. Which chaos tools have you seen, and how do you run a game day?

**Answer (say this, 30–60 sec):** For Kubernetes, Chaos Mesh and LitmusChaos are popular open-source tools. They define experiments as custom resources, like PodChaos or NetworkChaos. A game day is a planned session where the team runs a failure scenario together, watches dashboards, practises the runbook, and writes down gaps. In my DevOps work I have done failure testing like killing pods and checking rollouts [describe only what you really did]. A game day is like a rehearsal before the real show.

**Key points / details:**
- Chaos Mesh: `PodChaos`, `NetworkChaos` (delay, loss), `StressChaos`, `IOChaos`, `DNSChaos`, scheduled via `Schedule`.
- LitmusChaos: ChaosHub experiments (pod-delete, node-drain, network-latency), with probes to check steady state.
- AWS FIS: experiment templates, targets by tags, actions (`aws:ec2:stop-instances`, `aws:eks:pod-delete`, network disruption), stop conditions on CloudWatch alarms.
- Game day roles: facilitator, operator, observer/scribe, incident commander.
- Steps: pick scenario, hypothesis, notify, run, observe, abort if needed, debrief, track actions.
- Measure time to detect and time to mitigate during the game day, and test the alerts and runbooks too.

**Follow-up:** *How do you limit blast radius?* — Target a small percentage of pods or one AZ, use tags or label selectors, set a duration, and add an automatic stop condition on SLO alarms.

---

### Q57. What high availability patterns do you use — redundancy, multi-AZ and multi-region?

**Answer (say this, 30–60 sec):** High availability means removing single points of failure. First, redundancy: at least two or three copies of every component, behind a load balancer with health checks. Second, spread them across availability zones, because one data centre can fail. Multi-AZ covers most failures with low latency and simple data replication. Multi-region protects against a full region outage, but it is much more expensive and complex, mainly because of data. It is like a hospital with backup generators in different buildings.

**Key points / details:**
- Remove SPOFs at every layer: DNS, LB, app, cache, DB, queue, NAT gateway, secrets, CI/CD.
- Multi-AZ: ALB across AZs, ASG/node groups in 3 AZs, RDS Multi-AZ (synchronous standby), EKS topology spread.
- Multi-region: Route 53 failover/latency routing, Aurora Global Database, DynamoDB global tables, S3 CRR.
- Availability math: serial dependencies multiply (99.9% x 99.9% = 99.8%); parallel redundancy improves it: 1 − (1 − A)^n.
- Plan for N+1 capacity: if one AZ of three fails, the other two must carry 100% of the load.
- Do not forget static stability: the system should keep working without the control plane during a failure.

**Follow-up:** *Why not always go multi-region?* — Cost, data consistency, and operational complexity rise a lot; choose it only when the business RTO/RPO or regulation needs it.

---

### Q58. What is the difference between active-active and active-passive?

**Answer (say this, 30–60 sec):** In active-passive, one site serves all traffic and the other waits as a standby. When the active one fails, we fail over. It is simpler for data because only one site writes, but failover takes time and the standby may not really work if it is never used. In active-active, both sites serve traffic at the same time. Failover is fast because the other site is already warm, but you need to handle data written in two places, conflicts, and enough capacity in each site to take all the traffic. It is like two cashiers: both working, or one sitting ready to help.

**Key points / details:**
- Active-passive: lower cost, simple writes, RTO minutes to hours; risk of "stale standby" — test failover regularly.
- Active-active: lower RTO, better use of resources, but needs conflict resolution or data partitioning (home region per user).
- Each active site must have headroom: two sites at 50% each so one can carry 100%.
- Traffic steering: DNS (Route 53 weighted/latency/failover with health checks), global load balancers, anycast.
- DNS TTL affects failover speed; clients and resolvers may cache longer than the TTL.
- Warm standby is a middle ground: scaled-down copy running, scaled up during failover.

**Follow-up:** *How do you avoid split-brain in active-passive databases?* — Use a quorum-based or managed failover with fencing so the old primary cannot accept writes after a new primary is promoted.

---

### Q59. Explain RTO, RPO and the main disaster recovery strategies.

**Answer (say this, 30–60 sec):** RTO, recovery time objective, is how long the business can be down — how fast we must be back. RPO, recovery point objective, is how much data we can lose, measured in time — for example, the last five minutes of transactions. Smaller numbers cost more. On AWS the four common strategies, from cheap to expensive, are: backup and restore, pilot light, warm standby, and multi-site active-active. We pick based on what the business agrees, not what engineering likes. It is like house insurance: the more you pay, the faster and more completely you are made whole.

**Key points / details:**
- Backup and restore: RPO hours, RTO hours to a day; lowest cost.
- Pilot light: core data replicated, minimal infra off or tiny; RTO tens of minutes to hours.
- Warm standby: scaled-down full copy running; RTO minutes.
- Multi-site active-active: RTO/RPO near zero; highest cost and complexity.
- RPO is driven by replication/backup frequency (async replication lag = possible data loss).
- RTO includes detection, decision, DNS change, scaling, data checks — not just "start servers".
- Infrastructure as code (Terraform) makes rebuilds repeatable and reduces RTO.

**Follow-up:** *Who decides RTO and RPO?* — The business owners, using a business impact analysis; engineering explains the cost and builds to meet it.

---

### Q60. How do you make backups reliable, and how do you test restores?

**Answer (say this, 30–60 sec):** A backup is only real if you have restored it. I follow the 3-2-1 idea: three copies, on two types of storage, one off-site or in another account or region. Backups should be automated, encrypted, and protected from deletion, so ransomware or a bad script cannot remove them. Then I schedule restore tests: restore into a separate environment, check the data with queries or row counts, and measure how long it took, because that is your real RTO. It is like a spare tyre — you must check it has air before the trip.

**Key points / details:**
- Types: full, incremental, snapshots, continuous (point-in-time recovery, e.g. RDS PITR, WAL archiving).
- Immutability: S3 Object Lock, AWS Backup Vault Lock, cross-account copies, MFA delete.
- Kubernetes: Velero for cluster objects and persistent volumes; etcd snapshots for self-managed clusters (`etcdctl snapshot save`).
- Monitor backup jobs: alert on failure, on missing backups, and on size changes that look wrong.
- Restore test checklist: time taken, data integrity, app can start, secrets/keys available.
- Keep runbooks for restore and practise them in game days.

**Follow-up:** *Is database replication a backup?* — No; replication copies mistakes too, like a `DROP TABLE`, so you still need point-in-time backups.

---

### Q61. Explain the CAP theorem in simple words.

**Answer (say this, 30–60 sec):** CAP says that in a distributed system, when there is a network partition — some nodes cannot talk to others — you must choose between consistency and availability. Consistency means every read gets the latest write or an error. Availability means every request gets a response, even if the data may be old. Partitions will happen, so the real choice is C or A during a partition. Banks usually choose consistency for balances; a shopping cart or social feed may choose availability. Imagine two bank branches with the phone line cut: either stop withdrawals, or allow them and risk overdraft.

**Key points / details:**
- P is not optional in real networks; the choice is CP vs AP during a partition.
- CP examples: etcd, ZooKeeper, Consul (Raft/ZAB quorum); minority side refuses writes.
- AP examples: Cassandra, DynamoDB (default eventually consistent reads), DNS.
- PACELC extends it: if Partition, choose A or C; Else, choose Latency or Consistency.
- Many databases let you tune per request (Cassandra consistency levels, DynamoDB strongly consistent reads).
- Practical point: choose per feature, not per company.

**Follow-up:** *Why does etcd need an odd number of members?* — It needs a majority quorum; 3 nodes tolerate 1 failure and 5 tolerate 2, while adding a 4th gives no extra tolerance over 3.

---

### Q62. What are consistency models and how does quorum work?

**Answer (say this, 30–60 sec):** A consistency model tells you what a reader can see after a write. Strong consistency means everyone sees the latest write immediately. Eventual consistency means replicas will agree later, so a read may be old for a short time. In between there are models like read-your-writes. Quorum is a voting rule: with N replicas, a write must reach W nodes and a read must ask R nodes. If R plus W is greater than N, the read and write sets overlap, so the read sees the latest value. It is like asking enough friends that at least one of them was at the meeting.

**Key points / details:**
- Rule: `R + W > N` gives strong-ish reads; e.g. N=3, W=2, R=2.
- `W = N` makes writes slow and fragile; `R = 1, W = 1` is fast but eventually consistent.
- Majority quorum = floor(N/2) + 1; tolerates floor((N−1)/2) failures.
- Raft/Paxos use a leader plus majority to commit; used by etcd, Consul, CockroachDB.
- Eventual consistency issues: stale reads, conflicts; solved with versioning, last-write-wins, vector clocks, CRDTs.
- Replica lag in MySQL/Postgres read replicas is a common real-world eventual-consistency bug ("I saved but it disappeared").

**Follow-up:** *How do you fix "read after write shows old data" with read replicas?* — Route reads for that user to the primary for a short time after a write, or use session/sticky consistency.

---

### Q63. What is idempotency and why does it matter for reliability?

**Answer (say this, 30–60 sec):** An operation is idempotent if doing it many times has the same result as doing it once. This matters because in distributed systems we retry — a request may time out even though the server actually processed it. If a payment API is not idempotent, a retry can charge the customer twice. The common fix is an idempotency key: the client sends a unique ID with the request, the server stores the result for that ID, and if the same ID comes again it returns the saved result instead of doing the work again. It is like a lift button — pressing it five times still calls the lift once.

**Key points / details:**
- HTTP: GET, PUT, DELETE are idempotent by definition; POST is not unless you add a key.
- Pattern: `Idempotency-Key` header, stored with result and TTL in DB/Redis, unique constraint to handle races.
- Message queues often deliver "at least once" (SQS standard, Kafka by default), so consumers must be idempotent.
- Use upserts, conditional writes (`If-Match`, DynamoDB condition expressions), and dedup tables.
- Infrastructure too: Terraform, Ansible and `kubectl apply` are designed to be idempotent; scripts should be as well.
- Only retry operations that are safe (idempotent); otherwise retries create duplicates.

**Follow-up:** *Does Kafka give exactly-once?* — Kafka has idempotent producers and transactions for exactly-once within Kafka, but end-to-end with external systems you still need idempotent consumers.

---

### Q64. How should retries be done — what are exponential backoff and jitter?

**Answer (say this, 30–60 sec):** Retries help with short, temporary errors, but bad retries can kill a system. If every client retries immediately, a struggling service gets two or three times more traffic. So we use exponential backoff: wait 100 milliseconds, then 200, then 400, with a maximum. And we add jitter, which is randomness, so thousands of clients do not all retry at the same moment. We also limit the number of retries, only retry safe errors like timeouts or 503, and retry at one layer only. It is like people redialling a busy phone line — if everyone waits a random time, more calls get through.

**Key points / details:**
- Full jitter (AWS recommendation): `sleep = random(0, min(cap, base * 2^attempt))`.
- Retry on: timeouts, connection resets, 429, 502/503/504; do not retry 400/401/403/404 or non-idempotent POST without a key.
- Honour `Retry-After` headers.
- Retry budgets: allow retries only up to e.g. 10% of normal traffic (gRPC, Envoy, Finagle support this).
- Retry amplification: 3 layers x 3 retries = 27x load at the bottom; retry only at the edge or one layer.
- Combine with timeouts and circuit breakers; retries without a circuit breaker extend outages.

**Follow-up:** *Why is jitter needed if we already have backoff?* — Without jitter, clients that failed together retry together in synchronised waves; jitter spreads them over time.

---

### Q65. How do you choose timeouts?

**Answer (say this, 30–60 sec):** Every network call must have a timeout, because a call without a timeout can hang forever and hold threads and connections. I set timeouts based on measured latency of the dependency — usually a bit above its p99 — and not on a random big number like 60 seconds. Timeouts must also get smaller as you go deeper: if the user-facing request has two seconds, the downstream calls must fit inside that. Many systems pass a deadline along the chain so each service knows how much time is left. It is like a restaurant order: if the kitchen will not finish in time, better to tell the guest early.

**Key points / details:**
- Separate connect timeout (short, e.g. 1–3 s) and read/request timeout (based on p99 + margin).
- Outer timeout must be greater than inner timeout x retries, or retries are wasted.
- gRPC deadlines propagate automatically; in HTTP pass a header with remaining budget.
- Defaults are often dangerous: some HTTP clients and JDBC drivers have no timeout or very long ones.
- Layers to check: client, LB idle timeout (ALB default 60 s), ingress/NGINX `proxy_read_timeout`, app, DB `statement_timeout`.
- Mismatched idle timeouts (app keep-alive shorter than LB) cause random 502s.

**Follow-up:** *What happens if the LB idle timeout is longer than the backend keep-alive?* — The backend may close a connection the LB is about to reuse, and the LB returns a 502; keep backend keep-alive longer than the LB idle timeout.

---

### Q66. Explain circuit breakers and bulkheads.

**Answer (say this, 30–60 sec):** A circuit breaker protects you from a failing dependency. It counts failures; when they pass a threshold it "opens" and fails fast for a while, without calling the dependency. After a cool-down it goes "half-open", lets a few test requests through, and closes again if they succeed. This stops you wasting threads and gives the dependency time to recover. A bulkhead isolates resources — separate thread pools or connection pools per dependency — so one slow dependency cannot use up everything. Circuit breaker is like the fuse in your house; bulkhead is like the separate compartments in a ship.

**Key points / details:**
- States: closed → open (fail fast, return fallback) → half-open (trial) → closed.
- Config: failure rate threshold (e.g. 50%), minimum calls, open duration, slow-call threshold.
- Libraries/tools: Resilience4j (Java), Polly (.NET), Envoy/Istio outlier detection and connection pool limits.
- Fallbacks: cached data, default value, degrade feature, queue for later.
- Bulkheads: per-dependency thread pools, separate node pools for critical workloads, separate DB connection pools, cell-based architecture.
- Kubernetes analogy: ResourceQuotas and namespaces are a kind of bulkhead between teams.

**Follow-up:** *What does Istio outlier detection do?* — It ejects unhealthy endpoints from the load-balancing pool after consecutive errors for a period, like a per-host circuit breaker.

---

### Q67. What are rate limiting, load shedding and graceful degradation?

**Answer (say this, 30–60 sec):** These protect the service when demand is higher than capacity. Rate limiting caps how many requests a client can send, for example 100 per second per API key, and returns 429 when exceeded. Load shedding is when the server itself drops some work when it is overloaded, preferably the less important work, to keep the important work fast. Graceful degradation means switching off non-critical features — like recommendations — so the core feature, like checkout, keeps working. It is better to serve 90% of users well than 100% badly. It is like a restaurant at full capacity: stop seating new guests and offer a shorter menu.

**Key points / details:**
- Algorithms: token bucket (allows bursts), leaky bucket, fixed window, sliding window.
- Where: API gateway, NGINX `limit_req`, Envoy/Istio rate limit, AWS WAF rate-based rules, API Gateway usage plans.
- Distributed limits need a shared store (Redis) or a global rate limit service.
- Load shedding signals: queue length, concurrency, latency; drop early (at the edge) and cheaply; return 503 with `Retry-After`.
- Priority: critical (payments) > normal > background/batch; shed in reverse order.
- Degradation via feature flags or kill switches, serve stale cache, static fallback pages.

**Follow-up:** *Token bucket vs leaky bucket?* — Token bucket allows short bursts up to bucket size while keeping an average rate; leaky bucket smooths output to a constant rate.

---

### Q68. What are thundering herd and cascading failures, and how do you prevent them?

**Answer (say this, 30–60 sec):** A thundering herd is when many clients do the same thing at the same moment — for example all retry together, or all reconnect after a restart, or all reload a cache key that just expired. A cascading failure is when one part fails, its load moves to the others, they overload and fail too, and the failure spreads like dominoes. Usually it starts with overload, slow responses, retries adding more load, and health checks killing busy instances. Prevention is the toolkit we discussed: jitter, backoff, timeouts, circuit breakers, load shedding, and enough capacity headroom. It is like everyone leaving a stadium through one gate at once.

**Key points / details:**
- Herd causes: synchronised cron jobs, cache expiry at the same time, clients reconnecting after an outage, mass pod restarts.
- Fixes: jitter on schedules and TTLs, request coalescing (single-flight), staggered restarts, slow start on LBs.
- Cascade triggers: losing one AZ without N+1 capacity, retry storms, liveness probes that fail under load and restart pods.
- Liveness probes should not check dependencies; otherwise a DB issue restarts all your pods.
- Use admission control and limit concurrency per instance so instances stay healthy under overload.
- Recovery: sometimes you must block traffic, let the system warm up, then let traffic back gradually.

**Follow-up:** *Why can autoscaling make a cascade worse?* — New instances start cold and may hammer the DB with connections and cache misses; scaling the app does not help if the bottleneck is the database.

---

### Q69. Explain liveness, readiness and startup probes in Kubernetes.

**Answer (say this, 30–60 sec):** Readiness answers "can this pod take traffic now?" If it fails, Kubernetes removes the pod from the Service endpoints, but does not restart it. Liveness answers "is this process stuck?" If it fails, the kubelet restarts the container. Startup probe is for slow-starting apps: while it runs, liveness and readiness are paused, so the app is not killed while it is still booting. A common mistake is making liveness check the database — then a DB problem restarts every pod. It is like a shop: readiness is the "open" sign, liveness is checking the shopkeeper is awake.

**Key points / details:**
- Types: `httpGet`, `tcpSocket`, `exec`, `grpc`.
- Settings: `initialDelaySeconds`, `periodSeconds`, `timeoutSeconds` (default 1 s), `failureThreshold`, `successThreshold`.
- Liveness: cheap, local check only; readiness may include critical dependency or warm-up state.
- Startup probe: `failureThreshold x periodSeconds` = maximum boot time allowed (e.g. 30 x 10 s = 5 min).
- Missing readiness probe means traffic hits pods before the app is ready — errors during every deploy.
- Debug: `kubectl describe pod` events show "Liveness probe failed", restart count, and `kubectl get endpoints`.

**Follow-up:** *What happens if the readiness probe fails on all pods?* — The Service has no endpoints, so callers get connection refused or 503 from ingress; it is a full outage even though pods are running.

---

### Q70. What are PodDisruptionBudgets and topology spread constraints?

**Answer (say this, 30–60 sec):** A PodDisruptionBudget, or PDB, tells Kubernetes how many pods of an app must stay up during voluntary disruptions like node drains and cluster upgrades. For example `minAvailable: 2` means a drain will wait instead of killing the third-last pod. Topology spread constraints tell the scheduler to spread replicas evenly across zones or nodes, so one node or AZ failure does not take all replicas. Pod anti-affinity is an older way to do similar spreading. Together they make sure maintenance and failures do not remove all copies. It is like not putting all your eggs in one basket, and not letting anyone take more than one basket at a time.

**Key points / details:**
- PDB: `minAvailable` or `maxUnavailable` with a label selector; only protects against voluntary evictions (drain, eviction API), not node crashes.
- Bad PDB (`maxUnavailable: 0` or `minAvailable` = replicas) blocks node drains and upgrades forever.
- Topology spread: `topologyKey: topology.kubernetes.io/zone`, `maxSkew: 1`, `whenUnsatisfiable: DoNotSchedule` or `ScheduleAnyway`.
- Use both zone and hostname spread for critical services.
- Need at least 2–3 replicas; a PDB on a single replica either blocks drains or gives no protection.
- Check: `kubectl get pdb` shows `ALLOWED DISRUPTIONS`.

**Follow-up:** *Why did my node drain hang?* — Usually a PDB allows zero disruptions (too strict or pods not ready), so the eviction API keeps refusing; check `kubectl get pdb -A`.

---

### Q71. How do resource requests and limits affect reliability?

**Answer (say this, 30–60 sec):** Requests are what the scheduler reserves for a pod; limits are the maximum it may use. If requests are too low, too many pods get packed on a node and they fight for resources. Memory limit is hard: if the container goes above it, it is OOMKilled. CPU limit is soft: the container is throttled, which shows up as latency, not crashes. Requests and limits also set the QoS class, which decides who is evicted first when a node runs out of memory. I set requests from real usage, like p95, and set memory limits carefully. It is like booking a table: request is the reserved seats, limit is the maximum the restaurant allows.

**Key points / details:**
- QoS: Guaranteed (requests = limits for all containers), Burstable, BestEffort (none set — evicted first).
- OOMKilled: `kubectl describe pod` shows `Last State: Terminated, Reason: OOMKilled, Exit Code: 137`.
- CPU throttling: metric `container_cpu_cfs_throttled_periods_total`; many teams set CPU requests but no CPU limit for latency-sensitive apps.
- JVM/Node.js must know the container limit (`-XX:MaxRAMPercentage`, `--max-old-space-size`).
- Use LimitRange and ResourceQuota per namespace to stop "no requests" pods.
- Right-size with VPA in recommendation mode, or tools like Goldilocks.

**Follow-up:** *What is the difference between OOMKilled and an eviction?* — OOMKilled is the kernel killing a container over its memory limit; eviction is the kubelet removing pods because the node is under memory or disk pressure.

---

### Q72. How does the Horizontal Pod Autoscaler work and what are its pitfalls?

**Answer (say this, 30–60 sec):** The HPA watches a metric, like CPU utilisation compared to the request, and changes the replica count to keep the metric near the target. The formula is: desired replicas equals current replicas times current metric divided by target metric. It needs metrics-server for CPU and memory, or a custom metrics adapter for things like requests per second or queue length. Pitfalls are: no CPU requests set, so it cannot calculate; scaling too slowly for a spike; flapping up and down; and scaling pods when there are no nodes, so the cluster autoscaler must work too. It is like opening more checkout counters when the queue gets long.

**Key points / details:**
- Formula: `desired = ceil(current * currentMetric / targetMetric)`.
- `autoscaling/v2`: multiple metrics, `behavior` for scale-up/scale-down policies and `stabilizationWindowSeconds` (scale-down default 300 s).
- Better signals for many apps: RPS, latency, queue depth (KEDA for SQS/Kafka/RabbitMQ).
- Set sensible `minReplicas` (at least 2–3 for HA) and `maxReplicas` (protect the DB).
- Node scaling: Cluster Autoscaler or Karpenter; on-prem clusters often have fixed capacity, so HPA max must fit.
- Do not use HPA and VPA on the same CPU/memory metric together.

**Follow-up:** *HPA shows `<unknown>` for targets — why?* — metrics-server is missing or broken, or the pods have no resource requests for that metric.

---

### Q73. How do you upgrade a Kubernetes cluster safely?

**Answer (say this, 30–60 sec):** I treat a cluster upgrade like a release. First, read the release notes and check deprecated APIs, because removed APIs break manifests and Helm charts. I upgrade a lower environment first and run tests there. Then I upgrade the control plane, one minor version at a time, then add-ons like CNI, CoreDNS and kube-proxy, and then worker nodes, rolling them one by one with cordon and drain. PDBs and multiple replicas keep apps up during drains. I always have a backup — an etcd snapshot for self-managed clusters — and a clear rollback or blue-green node group plan. It is like changing the wheels of a bus one at a time while it keeps driving slowly.

**Key points / details:**
- Version skew: kubelet may be older than the API server (within supported skew) but never newer; upgrade control plane first.
- Find deprecated APIs: `kubent` (kube-no-trouble), `pluto`, API server metric `apiserver_requested_deprecated_apis`.
- Node rollout: `kubectl cordon`, `kubectl drain <node> --ignore-daemonsets --delete-emptydir-data`, then upgrade or replace.
- EKS: managed node groups or Karpenter for rolling replacement; or blue/green node groups.
- On-prem (kubeadm): `kubeadm upgrade plan`, `kubeadm upgrade apply`, then kubelet per node.
- Watch during upgrade: error rate, pending pods, PDB-blocked drains, DaemonSet health.

**Follow-up:** *Can you roll back a control plane upgrade?* — Usually not easily (EKS cannot downgrade), so the real safety is testing in lower environments, backups, and a blue-green cluster option for big jumps.

---

### Q74. How do you achieve zero-downtime deployments in Kubernetes?

**Answer (say this, 30–60 sec):** Zero downtime needs three things to work together. First, new pods must only get traffic when they are truly ready — a proper readiness probe. Second, old pods must stop cleanly — when a pod is terminating, endpoints and load balancers take a few seconds to remove it, so a `preStop` sleep keeps it serving until traffic stops, and the app handles SIGTERM by finishing in-flight requests. Third, the rollout strategy should keep capacity, like `maxUnavailable: 0` and `maxSurge: 1`. It is like a relay race: the next runner must be running before the first one stops.

**Key points / details:**
- Strategy: `rollingUpdate: { maxUnavailable: 0, maxSurge: 25% }` keeps full capacity during rollout.
- `lifecycle.preStop.exec.command: ["sh","-c","sleep 10"]` (or the newer `preStop.sleep` action) to cover endpoint propagation.
- `terminationGracePeriodSeconds` must be greater than preStop + app shutdown time (default 30 s).
- App must handle SIGTERM gracefully: stop accepting new connections, drain, close DB pools.
- `minReadySeconds` and PDBs add safety; check DB migrations are backward compatible (expand/contract).
- AWS ALB: tune target group deregistration delay to match.

**Follow-up:** *Why do you still see 502s on rollout even with readiness probes?* — Because of the termination side: the pod gets SIGTERM before the LB stops sending traffic; the preStop delay and graceful shutdown fix that.

---

### Q75. How do canary releases and progressive delivery with automated rollback work?

**Answer (say this, 30–60 sec):** In a canary release, we send a small part of traffic — say 5% — to the new version, compare its metrics with the old version, and increase traffic step by step only if it is healthy. Progressive delivery automates this: a controller like Argo Rollouts or Flagger shifts traffic, runs metric checks against Prometheus, and if the error rate or latency is worse than the threshold, it rolls back automatically, without a human. This reduces the blast radius of a bad release from all users to a few. It is like tasting food before serving the whole table.

**Key points / details:**
- Steps example (Argo Rollouts): `setWeight: 5` → pause 5m → analysis → 25 → 50 → 100.
- AnalysisTemplate queries, e.g. success rate `sum(rate(http_requests_total{code!~"5.."}[5m])) / sum(rate(http_requests_total[5m])) > 0.99`.
- Traffic splitting via service mesh (Istio, Linkerd), ingress (NGINX canary annotations), or ALB weighted target groups.
- Compare canary vs baseline, not canary vs a fixed number, to remove noise from overall traffic changes.
- Blue-green: full new environment, instant switch and instant rollback, but double capacity.
- Need enough traffic for the canary to be statistically meaningful; low-traffic services may need longer bake time.

**Follow-up:** *What cannot be rolled back automatically?* — Non-backward-compatible database migrations and external side effects; use expand/contract migrations so old and new versions both work.

---

### Q76. How do feature flags help reliability, and what are the risks?

**Answer (say this, 30–60 sec):** Feature flags separate deploy from release. We deploy the code turned off, then turn it on for internal users, then a percentage of customers. If something breaks, we turn the flag off in seconds — much faster than a rollback deployment. Flags also work as kill switches for heavy features during an incident, which helps graceful degradation. The risks are flag debt — old flags that nobody removes — and complex combinations that are hard to test. Flag changes are also production changes, so they need audit logs and should appear on our incident timeline. It is like a light switch: the wiring is installed, you decide when to turn it on.

**Key points / details:**
- Types: release flags (short-lived), ops/kill switches (long-lived), experiment flags (A/B), permission flags.
- Tools: LaunchDarkly, Unleash, Flagsmith, OpenFeature standard, AWS AppConfig.
- Safe default: if the flag service is down, the SDK uses a cached or safe default value.
- Gradual rollout by percentage, region, tenant or user segment; monitor SLIs per cohort.
- Remove flags after full rollout; add an expiry date or ticket.
- Log flag changes to the same place as deploys so on-call sees "what changed".

**Follow-up:** *Flag or canary — which one?* — Both: canary protects against bad binaries and infrastructure changes, flags protect against bad features and allow instant switch-off without redeploying.

---

### Q77. What does Linux load average mean, and what do you check when it is high?

**Answer (say this, 30–60 sec):** Load average is the average number of tasks that are running or waiting to run over 1, 5 and 15 minutes. On Linux it also counts tasks in uninterruptible sleep, the "D" state, which usually means waiting on disk or NFS. So high load does not always mean high CPU. I compare it with the number of CPU cores: load 8 on an 8-core machine is fully busy, load 8 on 2 cores is overloaded. Then I check if it is CPU or I/O: `top` for CPU and `wa`, `vmstat` for the run queue and blocked processes. It is like a queue at a bank: the people being served plus the people waiting.

**Key points / details:**
- `uptime` or `cat /proc/loadavg`; compare with `nproc`.
- `vmstat 1`: `r` = runnable (CPU pressure), `b` = blocked (I/O), `wa` = I/O wait, `st` = steal time (noisy neighbour on VMs).
- `top`/`htop`: `us`, `sy`, `wa`, `st`; press `1` for per-CPU view.
- `mpstat -P ALL 1` to see if one core is hot (single-threaded app).
- `ps -eo state,pid,cmd | grep "^D"` to find processes stuck in D state.
- `pidstat 1`, `iostat -xz 1` to tie it to a process or disk; PSI in `/proc/pressure/{cpu,io,memory}` on newer kernels.

**Follow-up:** *Load is 40 but CPU is 10% — what is happening?* — Many processes are in D state waiting on I/O, often a slow disk or a hung NFS mount; check `iostat` and `dmesg`.

---

### Q78. How do you troubleshoot high CPU and memory or OOM problems on Linux?

**Answer (say this, 30–60 sec):** For CPU, I find which process uses it with `top` or `pidstat`, then which thread, and then profile it with `perf` or a language profiler to see the hot function. I also check if it is user time, system time, or steal time. For memory, I remember Linux uses free memory for cache, so I look at "available", not "free". If the system ran out, the OOM killer kills a process, and I see that in `dmesg` or `journalctl -k`. Then I check if it is a leak — memory going up over days — or just a limit that is too small. It is like a full fridge: is it full of food you need, or old food nobody threw away?

**Key points / details:**
- CPU: `top -H -p <pid>` for threads, `perf top`, `perf record -g`, flame graphs; Java: `jstack`, async-profiler.
- `sy` high = syscalls/context switches (`vmstat` `cs`); `st` high = hypervisor stealing CPU.
- Memory: `free -m` (check `available`), `cat /proc/meminfo`, `ps aux --sort=-rss | head`, `smem`, `pmap -x <pid>`.
- OOM evidence: `dmesg -T | grep -i -E "killed process|out of memory"`; in K8s `OOMKilled`, exit code 137.
- Swap usage and `si/so` in `vmstat` show memory pressure; page cache can be dropped but should not be forced in production.
- cgroups: container memory includes page cache in some metrics; use `container_memory_working_set_bytes`.

**Follow-up:** *How do you protect an important process from the OOM killer?* — Lower its `oom_score_adj` (e.g. -1000 for critical daemons), but the better fix is right-sizing and limits so the wrong process is not starving the node.

---

### Q79. How do you troubleshoot disk I/O problems and "no space left" when df shows free space?

**Answer (say this, 30–60 sec):** For slow disk, I use `iostat -xz 1` and look at utilisation, await (latency per request) and queue size; then `iotop` or `pidstat -d` to find the process doing the I/O. For "No space left on device" while `df -h` shows free space, the first thing I check is inodes with `df -i`. Every file uses one inode, and millions of tiny files — like session files or logs — can use them all while bytes are still free. It is like a car park: there may be space on the ground, but every numbered parking ticket is already given out.

**Key points / details:**
- `iostat -xz 1`: `%util` near 100% (for single disks), high `await` (ms) and `aqu-sz` = saturated disk; cloud volumes may hit IOPS/throughput limits (EBS burst credits on gp2).
- `iotop -o`, `pidstat -d 1` to find the writer.
- Inodes: `df -i`; find directories with many files: `find /path -xdev -type f | cut -d/ -f2-4 | sort | uniq -c | sort -n | tail`.
- Bytes: `du -xh --max-depth=1 / | sort -h`, `ncdu`.
- Also check reserved blocks (ext4 reserves ~5% for root), and read-only remounts after errors (`dmesg`).
- Fix: delete/rotate files, logrotate, move to bigger volume, use a filesystem with dynamic inodes (XFS) for many small files.

**Follow-up:** *Why might `du` and `df` disagree?* — Usually deleted files still held open by a process, or files hidden under a mount point; `df` counts them but `du` cannot see them.

---

### Q80. How do you handle "too many open files" and deleted files still holding disk space?

**Answer (say this, 30–60 sec):** In Linux, sockets, pipes and files are all file descriptors. "Too many open files" means a process hit its limit, often because of a leak — connections not closed — or because the limit is too low for a busy server. I check the current count with `ls /proc/<pid>/fd | wc -l` and the limit in `/proc/<pid>/limits`. For disk space held by deleted files: if someone deletes a big log while the app still has it open, the space is not released until the process closes it. I find these with `lsof +L1` and fix by restarting or reloading the process, or truncating through `/proc`. It is like throwing a book away while someone is still reading it — the shelf is not free until they finish.

**Key points / details:**
- Limits: `ulimit -n` (shell), `/etc/security/limits.conf`, systemd `LimitNOFILE=`, system-wide `fs.file-max` and `cat /proc/sys/fs/file-nr`.
- Find top consumers: `lsof -n | awk '{print $2}' | sort | uniq -c | sort -rn | head`.
- Socket leak hints: many `CLOSE_WAIT` in `ss -tanp` means the app is not closing connections.
- Deleted open files: `lsof +L1` or `lsof | grep deleted`; free space without restart: `: > /proc/<pid>/fd/<fd>`.
- Prevention: logrotate with `copytruncate` or a signal to reopen logs; never `rm` an active log.
- In containers, the limit comes from the container runtime defaults; check inside the pod.

**Follow-up:** *What does many CLOSE_WAIT connections mean?* — The remote side closed the connection but our application never called close, which is almost always an application bug and leads to FD exhaustion.

---

### Q81. How do you troubleshoot network problems — DNS, TCP, TLS, latency and packet loss?

**Answer (say this, 30–60 sec):** I go layer by layer, following the path of a request. First DNS: does the name resolve to the right IP? Then TCP: can I connect to the port, and does the handshake complete? Then TLS: is the certificate valid, trusted and matching the hostname? Then HTTP: what status and how long? `curl -v` with timing shows me which step is slow. For latency and packet loss along the path I use `mtr`, and for deep problems I capture packets with `tcpdump`. It is like tracking a parcel: find the exact station where it got stuck.

**Key points / details:**
- DNS: `dig +short api.example.com`, `dig @8.8.8.8 ...` to compare resolvers, check TTL; in K8s check CoreDNS and `ndots:5` in `/etc/resolv.conf`.
- TCP: `nc -vz host 443`, `ss -tan` states; SYN with no SYN-ACK = firewall/security group/NACL or service down; RST = port closed.
- TLS: `openssl s_client -connect host:443 -servername host` (chain, expiry, SNI); `curl -vI https://host`.
- Timing: `curl -w "dns:%{time_namelookup} connect:%{time_connect} tls:%{time_appconnect} ttfb:%{time_starttransfer} total:%{time_total}\n" -o /dev/null -s URL`.
- Path: `mtr -rwc 100 host` — loss only at a middle hop is often ICMP rate limiting; loss that continues to the end is real.
- Capture: `tcpdump -i any -nn host 10.0.0.5 and port 443 -w cap.pcap`, analyse in Wireshark (retransmissions, zero window, resets).
- MTU issues: large packets fail, small work; test with `ping -M do -s 1472`.

**Follow-up:** *What do TCP retransmissions in tcpdump tell you?* — Packets are being lost or delayed on the path or the receiver is overloaded, which adds latency (RTO waits); check interface errors, `mtr`, and the receiver's CPU and buffers.

---

### Q82. How do you keep databases reliable — replication lag, connection pooling and slow queries?

**Answer (say this, 30–60 sec):** Three things cause most database incidents I have seen. First, replication lag: read replicas fall behind the primary, so users see old data, and failover to a lagging replica loses data. I monitor lag and alert before it hurts. Second, connections: every app pod opens its own pool, so when we scale pods, we can hit the database `max_connections`. A pooler like PgBouncer or RDS Proxy fixes this. Third, slow queries: one missing index can lock tables and slow everything. I use the slow query log and `EXPLAIN` to find and fix them. It is like a water tank: watch the level, limit the taps, and clear the blocked pipes.

**Key points / details:**
- Lag metrics: MySQL `Seconds_Behind_Master`/`Seconds_Behind_Source`, Postgres `pg_stat_replication` (`replay_lag`), CloudWatch `ReplicaLag`.
- Lag causes: heavy writes, long transactions, single-threaded apply, under-sized replica, network.
- Pool math: `pods x pool size per pod` must be below `max_connections` with headroom; HPA max affects this.
- PgBouncer transaction pooling, RDS Proxy, HikariCP settings (`maximumPoolSize`, `connectionTimeout`).
- Slow queries: `slow_query_log`, `pg_stat_statements`, `EXPLAIN ANALYZE`; add indexes, avoid `SELECT *` and N+1.
- Safety: `statement_timeout`, online schema change tools (gh-ost, pt-online-schema-change), backups with PITR.

**Follow-up:** *Pods scaled up and the DB started failing — why?* — More pods means more connections; the DB hit `max_connections` or memory per connection; add a pooler and cap HPA max replicas.

---

### Q83. Scenario: Latency suddenly spikes for a key API. What do you do?

**Answer (say this, 30–60 sec):** First I check the impact: which endpoints, what percentile, all users or one region, and is the SLO burning. I declare an incident if it is customer-facing. I ask "what changed?" — deploys, config, feature flags, traffic, dependencies. To mitigate, I roll back a recent change, or scale out if it is pure load, or shed non-critical traffic. Then I investigate with traces to see which span got slow — app, DB, cache or a downstream API — and check saturation like CPU throttling, connection pool waits or GC. Then fix the root cause and add an alert or test so we catch it earlier next time. It is like a traffic jam: open another lane first, then find the accident.

**Key points / details:**
- **Mitigate:** rollback last change, disable a flag, scale out, failover region, rate-limit abusive clients.
- **Investigate:** RED dashboards per endpoint; p50 vs p99 (all slow = shared resource; only tail = queueing, GC, one bad host).
- Check one-host outliers: if one pod or node is slow, cordon/remove it.
- Traces and DB metrics: slow query, lock waits, cache hit ratio drop, pool exhaustion.
- **Fix:** query/index fix, timeout and pool tuning, right-size limits.
- **Prevent:** latency SLO burn-rate alert, load test in CI, capacity review, postmortem actions.

**Follow-up:** *p50 is fine but p99 is bad — what does that suggest?* — Only some requests are slow, often one bad instance, GC pauses, a cold cache, lock contention, or retries; look at per-host latency and traces of slow requests.

---

### Q84. Scenario: Error rate spikes right after a deployment. What do you do?

**Answer (say this, 30–60 sec):** If errors start right after a deploy, the deploy is the main suspect, so I roll back first and debug later — I do not try to fix forward under pressure unless rollback is impossible. Rollback must be quick: a previous image tag, `kubectl rollout undo`, or Argo CD sync to the last good commit. Once errors go down, I compare the new version with the old: logs, config, environment variables, secrets, database migrations, and dependency versions. It is like a new recipe making guests sick — go back to the old recipe first, then study why.

**Key points / details:**
- **Mitigate:** `kubectl rollout undo deployment/<name>` or redeploy previous tag; turn off new feature flag; pause the pipeline for others.
- Confirm correlation: deploy annotations on Grafana dashboards; error by version label (canary vs stable).
- **Investigate:** `kubectl logs --previous`, `kubectl describe pod` (CrashLoopBackOff, image pull errors, probe failures), config/secret diff, migration logs.
- Common causes: missing env var or secret, schema change not backward compatible, new dependency timeout, wrong resource limits.
- **Fix:** correct and redeploy through the normal pipeline with tests.
- **Prevent:** canary with automated analysis, smoke tests post-deploy, config validation in CI, expand/contract migrations.

**Follow-up:** *Rollback is not possible because of a DB migration — now what?* — Fix forward with a small, reviewed hotfix, or use a feature flag to turn off the broken path; afterwards make migrations backward compatible.

---

### Q85. Scenario: A service has a memory leak and pods keep getting OOMKilled. What do you do?

**Answer (say this, 30–60 sec):** First I protect users. If pods are restarting one by one, users may only see a few errors; if they all die together, it is an outage. To mitigate, I can add replicas, temporarily raise the memory limit, or roll back if the leak came with a new version. A rolling restart can also buy time. Then I confirm it is really a leak: memory working set grows steadily under steady traffic and never comes down. I take heap dumps or profiles from a pod before it dies and compare them over time to see which objects grow. It is like a leaking tap: put a bucket under it first, then call the plumber.

**Key points / details:**
- **Mitigate:** rollback, increase limit temporarily, more replicas, scheduled restarts as a temporary band-aid only.
- Evidence: `kubectl describe pod` → `OOMKilled`, exit code 137; Prometheus `container_memory_working_set_bytes` trend per pod.
- Check correlation with deploy version or traffic type.
- **Investigate:** Java `jmap -dump:live,format=b,file=heap.hprof <pid>` + Eclipse MAT; Go `pprof` heap; Python `tracemalloc`; Node `--inspect` heap snapshots.
- Common causes: unbounded caches, listeners not removed, connection or thread leaks, large in-memory buffers, JVM heap larger than container limit.
- **Fix/Prevent:** code fix, bounded caches with TTL, soak test in pipeline, alert on memory growth rate.

**Follow-up:** *Memory is near the limit but the app works fine — is it a leak?* — Not necessarily; JVMs and caches use memory up to their configured size; a leak is continuous growth that does not drop after GC under stable load.

---

### Q86. Scenario: A production server or node disk is full. What do you do?

**Answer (say this, 30–60 sec):** A full disk can stop databases, logging and even SSH, so I act quickly but carefully. First I find what is filling it: `df -h` for which filesystem, `df -i` for inodes, then `du` to find the big directories. To mitigate, I free space safely — compress or delete old rotated logs, clean old container images, or extend the volume. I never delete database files or active logs. Then I find the root cause, like a log level left at debug or log rotation not working, and fix it. It is like an overflowing bin: empty it now, then find who is throwing so much rubbish.

**Key points / details:**
- **Mitigate:** `journalctl --vacuum-size=500M`, remove old rotated `*.gz` logs, `docker system prune` / `crictl rmi --prune`, extend EBS volume (`growpart` + `resize2fs`/`xfs_growfs`).
- Check deleted-but-open files: `lsof +L1`; truncate via `/proc/<pid>/fd/<n>` or restart the process.
- Kubernetes: node `DiskPressure` triggers pod eviction and image GC; check `/var/lib/containerd` or `/var/lib/docker`, `emptyDir` usage.
- **Investigate:** which process writes (`iotop`), sudden growth vs slow trend, debug logging, core dumps, temp files.
- **Fix:** logrotate config, log level, set `ephemeral-storage` limits, move data to a separate volume.
- **Prevent:** alert at 80% and on `predict_linear` time-to-full, centralised logging with retention.

**Follow-up:** *Why not just delete the big log file?* — If a process still has it open, the space is not freed and you lose the evidence; truncate it or rotate properly instead.

---

### Q87. Scenario: DNS outage — services cannot resolve names. What do you do?

**Answer (say this, 30–60 sec):** "It's always DNS" is a joke because DNS failures look like everything failing at once. First I confirm it is DNS: `dig` the name from an affected host and compare with another resolver. Then I find the scope — only inside Kubernetes, only one VPC, or the public domain. To mitigate inside a cluster, I check CoreDNS pods, scale them up, and restart if needed. If an external provider is down, we may switch to a secondary provider or use cached values. Then I investigate what changed — a bad record, an expired domain, a firewall change on port 53. It is like the phone book disappearing: everyone still exists, but nobody can find each other.

**Key points / details:**
- **Confirm:** `dig name`, `dig @<other-resolver> name`, `nslookup` inside a pod (`kubectl run -it --rm dnsutils --image=<dnsutils-image> -- sh`).
- Check `SERVFAIL` vs `NXDOMAIN` vs timeout: they point to different problems.
- **Mitigate (K8s):** `kubectl -n kube-system get pods -l k8s-app=kube-dns`, scale CoreDNS, check logs, NodeLocal DNSCache.
- Common K8s causes: CoreDNS overloaded, `ndots:5` causing many extra lookups, conntrack races on UDP, network policy blocking port 53.
- AWS: VPC resolver has a per-ENI packet limit (~1024 pps); Route 53 Resolver rules for hybrid on-prem DNS.
- **Prevent:** monitor DNS latency and errors, multiple resolvers, sensible TTLs, change review for DNS records, domain expiry alerts.

**Follow-up:** *How does `ndots:5` hurt performance?* — Names with fewer than five dots are first tried with every search domain, so one external lookup becomes several queries; use FQDNs with a trailing dot or lower `ndots`.

---

### Q88. Scenario: A TLS certificate expired in production. What do you do?

**Answer (say this, 30–60 sec):** Clients will get TLS errors, so it is a full outage for them and very visible. First I confirm with `openssl s_client` and check where the cert lives — load balancer, ingress, or inside the app. To mitigate, I renew or reissue the certificate and deploy it to every place that uses it, then verify from outside. If renewal takes time, a valid cert from the same CA or the managed provider can be used. After the incident, the real fix is automation and monitoring, because certificate expiry is fully predictable. It is like a passport expiring — the date was printed on it all along.

**Key points / details:**
- **Confirm:** `echo | openssl s_client -connect host:443 -servername host 2>/dev/null | openssl x509 -noout -dates -subject -issuer`.
- Check all endpoints: CDN, ALB/NLB listener, ingress secret, internal mTLS, Java keystores, client certs.
- **Mitigate:** renew via ACM / cert-manager (`kubectl describe certificate`, check `Ready` and challenges), or upload a new cert; reload NGINX/app.
- Also check intermediate chain is included, otherwise some clients still fail.
- **Fix/Prevent:** cert-manager or ACM auto-renew, alerts at 30/14/7 days (blackbox exporter `probe_ssl_earliest_cert_expiry`), inventory of all certs and owners.
- Postmortem: why did renewal fail (DNS challenge broken, expired API credentials) and why did no alert fire.

**Follow-up:** *cert-manager failed to renew — where do you look?* — `kubectl describe certificate`, then the `CertificateRequest`, `Order` and `Challenge` resources and cert-manager logs; often the HTTP-01 path or DNS-01 credentials are broken.

---

### Q89. Scenario: A critical downstream dependency is down. What do you do?

**Answer (say this, 30–60 sec):** First I confirm it is really the dependency and not our side — check its status page, our client error types, and whether other teams see the same. Then I protect our service: make sure timeouts and circuit breakers stop our threads from piling up, and switch to a fallback if we have one — cached data, a queue to process later, or a degraded mode that hides the feature. I contact the dependency owner or vendor and open a joint bridge. I update stakeholders regularly. Afterwards, I check whether we had the right timeouts, fallbacks and a second provider. It is like your supplier's truck breaking down: sell what is in stock and take orders for later.

**Key points / details:**
- **Mitigate:** open circuit breaker / kill switch, serve stale cache, queue writes (outbox pattern), show a friendly degraded message.
- Make sure retries are not making it worse (retry storm against a recovering service).
- **Investigate:** error types (timeouts vs 5xx vs DNS vs TLS), which regions, our egress (NAT gateway, proxy, firewall) — sometimes the "dependency" is our network.
- Communicate: incident channel, status page, ETA from vendor, business impact.
- **Fix:** wait for recovery, then let traffic back gradually to avoid a thundering herd.
- **Prevent:** dependency SLOs, bulkheads, fallback paths, multi-provider for critical items (e.g. payment gateways, SMS), game day for "dependency down".

**Follow-up:** *How do you know if a dependency is "critical"?* — If our user journey cannot complete without it; map dependencies per journey and design fallbacks for each critical one.

---

### Q90. Scenario: A whole cloud region fails. What do you do?

**Answer (say this, 30–60 sec):** This is where the DR plan matters. First I confirm it is a regional problem — the cloud health dashboard, many services failing together, and other customers reporting. Then the incident commander decides on failover based on our RTO, because failover itself has risk. If we are active-active, we shift all traffic to the healthy region and make sure it has capacity. If active-passive, we follow the runbook: promote the database in the DR region, scale up the standby, and switch DNS. Then we watch the data — what was the replication lag, what may be lost. Later we fail back in a planned way. It is like a fire in one office: move everyone to the other office using the drill you already practised.

**Key points / details:**
- **Mitigate:** Route 53 failover/health checks or weighted shift, promote Aurora Global DB secondary / RDS cross-region replica, scale ASGs/node groups in DR region.
- Avoid depending on the failed region's control plane during failover (static stability, pre-provisioned capacity, IAM/secrets already replicated).
- Check quotas and capacity in the DR region; others may be failing over too.
- Data: measure RPO actually lost (replication lag at time of failure); reconcile later.
- Communication: frequent updates to business and customers; one decision-maker.
- **Prevent:** regular DR drills, IaC for all regions, documented failback plan; on-prem plus cloud hybrid can also be a DR option [only if true in your setup].

**Follow-up:** *Why not fail over automatically?* — Automatic regional failover can trigger on false positives and cause split-brain or data loss; many teams automate the steps but keep a human decision for the switch.

---

### Q91. Scenario: A "noisy neighbour" is hurting your service. What do you do?

**Answer (say this, 30–60 sec):** A noisy neighbour is another workload sharing the same resource — node, disk, database or network — that uses too much and slows us down. The sign is that our service gets slow without any change on our side, often only on some nodes. First I find the shared resource: is it CPU on one node, disk I/O, the database, or VM steal time? To mitigate, I move our pods away by cordoning the node or rescheduling, or I throttle the noisy workload. Long term, I use requests and limits, quotas, priority classes and separate node pools for critical services. It is like a loud party next door: move rooms tonight, then talk to building management.

**Key points / details:**
- Signs: latency only on certain nodes; `st` (steal) high on VMs; CPU throttling or disk `await` high while our own usage is normal.
- Find it: `kubectl top pods -A --sort-by=cpu`, node-level `iotop`, per-pod network metrics, DB `pg_stat_activity`/top queries by tenant.
- **Mitigate:** `kubectl cordon` + delete our pods to reschedule, evict or scale down the noisy job, move batch jobs to off-peak.
- K8s isolation: requests/limits, `ResourceQuota`, `LimitRange`, `PriorityClass`, taints/tolerations for dedicated node pools.
- Storage/network: provisioned IOPS, separate volumes, bandwidth limits; DB: per-tenant rate limits or separate replicas for reporting.
- **Prevent:** capacity planning per tenant, batch workloads isolated from latency-sensitive ones.

**Follow-up:** *How do PriorityClasses help?* — When resources are short, higher-priority pods can preempt lower-priority ones, so critical services get scheduled first.

---

### Q92. Scenario: A message queue backlog keeps growing. What do you do?

**Answer (say this, 30–60 sec):** A growing backlog means messages are coming in faster than consumers process them. First I check if it is an input problem — a traffic spike or a producer bug sending duplicates — or a consumer problem — consumers crashed, slow, or stuck on one bad message. To mitigate, I scale consumers if the downstream can handle it, and move poison messages to a dead-letter queue. I also check the age of the oldest message, because that is what users feel. Then I fix the root cause, like a slow database call in the consumer. It is like a growing queue at a counter: open more counters, and remove the customer who is blocking everyone.

**Key points / details:**
- Key metrics: queue depth, oldest message age (SQS `ApproximateAgeOfOldestMessage`), Kafka consumer lag per partition.
- **Mitigate:** scale consumers (KEDA on lag/depth); but Kafka parallelism is limited by partition count.
- Poison messages: DLQ with max receive count; check visibility timeout vs processing time in SQS (too short = duplicate processing).
- Check downstream: scaling consumers can overload the DB; protect with concurrency limits.
- **Investigate:** consumer errors and restarts, rebalancing storms in Kafka, one hot partition (bad key).
- **Prevent:** alert on lag/age not just depth, idempotent consumers, autoscaling, capacity tests, backpressure on producers.

**Follow-up:** *Consumers are scaled but Kafka lag is not going down — why?* — You may have more consumers than partitions, so extra ones are idle, or one hot partition holds most messages; add partitions or fix the key distribution.

---

### Q93. Scenario: The load balancer is returning 5xx errors. What do you do?

**Answer (say this, 30–60 sec):** First I find who generated the 5xx: the load balancer itself or the backend. On AWS ALB there are separate metrics — `HTTPCode_ELB_5XX_Count` for the LB and `HTTPCode_Target_5XX_Count` for the targets. A 502 usually means a bad or closed connection to the backend; 503 means no healthy targets; 504 means the backend was too slow. To mitigate, I check target health, roll back recent changes, or scale out. Then I check timeouts, keep-alive settings and health check config. It is like a receptionist saying "sorry": did the receptionist fail, or the person they called?

**Key points / details:**
- 502: backend closed connection, crashed, or keep-alive shorter than LB idle timeout; also bad TLS to target.
- 503: no healthy targets in target group (health check failing, all pods not ready, wrong port/path).
- 504: target did not respond within idle timeout; slow backend or blocked security group.
- Check: target group health, `kubectl get endpoints`, ingress-controller logs, ALB access logs (`elb_status_code` vs `target_status_code`).
- During deploys: missing readiness/preStop and deregistration delay cause brief 502/503 bursts.
- **Prevent:** align timeouts (client < LB < backend keep-alive rule), health check on a lightweight path, alarms on both ELB and target 5xx.

**Follow-up:** *Health checks pass but users still get 502s — why?* — Often keep-alive timeout mismatch or pods being terminated without draining; check timing of errors against deploys and backend keep-alive settings.

---

### Q94. Scenario: A cache stampede overloads the database. What do you do?

**Answer (say this, 30–60 sec):** A cache stampede happens when a popular cache key expires, or the cache restarts, and thousands of requests miss at the same time and all hit the database together. The database overloads, requests get slower, and more keys expire — a cascade. To mitigate, I limit traffic to the database, warm the hottest keys, and serve stale data if possible. Long term, I add request coalescing so only one request rebuilds a key, add jitter to TTLs so keys do not expire together, and refresh hot keys in the background before they expire. It is like a shop with one item left on sale: let one person go to the warehouse, not everyone.

**Key points / details:**
- **Mitigate:** rate-limit/shed traffic to the DB, pre-warm hot keys, enable serve-stale, scale read replicas.
- Request coalescing / single-flight: a lock (e.g. Redis `SET key lock NX PX 5000`) so one worker recomputes while others wait or get stale data.
- TTL jitter: `ttl = base + random(0, 10%)` so keys do not expire at the same moment.
- Probabilistic early refresh (XFetch) or background refresh for hot keys.
- Cache cluster restart = cold cache; use replicas, persistence, or gradual traffic ramp after restart.
- **Prevent:** monitor cache hit ratio and DB QPS together; load-test cold-cache scenario; protect DB with connection limits.

**Follow-up:** *What is "serve stale while revalidate"?* — Return the old cached value immediately while one background request refreshes it, so users stay fast and the DB gets only one request.

---

### Q95. Tell me about the biggest incident you handled.

**Answer (say this, 30–60 sec):** Use STAR and keep it real. [Describe the incident: what broke, which service, what users saw.] I was the escalation point for deployment failures, so I joined the bridge, checked what had changed, and [your mitigation — e.g. rolled back / fixed config]. Service came back in [X minutes]. Then I led the RCA. We found [root cause] and added [actions]. It is like a doctor in emergency: stop the bleeding, then find the cause.

**Key points / details:**
- Structure: Situation → Task (your role) → Action (what YOU did) → Result (numbers only if true) → Learning.
- Mention impact clearly: users affected, duration, SLO/error budget [if known].
- Show SRE behaviours: timeline, clear roles, status updates, blameless postmortem, tracked actions.
- Do not exaggerate your role; "I was the escalation point and drove the rollback" is strong enough.
- Prepare one backup story in case they ask for a second one.

**Follow-up:** *What would you do differently?* — Name one honest improvement, such as earlier escalation, an alert that would have caught it sooner, or a canary step that would have limited the blast radius.

---

### Q96. How do you handle pressure during an outage?

**Answer (say this, 30–60 sec):** I try to slow my thinking down even when everything is fast. First, I make sure roles are clear — one incident commander, one person doing changes, one person communicating — so people do not step on each other. I write a short timeline in the incident channel as I go; it keeps me calm and helps the RCA later. I focus on mitigation, not on the perfect root cause. I avoid risky changes without saying them out loud first. And I give updates on a fixed rhythm, like every 15–30 minutes, so managers do not interrupt the engineers. It is like a pilot's checklist: in a crisis you follow the procedure, not your panic.

**Key points / details:**
- Use runbooks and checklists; they reduce stress and mistakes.
- "Say before you do": announce each production change in the channel.
- Escalate early; asking for help is a strength, not a weakness.
- Protect the team: shift handover for long incidents, avoid one hero working 12 hours.
- After the incident: blameless postmortem, rest, and fix the runbook gaps.

**Follow-up:** *A senior manager keeps asking for ETAs on the bridge — what do you do?* — Give a clear honest update with the next update time, and move status questions to a separate communication channel so engineers can focus.

---

### Q97. A team wants to ship a risky release on Friday evening. How do you push back?

**Answer (say this, 30–60 sec):** I do not just say "no"; I bring data and options. I ask what the business need is — maybe there is a real deadline. Then I explain the risk in simple terms: what can break, who will be on-call, how fast we can roll back, and how much error budget we have left. If the error budget is already used, our policy says reliability work comes first, so it is not a personal opinion. Then I offer safer options: release Monday morning, ship behind a feature flag, use a canary to 5%, or ship with a tested rollback plan and the developers on standby. It is like a doctor advising against surgery on a full stomach — you explain, you offer a safer time.

**Key points / details:**
- Focus on risk and data: change size, test coverage, rollback ability, recent incidents, error budget status.
- Offer alternatives: feature flag, canary, smaller scope, time window with full team available.
- Use agreed policies (change freeze, error budget policy) so it is not "SRE vs Dev".
- If the business still accepts the risk, document the decision and prepare: runbook, monitoring, people on call.
- Stay collaborative; the goal is shipping safely, not blocking.

**Follow-up:** *What if they override you?* — I accept the decision if the right owner made it knowingly, make the release as safe as possible, and review the outcome together afterwards.

---

### Q98. How have you reduced toil?

**Answer (say this, 30–60 sec):** Toil is manual, repetitive work that grows with the system and has no lasting value — like running the same deployment steps by hand every time. I built shared pipeline libraries so teams could reuse tested deployment steps instead of writing their own. My approach is: measure where time goes, automate the most frequent and painful task first, and make the automation self-service. It is like installing a dishwasher instead of washing every plate by hand.

**Key points / details:**
- Google SRE definition of toil: manual, repetitive, automatable, tactical, no enduring value, scales linearly with growth.
- Measure: track on-call tickets and repeated tasks; SRE guideline is to keep toil under ~50% of time.
- Prioritise by frequency x time x risk.
- Make it safe: idempotent scripts, dry-run mode, logging, documentation.
- Measure after: time saved, fewer failures, fewer tickets [your numbers].

**Follow-up:** *Is all manual work toil?* — No; incident analysis, design work and one-off migrations are engineering work; toil is the repetitive part that a machine could do.

---

### Q99. How do you mentor or share knowledge with other engineers?

**Answer (say this, 30–60 sec):** I believe reliability improves when knowledge is not stuck in one person's head. I mentor in three ways. First, documentation and runbooks — when I fix something, I write down how, so the next person does not need me at 2 a.m. Second, pairing — I let juniors drive during deployments or debugging while I guide, because doing teaches more than watching. Third, sharing after incidents — walking the team through the RCA and the fix. It is like teaching someone to fish instead of giving them fish.

**Key points / details:**
- Runbooks with clear steps, commands and "how to verify".
- Pairing on on-call and shadow on-call for new joiners.
- Blameless postmortem reviews as learning sessions.
- Code review with explanation, not just "change this".
- Measure success: fewer escalations to you, juniors handling incidents alone.
- Keep it honest: mention real mentoring only [number of people, topics].

**Follow-up:** *How do you onboard a new engineer to on-call?* — Shadow first, then reverse-shadow with me as backup, with runbooks and a list of common alerts to study before taking the pager alone.

---

### Q100. You don't have an SRE title — why should we hire you as an SRE?

**Answer (say this, 30–60 sec):** "My title was DevOps engineer, but a big part of my work is what SREs do. I am on-call and the escalation point for deployment failures. What I want to grow now is the formal SRE side — SLOs, error budgets and capacity planning — and I already practise them." It is like a cook who has run a kitchen for years without the chef title.

**Key points / details:**
- Map your work to SRE pillars: incident response, postmortems, toil reduction, release safety, availability design.
- Be honest about gaps (e.g. formal SLO programme) and show how you are closing them [course, project, home lab].
- Show mindset: data-driven, automation-first, blameless, user-focused.
- Keep it short and confident; do not apologise for the title.
- End with a question back: "What reliability problems is the team facing now?"

**Follow-up:** *What is the difference between DevOps and SRE in your view?* — DevOps is a culture of shared ownership between dev and ops; SRE is one concrete way to implement it, using SLOs, error budgets and engineering to manage reliability.
