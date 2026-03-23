# GitHub workflow, Issues, and Projects

**Exam:** AZ-400 — *Design and implement processes and communications* → Flow of work (**GitHub Flow**), feedback (**Issues**, notifications), **Projects** (tracking), traceability.

## What it is

**GitHub** supports lightweight process: **Issues** for bugs/features/discussion, **Projects** (classic or newer Projects tables/boards) for prioritization, **GitHub Flow** (branch → PR → review → merge to default), and **notifications** (subscriptions, mentions, workflows).

## Architecture (mental model)

```
Issue / Discussion ──► Branch + PR ──► Merge ──► (optional) link to Azure Boards
        │                      │
        └──── Projects (views, fields, automation)
```

- **Traceability**: issue numbers in commits/PRs, **linked** PRs, project fields for status.
- **Feedback cycles**: CODEOWNERS, PR templates, issue templates, automated labeling (Actions).

## What to internalize for the exam

- **GitHub Flow** vs **trunk-based** (complement [git-branching-and-repositories](../git-branching-and-repositories/)).
- **Issues**: labels, milestones, assignees, linking PRs **Closes #n**.
- **Projects**: use for cross-repo or sprint views; understand **built-in** vs **custom** fields at a conceptual level.
- Notifications: **watch**, **@mentions**, team routing.

## Explore in GitHub

1. Create a **repository** → enable **Issues** → create issue with template.
2. Create a **branch** → PR referencing `Fixes #1` → merge and verify auto-close.
3. **Projects** → **New project** → add items from repo; experiment with **views** (table/board).
4. **Settings** → **Webhooks** (pair with [collaboration-and-integrations](../collaboration-and-integrations/)).
5. Optional: install **Azure Boards** GitHub app to sync work items.

## Learn more

- [GitHub Flow](https://docs.github.com/en/get-started/using-github/github-flow)
- [About issues](https://docs.github.com/en/issues/tracking-your-work-with-issues/about-issues)
- [About Projects](https://docs.github.com/en/issues/planning-and-tracking-with-projects)
