# Azure API Management (APIM)

**Exam:** AZ-204 — *Connect to and consume Azure services* → Implement Azure API Management.

## What it is

**API Management** is a **gateway** in front of one or more backends (App Service, Functions, Container Apps, external URLs). It provides **routing**, **throttling**, **authentication**, **revision/versioning**, **developer portal**, and **policies** (XML-based pipeline).

## Architecture (mental model)

```
Clients ──► APIM gateway (public/private)
              ├── products / subscriptions (keys, OAuth)
              ├── APIs + operations
              ├── policies (inbound / backend / outbound / on-error)
              └── backends (URLs, credentials)
```

- **Tiers:** Developer (no SLA), Basic/Standard/Premium (VNet, multi-region in higher tiers).
- **Subscriptions** = client access keys (or OAuth) scoped to **products**.

## What to internalize for the exam

- Create **APIM instance**; import **OpenAPI** from Function App or static spec.
- **Operations** mapping to **backend** URLs.
- **Policies:** rate limit, rewrite URI, set headers, **cache**, **validate-jwt**, mock responses.
- **Authentication** to backend: **managed identity**, **subscription key**, OAuth.

## Explore in Azure

1. **Portal:** **API Management** → create (Publisher portal vs new **developer portal** — UI evolves).
2. **APIs** → **Add API** → **HTTP** or **OpenAPI** import → set **Web service URL** to a sample backend.
3. **Test** tab on an operation; inspect **trace** (if enabled) for policy execution.
4. **Policies:** Edit **inbound** — add `rate-limit-by-key` or `set-header`.
5. **Subscriptions:** Create **product** → add API → **subscription key** in test client.

**CLI sketch:**

```bash
az apim create -g rg-az204-apim -n apim-az204-demo \
  --publisher-email you@example.com --publisher-name AZ204
```

## Learn more

- [API Management overview](https://learn.microsoft.com/en-us/azure/api-management/api-management-key-concepts)
- [API Management policies](https://learn.microsoft.com/en-us/azure/api-management/api-management-policies)
