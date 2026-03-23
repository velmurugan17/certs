# Infrastructure as code (IaC) and configuration management

**Exam:** AZ-400 — *Design and implement build and release pipelines* → **IaC strategy** (source control, test, deploy automation); **ARM**, **Bicep**, **Azure Automation State Configuration**, **Automanage Machine Configuration**; **Azure Deployment Environments**; config management technology choice.

## What it is

**IaC** defines infrastructure in **versioned** files deployed by **pipelines**. On Azure, **ARM templates** and **Bicep** compile to ARM; **Deployment Environments** provides **self-service** sandbox environments from templates. **Desired state** for VMs can use **Guest Configuration** / Automanage patterns the exam lists.

## Architecture (mental model)

```
Repo (main.bicep / ARM.json)
        │
        ▼
Pipeline ──► az deployment sub/group create / Azure Pipelines ARM/Bicep task
        │
        ├── What-if / validation stage
        └── Parameter files per environment (dev/prod)
```

## What to internalize for the exam

- **Idempotent** deployments; **module** reuse in Bicep; **parameterization** for environments.
- **State Configuration** (DSC) vs **imperative** scripts—when exam mentions **Azure Automation State Configuration**.
- **Automanage Machine Configuration** as **Azure**-managed baseline for VMs.
- **Deployment Environments**: **project admin** defines **templates**; devs spin **environments** from **Developer Portal**; integration with **ADO**.
- **Policy**: link between **compliance** and **IaC** drift detection (high level).

## Explore in Azure

1. **Bicep:** Install Bicep CLI → author `main.bicep` deploying **Storage Account** → `az deployment group create`.
2. **What-if:** `az deployment group what-if` before prod apply.
3. **Azure DevOps:** Pipeline with **Azure Resource Manager template deployment** task or **Azure CLI** `bicep build`.
4. **Deployment Environments:** [Microsoft Learn module](https://learn.microsoft.com/en-us/training/modules/intro-to-azure-deployment-environments/) — create **dev center** / **environment type** (UI evolves).
5. Skim **Guest Configuration** docs for **policy** assignment to VM (concept).

## Learn more

- [Bicep overview](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/overview)
- [ARM templates](https://learn.microsoft.com/en-us/azure/azure-resource-manager/templates/overview)
- [Azure Deployment Environments](https://learn.microsoft.com/en-us/azure/deployment-environments/overview)
- [Automanage Machine Configuration](https://learn.microsoft.com/en-us/azure/automanage/machine-configuration-overview)
