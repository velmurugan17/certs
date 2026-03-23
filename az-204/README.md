# AZ-204: Developing Solutions for Microsoft Azure

Study pack for **Microsoft Certified: Azure Developer Associate** (Exam **AZ-204**). Use the service folders for architecture context and hands-on exploration paths.

> **Retirement:** Microsoft has announced this exam retires **July 31, 2026** (see [certification page](https://learn.microsoft.com/en-us/credentials/certifications/azure-developer/)). Plan exam and renewal accordingly.

## What the exam tests

You are evaluated across the **full dev lifecycle**: requirements, design, coding, deployment, security, maintenance, performance, and monitoring. Expect **GA features**; preview features may appear if commonly adopted.

**Stated candidate profile:**

- Proficiency with **Azure SDKs**, storage options, connections, **APIs**, auth, **compute/containers**, and **debugging**
- **~2+ years** programming experience
- Comfort with **Azure CLI**, **PowerShell**, and portal workflows

## Skills measured (weight ranges)

| Domain | Weight | Focus |
|--------|--------|--------|
| **Develop Azure compute solutions** | 25–30% | Containers (images, ACR, ACI, Container Apps), **App Service** Web Apps, **Azure Functions** |
| **Develop for Azure storage** | 15–20% | **Cosmos DB** (SDK, consistency, change feed), **Blob Storage** (metadata, SDK, lifecycle) |
| **Implement Azure security** | 15–20% | **Microsoft identity platform** / **Entra ID**, **Microsoft Graph**, **SAS**, **Key Vault** / **App Configuration**, **managed identities** |
| **Monitor, troubleshoot, and optimize** | 5–10% | **Application Insights** (metrics, logs, traces, availability tests, alerts, instrumentation) |
| **Connect to and consume Azure services** | 20–25% | **API Management**, **Event Grid**, **Event Hubs**, **Service Bus**, **Queue Storage** |

Official outline: [Study guide AZ-204](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-204).

## Services in this repo (map to skills)

| Folder | Role on the exam |
|--------|-------------------|
| [app-service](./app-service/) | Web Apps, deployment slots, TLS, diagnostics, autoscale, container deploy to App Service |
| [azure-functions](./azure-functions/) | Triggers, bindings, Durable Functions patterns (where relevant to objectives) |
| [container-registry](./container-registry/) | Build/push images, ACR tasks basics |
| [container-instances](./container-instances/) | Run containers without orchestrating a cluster |
| [container-apps](./container-apps/) | Serverless-style container hosting, revisions, scaling |
| [cosmos-db](./cosmos-db/) | Containers/items, consistency, change feed, SDK usage |
| [blob-storage](./blob-storage/) | Blobs, metadata, lifecycle management, SDK; **SAS** often tested here |
| [queue-storage](./queue-storage/) | Async messaging via storage queues |
| [key-vault](./key-vault/) | Secrets, keys, certificates; app integration |
| [app-configuration](./app-configuration/) | Feature flags and centralized config (alternative to Key Vault for non-secret config) |
| [managed-identities](./managed-identities/) | System/user-assigned MI, connecting Azure resources without secrets in code |
| [microsoft-entra-identity](./microsoft-entra-identity/) | App registration, OAuth/OIDC, MSAL, **Microsoft Graph** calls |
| [application-insights](./application-insights/) | Telemetry, KQL, alerts, availability tests |
| [api-management](./api-management/) | Gateways, products, policies, auth to backends |
| [event-grid](./event-grid/) | Event-driven routing (topics, subscriptions, schemas) |
| [event-hubs](./event-hubs/) | High-throughput event streaming, consumers |
| [service-bus](./service-bus/) | Queues, topics/subscriptions, dead-letter, sessions (as objectives require) |

## How to use this material

1. Read **skills measured** on Learn (link above) and mark weak areas.
2. For each weak service, open its folder `README.md`: architecture first, then **Explore in Azure** steps.
3. Complete at least one **end-to-end path** per domain (e.g., Function → Storage → Key Vault + MI → App Insights).
4. Take the [free practice assessment](https://learn.microsoft.com/en-us/credentials/certifications/exams/az-204/practice/assessment?assessment-type=practice&assessmentId=35) and revisit folders that miss.

## Core Microsoft Learn entry points

- [AZ-204 exam page](https://learn.microsoft.com/en-us/credentials/certifications/exams/az-204)
- [Azure Developer learning path (filter for AZ-204)](https://learn.microsoft.com/en-us/training/browse/?roles=developer&products=azure)
- [Azure documentation hub](https://learn.microsoft.com/en-us/azure/)

## Conventions in service docs

- **Architecture**: how the service fits in a typical solution.
- **Explore in Azure**: portal-first steps you can repeat in a personal subscription or **Azure free account**; CLI examples are illustrative—adjust names and regions.

---

*Content aligns with **Skills measured as of January 14, 2026** per Microsoft Learn; verify the study guide periodically for updates.*
