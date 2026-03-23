# Deployment patterns and release engineering

**Exam:** AZ-400 — *Design and implement build and release pipelines* → **Blue-green**, **canary**, **ring**, **progressive exposure**, **feature flags**, **A/B**; **ordering** dependencies; **VIP swap**, **LB**, **rolling**, **deployment slots**; **hotfix** path; **resiliency**; **containers/binaries/scripts**; **database** tasks; **App Configuration** feature flags.

## What it is

This domain is **strategy**, not a single product: how you move artifacts to production with **low downtime**, **controlled risk**, and **fast rollback**. Azure-specific levers include **App Service deployment slots** and **VIP swap**, **Traffic Manager** / **Front Door** for **weighted** routing, and **Azure App Configuration** for **runtime** toggles.

## Architecture (mental model)

```
Artifact (container/binary)
        │
        ├── Blue-green: two identical envs, switch router
        ├── Canary: small % traffic to new version
        ├── Rings: progressive rings (inner → outer)
        └── Feature flags: single deploy, config toggles behavior
```

- **DB changes**: **backward-compatible** migrations, **expand/contract**, **dacpac**/Flyway/Liquibase in pipeline—know **ordering** (schema before app or paired).
- **Hotfix**: branch from **release tag**, fast pipeline, **cherry-pick** back to main.

## What to internalize for the exam

- Compare **blue-green** vs **canary** vs **rolling**; **slot swap** as blue-green variant for App Service.
- **Progressive exposure** with **App Gateway** / **Front Door** / **APIM** (conceptual).
- **Feature flags**: **App Configuration** + SDK vs **LaunchDarkly-style** (exam names **App Configuration Feature Manager**).
- **Resiliency**: **health checks**, **automatic rollback** on probe failure (where product supports).

## Explore in Azure

1. **App Service:** Deploy app → create **staging slot** → deploy new build to slot → **Swap** with production.
2. **App Configuration:** Create store → **Feature manager** → add flag → small **console or Web App** reads flag via SDK.
3. **Container Apps:** **Revisions** + **traffic splitting** as **canary**-style exercise.
4. Sketch **ring** deployment on paper: who gets **ring 0** vs **ring 3** and what **telemetry** gates promotion.
5. Add **smoke tests** step post-deploy in **GitHub Actions** or **Azure Pipelines**.

## Learn more

- [Deployment best practices](https://learn.microsoft.com/en-us/azure/well-architected/devops/deployment)
- [App Service staging slots](https://learn.microsoft.com/en-us/azure/app-service/deploy-staging-slots)
- [App Configuration feature management](https://learn.microsoft.com/en-us/azure/azure-app-configuration/concept-feature-management)
