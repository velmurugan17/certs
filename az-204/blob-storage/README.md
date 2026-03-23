# Azure Blob Storage

**Exam:** AZ-204 — *Develop for Azure storage* → Develop solutions that use Azure Blob Storage.

## What it is

**Blob storage** stores unstructured **binary/text** data at massive scale: files, images, logs, backups, data lake scenarios (**ADLS Gen2** adds hierarchical namespace + ACLs on the same storage platform).

## Architecture (mental model)

```
Storage account
 └── blob service
       └── containers (like buckets)
             └── blobs (block / append / page)
```

- **Access tiers:** Hot, Cool, Archive (latency and cost tradeoffs).
- **Security:** **Shared Access Signatures (SAS)** — scoped permissions, expiry, IP, protocol; **Entra ID** / **MI** for app access; **RBAC** on data plane.

## What to internalize for the exam

- **SDK operations:** upload, download, list, delete; **metadata** and **HTTP properties**.
- **Lifecycle management** policies (transition tier, delete after N days).
- **SAS:** account vs service vs user delegation SAS; **stored access policy** (revocable).
- **Soft delete**, **versioning** (awareness for “policies” and recovery scenarios).

## Explore in Azure

1. **Portal:** Create **Storage account** (standard, LRS for lab) → **Containers** → create **container** (access level private for secure default).
2. **Upload** blob; edit **metadata** in blob properties.
3. **SAS:** Blob → **Generate SAS** → pick permissions + expiry → test URL in browser or `curl` (HTTPS only in production mindset).
4. **Lifecycle:** **Lifecycle management** → add rule (e.g., move to cool after 30 days).
5. **SDK / tools:** **Storage Explorer** (desktop) or code quickstart; **Azurite** for local dev.

**CLI sketch:**

```bash
az storage account create -g rg-az204-stg -n staz204blob --sku Standard_LRS -l eastus
az storage container create --account-name staz204blob -n blobs --auth-mode login
```

## Learn more

- [Blob storage introduction](https://learn.microsoft.com/en-us/azure/storage/blobs/storage-blobs-introduction)
- [Grant limited access with SAS](https://learn.microsoft.com/en-us/azure/storage/common/storage-sas-overview)
- [Lifecycle management](https://learn.microsoft.com/en-us/azure/storage/blobs/lifecycle-management-overview)
