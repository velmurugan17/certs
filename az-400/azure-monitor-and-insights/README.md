# Azure Monitor, Log Analytics, and DevOps instrumentation

**Exam:** AZ-400 — *Implement an instrumentation strategy* → **Azure Monitor** + **Log Analytics** with DevOps tools; **Application Insights**, **VM Insights**, **Container Insights**, **Storage Insights**, **Network Insights**; **GitHub** insights/charts; **alerts** for **GitHub Actions** and **Azure Pipelines**; **KQL**; **distributed tracing**.

## What it is

**Operations** visibility ties **infrastructure** (VMs, AKS, storage, network) to **application** telemetry. DevOps engineers wire **Monitor** to **dashboards** and **alerts**, and use **pipeline/GitHub** signals (failed runs, duration) as **DORA**-style metrics alongside Azure platform metrics.

## Architecture (mental model)

```
Azure resources ──► Metrics / logs ──► Log Analytics workspace
                         │                      │
                         └── Insights solutions ─┴──► Workbooks, alerts, KQL

GitHub / ADO ──► API / webhooks ──► dashboards, Power BI, or GitHub Insights
```

## What to internalize for the exam

- **Workspace** design: single vs multiple; **data retention** cost.
- **Insights**: what each adds (**Container** = AKS metrics/logs; **VM** = Map/performance).
- **Application Insights**: **AppMap**, **transactions**, **KQL** tables (`requests`, `dependencies`, `exceptions`).
- **Alerts**: metric alert vs **log alert**; **action groups** → email, ITSM, **Logic App**.
- **Pipeline alerts**: failed **Azure Pipelines** run; **GitHub Actions** failure notifications to **Teams** or **email**.

## Explore in Azure

1. Create **Log Analytics workspace** → onboard a **VM** with **Azure Monitor agent** → open **VM insights**.
2. Deploy **Application Insights** → send sample traffic → **Logs** → run `requests | summarize count() by resultCode`.
3. **Monitor** → **Alerts** → create **metric alert** on **CPU** for a VM or **Failed requests** for App Insights.
4. **GitHub:** **Insights** tab → **Actions** usage / workflow runs (scope varies by repo type).
5. **Azure DevOps:** **Analytics** / **Dashboards** with **Build history** widget; configure **notification** subscription on failed build.

## Learn more

- [Azure Monitor overview](https://learn.microsoft.com/en-us/azure/azure-monitor/overview)
- [Log Analytics tutorial](https://learn.microsoft.com/en-us/azure/azure-monitor/logs/log-analytics-tutorial)
- [KQL quick reference](https://learn.microsoft.com/en-us/azure/data-explorer/kql-quick-reference)
- [Application Insights overview](https://learn.microsoft.com/en-us/azure/azure-monitor/app/app-insights-overview)
