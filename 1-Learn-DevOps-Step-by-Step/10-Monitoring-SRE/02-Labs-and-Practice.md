# 02 - Labs and Practice: Monitoring, Observability and SRE

All labs are free and run on your own computer. Each lab has a **Goal**, **Steps**, **Expected result** and a **Break it and fix it** section. Breaking things on purpose is the fastest way to learn how to debug them.

---

## Before you start

**You need:**

| Tool | Check command | Used in labs |
|------|---------------|--------------|
| Docker + Docker Compose v2 | `docker compose version` | 1-6, 8-11 |
| kind | `kind version` | 7 |
| kubectl | `kubectl version --client` | 7 |
| Helm 3 | `helm version` | 7 |
| curl | `curl --version` | most labs |

**Notes:**
- Commands are written for **bash** (Linux, macOS, WSL or Git Bash on Windows). PowerShell differences are shown where they matter.
- Images use the `latest` tag to keep the labs simple. In real projects, always **pin versions**.
- Give Docker at least 4 GB RAM (6 GB for Lab 7).
- Labs 1-6, 9 and 11 build on one folder called `obs-lab`. Labs 8 and 10 use their own folders. Lab 7 uses kind. Lab 12 is a writing lab.

**Ports used:**

| Service | URL |
|---------|-----|
| Prometheus | http://localhost:9090 |
| Grafana | http://localhost:3000 (admin / admin) |
| Alertmanager | http://localhost:9093 |
| node-exporter | http://localhost:9100/metrics |
| Demo app | http://localhost:8000 |
| Jaeger UI | http://localhost:16686 |
| Loki | http://localhost:3100 |

---

## Lab 1 - Run Prometheus, node-exporter and Grafana with Docker Compose

**Goal:** Start a small monitoring stack and see real metrics.

**Steps:**

1. Create the folder structure:
```bash
mkdir -p obs-lab/prometheus obs-lab/grafana/provisioning/datasources
cd obs-lab
```

2. Create `prometheus/prometheus.yml`:
```yaml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

scrape_configs:
  - job_name: prometheus
    static_configs:
      - targets: ["localhost:9090"]

  - job_name: node
    static_configs:
      - targets: ["node-exporter:9100"]
```

3. Create `grafana/provisioning/datasources/datasource.yml`:
```yaml
apiVersion: 1
datasources:
  - name: Prometheus
    uid: prometheus
    type: prometheus
    access: proxy
    url: http://prometheus:9090
    isDefault: true
```

4. Create `docker-compose.yml`:
```yaml
name: obs-lab

services:
  prometheus:
    image: prom/prometheus:latest
    command:
      - --config.file=/etc/prometheus/prometheus.yml
      - --storage.tsdb.path=/prometheus
      - --storage.tsdb.retention.time=7d
      - --web.enable-lifecycle
    volumes:
      - ./prometheus:/etc/prometheus:ro
      - prom-data:/prometheus
    ports:
      - "9090:9090"

  node-exporter:
    image: prom/node-exporter:latest
    ports:
      - "9100:9100"

  grafana:
    image: grafana/grafana:latest
    environment:
      GF_SECURITY_ADMIN_USER: admin
      GF_SECURITY_ADMIN_PASSWORD: admin
    volumes:
      - ./grafana/provisioning:/etc/grafana/provisioning:ro
      - grafana-data:/var/lib/grafana
    ports:
      - "3000:3000"
    depends_on:
      - prometheus

volumes:
  prom-data:
  grafana-data:
```

5. Start it:
```bash
docker compose up -d
docker compose ps
```

6. Check that metrics are exposed and scraped:
```bash
curl -s localhost:9100/metrics | grep '^node_cpu_seconds_total' | head
curl -s 'localhost:9090/api/v1/query?query=up' 
```

7. Open http://localhost:9090/targets. Open http://localhost:3000, log in, go to **Connections -> Data sources** and confirm "Prometheus" is there.

**Expected result:**
- Both targets (`prometheus` and `node`) show **UP** on the Targets page.
- The `up` query returns two results with value `1`.
- Grafana shows the provisioned Prometheus data source.

> Note: on Docker Desktop (Windows/macOS), node-exporter sees the Docker virtual machine, not your laptop. That is fine for learning.

**Break it and fix it:**
1. Change the node target to `node-exporter:9999` and reload the config without a restart:
```bash
curl -X POST localhost:9090/-/reload
```
2. The Targets page now shows `node` as **DOWN** with "connection refused". The query `up{job="node"}` returns `0`.
3. Fix the port back to `9100`, reload again, and watch it become UP.
4. Lesson: the `up` metric is your free health check, and `/-/reload` (enabled by `--web.enable-lifecycle`) applies config changes without losing data.

---

## Lab 2 - Write PromQL queries

**Goal:** Practise the most common PromQL patterns on real data.

**Steps:** Open http://localhost:9090/query (the "Query" page). Run each query in **Table** view, then **Graph** view.

```promql
# 1. Which targets are up?
up

# 2. Only the node job
up{job="node"}

# 3. Raw counter - it only goes up
node_cpu_seconds_total{mode="idle"}

# 4. Per-second rate of the counter
rate(node_cpu_seconds_total{mode="idle"}[1m])

# 5. CPU busy percent per instance (USE: utilization)
100 * (1 - avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])))

# 6. Memory available percent
100 * node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes

# 7. Filesystem used percent, ignoring virtual filesystems
100 * (1 - node_filesystem_avail_bytes{fstype!~"tmpfs|overlay|squashfs"}
         / node_filesystem_size_bytes{fstype!~"tmpfs|overlay|squashfs"})

# 8. Network received bytes per second per interface
sum by (device) (rate(node_network_receive_bytes_total[5m]))

# 9. HTTP requests to Prometheus itself, per handler
sum by (handler) (rate(prometheus_http_requests_total[5m]))

# 10. Top 3 handlers by traffic
topk(3, sum by (handler) (rate(prometheus_http_requests_total[5m])))

# 11. Total samples ingested in the last hour
increase(prometheus_tsdb_head_samples_appended_total[1h])

# 12. Number of time series in the head block (cardinality)
prometheus_tsdb_head_series

# 13. Top 10 metric names by series count
topk(10, count by (__name__) ({__name__=~".+"}))

# 14. Compare traffic with 1 hour ago
sum(rate(prometheus_http_requests_total[5m]))
  / sum(rate(prometheus_http_requests_total[5m] offset 1h))

# 15. Predict free disk in 24h based on the last 1h trend
predict_linear(node_filesystem_avail_bytes{mountpoint="/"}[1h], 24 * 3600)
```

**Expected result:**
- Query 3 is an always-increasing line; query 4 is a flat-ish line. That shows why you use `rate()` on counters.
- Query 5 gives one number between 0 and 100.
- Query 14 may return nothing if Prometheus has run for less than 1 hour - that is expected (no data for `offset 1h`).

**Break it and fix it:**
1. Run `rate(node_memory_MemAvailable_bytes[5m])`. It returns strange tiny numbers. **Why?** `rate()` is for counters; memory available is a gauge. Fix: use the gauge directly, or `deriv()` / `delta()` for change over time.
2. Run `sum(node_cpu_seconds_total)` and then `rate(...)` on it with a subquery: `rate(sum(node_cpu_seconds_total)[5m:])`. Restart node-exporter (`docker compose restart node-exporter`) and compare with `sum(rate(node_cpu_seconds_total[5m]))`. The first gives a wrong dip or spike at the restart. Lesson: **rate first, then sum**.
3. Run `rate(node_cpu_seconds_total[10s])`. It returns empty or gaps, because a 10s window has fewer than two samples at a 15s scrape interval. Fix: use at least 4x the scrape interval (`[1m]`).

---

## Lab 3 - Build a Grafana dashboard

**Goal:** Build a host dashboard with a variable, then save it as code.

**Steps:**

1. In Grafana, go to **Dashboards -> New -> New dashboard -> Add visualization**, choose the **Prometheus** data source.

2. Create a variable first: **Dashboard settings -> Variables -> New variable**:
   - Name: `instance`
   - Type: Query
   - Query: `label_values(node_uname_info, instance)`
   - Save.

3. Add these panels (use **Code** mode in the query editor):

| Panel title | Visualization | Query | Unit |
|-------------|---------------|-------|------|
| CPU busy % | Time series | `100 * (1 - avg by (instance) (rate(node_cpu_seconds_total{mode="idle",instance="$instance"}[$__rate_interval])))` | Percent (0-100) |
| Memory available % | Gauge | `100 * node_memory_MemAvailable_bytes{instance="$instance"} / node_memory_MemTotal_bytes{instance="$instance"}` | Percent (0-100) |
| Load per CPU | Stat | `node_load1{instance="$instance"} / count(node_cpu_seconds_total{mode="idle",instance="$instance"})` | none |
| Network in | Time series | `sum by (device) (rate(node_network_receive_bytes_total{instance="$instance"}[$__rate_interval]))` | bytes/sec |
| Targets up | Stat | `sum(up)` | none |

4. On the "Memory available %" gauge, set **Thresholds**: red at base, orange at 10, green at 20.

5. Save the dashboard as "Host Overview".

6. Export it: **Share / Export -> Export -> Export as JSON** and save the file as `grafana/dashboards/host-overview.json` (create the folder).

7. Provision dashboards from files. Create `grafana/provisioning/dashboards/dashboards.yml`:
```yaml
apiVersion: 1
providers:
  - name: lab-dashboards
    folder: Lab
    type: file
    allowUiUpdates: false
    options:
      path: /var/lib/grafana/dashboards
```
8. Add this volume to the `grafana` service in `docker-compose.yml`:
```yaml
      - ./grafana/dashboards:/var/lib/grafana/dashboards:ro
```
9. Apply: `docker compose up -d grafana`.

**Expected result:** The dashboard shows live data, the `instance` drop-down works, and after step 9 a copy of the dashboard appears in the **Lab** folder, loaded from the JSON file (dashboards as code).

> Optional: import community dashboard **ID 1860** ("Node Exporter Full") via **Dashboards -> New -> Import** to see a complete example.

**Break it and fix it:**
1. Change the variable query to `label_values(node_uname_info, host)`. The drop-down becomes empty and panels show "No data". Fix: use a label that really exists (check it in Prometheus with `node_uname_info`).
2. Change a panel's range to `[$__interval]` and zoom in to "Last 5 minutes". The graph may break into gaps. Fix: use `$__rate_interval`, which Grafana makes at least 4x the scrape interval.

---

## Lab 4 - Create an alert with Alertmanager

**Goal:** Write an alert rule, route it through Alertmanager to a webhook, then silence it.

**Steps:**

1. Create `prometheus/rules.yml`:
```yaml
groups:
  - name: lab-alerts
    rules:
      - alert: InstanceDown
        expr: up == 0
        for: 30s
        labels:
          severity: page
        annotations:
          summary: "Target {{ $labels.instance }} is down"
          runbook_url: "https://example.com/runbooks/instance-down"
```

2. Update `prometheus/prometheus.yml` - add these blocks at the top level (keep `global` and `scrape_configs`):
```yaml
rule_files:
  - /etc/prometheus/rules.yml

alerting:
  alertmanagers:
    - static_configs:
        - targets: ["alertmanager:9093"]
```

3. Create `alertmanager/alertmanager.yml`:
```yaml
route:
  receiver: webhook-default
  group_by: ["alertname", "job"]
  group_wait: 10s
  group_interval: 1m
  repeat_interval: 1h
  routes:
    - matchers:
        - severity="page"
      receiver: webhook-pager

receivers:
  - name: webhook-default
    webhook_configs:
      - url: http://webhook-logger:8080/default
        send_resolved: true
  - name: webhook-pager
    webhook_configs:
      - url: http://webhook-logger:8080/pager
        send_resolved: true

inhibit_rules:
  - source_matchers:
      - severity="page"
    target_matchers:
      - severity="warning"
    equal: ["instance"]
```

4. Add two services to `docker-compose.yml` (under `services:`):
```yaml
  alertmanager:
    image: prom/alertmanager:latest
    command:
      - --config.file=/etc/alertmanager/alertmanager.yml
    volumes:
      - ./alertmanager:/etc/alertmanager:ro
    ports:
      - "9093:9093"

  webhook-logger:
    image: mendhak/http-https-echo:latest
    environment:
      HTTP_PORT: 8080
```
The `webhook-logger` container prints every HTTP request it receives, so it acts as a fake Slack/PagerDuty.

5. Validate configs before starting (good habit):
```bash
docker run --rm -v "$(pwd)/prometheus:/etc/prometheus" --entrypoint promtool prom/prometheus:latest check config /etc/prometheus/prometheus.yml
docker run --rm -v "$(pwd)/alertmanager:/etc/alertmanager" --entrypoint amtool prom/alertmanager:latest check-config /etc/alertmanager/alertmanager.yml
```
> We mount the folder at the same path Prometheus uses, so `promtool` also finds and checks `rules.yml`. In PowerShell, replace `$(pwd)` with `${PWD}`.

6. Start and reload:
```bash
docker compose up -d
curl -X POST localhost:9090/-/reload
```

7. Trigger the alert:
```bash
docker compose stop node-exporter
```
Watch http://localhost:9090/alerts: `InstanceDown` goes **Pending** (for 30s) then **Firing**. Open http://localhost:9093 to see it in Alertmanager.

8. See the "notification":
```bash
docker compose logs -f webhook-logger
```
You will see a JSON body with `"status": "firing"` sent to path `/pager`.

9. Create a silence (maintenance window) using `amtool` inside the container:
```bash
docker compose exec alertmanager amtool silence add alertname=InstanceDown \
  --duration=30m --comment="Lab maintenance" --author="lab" \
  --alertmanager.url=http://localhost:9093
docker compose exec alertmanager amtool silence query --alertmanager.url=http://localhost:9093
```

10. Start node-exporter again: `docker compose start node-exporter`. Expire the silence (or click **Expire** in the Alertmanager UI):
```bash
ID=$(docker compose exec -T alertmanager amtool silence query -q --alertmanager.url=http://localhost:9093)
docker compose exec -T alertmanager amtool silence expire $ID --alertmanager.url=http://localhost:9093
```

**Expected result:** Alert goes Inactive -> Pending -> Firing; the webhook logger receives a "firing" message on `/pager`, then a "resolved" message after node-exporter is back. The silence appears in the Alertmanager UI under **Silences**.

**Break it and fix it:**
1. In `alertmanager.yml`, change the matcher to `severity="critical"`. Reload: `curl -X POST localhost:9093/-/reload`. Trigger the alert again: now it goes to `/default`, not `/pager`. Lesson: label values in rules and routes must match exactly. Fix it back.
2. Remove the `alerting:` block from `prometheus.yml` and reload. The alert fires in Prometheus but Alertmanager never sees it. Check http://localhost:9090/status/runtimeinfo or the metric `prometheus_notifications_alertmanagers_discovered` (it is `0`). Fix by adding the block back.

## Lab 5 - Instrument a small app with the Prometheus client library

**Goal:** Add RED metrics (Rate, Errors, Duration) to your own code and scrape them.

**Steps:**

1. Create `app/app.py`:
```python
import os
import random
import time

from flask import Flask
from prometheus_client import Counter, Gauge, Histogram, make_wsgi_app
from werkzeug.middleware.dispatcher import DispatcherMiddleware

app = Flask(__name__)

ERROR_RATE = float(os.getenv("ERROR_RATE", "0.02"))
EXTRA_LATENCY = float(os.getenv("EXTRA_LATENCY", "0"))

REQUESTS = Counter(
    "http_requests_total", "Total HTTP requests", ["method", "path", "code"]
)
LATENCY = Histogram(
    "http_request_duration_seconds",
    "HTTP request latency in seconds",
    ["path"],
    buckets=[0.05, 0.1, 0.25, 0.3, 0.5, 1, 2.5, 5],
)
IN_PROGRESS = Gauge("http_requests_in_progress", "Requests being served now")


@app.route("/")
def index():
    start = time.perf_counter()
    IN_PROGRESS.inc()
    code = 500
    try:
        time.sleep(random.uniform(0.01, 0.2) + EXTRA_LATENCY)
        code = 500 if random.random() < ERROR_RATE else 200
        return ("internal error\n" if code == 500 else "ok\n"), code
    finally:
        LATENCY.labels(path="/").observe(time.perf_counter() - start)
        REQUESTS.labels(method="GET", path="/", code=str(code)).inc()
        IN_PROGRESS.dec()


# Expose /metrics next to the Flask app
app.wsgi_app = DispatcherMiddleware(app.wsgi_app, {"/metrics": make_wsgi_app()})

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=8000, threaded=True)
```

2. Create `app/requirements.txt`:
```text
flask==3.*
prometheus-client==0.*
```

3. Create `app/Dockerfile`:
```dockerfile
FROM python:3.12-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY app.py .
EXPOSE 8000
CMD ["python", "app.py"]
```

4. Add the app to `docker-compose.yml`:
```yaml
  app:
    build: ./app
    environment:
      ERROR_RATE: ${ERROR_RATE:-0.02}
      EXTRA_LATENCY: ${EXTRA_LATENCY:-0}
    ports:
      - "8000:8000"
```

5. Add a scrape job in `prometheus/prometheus.yml` under `scrape_configs`:
```yaml
  - job_name: app
    static_configs:
      - targets: ["app:8000"]
```

6. Add a symptom-based alert to `prometheus/rules.yml` (inside the same `rules:` list):
```yaml
      - alert: AppHighErrorRate
        expr: |
          sum(rate(http_requests_total{job="app",code=~"5.."}[2m]))
            / sum(rate(http_requests_total{job="app"}[2m])) > 0.05
        for: 1m
        labels:
          severity: page
        annotations:
          summary: "App 5xx ratio is {{ $value | humanizePercentage }}"
          runbook_url: "https://example.com/runbooks/app-high-error-rate"
```

7. Build, start and reload:
```bash
docker compose up -d --build
curl -X POST localhost:9090/-/reload
curl -s localhost:8000/metrics | grep http_request
```

8. Generate traffic (leave it running in a second terminal):
```bash
while true; do curl -s -o /dev/null localhost:8000/; sleep 0.05; done
```

9. Query RED metrics in Prometheus:
```promql
# Rate
sum(rate(http_requests_total{job="app"}[1m]))
# Errors (ratio)
sum(rate(http_requests_total{job="app",code=~"5.."}[1m])) / sum(rate(http_requests_total{job="app"}[1m]))
# Duration p50 / p95 / p99
histogram_quantile(0.95, sum by (le) (rate(http_request_duration_seconds_bucket{job="app"}[1m])))
```

**Expected result:** `/metrics` shows `http_requests_total`, `http_request_duration_seconds_bucket` and the gauge. The error ratio is about 0.02 (2 percent) and p95 is about 0.2 seconds. The `AppHighErrorRate` alert stays inactive.

**Break it and fix it:**
1. Increase errors: `ERROR_RATE=0.3 docker compose up -d app` (PowerShell: `$env:ERROR_RATE="0.3"; docker compose up -d app`). After 2-3 minutes `AppHighErrorRate` fires and the webhook logger gets it. Fix: `ERROR_RATE=0.02 docker compose up -d app`. This is a "bad deploy" and "rollback" in miniature.
2. Cardinality trap: imagine you add a label `user_id` to `REQUESTS`. With 100,000 users, that is 100,000+ new series per metric. Do **not** do it. Instead, count `count by (__name__) ({job="app"})` and keep it small. Put user IDs in logs or traces.

---

## Lab 6 - Recording rules and unit tests for alerts

**Goal:** Pre-compute RED metrics with recording rules and test alert rules with `promtool`.

**Steps:**

1. Add a new group to `prometheus/rules.yml` (same file, under `groups:`):
```yaml
  - name: app-recording
    interval: 30s
    rules:
      - record: job:http_requests:rate1m
        expr: sum by (job) (rate(http_requests_total[1m]))
      - record: job:http_requests_errors:rate1m
        expr: sum by (job) (rate(http_requests_total{code=~"5.."}[1m]))
      - record: job:http_requests_error_ratio:rate1m
        expr: job:http_requests_errors:rate1m / job:http_requests:rate1m
      - record: job:http_request_duration_seconds:p95_1m
        expr: histogram_quantile(0.95, sum by (job, le) (rate(http_request_duration_seconds_bucket[1m])))
```

2. Create `prometheus/tests.yml`:
```yaml
rule_files:
  - rules.yml

evaluation_interval: 1m

tests:
  - interval: 1m
    input_series:
      - series: 'up{job="node", instance="node-exporter:9100"}'
        values: "1 1 0 0 0 0"
    alert_rule_test:
      - eval_time: 1m
        alertname: InstanceDown
        exp_alerts: []
      - eval_time: 5m
        alertname: InstanceDown
        exp_alerts:
          - exp_labels:
              severity: page
              job: node
              instance: node-exporter:9100
            exp_annotations:
              summary: "Target node-exporter:9100 is down"
              runbook_url: "https://example.com/runbooks/instance-down"
```

3. Check and test:
```bash
docker run --rm -v "$(pwd)/prometheus:/work" -w /work --entrypoint promtool prom/prometheus:latest check rules rules.yml
docker run --rm -v "$(pwd)/prometheus:/work" -w /work --entrypoint promtool prom/prometheus:latest test rules tests.yml
```

4. Reload Prometheus and query the new series:
```bash
curl -X POST localhost:9090/-/reload
```
```promql
job:http_requests_error_ratio:rate1m{job="app"}
job:http_request_duration_seconds:p95_1m{job="app"}
```

**Expected result:** `check rules` prints `SUCCESS` with the number of rules. `test rules` prints `SUCCESS`. The recording rule series appear in Prometheus and are much faster to graph.

**Break it and fix it:**
1. In `tests.yml`, change `severity: page` to `severity: critical`. Run the test again: it fails and shows the expected vs actual labels. Fix it back. Lesson: put alert tests in CI so routing labels cannot change by accident.
2. Rename a recording rule to `job-http-requests` (with dashes). `check rules` fails because metric names cannot contain `-`. Fix: use the `level:metric:operations` naming with colons and underscores.

---

## Lab 7 - kube-prometheus-stack on kind with Helm

**Goal:** Install the standard Kubernetes monitoring stack (Prometheus Operator, Prometheus, Alertmanager, Grafana, node-exporter, kube-state-metrics) and scrape an app with a ServiceMonitor.

**Steps:**

1. Create a cluster and install the chart:
```bash
kind create cluster --name obs
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
helm install kps prometheus-community/kube-prometheus-stack \
  --namespace monitoring --create-namespace
kubectl -n monitoring get pods -w
```
Wait until all pods are `Running` (2-5 minutes).

2. Open Grafana and Prometheus:
```bash
kubectl -n monitoring get secret kps-grafana -o jsonpath="{.data.admin-password}" | base64 -d; echo
kubectl -n monitoring port-forward svc/kps-grafana 3000:80
# in another terminal
kubectl -n monitoring port-forward svc/prometheus-operated 9090:9090
```
PowerShell password decode:
```powershell
[Text.Encoding]::UTF8.GetString([Convert]::FromBase64String((kubectl -n monitoring get secret kps-grafana -o jsonpath="{.data.admin-password}")))
```
(Stop the Lab 1 stack first with `docker compose stop` if ports 3000 or 9090 are busy.)

3. Explore built-in dashboards in Grafana: **Dashboards -> Kubernetes / Compute Resources / Namespace (Pods)**. Explore built-in alert rules at http://localhost:9090/alerts.

4. Deploy a demo app that exposes metrics (podinfo exposes `/metrics` on port 9898). Save as `podinfo.yaml`:
```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: demo
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: podinfo
  namespace: demo
spec:
  replicas: 2
  selector:
    matchLabels:
      app: podinfo
  template:
    metadata:
      labels:
        app: podinfo
    spec:
      containers:
        - name: podinfo
          image: ghcr.io/stefanprodan/podinfo:latest
          ports:
            - name: http
              containerPort: 9898
---
apiVersion: v1
kind: Service
metadata:
  name: podinfo
  namespace: demo
  labels:
    app: podinfo
spec:
  selector:
    app: podinfo
  ports:
    - name: http
      port: 9898
      targetPort: http
---
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: podinfo
  namespace: demo
  labels:
    release: kps
spec:
  selector:
    matchLabels:
      app: podinfo
  namespaceSelector:
    matchNames: ["demo"]
  endpoints:
    - port: http
      path: /metrics
      interval: 15s
```
```bash
kubectl apply -f podinfo.yaml
```

5. After about 1 minute, check http://localhost:9090/targets for `serviceMonitor/demo/podinfo/0`, then query:
```promql
up{namespace="demo"}
sum by (pod) (rate(http_requests_total{namespace="demo"}[5m]))
sum by (pod) (container_memory_working_set_bytes{namespace="demo", container="podinfo"})
kube_deployment_status_replicas_available{namespace="demo"}
```

6. Add a custom alert with a `PrometheusRule`. Save as `podinfo-rule.yaml`:
```yaml
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: podinfo-rules
  namespace: demo
  labels:
    release: kps
spec:
  groups:
    - name: podinfo
      rules:
        - alert: PodinfoReplicasLow
          expr: kube_deployment_status_replicas_available{namespace="demo", deployment="podinfo"} < 2
          for: 1m
          labels:
            severity: warning
          annotations:
            summary: "podinfo has fewer than 2 available replicas"
```
```bash
kubectl apply -f podinfo-rule.yaml
kubectl -n demo scale deploy/podinfo --replicas=1
```

**Expected result:** podinfo targets are UP, the queries return data, and `PodinfoReplicasLow` fires after about 1 minute. Scale back to 2 and it resolves.

**Break it and fix it:**
1. Remove the `release: kps` label from the ServiceMonitor and re-apply. Delete and re-create it if needed. The target disappears. **Why?** The chart's Prometheus only selects ServiceMonitors with the release label (by default). Check with:
```bash
kubectl -n monitoring get prometheus -o jsonpath='{.items[0].spec.serviceMonitorSelector}'; echo
```
Fix: add the label back (or set `prometheus.prometheusSpec.serviceMonitorSelectorNilUsesHelmValues=false` in Helm values to select all).
2. Change the ServiceMonitor `port: http` to `port: metrics`. The target vanishes because no Service port has that name. Fix: the endpoint `port` must match the **name** of the Service port.

**Clean up:** `kind delete cluster --name obs`

---

## Lab 8 - Ship logs with Fluent Bit to Loki and query them in Grafana

**Goal:** Build a log pipeline: app -> Docker logging driver -> Fluent Bit -> Loki -> Grafana.

**Steps:**

1. Create a new folder:
```bash
mkdir -p logs-lab/grafana && cd logs-lab
```

2. Create `fluent-bit.conf`:
```ini
[SERVICE]
    Flush        1
    Log_Level    info
    Parsers_File parsers.conf

[INPUT]
    Name   forward
    Listen 0.0.0.0
    Port   24224

[FILTER]
    Name         parser
    Match        *
    Key_Name     log
    Parser       json
    Reserve_Data On

[OUTPUT]
    Name       loki
    Match      *
    Host       loki
    Port       3100
    Labels     job=fluent-bit, container=$container_name
    Line_Format json
```

3. Create `grafana/datasource.yml`:
```yaml
apiVersion: 1
datasources:
  - name: Loki
    uid: loki
    type: loki
    access: proxy
    url: http://loki:3100
    isDefault: true
```

4. Create `docker-compose.yml`:
```yaml
name: logs-lab

services:
  loki:
    image: grafana/loki:latest
    command: -config.file=/etc/loki/local-config.yaml
    ports:
      - "3100:3100"

  fluent-bit:
    image: fluent/fluent-bit:latest
    volumes:
      - ./fluent-bit.conf:/fluent-bit/etc/fluent-bit.conf:ro
    ports:
      - "24224:24224"
    depends_on:
      - loki

  grafana:
    image: grafana/grafana:latest
    environment:
      GF_SECURITY_ADMIN_PASSWORD: admin
    volumes:
      - ./grafana/datasource.yml:/etc/grafana/provisioning/datasources/datasource.yml:ro
    ports:
      - "3001:3000"

  log-generator:
    image: busybox:latest
    depends_on:
      - fluent-bit
    logging:
      driver: fluentd
      options:
        fluentd-address: localhost:24224
        fluentd-async: "true"
        tag: shop.checkout
    command:
      - sh
      - -c
      - |
        i=0
        while true; do
          i=$$((i+1))
          if [ $$((i % 5)) -eq 0 ]; then
            echo "{\"level\":\"error\",\"service\":\"checkout\",\"order\":$$i,\"msg\":\"payment provider timeout\",\"duration_ms\":2100}"
          else
            echo "{\"level\":\"info\",\"service\":\"checkout\",\"order\":$$i,\"msg\":\"order placed\",\"duration_ms\":120}"
          fi
          sleep 1
        done
```
> `$$` escapes `$` in Compose files. The `fluentd` logging driver is used by the **Docker engine**, so the address is `localhost:24224` (the published port), not `fluent-bit:24224`.

5. Start it:
```bash
docker compose up -d
docker compose logs fluent-bit | tail
```

6. Open Grafana at http://localhost:3001 (admin/admin) -> **Explore** -> data source **Loki**, and run these LogQL queries:
```logql
{job="fluent-bit"}
{job="fluent-bit"} | json | level="error"
{job="fluent-bit"} | json | duration_ms > 1000
sum by (level) (count_over_time({job="fluent-bit"} | json [1m]))
sum(rate({job="fluent-bit"} |= "timeout" [5m]))
```

**Expected result:** Log lines appear in Explore within a few seconds. About 1 in 5 lines is an error, and the metric query shows a graph of log lines per level - a "log-based metric".

**Break it and fix it:**
1. Stop Loki: `docker compose stop loki`. Fluent Bit logs show retry errors, but because it buffers, start Loki again (`docker compose start loki`) and most recent logs still arrive. Lesson: agents need buffering; check `Retry_Limit` and storage buffering (`storage.type filesystem`) for production.
2. Add `order=$order` to the `Labels` line in `fluent-bit.conf` and restart Fluent Bit. Every order now creates a new stream - a cardinality explosion in Loki. Fix: keep labels low-cardinality (job, container, level) and filter on content with `| json | order=...` instead.

**Clean up:** `docker compose down -v`

## Lab 9 - Write an SLO, calculate the error budget and add burn-rate alerts

**Goal:** Turn the app from Lab 5 into an SLO with an error budget and multi-window burn-rate alerts.

**Part A - Calculate by hand (paper or spreadsheet)**

The checkout API has this SLO: **99 percent of requests return a non-5xx response, over a 30-day window.**

Last 30 days: 2,000,000 requests, 14,000 were 5xx.

1. Error budget (ratio) = 1 - 0.99 = 0.01
2. Allowed bad requests = 2,000,000 x 0.01 = **20,000**
3. Budget consumed = 14,000 / 20,000 = **70 percent**; remaining = **30 percent**
4. Actual SLI = 1 - 14,000 / 2,000,000 = **99.3 percent** (SLO met)
5. Time-based view: 30 days x 24 h x 0.01 = **7.2 hours** of full downtime allowed
6. If the error ratio right now is 5 percent, burn rate = 0.05 / 0.01 = **5**. The full 30-day budget would last 30 / 5 = **6 days**.

**Part B - Implement it in Prometheus**

Real burn-rate alerts use 1h/5m and 6h/30m windows. In the lab we **scale the windows down** (5m/1m and 15m/3m) so you see results in minutes. The logic is the same.

1. Run the app with a healthy error rate (0.5 percent):
```bash
ERROR_RATE=0.005 docker compose up -d app
```
Keep the traffic loop from Lab 5 running.

2. Add to `prometheus/rules.yml`:
```yaml
  - name: app-slo
    interval: 30s
    rules:
      - record: slo:app_error_ratio:rate1m
        expr: sum(rate(http_requests_total{job="app",code=~"5.."}[1m])) / sum(rate(http_requests_total{job="app"}[1m]))
      - record: slo:app_error_ratio:rate3m
        expr: sum(rate(http_requests_total{job="app",code=~"5.."}[3m])) / sum(rate(http_requests_total{job="app"}[3m]))
      - record: slo:app_error_ratio:rate5m
        expr: sum(rate(http_requests_total{job="app",code=~"5.."}[5m])) / sum(rate(http_requests_total{job="app"}[5m]))
      - record: slo:app_error_ratio:rate15m
        expr: sum(rate(http_requests_total{job="app",code=~"5.."}[15m])) / sum(rate(http_requests_total{job="app"}[15m]))

      # SLO target 99% -> error budget 0.01
      - alert: AppErrorBudgetFastBurn
        expr: |
          (slo:app_error_ratio:rate5m > (14.4 * 0.01) and slo:app_error_ratio:rate1m > (14.4 * 0.01))
          or
          (slo:app_error_ratio:rate15m > (6 * 0.01) and slo:app_error_ratio:rate3m > (6 * 0.01))
        labels:
          severity: page
        annotations:
          summary: "App is burning its 99% error budget fast"
          runbook_url: "https://example.com/runbooks/app-slo-burn"
```

3. Reload and look at the numbers:
```bash
curl -X POST localhost:9090/-/reload
```
```promql
# Current burn rate (5m)
slo:app_error_ratio:rate5m / 0.01

# SLI over the last hour (lab stand-in for 30 days)
1 - (sum(increase(http_requests_total{job="app",code=~"5.."}[1h])) / sum(increase(http_requests_total{job="app"}[1h])))

# Error budget remaining over the last hour (1 = full, 0 = spent)
1 - ((sum(increase(http_requests_total{job="app",code=~"5.."}[1h])) / sum(increase(http_requests_total{job="app"}[1h]))) / 0.01)
```

4. Add a Grafana dashboard "App SLO" with three Stat panels: **SLI**, **Burn rate**, **Budget remaining** (use the three queries above; unit "Percent (0.0-1.0)" for SLI and budget).

5. Simulate a bad release: `ERROR_RATE=0.2 docker compose up -d app`. Watch the burn rate jump to about 20 and `AppErrorBudgetFastBurn` fire. Roll back: `ERROR_RATE=0.005 docker compose up -d app`.

**Expected result:** With 0.5 percent errors, burn rate is about 0.5 and no alert fires. With 20 percent errors, burn rate is about 20 and the page fires within a few minutes. After the rollback, the short window drops quickly and the alert resolves, even though the long window is still elevated - this is exactly why the short window exists.

**Break it and fix it:**
1. Remove the short-window conditions (`and slo:app_error_ratio:rate1m ...`). Repeat the bad release and rollback. The alert now keeps firing for several minutes after the fix. Lesson: the short window makes the alert reset fast.
2. Write a one-page **error budget policy** for this app (what happens at 50 percent, 0 percent budget). Compare with the example in [01-Concepts.md](01-Concepts.md#error-budget-policy).

---

## Lab 10 - Distributed tracing with OpenTelemetry and Jaeger

**Goal:** Auto-instrument two Python services, propagate trace context between them, and view the trace in Jaeger.

**Steps:**

1. Create the folder:
```bash
mkdir -p trace-lab/svc && cd trace-lab
```

2. Create `svc/app.py` (one file used by both services):
```python
import os
import random
import time

import requests
from flask import Flask

app = Flask(__name__)
ROLE = os.getenv("ROLE", "frontend")
BACKEND_URL = os.getenv("BACKEND_URL", "http://backend:8000/price")


@app.route("/")
def home():
    # frontend calls backend; trace context is propagated automatically
    r = requests.get(BACKEND_URL, timeout=3)
    return f"frontend got: {r.text}\n", r.status_code


@app.route("/price")
def price():
    delay = random.choice([0.02, 0.05, 0.05, 0.8])  # sometimes slow
    time.sleep(delay)
    if random.random() < 0.1:
        return "db error\n", 500
    return "42.00\n", 200


if __name__ == "__main__":
    app.run(host="0.0.0.0", port=8000)
```

3. Create `svc/requirements.txt`:
```text
flask==3.*
requests==2.*
opentelemetry-distro
opentelemetry-exporter-otlp
```

4. Create `svc/Dockerfile`:
```dockerfile
FROM python:3.12-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt && opentelemetry-bootstrap -a install
COPY app.py .
CMD ["opentelemetry-instrument", "python", "app.py"]
```
`opentelemetry-bootstrap` installs instrumentation for the libraries it finds (Flask, requests). `opentelemetry-instrument` turns it on without code changes.

5. Create `docker-compose.yml`:
```yaml
name: trace-lab

x-otel-env: &otel-env
  OTEL_TRACES_EXPORTER: otlp
  OTEL_METRICS_EXPORTER: none
  OTEL_LOGS_EXPORTER: none
  OTEL_EXPORTER_OTLP_PROTOCOL: http/protobuf
  OTEL_EXPORTER_OTLP_ENDPOINT: http://jaeger:4318
  OTEL_TRACES_SAMPLER: parentbased_always_on

services:
  jaeger:
    image: jaegertracing/jaeger:latest
    ports:
      - "16686:16686"   # UI
      - "4317:4317"     # OTLP gRPC
      - "4318:4318"     # OTLP HTTP

  frontend:
    build: ./svc
    environment:
      <<: *otel-env
      ROLE: frontend
      OTEL_SERVICE_NAME: frontend
      BACKEND_URL: http://backend:8000/price
    ports:
      - "8080:8000"
    depends_on:
      - backend
      - jaeger

  backend:
    build: ./svc
    environment:
      <<: *otel-env
      ROLE: backend
      OTEL_SERVICE_NAME: backend
    depends_on:
      - jaeger
```

6. Start and send traffic:
```bash
docker compose up -d --build
for i in $(seq 1 50); do curl -s localhost:8080/ > /dev/null; done
```

7. Open http://localhost:16686. Choose service **frontend** and click **Find Traces**. Open a slow trace (about 800 ms) and an error trace (red).

**Expected result:** Each trace shows `frontend GET /` as the parent span, a client span for the outgoing `GET` from `requests`, and a child span `backend GET /price` in a different service - one `trace_id` across two services. Slow traces clearly show the time is spent in `backend`. Error traces show status `ERROR` and `http.response.status_code=500`. The **System Architecture** / dependency view shows `frontend -> backend`.

**Break it and fix it:**
1. Set `OTEL_EXPORTER_OTLP_ENDPOINT: http://jaeger:4317` (the gRPC port) while keeping `http/protobuf`. Rebuild and send traffic: no new traces appear, and `docker compose logs frontend` shows export errors. Fix: the HTTP protocol uses port **4318**; gRPC uses **4317**.
2. Set `OTEL_TRACES_SAMPLER: traceidratio` and `OTEL_TRACES_SAMPLER_ARG: "0.1"` for **both** services. Send 50 requests: only about 5 traces appear. This is **head sampling**. Discuss: how would you still keep all error traces? (Answer: tail sampling in an OpenTelemetry Collector.)

**Clean up:** `docker compose down`

---

## Lab 11 - Load test with k6 and watch the golden signals

**Goal:** Run a load test with SLO-based thresholds and see the effect on latency, traffic, errors and saturation.

**Steps:**

1. Go back to `obs-lab` (Lab 5 app running, `ERROR_RATE=0.005`). Stop the curl traffic loop.

2. Create `k6/load.js`:
```javascript
import http from 'k6/http';
import { check, sleep } from 'k6';

export const options = {
  scenarios: {
    ramp: {
      executor: 'ramping-vus',
      startVUs: 0,
      stages: [
        { duration: '30s', target: 20 },
        { duration: '1m', target: 20 },
        { duration: '30s', target: 60 },
        { duration: '1m', target: 60 },
        { duration: '30s', target: 0 },
      ],
    },
  },
  thresholds: {
    http_req_failed: ['rate<0.01'],
    http_req_duration: ['p(95)<300', 'p(99)<800'],
  },
};

export default function () {
  const res = http.get('http://app:8000/');
  check(res, { 'status is 200': (r) => r.status === 200 });
  sleep(0.5);
}
```

3. Run k6 in Docker on the same network as the app:
```bash
docker run --rm -i --network obs-lab_default -v "$(pwd)/k6:/scripts" grafana/k6 run /scripts/load.js
```

4. While it runs, watch in Prometheus or Grafana:
```promql
sum(rate(http_requests_total{job="app"}[1m]))                                                   # traffic
histogram_quantile(0.95, sum by (le) (rate(http_request_duration_seconds_bucket{job="app"}[1m])))  # latency
sum(http_requests_in_progress{job="app"})                                                        # saturation
```

**Expected result:** k6 prints a summary with `http_req_duration` p(95) and `http_req_failed`. Thresholds pass with a green check mark when p95 < 300 ms and errors < 1 percent. Traffic in Prometheus rises in steps that match the stages.

**Break it and fix it:**
1. Make the app slow: `EXTRA_LATENCY=0.4 docker compose up -d app` and rerun k6. The `p(95)<300` threshold fails and k6 exits with a non-zero code. In CI, this would block the release. Fix: `EXTRA_LATENCY=0 docker compose up -d app`.
2. Increase the peak to 300 VUs. The single-threaded Flask dev server saturates: `http_requests_in_progress` rises and latency grows even with no extra delay. That is **saturation**. Discuss fixes: run with a production server (gunicorn with workers), add replicas, add rate limiting. Record the max RPS at which p95 stays under 300 ms - that number is input for **capacity planning**.

---

## Lab 12 - Write a blameless postmortem from a sample incident

**Goal:** Practise writing a postmortem with a timeline, impact, 5 Whys and good action items.

**The incident (raw notes from the incident channel, all times UTC):**

```text
13:58  Deploy v4.12 of "orders-api" starts (adds a new DB query for order history).
14:05  Deploy finished, all pods healthy.
14:21  p99 latency of orders-api rises from 250 ms to 4 s. No alert (latency alert threshold is p99 > 5s).
14:32  Customers report on social media that "my orders" page times out.
14:35  Support opens a ticket. On-call engineer is paged manually at 14:38.
14:41  On-call acknowledges, opens dashboards. DB CPU is at 98%.
14:49  Incident declared SEV2. Incident commander assigned. Status page updated.
14:55  Team suspects v4.12. Rollback started.
15:02  Rollback finished. Latency still high because DB has a long queue of slow queries.
15:10  DBA kills long-running queries. Latency returns to normal at 15:12.
15:40  Incident resolved. Monitoring for 30 more minutes.
Facts found later: the new query did a full table scan on "orders" (80M rows) because an index was missing.
Staging DB has 200k rows, so the query was fast there. Error budget: about 35% of the monthly budget used.
```

**Steps:**
1. Copy the postmortem template from [03-Cheat-Sheet.md](03-Cheat-Sheet.md#postmortem-template).
2. Fill in: summary, impact, timeline, root cause and contributing factors, detection, what went well / badly, action items (at least 5, each with type, owner role and due date).
3. Calculate: time to detect, time to acknowledge, time to mitigate.
4. Do a 5 Whys analysis.
5. Check your language is blameless (no "engineer X forgot to...").

**Expected result:** A one- to two-page document. Compare with the sample below.

<details>
<summary>Sample solution</summary>

```markdown
# Postmortem: Order history page timeouts after v4.12 release
Date: incident day | Severity: SEV2 | Status: Final | Authors: orders team, SRE

## Summary
A new database query in orders-api v4.12 did a full table scan on the 80M-row orders table.
Database CPU saturated and the "my orders" page timed out for about 51 minutes (14:21-15:12 UTC).
We mitigated by rolling back and stopping the long-running queries.

## Impact
- About 40% of "my orders" page loads failed or took longer than 4 s for 51 minutes.
- Checkout was not affected.
- About 35% of the monthly error budget for orders-api was used.

## Timeline (UTC)
- 13:58 Deploy v4.12 starts. 14:05 deploy finished.
- 14:21 Impact starts: p99 latency 250 ms -> 4 s. No alert fired.
- 14:32 Customer reports on social media. 14:35 support ticket.
- 14:38 On-call paged manually. 14:41 acknowledged.
- 14:49 SEV2 declared, incident commander assigned, status page updated.
- 14:55 Rollback started. 15:02 rollback complete; DB still overloaded.
- 15:10 Long-running queries stopped. 15:12 latency normal (mitigated).
- 15:40 Resolved.

## Key numbers
- Time to detect: 14:21 -> 14:35 = 14 min (by customers, not monitoring)
- Time to acknowledge: 14:38 -> 14:41 = 3 min
- Time to mitigate: 14:21 -> 15:12 = 51 min

## Root cause and contributing factors
- The new query had no supporting index, causing a full table scan.
- Staging data is 400x smaller than production, so the problem was invisible in testing.
- The latency alert threshold (p99 > 5 s) was above the level users already found unusable.
- No canary step: 100% of traffic moved to v4.12 at once.
- The rollback did not stop queries already running on the DB.

## 5 Whys
1. Why did the page time out? The database CPU was saturated.
2. Why? A new query scanned the full orders table.
3. Why? The index it needed did not exist.
4. Why was this not found before release? Staging has very little data, and query plans are not reviewed.
5. Why? There is no process for production-like data in staging or for automated query plan checks.

## What went well
- Rollback was quick once started (7 minutes).
- Clear roles after the incident was declared.

## What went badly
- Customers detected the problem before our monitoring.
- 11 minutes passed between the first customer signal and declaring the incident.

## Where we got lucky
- The peak happened outside the busiest sales period.

## Action items
| Action | Type | Owner | Due |
|--------|------|-------|-----|
| Add the missing index on orders(customer_id, created_at) | Prevent | Orders team | 1 week |
| Add SLO burn-rate alerts for orders-api latency (p99 < 1 s) | Detect | SRE | 2 weeks |
| Add canary releases with automatic rollback on SLO burn | Mitigate | Platform team | 1 month |
| Add EXPLAIN plan check for new queries to CI | Prevent | Orders team | 1 month |
| Create anonymized production-size dataset for staging | Prevent | Data team | 1 quarter |
| Add "kill long-running queries" step to the DB runbook | Mitigate | DBA team | 1 week |
| Add database statement timeout (e.g. 5 s) for orders-api user | Mitigate | DBA team | 2 weeks |

## Lessons learned
Testing with small data hides performance problems. Alerts must match what users feel (SLOs), not arbitrary high thresholds.
```

</details>

**Break it and fix it:** Read this bad action item: "Be more careful with database queries." Why is it bad? (Not specific, not measurable, no owner, relies on humans.) Rewrite it as a system change, for example "Add an automated EXPLAIN check in CI that fails on sequential scans of tables over 1M rows - owner: orders team - due in 1 month."

---

## Practice tasks

Try each task yourself first. Open the solution only after you have an answer.

**Task 1.** Write a PromQL query for the 5xx error ratio per `service` over 5 minutes.
<details><summary>Solution</summary>

```promql
sum by (service) (rate(http_requests_total{code=~"5.."}[5m]))
  / sum by (service) (rate(http_requests_total[5m]))
```
</details>

**Task 2.** Write a query for p99 latency per `route`, using the histogram `http_request_duration_seconds`.
<details><summary>Solution</summary>

```promql
histogram_quantile(0.99, sum by (le, route) (rate(http_request_duration_seconds_bucket[5m])))
```
Keep `le` in the `by` clause, or `histogram_quantile` cannot work.
</details>

**Task 3.** Write an alert that fires if any filesystem will be full within 4 hours, but only if it is already more than 80 percent used.
<details><summary>Solution</summary>

```yaml
- alert: DiskWillFillIn4Hours
  expr: |
    predict_linear(node_filesystem_avail_bytes{fstype!~"tmpfs|overlay"}[6h], 4 * 3600) < 0
    and
    (1 - node_filesystem_avail_bytes{fstype!~"tmpfs|overlay"} / node_filesystem_size_bytes{fstype!~"tmpfs|overlay"}) > 0.80
  for: 15m
  labels:
    severity: page
  annotations:
    summary: "Disk {{ $labels.mountpoint }} on {{ $labels.instance }} will be full within 4h"
```
</details>

**Task 4.** A 99.95 percent monthly (30-day) SLO: how many minutes of downtime are allowed?
<details><summary>Solution</summary>

30 x 24 x 60 = 43,200 minutes. 43,200 x 0.0005 = **21.6 minutes**.
</details>

**Task 5.** Three services in series each have 99.9 percent availability. What is the best possible combined availability?
<details><summary>Solution</summary>

0.999 x 0.999 x 0.999 = 0.997 = **99.7 percent** (about 2.2 hours of downtime per 30 days, versus 43 minutes for one service).
</details>

**Task 6.** Your SLO is 99.9 percent. The error ratio over the last hour is 1.44 percent. What is the burn rate, and how long until a 30-day budget is gone?
<details><summary>Solution</summary>

Burn rate = 0.0144 / 0.001 = **14.4**. Time to exhaust = 30 days / 14.4 = about **2.08 days (50 hours)**. One hour at this rate uses 1/720 x 14.4 = **2 percent** of the budget.
</details>

**Task 7.** Write an Alertmanager route that sends `team="db"` alerts to `db-pager` and everything else to `default`, grouping by `alertname` and `cluster`.
<details><summary>Solution</summary>

```yaml
route:
  receiver: default
  group_by: ["alertname", "cluster"]
  routes:
    - matchers:
        - team="db"
      receiver: db-pager
receivers:
  - name: default
  - name: db-pager
```
(Real receivers need `slack_configs`, `pagerduty_configs` and so on.)
</details>

**Task 8.** Write an inhibition rule: when `ClusterUnreachable` fires for a cluster, mute all other alerts for the same cluster.
<details><summary>Solution</summary>

```yaml
inhibit_rules:
  - source_matchers:
      - alertname="ClusterUnreachable"
    target_matchers:
      - alertname!="ClusterUnreachable"
    equal: ["cluster"]
```
</details>

**Task 9.** Write recording rules for request rate and error ratio per job using the standard naming convention.
<details><summary>Solution</summary>

```yaml
groups:
  - name: red
    rules:
      - record: job:http_requests:rate5m
        expr: sum by (job) (rate(http_requests_total[5m]))
      - record: job:http_requests_error_ratio:rate5m
        expr: |
          sum by (job) (rate(http_requests_total{code=~"5.."}[5m]))
            / sum by (job) (rate(http_requests_total[5m]))
```
</details>

**Task 10.** A metric `api_requests_total` has labels `method` (4 values), `status` (8 values), `endpoint` (60 values), `pod` (25 values). How many series at most? A developer wants to add `customer_id` (50,000 values). What happens?
<details><summary>Solution</summary>

4 x 8 x 60 x 25 = **48,000** series. Adding `customer_id` multiplies it by 50,000 = **2.4 billion** possible series - Prometheus would run out of memory. Reject the label; use logs/traces for per-customer data, or a separate low-cardinality label like `customer_tier`.
</details>

**Task 11.** Write a LogQL query that counts error lines per app in namespace `shop` per minute.
<details><summary>Solution</summary>

```logql
sum by (app) (count_over_time({namespace="shop"} | json | level="error" [1m]))
```
</details>

**Task 12.** Write a blackbox_exporter scrape job that probes `https://example.com` with the `http_2xx` module.
<details><summary>Solution</summary>

```yaml
- job_name: blackbox-http
  metrics_path: /probe
  params:
    module: [http_2xx]
  static_configs:
    - targets: ["https://example.com"]
  relabel_configs:
    - source_labels: [__address__]
      target_label: __param_target
    - source_labels: [__param_target]
      target_label: instance
    - target_label: __address__
      replacement: blackbox-exporter:9115
```
Alert: `probe_success{job="blackbox-http"} == 0` for 2m.
</details>

**Task 13.** Write an alert for TLS certificates expiring in less than 14 days.
<details><summary>Solution</summary>

```yaml
- alert: TLSCertExpiringSoon
  expr: (probe_ssl_earliest_cert_expiry - time()) / 86400 < 14
  for: 1h
  labels:
    severity: ticket
  annotations:
    summary: "Certificate for {{ $labels.instance }} expires in {{ $value | humanize }} days"
```
</details>

**Task 14.** Classify each as toil or not toil: (a) manually resizing disks every week, (b) writing a design doc, (c) restarting a stuck job every night, (d) a weekly planning meeting, (e) manually approving routine access requests.
<details><summary>Solution</summary>

Toil: **a, c, e** (manual, repetitive, automatable, no lasting value, grows with scale). Not toil: **b** (engineering), **d** (overhead).
</details>

**Task 15.** Incident: impact started at 09:00, alert at 09:12, ack at 09:15, mitigated at 09:45, root cause fixed at 13:00. Give TTD, TTA, TTR (to restore).
<details><summary>Solution</summary>

TTD = **12 min**, TTA = **3 min** (from alert), time to restore = **45 min** (from impact start to mitigation). The root-cause fix at 13:00 is "time to resolve", which some teams track separately.
</details>

**Task 16.** Write a k6 threshold block for: errors under 0.5 percent, p95 under 400 ms, p99 under 1 s.
<details><summary>Solution</summary>

```javascript
thresholds: {
  http_req_failed: ['rate<0.005'],
  http_req_duration: ['p(95)<400', 'p(99)<1000'],
}
```
</details>

**Task 17.** Database backups run every 6 hours and a restore takes 3 hours. A disaster happens. What are the worst-case RPO and the minimum RTO?
<details><summary>Solution</summary>

Worst-case RPO = **6 hours** of data lost (failure just before the next backup). RTO is at least **3 hours** plus detection, decision and validation time. If the business needs RPO of 5 minutes, add continuous replication or point-in-time recovery (WAL/binlog shipping).
</details>

**Task 18.** Write a Kubernetes liveness and readiness probe for an app with `/healthz` (process alive) and `/ready` (dependencies OK) on port 8080.
<details><summary>Solution</summary>

```yaml
livenessProbe:
  httpGet:
    path: /healthz
    port: 8080
  initialDelaySeconds: 10
  periodSeconds: 10
  failureThreshold: 3
readinessProbe:
  httpGet:
    path: /ready
    port: 8080
  periodSeconds: 5
  failureThreshold: 2
```
Liveness should not check external dependencies, or a database outage would restart all pods.
</details>

---

## Challenges

**Challenge 1 - Full SLO pipeline.** For a service with a **latency SLO** ("99 percent of requests faster than 300 ms over 28 days"), write: the SLI query, recording rules for 5m, 30m, 1h and 6h windows, and a multi-window burn-rate page alert.

<details>
<summary>Solution</summary>

The bad-event ratio is "requests slower than 300 ms". The histogram must have a bucket at `le="0.3"`.

```yaml
groups:
  - name: latency-slo-recording
    rules:
      - record: job:slo_latency_bad_ratio:rate5m
        expr: |
          1 - (
            sum by (job) (rate(http_request_duration_seconds_bucket{le="0.3"}[5m]))
              / sum by (job) (rate(http_request_duration_seconds_count[5m]))
          )
      - record: job:slo_latency_bad_ratio:rate30m
        expr: |
          1 - (
            sum by (job) (rate(http_request_duration_seconds_bucket{le="0.3"}[30m]))
              / sum by (job) (rate(http_request_duration_seconds_count[30m]))
          )
      - record: job:slo_latency_bad_ratio:rate1h
        expr: |
          1 - (
            sum by (job) (rate(http_request_duration_seconds_bucket{le="0.3"}[1h]))
              / sum by (job) (rate(http_request_duration_seconds_count[1h]))
          )
      - record: job:slo_latency_bad_ratio:rate6h
        expr: |
          1 - (
            sum by (job) (rate(http_request_duration_seconds_bucket{le="0.3"}[6h]))
              / sum by (job) (rate(http_request_duration_seconds_count[6h]))
          )
  - name: latency-slo-alerts
    rules:
      - alert: LatencyBudgetBurn
        expr: |
          (job:slo_latency_bad_ratio:rate1h > (14.4 * 0.01) and job:slo_latency_bad_ratio:rate5m > (14.4 * 0.01))
          or
          (job:slo_latency_bad_ratio:rate6h > (6 * 0.01) and job:slo_latency_bad_ratio:rate30m > (6 * 0.01))
        labels:
          severity: page
        annotations:
          summary: "{{ $labels.job }} is burning its latency error budget"
```
SLI over 28 days:
```promql
sum(rate(http_request_duration_seconds_bucket{job="api",le="0.3"}[28d]))
  / sum(rate(http_request_duration_seconds_count{job="api"}[28d]))
```
Tip: in production, generate these with a tool like Sloth or Pyrra so the math is consistent.
</details>

**Challenge 2 - Alert storm cleanup.** Your team gets about 300 pages per week. Most are `HighCPU` (> 80 percent for 1m) on 40 nodes, `PodRestart` for any restart, and `DiskUsage > 70 percent`. Users are rarely affected. Redesign the alerting.

<details>
<summary>Solution</summary>

1. **Measure first:** list alerts by count and by "was action taken?" for the last 30 days.
2. **Page only on symptoms:** create SLO burn-rate alerts for each user-facing service (availability and latency). These become the main pages.
3. **HighCPU:** remove as a page. CPU at 80 percent is often healthy. Keep it on dashboards; if needed, a ticket for sustained saturation (`for: 1h`) combined with latency impact.
4. **PodRestart:** replace with `increase(kube_pod_container_status_restarts_total[1h]) > 5` (crash loop) as a ticket, or page only if the deployment has fewer available replicas than desired for 15m.
5. **DiskUsage:** replace the static threshold with `predict_linear(...[6h], 4*3600) < 0` (page) and `predict_linear(...[1d], 7*86400) < 0` (ticket).
6. **Alertmanager:** `group_by: [alertname, cluster]`, inhibit node alerts when `NodeDown` fires, and route tickets to a chat channel instead of the pager.
7. **Governance:** every page has an owner and a runbook; weekly review of pages; delete alerts nobody acts on. Target: fewer than 2 pages per on-call shift.
</details>

**Challenge 3 - Monitor 30 Kubernetes clusters.** Design a metrics architecture for 30 clusters in 3 regions, 13 months of retention, one global Grafana, and no single point of failure.

<details>
<summary>Solution</summary>

- In each cluster: kube-prometheus-stack (Prometheus Operator, node-exporter, kube-state-metrics), Prometheus with **2 replicas** and short local retention (for example 24h-2d), external labels `cluster` and `region`.
- Ship data to central long-term storage: **Thanos** (sidecar uploads blocks to object storage, querier, store gateway, compactor with downsampling) or **Grafana Mimir / Cortex / VictoriaMetrics** via `remote_write`.
- Object storage (S3/GCS) for 13-month retention with downsampled data (5m and 1h resolution) for old ranges.
- Global query layer (Thanos Query or Mimir query-frontend) with caching; one Grafana with a `cluster` variable.
- Alerting: evaluate most alerts **locally** in each cluster (works even if the central system is down), sent to an HA Alertmanager cluster; global alerts (for example, SLOs across regions) in the central ruler.
- A "meta-monitoring" check: an external system or a dead man's switch alert (`vector(1)` "Watchdog" alert that must always fire) to detect when monitoring itself is broken.
- Control cardinality with `metric_relabel_configs`, per-tenant limits and recording rules.
</details>

**Challenge 4 - Resilient client.** A service calls a payment API that sometimes times out and sometimes is down for minutes. Design the client-side reliability patterns with concrete numbers.

<details>
<summary>Solution</summary>

- **Timeout:** connect 1 s, total 3 s (payment API p99 is about 1.2 s). Pass a deadline so you do not wait longer than the user's request budget.
- **Retries:** max 2 retries, only on timeouts/503/connection errors, exponential backoff with full jitter (base 200 ms, cap 2 s). Use an **idempotency key** per payment so a retry never charges twice.
- **Retry budget:** retries limited to 10 percent of requests to avoid retry storms.
- **Circuit breaker:** open when more than 50 percent of the last 20 calls fail; stay open 30 s; half-open with 3 test calls.
- **Fallback / graceful degradation:** when open, accept the order as "payment pending", queue it, and process it later; show the user a clear message.
- **Bulkhead:** a separate connection pool (for example 50 connections) for the payment API so it cannot use all threads.
- **Observability:** metrics for breaker state, retries, timeouts; alert on breaker open for more than 5 minutes.
</details>

**Challenge 5 - Incident simulation (game day).** Run a 1-hour game day with your Lab 5 / Lab 9 stack. One person is the incident commander, one investigates, one handles communication. A "game master" secretly breaks something.

<details>
<summary>Solution (how to run it)</summary>

1. **Prepare:** dashboards from Labs 3 and 9, alerts from Labs 4, 5 and 9, a runbook for `AppHighErrorRate`.
2. **Game master options (pick one secretly):**
   - `ERROR_RATE=0.25 docker compose up -d app` (bad release)
   - `EXTRA_LATENCY=1 docker compose up -d app` (slow dependency)
   - `docker compose stop node-exporter` (lost visibility)
   - Change the Alertmanager route so pages go to the wrong receiver (broken alerting)
3. **Team:** detect (from alerts, not from the game master), declare severity, name the IC, post status updates every 10 minutes, mitigate, then resolve.
4. **Measure:** time to detect, acknowledge and mitigate.
5. **Afterwards:** write a short blameless postmortem (Lab 12 template). Especially note any gaps: Did the right alert fire? Was the runbook useful? Did anyone know how to roll back?
6. Expected learnings: latency issues are not caught by error-rate alerts (add a latency SLO); a silent monitoring failure needs a "Watchdog"/`absent()` alert; a wrong route needs alert routing tests.
</details>

---

**Next:** revise with [03-Cheat-Sheet.md](03-Cheat-Sheet.md), then practise answers in [04-Interview-QA.md](04-Interview-QA.md).
