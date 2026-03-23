# Azure Container Instances (ACI)

**Exam:** AZ-204 — *Develop Azure compute solutions* → Run containers by using Azure Container Instances.

## What it is

**ACI** runs **containers** on Azure without managing VMs or Kubernetes. Fast startup, per-second billing, good for **burst**, **jobs**, or **simple** workloads. Not a full orchestrator (no built-in service discovery/replicas like Kubernetes).

## Architecture (mental model)

```
Your image (ACR / Docker Hub / public)
              │
              ▼
┌─────────────────────────────┐
│  Container group             │  ← shared network/IP, optional volumes
│  [container a] [container b] │
└─────────────────────────────┘
```

- **Container group** = top-level deployable unit (like a pod-lite).
- **Restart policy:** Always, OnFailure, Never.
- **Networking:** Public IP, **private** with VNet integration (SKU/region dependent — check current docs).

## What to internalize for the exam

- Deploy from **ACR** (registry credentials or managed identity).
- **Environment variables**, **CPU/memory** limits, **ports**.
- Difference vs **Container Apps** (scale to zero, revisions, ingress abstraction) and when exam expects ACI.

## Explore in Azure

1. **Portal:** **Create** → **Container Instances** → image from **ACR** or quickstart `mcr.microsoft.com/...`.
2. Set **DNS name** for public HTTP if testing a web image.
3. **Logs:** **Containers** → **Logs** / **Connect** (if supported for image).
4. **ACR integration:** Same RG registry → portal can wire admin creds; production path = MI + `acr pull`.

**CLI sketch:**

```bash
az container create -g rg-az204-aci -n aci-demo \
  --image mcr.microsoft.com/azuredocs/aci-helloworld:latest \
  --dns-name-label aci-az204-$RANDOM --ports 80
```

## Learn more

- [ACI overview](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-overview)
- [Deploy to ACI](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-quickstart)
