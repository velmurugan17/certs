# Azure Pipelines

**Exam:** AZ-400 — *Design and implement build and release pipelines* → **YAML** pipelines, agents, triggers, templates, **environments** (approvals/checks), variables/groups, **GitHub integration**, **classic → YAML** migration, optimization.

## What it is

**Azure Pipelines** is the CI/CD service in **Azure DevOps**. It runs **jobs** on **Microsoft-hosted** or **self-hosted agents**, supports **multi-stage** YAML, **deployment jobs**, **environments**, and can build from **Azure Repos** or **GitHub**.

## Architecture (mental model)

```
Trigger (CI: branch/PR; CD: branch/resource/manual)
        │
        ▼
Pipeline (YAML) ──► Stages → Jobs → Steps (tasks)
        │
        ├── Agent pool (hosted vs self-hosted, scale, networking)
        ├── Service connections → Azure, Docker, GitHub, …
        └── Environments → approvals, checks, deployment history
```

## What to internalize for the exam

- **YAML** structure: `trigger`, `pr`, `stages`, `jobs`, `steps`, `pool`, **template** `extends` / `steps` reuse.
- **Triggers**: branch filters, path filters, **batch**, **schedules**, **pipeline resources** (pipeline completion).
- **Variables** vs **variable groups** (link to **Key Vault** secrets); **runtime** vs **compile time**.
- **Environments**: **approvals**, **branch control**, **Azure Function** / **REST** checks.
- **Agent pools**: cost, **licensing**, **VNet** injection (self-hosted), maintenance.
- **Retention** policies for runs and artifacts; **flaky test** detection awareness.
- **Migrate classic** to YAML: mapping stages/tasks to YAML equivalents.

## Explore in Azure DevOps

1. **Pipelines** → **New pipeline** → select **GitHub** or **Azure Repos** → **Starter pipeline**.
2. Add a **second stage** (e.g., `Deploy`) with `dependsOn` and **condition**.
3. **Pipelines** → **Library** → **Variable group** → optional **Azure Key Vault** linkage.
4. **Environments** → **New** → add **Approvals** → reference `environment:` in deployment job.
5. **Agent pools** → inspect **Microsoft-hosted** vs create **self-hosted** pool (VM or scale set).
6. Open **classic** release (if available) and compare to **YAML** multi-stage deploy.

## Learn more

- [Azure Pipelines YAML schema](https://learn.microsoft.com/en-us/azure/devops/pipelines/yaml-schema/)
- [Environments](https://learn.microsoft.com/en-us/azure/devops/pipelines/process/environments)
- [Migrate classic to YAML](https://learn.microsoft.com/en-us/azure/devops/pipelines/migrate/from-classic-pipelines)
