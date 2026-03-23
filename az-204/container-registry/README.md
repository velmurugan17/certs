# Azure Container Registry (ACR)

**Exam:** AZ-204 — *Develop Azure compute solutions* → Implement containerized solutions (images, publish to ACR).

## What it is

**ACR** is a private **Docker/OCI registry** in Azure. You **push** and **pull** images; integrate with **ACI**, **Container Apps**, **AKS**, **App Service**, and **Functions** (containers).

## Architecture (mental model)

```
docker build/push ──► ACR (repositories, tags)
                           │
         ┌─────────────────┼─────────────────┐
         ▼                 ▼                 ▼
       ACI          Container Apps      App Service
```

- **Tiers:** Basic/Standard/Premium (geo-replication, webhooks, retention — know Premium features at a high level).
- **Authentication:** `az acr login`, admin user (discouraged for prod), **service principal** / **managed identity** for pull from Azure services.

## What to internalize for the exam

- **Build and tag** images locally or with **ACR Tasks** (`az acr build`).
- **Push** to ACR; **grant pull** rights to compute (RBAC: e.g., AcrPull).
- **Private networking** (Premium + private endpoint) — conceptual for “secure solutions.”

## Explore in Azure

1. **Portal:** Create **Container Registry** → enable **Admin user** only for lab (then prefer MI/SP).
2. **Local Docker:** `az acr login -n <registryName>` then `docker tag` / `docker push <loginServer>/demo:v1`.
3. **Cloud build:** **ACR Tasks** → **Quick task** or CLI `az acr build -r <registry> -t demo:v1 .`
4. **Repositories:** Portal **Services** → **Repositories** → see tags, scan (if Defender enabled).
5. **Access:** Create **ACI** or **Container Apps** that reference `acr.io/...` image; assign **managed identity** + **AcrPull** on registry.

**CLI sketch:**

```bash
az acr create -g rg-az204-acr -n craz204demo --sku Basic
az acr build -r craz204demo -t hello:v1 .
```

## Learn more

- [Container Registry introduction](https://learn.microsoft.com/en-us/azure/container-registry/container-registry-intro)
- [Authenticate with ACR](https://learn.microsoft.com/en-us/azure/container-registry/container-registry-authentication)
