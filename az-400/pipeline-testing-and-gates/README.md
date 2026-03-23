# Pipeline testing, quality gates, and coverage

**Exam:** AZ-400 — *Design and implement build and release pipelines* → **Testing strategy** (local, unit, integration, load), **test tasks** in pipelines, **agents**, **test results** integration, **code coverage**, **quality/release gates** (incl. security/governance).

## What it is

Pipelines run automated **tests** as **gates** before merge or deploy. **Azure Pipelines** publishes results via tasks (PublishTestResults, code coverage); **GitHub Actions** uses marketplace actions (e.g., **trx** upload). **Release gates** in ADO (classic) or **checks** on environments enforce policy.

## Architecture (mental model)

```
PR / CI pipeline
   ├── Unit tests (fast, parallel)
   ├── Integration tests (services, containers)
   ├── Load tests (separate stage, often scheduled)
   └── Coverage → Sonar / built-in reports
            │
            ▼
Required check ──► branch protection / pipeline policy
```

## What to internalize for the exam

- **Test result formats**: TRX, JUnit XML; **flaky** test handling and **retry** policies.
- **Microsoft-hosted** vs **self-hosted** for integration tests needing **private** endpoints.
- **Code coverage**: line/branch; **minimum threshold** in gate (tool-specific).
- **Quality gates**: failed tests block merge; **SonarQube** / **policy** checks; **manual approval** as gate.
- **Load testing**: **Azure Load Testing** or JMeter in pipeline—know **when** it runs (not every commit).

## Explore

1. **Azure Pipelines:** Add **.NET** or **Node** test task → **Publish test results** → view **Tests** tab on run.
2. Enable **code coverage** (e.g., Cobertura) → publish coverage → view **Code coverage** tab.
3. **GitHub Actions:** Use workflow that uploads **JUnit** with `dorny/test-reporter` or built-in **check** from test summary.
4. **Branch policy:** Require **specific pipeline** to succeed before merge to `main`.
5. Optional: **Azure Load Testing** resource → run test from pipeline (high-level lab).

## Learn more

- [Test results in Azure Pipelines](https://learn.microsoft.com/en-us/azure/devops/pipelines/test/review-continuous-test-results)
- [GitHub Actions workflow commands](https://docs.github.com/en/actions/using-workflows/workflow-commands-for-github-actions)
