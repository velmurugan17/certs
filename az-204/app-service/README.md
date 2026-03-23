# Azure App Service (Web Apps)

**Exam:** AZ-204 — *Develop Azure compute solutions* → Implement Azure App Service Web Apps.

## What it is

**App Service** is a managed platform for hosting web apps, REST APIs, and mobile backends. You deploy code or containers; Azure manages the runtime, patching, and scaling primitives (with configuration from you).

## Architecture (mental model)

```
Internet / VNet
      │
      ▼
┌─────────────────────────────────────┐
│  App Service Plan (compute SKU)      │  ← one plan can host multiple apps
│  ┌─────────┐ ┌─────────┐ ┌─────────┐ │
│  │ Web App │ │ API App │ │ slot:   │ │
│  │ (prod)  │ │         │ │ staging │ │
│  └─────────┘ └─────────┘ └─────────┘ │
└─────────────────────────────────────┘
      │ service connections / MI / VNet integration
      ▼
Storage, SQL, Key Vault, Service Bus, etc.
```

- **Web App** = logical app bound to a **plan** (shared or dedicated workers).
- **Deployment slots** = parallel instances (e.g., staging) for swap-to-prod.
- **Diagnostics** = logs and metrics to Log Analytics / storage.
- **TLS / API settings** = HTTPS bindings, CORS, Easy Auth integration with identity.

## What to internalize for the exam

- Create and configure a Web App; **deployment** (ZIP, GitHub Actions, containers on App Service).
- **Deployment slots**, **swap**, slot settings (sticky).
- **Autoscale** rules on the plan (where applicable to SKU).
- **Application logging**, **failed request tracing**, **Log stream**.
- **Managed identity** + connection strings / Key Vault references.
- **Always On**, **ARR affinity**, **health check path** (operational behavior).

## Explore in Azure

1. **Portal:** Create resource → **Web App** → pick runtime stack or **Docker** → choose **region** and **App Service plan** (start with cheapest dev SKU).
2. **Deployment:** Use **Deployment Center** to connect a repo, or deploy from VS / `az webapp up` after local build.
3. **Slots:** **Deployment slots** → add **staging** → deploy different version → **Swap**.
4. **TLS:** **TLS/SSL settings** → enforce HTTPS; upload or bind certificate if you use custom domain.
5. **Scale out:** **Scale out (App Service plan)** → manual count or **autoscale** rule (CPU, memory, schedule).
6. **Diagnostics:** **App Service logs** → enable **Application Logging (Filesystem)** or **Blob**; open **Log stream**.
7. **Identity:** **Identity** → turn on **System assigned** managed identity; grant RBAC on Key Vault or Storage.

**CLI sketch (adjust names):**

```bash
az group create -n rg-az204-appsvc -l eastus
az appservice plan create -g rg-az204-appsvc -n plan-az204 --sku B1
az webapp create -g rg-az204-appsvc -p plan-az204 -n webapp-az204-demo --runtime "NODE:20-lts"
```

## Learn more

- [App Service overview](https://learn.microsoft.com/en-us/azure/app-service/overview)
- [Deployment slots](https://learn.microsoft.com/en-us/azure/app-service/deploy-staging-slots)
