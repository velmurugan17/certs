# DevOps identity, authentication, and permissions

**Exam:** AZ-400 — *Develop a security and compliance plan* → **Service principals vs managed identity**; **GitHub Apps**, **`GITHUB_TOKEN`**, **PATs**; **Azure DevOps service connections** and **PATs**; **GitHub** roles; **Azure DevOps** security groups and permissions; **stakeholder** / **outside collaborator** access; **projects and teams**.

## What it is

Pipelines and humans authenticate to **Azure**, **GitHub**, and **Azure DevOps** with different **identity types**. Least privilege means picking **managed identity** or **OIDC** over long-lived **secrets** where possible, and scoping **PATs** / **service connections** to one job or resource.

## Architecture (mental model)

```
Human ──► Entra ID ──► Azure DevOps org / GitHub user / Azure portal

Pipeline ──► Managed identity / OIDC federated credential ──► Azure RM
        ──► Service connection (SP + secret or workload identity)
        ──► GITHUB_TOKEN (repo-scoped) vs GitHub App (installation token)
```

## What to internalize for the exam

- **System vs user-assigned managed identity** for Azure resources; **federated credentials** for GitHub Actions → Azure (no secret in repo).
- **Service principal** + **client secret/cert**: rotation, **Key Vault** storage.
- **GitHub**: **org/repo roles**, **team** maintainers, **outside collaborator** vs member.
- **Azure DevOps**: **Project Collection Administrators** vs **Project Administrators**; **Readers** vs **Contributors**; **Stakeholder** license limits.
- **Service connections**: **Workload Identity federation** (recommended) vs secret-based.

## Explore

1. **Azure:** Create **user-assigned managed identity** → grant **Contributor** on RG → run pipeline using **Azure CLI** task with **federated login** (GitHub) or **Managed identity** (self-hosted agent on Azure VM).
2. **GitHub:** Repo **Settings** → **Collaborators** → invite **outside collaborator** with **read** vs **write**.
3. **Azure DevOps:** **Organization settings** → **Users** → add user as **Stakeholder**; verify **Boards** access vs **Repos**.
4. **Service connection:** **Project settings** → **Service connections** → **New** → **Azure Resource Manager** → **Workload Identity federation**.
5. **GitHub App** vs **PAT**: read [GitHub Apps](https://docs.github.com/en/apps) overview—installation tokens, fine-grained PATs.

## Learn more

- [Azure DevOps permissions](https://learn.microsoft.com/en-us/azure/devops/organizations/security/permissions-access)
- [GitHub repository roles](https://docs.github.com/en/organizations/managing-user-access-to-your-organizations-repositories/repository-roles-for-an-organization)
- [Connect to Azure with OIDC](https://learn.microsoft.com/en-us/azure/devops/pipelines/library/connect-to-azure)
