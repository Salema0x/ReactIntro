# Module 9 — Monitoring & Observability

> "You can't operate what you can't see." This module is what separates someone who *deploys* systems from someone who *runs* them in production. Heavily valued for SRE/Platform roles.

Topics: Metrics · Logs · Traces · Dashboards · Alerting · Prometheus · Grafana · ELK Stack · Loki.

---

## 9.1 Monitoring vs Observability + the 3 pillars

**Monitoring** = watching **known** problems (predefined dashboards/alerts: "is CPU > 80%?"). **Observability** = ability to ask **arbitrary new questions** about a system from its outputs, to debug **unknown** problems ("why are *these specific* users seeing slow checkouts?").

**The three pillars of observability:**
1. **Metrics** — numeric time-series (CPU, request rate, latency, error count). Cheap, aggregatable, great for dashboards & alerts. *"What is happening."*
2. **Logs** — timestamped discrete events/records (often structured JSON). Detailed context. *"What exactly happened."*
3. **Traces** — the path of a single request across services (distributed tracing). *"Where time was spent / where it failed."*

> 💡 Modern best practice: **structured logging** (JSON), **correlation IDs** to tie logs/traces/metrics together, and **OpenTelemetry (OTel)** as the vendor-neutral standard for emitting all three.

**The RED & USE methods (interview gold):**
- **RED** (for services/requests): **R**ate, **E**rrors, **D**uration.
- **USE** (for resources): **U**tilization, **S**aturation, **E**rrors.
- **Four Golden Signals** (Google SRE): Latency, Traffic, Errors, Saturation.

**🎯 Interview questions.** "Monitoring vs observability?" · "Three pillars?" · "RED vs USE method?" · "What are the four golden signals?" · "What's a correlation ID and why does it matter?" · "What is OpenTelemetry?".

---

## 9.2 Metrics — Prometheus

**What it is.** The de-facto open-source metrics system (CNCF). **Pull-based**: Prometheus scrapes HTTP `/metrics` endpoints on targets. Stores time-series; queried with **PromQL**. Pairs with Grafana for dashboards and **Alertmanager** for alerts.

**Architecture:**
```
[app /metrics] [node_exporter] [cAdvisor]   ← exporters expose metrics
        ▲ scrape (pull)
   ┌────┴─────────────────┐
   │  Prometheus server   │── stores TSDB, evaluates alert rules
   └──────────┬───────────┘
        push alerts │            query (PromQL)
            ┌───────▼──────┐   ┌──────────────┐
            │ Alertmanager │   │   Grafana    │ (dashboards)
            └──────┬───────┘   └──────────────┘
         routes → Slack / PagerDuty / email
```

**Concepts:** **exporters** (node_exporter for host metrics, cAdvisor for containers, app instrumentation libraries); **service discovery** (auto-find targets in k8s/EC2); **scrape interval**; **labels** (key dimensions); **metric types** — Counter (only up), Gauge (up/down), Histogram, Summary.

**PromQL examples:**
```promql
rate(http_requests_total[5m])                              # request rate
sum by (status) (rate(http_requests_total[5m]))            # by status code
histogram_quantile(0.95, rate(http_request_duration_seconds_bucket[5m]))  # p95 latency
100 - (avg by(instance)(rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)  # CPU %
(node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes) * 100         # mem avail %
```
**Alert rule:**
```yaml
groups:
  - name: app
    rules:
      - alert: HighErrorRate
        expr: sum(rate(http_requests_total{status=~"5.."}[5m]))
              / sum(rate(http_requests_total[5m])) > 0.05
        for: 5m
        labels: { severity: critical }
        annotations:
          summary: "5xx error rate > 5% for 5m"
```
In **Kubernetes**, deploy via the **kube-prometheus-stack** Helm chart (Prometheus Operator + Grafana + Alertmanager + node exporters + default dashboards).

**🎯 Interview questions.** "How does Prometheus collect metrics?" (pull/scrape) · "Pull vs push monitoring — trade-offs?" · "Counter vs gauge vs histogram?" · "What's an exporter?" · "How do you compute p95 latency?" (histogram_quantile) · "How does Prometheus discover targets in k8s?" (service discovery / Operator) · "How is long-term storage handled?" (Thanos/Cortex/Mimir — mention for scale).

---

## 9.3 Dashboards & Visualization — Grafana

**What it is.** The leading open-source visualization/dashboarding tool. Connects to many data sources (Prometheus, Loki, Elasticsearch, CloudWatch, Postgres) and builds panels, dashboards, and alerts.

**Concepts:** data sources, panels (graphs, gauges, tables, heatmaps), dashboards, **variables/templating** (one dashboard, switch service/env), **dashboard-as-code** (JSON / provisioning / Terraform), Grafana alerting, importing community dashboards by ID.

**Why it matters.** A good dashboard answers "is the system healthy?" at a glance and is the first thing you open during an incident.

**🎯 Interview questions.** "What does Grafana do vs Prometheus?" (visualize/alert vs collect/store) · "How do you make dashboards reusable across services?" (template variables) · "How do you version dashboards?" (as code / provisioning) · "What makes a good dashboard?" (golden signals up top, drill-down below, not 200 panels).

**🛠️ Exercise.** Run `docker compose` with Prometheus + node_exporter + Grafana; import the Node Exporter Full dashboard (ID 1860); build a custom RED dashboard for a sample app.

---

## 9.4 Logs — ELK Stack & Loki

### ELK / Elastic Stack
**What it is.** **E**lasticsearch (search/store/index), **L**ogstash (ingest/parse/transform), **K**ibana (visualize/search). Plus **Beats** (lightweight shippers: Filebeat for logs, Metricbeat). Often "**EFK**" with **Fluentd/Fluent Bit** replacing Logstash (common in k8s).

```
[apps/containers] → Filebeat/Fluent Bit → (Logstash parse) → Elasticsearch → Kibana
```
**Use when:** powerful full-text search & analytics over large log volumes; complex queries; security/audit (SIEM).

**Concepts:** indices, mappings, shards/replicas, ingest pipelines, index lifecycle management (ILM) for retention/cost, structured (JSON) logs.

### Loki (+ Promtail/Grafana Agent)
**What it is.** "Prometheus, but for logs" by Grafana Labs. **Indexes only labels** (not full text) → much cheaper and simpler than Elasticsearch; query with **LogQL** in Grafana. Promtail/Grafana Agent/Alloy ship logs.

**ELK vs Loki (interview):** ELK = full-text indexing, powerful search, heavier/costlier. Loki = label-based, cheap, integrates natively with Grafana/Prometheus labels, less powerful free-text search. Choose Loki for cost-effective k8s logging tied to metrics; ELK for deep search/SIEM.

**LogQL example:** `{app="api", env="prod"} |= "ERROR" | json | status >= 500`

**🎯 Interview questions.** "Explain the ELK stack components." · "ELK vs Loki?" · "Logstash vs Fluentd/Fluent Bit?" · "How do you centralize logs from many containers?" (sidecar/agent → backend) · "Why structured logging?" · "How do you control log storage cost?" (retention/ILM, label-based indexing, sampling).

---

## 9.5 Traces (distributed tracing)

**What it is.** Tracks a single request as it flows across microservices, breaking it into **spans** (each operation) with timing, linked by a **trace ID**. Reveals *where* latency/errors occur in a distributed system.

**Tools:** **OpenTelemetry** (instrumentation standard) → backends like **Jaeger**, **Tempo** (Grafana), **Zipkin**, AWS X-Ray.

**Why it matters.** In microservices, "the checkout is slow" is meaningless without tracing — tracing shows it's the payment service's DB call taking 2s.

**🎯 Interview questions.** "What is distributed tracing / a span / trace ID?" · "When do you need tracing?" (microservices latency/error attribution) · "What is OpenTelemetry's role?" · "How do you correlate a log line to a trace?" (trace/correlation IDs).

---

## 9.6 Alerting

**What it is.** Turning signals into action: rules → notifications → on-call response. Done via Alertmanager (Prometheus), Grafana Alerting, CloudWatch Alarms → routed to Slack/PagerDuty/Opsgenie/email.

**Best practices (and interview points):**
- **Alert on symptoms, not causes** — alert on user-facing SLO breaches (high error rate, high latency), not every CPU blip.
- **Make alerts actionable** — every alert needs a clear "what do I do" (link to a runbook).
- **Avoid alert fatigue** — too many noisy alerts → people ignore them. Tune thresholds, use `for:` durations, severities, deduplication, and routing.
- **SLO/SLI/SLA + error budgets** — define **SLIs** (measured: e.g., % requests < 300ms), set **SLOs** (target: 99.9%), **SLA** (contractual promise + penalty). Alert when burning the **error budget**.
- **On-call & runbooks** — rotations, escalation, blameless postmortems for every page.

**🎯 Interview questions.** "What makes a good alert?" (actionable, symptom-based, low-noise) · "SLI vs SLO vs SLA?" · "What's an error budget?" · "How do you reduce alert fatigue?" · "What goes in a runbook?" · "Symptom-based vs cause-based alerting — why prefer symptoms?".

---

## 9.7 Putting it together — an observability stack

A typical modern open-source stack (the "PLG/Grafana" stack):
- **Metrics:** Prometheus (+ Thanos/Mimir for long-term/scale)
- **Logs:** Loki (or ELK/EFK)
- **Traces:** Tempo (or Jaeger)
- **Visualize/alert:** Grafana + Alertmanager
- **Instrumentation:** OpenTelemetry
- **On AWS:** CloudWatch + X-Ray (native) or managed Grafana/Prometheus (AMP/AMG).

**🛠️ Capstone exercise.** Stand up Prometheus + Grafana + Loki + node_exporter + cAdvisor via Docker Compose (or kube-prometheus-stack on minikube). Instrument a sample app to expose `/metrics`. Build a golden-signals dashboard, ship logs to Loki, and configure an alert (high 5xx) that fires to a Slack webhook. Write a one-page runbook for that alert.

## Module 9 checklist
- [ ] Explain monitoring vs observability and the 3 pillars.
- [ ] Explain RED/USE/golden signals.
- [ ] Set up Prometheus (scraping, exporters) and write PromQL (rate, p95).
- [ ] Build Grafana dashboards with template variables.
- [ ] Compare ELK vs Loki and centralize logs.
- [ ] Explain distributed tracing and OpenTelemetry.
- [ ] Design good alerts; explain SLI/SLO/SLA and error budgets.

Next → [10-security.md](./10-security.md)
