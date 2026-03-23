# Azure Boards

**Exam:** AZ-400 — *Design and implement processes and communications* → Tracking work, metrics, **integration with GitHub** repositories.

## What it is

**Azure Boards** provides **work items** (Epic, Feature, User Story, Task, Bug, etc.), **backlogs**, **sprints**, **boards**, **queries**, and **dashboards**. It is the Azure DevOps work-tracking system and can link to **GitHub** commits, PRs, and branches for **traceability**.

## Architecture (mental model)

```
Work items (ADO) ◄──link──► GitHub commits / PRs / branches
        │
        ├── Queries (WIQL) → charts, dashboards
        └── Process (Agile, Scrum, CMMI, Basic)
```

- **Process** defines work item types and workflows; inherited processes allow customization.
- **Service connections** to GitHub enable **AB#123** commit linking and **Azure Boards** app integration.

## What to internalize for the exam

- Map **flow of work**: backlogs, boards, sprint cadence.
- **Queries** for planning, dev, test, security, delivery, ops metrics (cycle time, lead time, MTTR narratives).
- **Dashboards**: widgets from queries, build/release, test.
- **GitHub integration**: connect repo to project; traceability from code to work item.

## Explore in Azure

1. Create or use an **Azure DevOps organization** → **Project** (Agile/Scrum).
2. Create **User Story** + **Task**; drag on **Board**; run **Sprint** backlog.
3. **Boards** → **Queries** → **New query** → save → add to **Dashboard**.
4. **Project settings** → **GitHub connections** → connect org/repo; in Git commit message use `Fixes AB#<id>` (syntax per [docs](https://learn.microsoft.com/en-us/azure/devops/boards/github/link-to-from-github)).
5. Open **Dashboards** → add **Chart for work items** widget.

## Learn more

- [Azure Boards documentation](https://learn.microsoft.com/en-us/azure/devops/boards/)
- [Azure Boards + GitHub](https://learn.microsoft.com/en-us/azure/devops/boards/github/)
