# Azure App Configuration

**Exam:** AZ-204 — *Implement Azure security* → Secure app configuration data using **App Configuration** or **Key Vault**.

## What it is

**App Configuration** is a service for **centralized application settings** and **feature flags**. It complements **Key Vault**: use Key Vault for **secrets**, App Configuration for **non-secret** toggles, hierarchical keys, and **labels** (environments).

## Architecture (mental model)

```
Apps / Functions ──► App Configuration store
                         ├── key-values (JSON, strings)
                         ├── feature flags
                         └── snapshots / labels (dev, prod)
```

- **Key Vault references** can be stored as values (resolved at runtime with proper identity).
- **Sentinel key** pattern for cache refresh.

## What to internalize for the exam

- When exam says “secure **configuration**,” choose **Key Vault** for secrets and **App Configuration** for structured config and **feature management**.
- **SDK:** configuration provider refreshes; **feature flag** evaluation in code.
- **Managed identity** access to the store.

## Explore in Azure

1. **Portal:** Create **App Configuration** resource → **Configuration explorer** → **Create** key `App:Settings:Message` with value.
2. **Feature manager:** Add **feature flag**; test with sample ASP.NET / console app from Learn.
3. **Access keys** vs **Entra ID** / **MI** — prefer MI in app integration.
4. Link a lab app: follow [Quickstart: ASP.NET Core](https://learn.microsoft.com/en-us/azure/azure-app-configuration/quickstart-aspnet-core-app) or Node equivalent.

## Learn more

- [App Configuration overview](https://learn.microsoft.com/en-us/azure/azure-app-configuration/overview)
- [Feature management](https://learn.microsoft.com/en-us/azure/azure-app-configuration/concept-feature-management)
