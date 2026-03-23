# Secrets, Key Vault, and safe automation

**Exam:** AZ-400 — *Develop a security and compliance plan* → **Azure Key Vault** for secrets/keys/certs; secrets in **GitHub Actions** and **Azure Pipelines**; **secure files**; **prevent secret leakage** in logs.

## What it is

Secrets must never live in **source code** or **build output**. **Key Vault** centralizes secrets; pipelines **fetch at runtime** using **managed identity**, **service connection**, or **variable group** linkage. **Secure files** in ADO store signing certs and similar binaries with **restricted** access.

## Architecture (mental model)

```
Key Vault
   ▲
   │ RBAC / access policies
   │
Pipeline ──► AzureKeyVault@2 / variable group (KV secrets)
        ──► GitHub encrypted secrets / OIDC to Azure then KV SDK

Logs ──► scrubbed (secret scanning in pipeline settings)
```

## What to internalize for the exam

- **Variable groups** linked to **Key Vault** (ADO); **Get secrets** step mapping names.
- **GitHub**: **Environment secrets**, **organization secrets**, **repository secrets** precedence.
- **Masking**: `***` in logs; avoid `echo ${{ secrets.FOO }}`; use **Step output** carefully.
- **Secure files**: download in **Azure Pipelines** with **permissions** on library.
- **Rotation**: update secret in KV → next pipeline run picks up new version (if by name) or update variable reference.

## Explore in Azure

1. Create **Key Vault** → add secret `SqlPassword`.
2. **Azure DevOps:** **Library** → **Variable group** → **Link secrets** from KV via **service connection** → use in YAML `group: my-group`.
3. **GitHub Actions:** Store `AZURE_CREDENTIALS` only if unavoidable; prefer **OIDC** + **azure/login** then **Azure/get-keyvault-secrets** action or SDK.
4. **ADO:** **Pipelines** → **Settings** → enable **Protect secrets** / limit **shell access** options per org policy.
5. Intentionally fail a step that would print a secret—confirm **masking** in log.

## Learn more

- [Azure Key Vault](https://learn.microsoft.com/en-us/azure/key-vault/general/overview)
- [Use Azure Key Vault secrets in Azure Pipelines](https://learn.microsoft.com/en-us/azure/devops/pipelines/library/variable-groups)
- [Encrypted secrets](https://docs.github.com/en/actions/security-guides/encrypted-secrets)
