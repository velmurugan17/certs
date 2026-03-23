# Azure Key Vault

**Exam:** AZ-204 — *Implement Azure security* → Secure app configuration; keys, secrets, certificates.

## What it is

**Key Vault** centralizes **secrets**, **cryptographic keys**, and **certificates**. Apps fetch at runtime using **SDK** or **managed identity** (no secrets in source control). Often paired with **App Service / Functions** key references.

## Architecture (mental model)

```
App (MI / SP) ──RBAC / access policies──► Key Vault
                                              ├── secrets (connection strings, API keys)
                                              ├── keys (encrypt/sign via HSM/software)
                                              └── certificates (import or issue)
```

- **RBAC** (preferred) vs legacy **access policies** — know both exist.
- **Soft delete** / **purge protection** — recovery and compliance.

## What to internalize for the exam

- **SDK:** `SecretClient`, `KeyClient`, `CertificateClient` with **DefaultAzureCredential**.
- **App Service** references: `@Microsoft.KeyVault(SecretUri=...)` with MI.
- **Rotation** concepts (event grid notifications, versioned secrets).

## Explore in Azure

1. **Portal:** Create **Key Vault** → **Secrets** → **Generate/Import** → store a test secret.
2. **Access:** **Access control (IAM)** → assign **Key Vault Secrets User** (or similar) to your user or app’s **managed identity**.
3. **From code:** Run Microsoft Learn quickstart using **DefaultAzureCredential** (local: Azure CLI login; in Azure: MI).
4. **Networking:** Optional **private endpoint** for “secure solutions” narratives.

**CLI sketch (RBAC model):**

```bash
az keyvault create -g rg-az204-kv -n kv-az204-demo
az keyvault secret set --vault-name kv-az204-demo -n DemoSecret --value "hello"
```

## Learn more

- [Key Vault overview](https://learn.microsoft.com/en-us/azure/key-vault/general/overview)
- [Use Key Vault from App Service](https://learn.microsoft.com/en-us/azure/app-service/app-service-key-vault-references)
