# Collaboration, wikis, webhooks, and Teams

**Exam:** AZ-400 — *Design and implement processes and communications* → Wikis (**Markdown**, **Mermaid**), release/API documentation, doc automation from Git, **webhooks**, **Azure Boards ↔ GitHub**, **GitHub/Azure DevOps ↔ Microsoft Teams**.

## What it is

DevOps communication spans **human-readable docs** (wikis, README, generated docs) and **machine integrations** (webhooks, chat). **Mermaid** diagrams in Markdown render in GitHub and Azure DevOps wikis for architecture and process diagrams.

## Architecture (mental model)

```
Repo / Wiki (Markdown, Mermaid)
        │
        ├── CI generates docs (e.g., from OpenAPI, git history)
        │
Webhooks ─┼──► external systems (Teams, custom listener, pipeline triggers)
        │
Teams ◄─┴──► Subscriptions to ADO / GitHub events
```

## What to internalize for the exam

- **Azure DevOps Wiki** vs **GitHub Wiki** / repo docs—when to use each.
- **Mermaid** syntax for flowcharts/sequence diagrams in Markdown.
- **Release notes**: generate from PR labels, conventional commits, or ADO **Release** notes patterns.
- **Webhooks**: payload, secrets, **SSL**, retry behavior; triggering automation.
- **Teams**: connectors or apps linking **pipelines**, **repos**, **Boards** notifications.

## Explore

1. **Azure DevOps:** **Overview** → **Wiki** → create page with **Mermaid** fenced block.
2. **GitHub:** `README.md` or **Wiki** with Mermaid; verify preview.
3. **Webhooks:** Repo **Settings** → **Webhooks** → send test delivery to **https://webhook.site** (lab only).
4. **Teams:** Add **Azure DevOps** or **GitHub** connector/app; subscribe to **build complete** or **PR** events.
5. **Automation:** Small **GitHub Action** that builds docs with `git log` or publishes static site (concept for “automate from Git history”).

## Learn more

- [Azure DevOps Wiki](https://learn.microsoft.com/en-us/azure/devops/project/wiki/about-wiki)
- [Mermaid syntax](https://mermaid.js.org/)
- [About webhooks](https://docs.github.com/en/webhooks)
- [Azure DevOps Teams integration](https://learn.microsoft.com/en-us/azure/devops/service-hooks/services/teams)
