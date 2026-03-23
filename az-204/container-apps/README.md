# Azure Container Apps

**Exam:** AZ-204 — *Develop Azure compute solutions* → Create solutions by using Azure Container Apps.

## What it is

**Container Apps** runs **containers** on a **serverless** model built on Kubernetes (without you operating the cluster). Features include **scale to zero** (consumption), **revisions**, **ingress**, **Dapr** integration, and **KEDA**-style scaling from queues/events.

## Architecture (mental model)

```
Ingress (HTTP/external) ──► Container Apps Environment
                                 │
                    ┌────────────┴────────────┐
                    ▼                         ▼
              Revision A                 Revision B
              (traffic %)                 (canary)
                    │
              Template: container(s), scale rules
```

- **Environment** = boundary for networking and logging (shared by multiple apps).
- **Revision** = immutable snapshot of a deployment; **traffic splitting** between revisions.
- **Scaling:** HTTP concurrency, CPU, custom metrics, **KEDA** scalers (Service Bus, storage queue, etc.).

## What to internalize for the exam

- Create **environment** + **container app**; configure **ingress** (external vs internal).
- **Secrets** and **environment variables**; registry authentication (MI recommended).
- **Scale rules** (min/max replicas, triggers).
- Contrast with **ACI** (single group, no built-in HTTP scale) and **App Service** containers.

## Explore in Azure

1. **Portal:** **Container Apps** → **Create** → new **Container Apps Environment** → deploy from **ACR** sample or public image.
2. **Ingress:** Enable **external** ingress, target port **80** or app port; hit FQDN.
3. **Revision management:** Change image/env → new revision → **traffic allocation** between revisions.
4. **Monitoring:** **Log stream** and **Log Analytics** workspace linked to environment.
5. **Scale:** **Application** → **Scale** → add rule based on HTTP requests or queue depth (if you wire a queue).

**CLI sketch:**

```bash
az containerapp env create -g rg-az204-ca -n env-az204 -l eastus
az containerapp create -g rg-az204-ca -n app-az204 \
  --image mcr.microsoft.com/k8se/quickstart:latest \
  --environment env-az204 --target-port 8080 --ingress external
```

## Learn more

- [Container Apps overview](https://learn.microsoft.com/en-us/azure/container-apps/overview)
- [Revisions](https://learn.microsoft.com/en-us/azure/container-apps/revisions)
