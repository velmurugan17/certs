# Security scanning: Defender for DevOps, GHAS, Dependabot, containers

**Exam:** AZ-400 — *Develop a security and compliance plan* → Strategy for **dependency**, **code**, **secret**, **license** scanning; **Microsoft Defender for Cloud DevOps Security**; **GitHub Advanced Security** on **GitHub** and **Azure DevOps**; **Defender + GHAS** integration; **container** image scanning; **CodeQL** in container; **Dependabot** alerts.

## What it is

**Shift-left** scanning finds **vulnerable dependencies**, **exposed secrets**, **license risk**, and **code patterns** before production. **Defender for Cloud** can connect to **ADO** and **GitHub** for **DevOps security** posture. **GHAS** adds **CodeQL**, **secret scanning**, **dependency review** (feature set varies by platform and license).

## Architecture (mental model)

```
Repo ──► Dependabot / npm audit / NuGet audit
     ──► CodeQL analysis (scheduled + PR)
     ──► Secret scanning (push)
     ──► Container build ──► Trivy / Defender / GHCR scan

Cloud ──► Defender for Cloud DevOps ──► unified recommendations
```

## What to internalize for the exam

- **Dependabot**: **version updates** vs **security updates**; **grouping**; **auto-merge** tradeoffs.
- **CodeQL**: **interpreted** query suite languages; workflow **`github/codeql-action`**.
- **Defender for Cloud**: enable **DevOps security**; connect **organizations**; **recommendations** mapping to **CSPM**.
- **GHAS on Azure DevOps** (availability/licensing per Microsoft docs at your study time).
- **Container scanning**: scan **image** in CI before push to registry; fail on **critical** CVE threshold.

## Explore

1. **GitHub:** Enable **Dependabot** via `dependabot.yml` → open **Security** tab → **Dependabot alerts**.
2. **CodeQL:** **Security** → **Set up CodeQL** → default workflow on `push`/`schedule`.
3. **Defender for Cloud:** Portal → **Environment settings** → connect **GitHub** or **Azure DevOps** org → review **DevOps security** recommendations.
4. **GitHub Actions:** Add **Trivy** or **Microsoft Defender for Containers** integration sample (image scan on `docker build`).
5. Read **dependency review** action for **pull requests** comparing base vs head lockfiles.

## Learn more

- [Defender for Cloud DevOps security](https://learn.microsoft.com/en-us/azure/defender-for-cloud/defender-for-devops-introduction)
- [GitHub Advanced Security](https://docs.github.com/en/get-started/learning-about-github/about-github-advanced-security)
- [Dependabot](https://docs.github.com/en/code-security/dependabot)
- [CodeQL](https://docs.github.com/en/code-security/code-scanning/introduction-to-code-scanning/about-code-scanning-with-codeql)
