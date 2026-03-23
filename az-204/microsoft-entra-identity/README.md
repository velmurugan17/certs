# Microsoft Entra ID, identity platform, and Microsoft Graph

**Exam:** AZ-204 — *Implement Azure security* → Authenticate users and apps; **Microsoft Graph** interactions; **SAS** is covered under storage ([blob-storage](../blob-storage/)).

## What it is

- **Microsoft Entra ID** (formerly Azure AD) is the **identity** directory for Microsoft cloud.
- **Microsoft identity platform** implements **OAuth 2.0** and **OpenID Connect** for signing in **users** and **daemon/service** apps.
- **Microsoft Graph** is the **API** to directory data (users, groups, mail, files) — call it with **delegated** (user) or **application** permissions.

## Architecture (mental model)

```
Public client (SPA/mobile) ──► Auth code / PKCE ──► Entra ID
Confidential client (web API) ──► client secret / cert ──► tokens
Daemon app ──► client credentials ──► app-only token

Token ──► Your API (validate JWT) or ──► Microsoft Graph
```

- **App registration:** Application (client) ID, tenant, redirect URIs, **secrets/certificates**.
- **Scopes** (delegated) vs **app roles** / **application permissions** (app-only).
- **MSAL** libraries acquire and cache tokens per language.

## What to internalize for the exam

- Register app; configure **redirect URIs**; **expose an API** / **App roles** if building a protected API.
- **MSAL** flows: auth code, **on-behalf-of**, **client credentials**.
- Validate **JWT** in APIs (issuer, audience, signing keys).
- **Graph** SDK: call `/me` (delegated) vs directory reads (app permission + admin consent).

## Explore in Azure

1. **Portal:** **Microsoft Entra ID** → **App registrations** → **New registration** → note **Application (client) ID**, **Directory (tenant) ID**.
2. **Certificates & secrets:** create **client secret** (lab only); prefer **cert** for prod patterns.
3. **API permissions:** add **Microsoft Graph** → **User.Read** (delegated) → **Grant admin consent** (if you own the tenant).
4. **Quickstart:** Run official **MSAL** sample for your stack ([MSAL overview](https://learn.microsoft.com/en-us/entra/identity-platform/msal-overview)).
5. **Easy Auth:** App Service **Authentication** → add identity provider → see tokens in headers (`X-MS-TOKEN-AAD-ID-TOKEN` pattern awareness).

## Learn more

- [Microsoft identity platform](https://learn.microsoft.com/en-us/entra/identity-platform/v2-overview)
- [Microsoft Graph overview](https://learn.microsoft.com/en-us/graph/overview)
- [Authentication flows](https://learn.microsoft.com/en-us/entra/identity-platform/authentication-flows-app-scenarios)
