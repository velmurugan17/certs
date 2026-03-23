# Managed Identities for Azure resources

**Exam:** AZ-204 — *Implement Azure security* → Implement Managed Identities for Azure resources.

## What it is

A **managed identity** is an **Entra ID** identity Azure manages for a service (VM, App Service, Function, Container Apps, etc.). Your code requests **tokens** for Azure resources **without** storing credentials in code or config.

## Architecture (mental model)

```
Azure resource (e.g., Web App)
        │ system-assigned or user-assigned MI
        ▼
    Entra ID token endpoint
        │ OAuth token for resource (e.g., https://vault.azure.net)
        ▼
Key Vault / Storage / SQL / …  (RBAC grants on data plane)
```

- **System-assigned:** lifecycle tied to the resource; one per resource.
- **User-assigned:** standalone resource; attach to multiple compute resources; good for shared access patterns.

## What to internalize for the exam

- Enable MI on **App Service**, **Functions**, **Container Apps**, etc.
- Grant **RBAC** on target (e.g., **Key Vault Secrets User**, **Storage Blob Data Contributor**).
- **`DefaultAzureCredential`** (SDK) — local dev via CLI/VS login; in Azure via MI.
- Difference from **service principal** (you manage client secret/cert).

## Explore in Azure

1. **App Service:** **Identity** → **System assigned** → **On** → **Save**.
2. **Key Vault:** **Access control** → **Add role assignment** → **Key Vault Secrets User** → assign to the Web App’s MI.
3. **Verify:** Small Web App that reads secret via SDK (no connection string to Key Vault secret value in app settings — use vault URI only).
4. **User-assigned:** Create **User assigned managed identity** → assign to two apps → same RBAC assignments.

## Learn more

- [Managed identities overview](https://learn.microsoft.com/en-us/entra/identity/managed-identities-azure-resources/overview)
- [Use MI with App Service](https://learn.microsoft.com/en-us/azure/app-service/overview-managed-identity)
