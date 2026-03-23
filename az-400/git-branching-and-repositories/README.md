# Git branching strategies and repository management

**Exam:** AZ-400 — *Design and implement a source control strategy* → Trunk-based, feature, release branches; **PR** workflow; **branch policies** / **protections**; **LFS** / large files; **Scalar**; permissions; tags; **Git** recovery and removing sensitive data.

## What it is

Source control strategy covers **how teams branch**, **review**, and **merge**, plus **repo hygiene** (size, binaries, access). Applies to **Azure Repos** and **GitHub** with parallel concepts: **branch policies** (ADO) vs **branch protection rules** (GitHub).

## Architecture (mental model)

```
Default branch (protected)
     ▲
     │ PR + required checks + reviewers
feature/* release/* hotfix/*
```

- **Trunk-based**: short-lived branches, frequent merges to main.
- **Git LFS**: pointer files for large binaries; **git-fat** alternatives (exam mention).
- **Scalar** (Microsoft): VFS for large repos—know it as a **scaling** option.

## What to internalize for the exam

- Compare **trunk-based**, **Git Flow-style feature**, **release** branches; when **hotfix** bypasses normal flow.
- **Branch policies**: build validation, minimum reviewers, comment resolution, **required templates**.
- **Permissions**: repo-level vs project/org; **outside collaborator** (GitHub) vs **stakeholder** (ADO) access levels.
- **Tags**: release tagging, **SemVer** alignment with [package-management](../package-management/).
- **Recovery**: `git reflog`, `git revert` vs `reset`; **BFG** / `git filter-repo` concepts for removing secrets (coordinate with team).

## Explore

1. **GitHub:** **Settings** → **Branches** → **Add rule** on `main`: require PR, status checks, dismiss stale reviews.
2. **Azure DevOps:** **Repos** → **Branches** → **main** → **Branch policies** → add **Build validation** linking a pipeline.
3. **Git LFS:** `git lfs install`, `git lfs track "*.psd"`, commit `.gitattributes`.
4. **Tags:** Create **annotated** tag on release; optional **GitHub Release** from tag.
5. Read **Scalar** / **GVFS** overview on Learn (no need to fully deploy for exam).

## Learn more

- [Branch strategies](https://learn.microsoft.com/en-us/azure/devops/repos/git/git-branching-guidance)
- [GitHub branch protection](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches)
- [Git LFS](https://git-lfs.com/)
- [Scalar (Git at scale)](https://github.com/microsoft/scalar)
