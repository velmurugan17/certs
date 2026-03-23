# GitHub Actions

**Exam:** AZ-400 — *Design and implement build and release pipelines* → **Workflows**, **runners** (hosted/self-hosted), triggers, **reusable workflows**, **matrix**, secrets, integration with Azure.

## What it is

**GitHub Actions** automates CI/CD inside **GitHub** using **YAML workflows** (`.github/workflows/*.yml`). Jobs run on **GitHub-hosted runners** or **self-hosted** runners you manage; **composite actions** and **reusable workflows** reduce duplication.

## Architecture (mental model)

```
Event (push, pull_request, workflow_dispatch, schedule, workflow_call)
        │
        ▼
Workflow ──► Jobs (runner: ubuntu/windows/macos or self-hosted)
                 └── Steps: uses: actions/checkout, run:, secrets.*
        │
        └── OIDC to Azure (azure/login) with federated credentials
```

## What to internalize for the exam

- **Triggers**: `on:` keys, **path** filters, **concurrency** groups, **workflow_dispatch** inputs.
- **`GITHUB_TOKEN`** permissions (`permissions:`), least privilege; contrast with **PAT** / **GitHub App**.
- **Secrets**: repo vs environment vs org; **OIDC** to Azure (no long-lived client secret in repo).
- **Self-hosted runners**: cost, isolation, **labels**, patching, **private network** access.
- **Reusable workflows** (`workflow_call`) vs **composite actions**.
- **Matrix** builds: parallelism vs **cost** and **queue** time (tie to pipeline optimization objectives).

## Explore in GitHub

1. **Actions** → **New workflow** → **set up a workflow yourself** → commit a **build** on `push`.
2. Add **job** with `needs:` dependency chain; add **environment** `production` with **protection rules**.
3. Configure **OpenID Connect** with Azure: create **federated credential** on app registration; use `azure/login@v2` with `client-id`, `tenant-id`, `subscription-id`.
4. Add **self-hosted runner** (dev VM) via **Settings** → **Actions** → **Runners** (lab only; lock down in real use).
5. Extract **reusable workflow** in `.github/workflows/reusable.yml` and `uses:` from caller.

## Learn more

- [Workflow syntax](https://docs.github.com/en/actions/using-workflows/workflow-syntax-for-github-actions)
- [OpenID Connect with Azure](https://docs.github.com/en/actions/deployment/security-hardening-your-deployments/configuring-openid-connect-in-azure)
- [Reusable workflows](https://docs.github.com/en/actions/using-workflows/reusing-workflows)
