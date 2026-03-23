# AZ-400: Designing and Implementing Microsoft DevOps Solutions

Study pack for **Microsoft Certified: DevOps Engineer Expert** (Exam **AZ-400**). Topic folders map to **processes, source control, pipelines (largest weight), security, and instrumentation**—with hands-on exploration paths for **GitHub** and **Azure DevOps**.

## What the exam tests

You are evaluated as a **DevOps engineer** who blends **people, process, and product** to deliver **continuous** integration, testing, delivery, deployment, **security**, monitoring, and feedback.

**Stated candidate profile:**

- Experience **administering and developing in Azure** (strong in at least one)
- Hands-on implementing both **GitHub** and **Azure DevOps** solutions
- Cross-functional work with developers, SREs, Azure admins, security engineers

Expect **GA** features; preview may appear if widely used.

Official outline: [Study guide AZ-400](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-400).

## Skills measured (weight ranges)

| Domain | Weight | Focus |
|--------|--------|--------|
| **Design and implement processes and communications** | 10–15% | Work flow (e.g., GitHub Flow), feedback (issues, notifications), **Azure Boards** + **GitHub** linkage, traceability, **dashboards/metrics** across SDLC, **wikis** / **Mermaid**, webhooks, **Teams** |
| **Design and implement a source control strategy** | 10–15% | Branching (trunk, feature, release), **PR** policies / protections, **LFS** / large files, **Scalar** / repo scale, permissions, tags, **Git** recovery and history cleanup |
| **Design and implement build and release pipelines** | **50–55%** | **GitHub Actions** + **Azure Pipelines**, runners/agents, YAML, triggers, templates, **Azure Artifacts** + **GitHub Packages**, testing/gates/coverage, **deployment** patterns (blue-green, canary, slots, feature flags, DB), **IaC** (ARM, **Bicep**, state config, **Deployment Environments**), pipeline maintenance |
| **Develop a security and compliance plan** | 10–15% | **SP vs managed identity**, GitHub (**Apps**, `GITHUB_TOKEN`, PATs), **service connections** / ADO PATs, roles & groups, **Key Vault**, secrets in Actions/Pipelines, **secure files**, **Defender for Cloud DevOps**, **GitHub Advanced Security**, **Dependabot**, container/CodeQL scanning |
| **Implement an instrumentation strategy** | 5–10% | **Azure Monitor** / **Log Analytics**, **Insights** (VM, container, storage, network), **Application Insights** + **KQL**, GitHub insights/charts, **alerts** on pipeline/GitHub events |

*Skills measured as of **July 26, 2024** per Microsoft Learn—confirm the study guide before your exam date.*

## Topics in this repo (map to skills)

| Folder | Role on the exam |
|--------|------------------|
| [azure-boards](./azure-boards/) | Work items, queries, dashboards; **Azure Boards ↔ GitHub** repos |
| [github-workflow-and-issues](./github-workflow-and-issues/) | GitHub Flow, **Issues**, **Projects**, notifications, traceability |
| [collaboration-and-integrations](./collaboration-and-integrations/) | Wikis, **Mermaid**, release notes, webhooks, **Teams** integration |
| [git-branching-and-repositories](./git-branching-and-repositories/) | Branch strategies, protections/policies, LFS, Scalar, tags, Git recovery |
| [azure-pipelines](./azure-pipelines/) | YAML pipelines, agents, environments/approvals, variables, templates, classic→YAML |
| [github-actions](./github-actions/) | Workflows, runners (hosted/self-hosted), triggers, reusable workflows |
| [package-management](./package-management/) | **Azure Artifacts**, **GitHub Packages**, feeds/views/upstreams, **SemVer** / **CalVer** |
| [pipeline-testing-and-gates](./pipeline-testing-and-gates/) | Unit/integration/load tests in CI, agents, results, coverage, quality/release gates |
| [deployment-patterns](./deployment-patterns/) | Blue-green, canary, ring, slots/VIP swap, containers/scripts, **App Configuration** feature flags, DB deploy considerations |
| [infrastructure-as-code](./infrastructure-as-code/) | **ARM**, **Bicep**, desired-state options, **Azure Deployment Environments**, config management choices |
| [devops-identity-and-permissions](./devops-identity-and-permissions/) | Managed identity vs service principal; GitHub/ADO auth models, roles, stakeholders/collaborators |
| [secrets-and-key-vault](./secrets-and-key-vault/) | Key Vault with automation; GitHub/ADO secrets; secure files; avoiding leakage |
| [security-scanning-defender-ghas](./security-scanning-defender-ghas/) | Dependency/secret/code/license scanning; **Defender for Cloud** DevOps; **GHAS**; Dependabot; container scanning |
| [azure-monitor-and-insights](./azure-monitor-and-insights/) | Monitor + Log Analytics for DevOps; VM/Container/Storage/Network Insights; pipeline/GitHub alerts; **KQL** + App Insights |

## How to use this material

1. Read the full **skills measured** list on Learn (link above)—the **pipeline domain is ~half** the exam.
2. For each weak area, open the folder `README.md`: **architecture** first, then **Explore** steps.
3. Run parallel labs: same scenario in **GitHub Actions** and **Azure Pipelines** where objectives mention both.
4. Take the [free practice assessment](https://learn.microsoft.com/en-us/credentials/certifications/exams/az-400/practice/assessment?assessment-type=practice&assessmentId=56) and revisit weak folders.

## Core Microsoft Learn entry points

- [AZ-400 exam page](https://learn.microsoft.com/en-us/credentials/certifications/exams/az-400)
- [DevOps Engineer Expert certification](https://learn.microsoft.com/en-us/credentials/certifications/devops-engineer/)
- [DevOps resource center](https://learn.microsoft.com/en-us/devops/)
- [Azure DevOps documentation](https://learn.microsoft.com/en-us/azure/devops/)
- [GitHub + Azure DevOps integration](https://learn.microsoft.com/en-us/azure/developer/github/integrate-azure-devops)

## Conventions in topic docs

- **Architecture**: how the tool fits in an end-to-end DevOps flow.
- **Explore**: practical steps (Azure DevOps org, GitHub org, Azure subscription); product UIs change—verify labels in current portal.

---

*Verify the official study guide periodically for exam updates.*
