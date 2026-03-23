# Azure Monitor Application Insights

**Exam:** AZ-204 — *Monitor, troubleshoot, and optimize Azure solutions* → Application Insights (metrics, logs, traces, availability tests, alerts, instrumentation).

## What it is

**Application Insights** is an **APM** feature of **Azure Monitor** for live apps. It collects **telemetry** (requests, dependencies, exceptions, custom events), supports **distributed tracing**, **KQL** queries in **Logs**, and **availability** / **alerting**.

## Architecture (mental model)

```
App (SDK / OpenTelemetry / agent)
        │ telemetry
        ▼
Application Insights resource ──► Log Analytics workspace (modern)
        │                              │
        ├── Metrics / dashboards        └── KQL queries, workbooks
        ├── Smart detection / alerts
        └── Availability tests (synthetic)
```

- **Connection string** or **instrumentation key** wires the app to the resource (prefer **connection string**).
- **Sampling** reduces volume; know it exists for exam “why am I missing some traces?”

## What to internalize for the exam

- **Auto-instrumentation** vs **SDK** custom telemetry (`TrackEvent`, `TrackDependency`).
- **Log Analytics** / **Transaction search** — finding failed requests and dependencies.
- **KQL** basics: `requests`, `dependencies`, `exceptions`, `traces` tables.
- **Availability tests** (URL ping / Standard — follow current UI).
- **Alerts** on metrics or log query results.

## Explore in Azure

1. **Portal:** Create **Application Insights** (workspace-based) or enable from **App Service** / **Function App** creation flow.
2. Copy **connection string** into sample app ([enable monitoring](https://learn.microsoft.com/en-us/azure/azure-monitor/app/opentelemetry-enable)).
3. Generate traffic → open **Live Metrics** → watch requests.
4. **Logs** → run: `requests | take 10` and `exceptions | take 10`.
5. **Availability:** **Availability** → **Add test** → public URL → wait for results; create **alert** on failure.

## Learn more

- [Application Insights overview](https://learn.microsoft.com/en-us/azure/azure-monitor/app/app-insights-overview)
- [Log queries in Azure Monitor](https://learn.microsoft.com/en-us/azure/azure-monitor/logs/log-query-overview)
