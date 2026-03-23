# Package management (Azure Artifacts and GitHub Packages)

**Exam:** AZ-400 — *Design and implement build and release pipelines* → **GitHub Packages**, **Azure Artifacts**, feeds/views, **upstream** sources, **SemVer** / **CalVer**, **pipeline artifact** versioning.

## What it is

**Azure Artifacts** hosts **feeds** for **npm**, **NuGet**, **Maven**, **Python**, **Universal** packages with **upstream** proxies to public registries. **GitHub Packages** attaches packages to a **repository** or org (containers, npm, NuGet, etc.). Both support **immutable** published versions and **dependency** governance.

## Architecture (mental model)

```
Build pipeline ──publish──► Feed (ADO) or ghcr.io / npm.pkg.github.com
                                │
                    upstreams ──┴──► npmjs.org, NuGet.org, …
```

- **Views** (@prerelease, @release) in Artifacts promote **quality stages**.
- **Versioning**: **SemVer** `MAJOR.MINOR.PATCH` vs **CalVer** for time-based releases; **lockfiles** in repo.

## What to internalize for the exam

- When to use **organization feed** vs **project feed** (ADO); **public** vs **private** GitHub Packages.
- **Upstream sources**: caching, **vulnerability** surface, offline/air-gapped patterns (conceptual).
- **Pipeline artifacts** (`publish`/`download` in ADO; `actions/upload-artifact` in GitHub) vs **package** feeds.
- **Authentication**: **PAT** + `.npmrc`/`nuget.config`, **Workload identity** / **ADO service connections**.

## Explore

1. **Azure DevOps:** **Artifacts** → **Create Feed** → enable **upstream** to **npmjs** → `npm publish` / `npm install` from pipeline with **Authenticate** task.
2. **GitHub:** Publish **container** to `ghcr.io` with `GITHUB_TOKEN` and `permissions: packages: write`.
3. Define **SemVer** tagging strategy: pipeline bumps version from **git tag** or **conventional commits** (tooling optional).
4. **Views:** In ADO feed, promote package through **@prerelease** → **@release** (per current UI).

## Learn more

- [Azure Artifacts overview](https://learn.microsoft.com/en-us/azure/devops/artifacts/start-using-azure-artifacts)
- [GitHub Packages](https://docs.github.com/en/packages)
- [Semantic Versioning](https://semver.org/)
