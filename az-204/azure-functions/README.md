# Azure Functions

**Exam:** AZ-204 — *Develop Azure compute solutions* → Implement Azure Functions.

## What it is

**Azure Functions** runs small pieces of code (**functions**) in a **serverless** hosting model (consumption, premium, or dedicated/App Service plan). Execution is driven by **triggers**; **bindings** simplify reading/writing to other services without boilerplate.

## Architecture (mental model)

```
Trigger (HTTP, Timer, Queue, Blob, Event Grid, …)
        │
        ▼
┌───────────────────┐     bindings (input/output)
│  Function app      │────────────────────────────► Storage, Service Bus,
│  (host + workers)  │                         Cosmos DB, SendGrid, etc.
└───────────────────┘
```

- **Function app** = unit of deployment (host.json, app settings, storage account requirement for runtime metadata).
- **Triggers** = what invokes the function (one primary trigger per function).
- **Bindings** = declarative connections in `function.json` / attributes (C#) / decorators (Python).

## What to internalize for the exam

- Create **Function App**; choose **hosting plan** (Consumption vs Premium vs Dedicated) and implications (VNet, cold start, timeouts).
- **Triggers:** HTTP, **Timer**, **Blob**, **Queue**, **Event Grid**, **Cosmos DB** (where in scope), **Service Bus** — know which is pull vs push.
- **Bindings:** `in`, `out`, `inout`; connection via **app settings**; **binding expressions**.
- **Durable Functions** (orchestrations): understand at **pattern** level if modules reference them (fan-out/fan-in, human timer) — follow current skills outline.

## Explore in Azure

1. **Portal:** Create **Function App** → runtime (.NET, Node, Python, etc.) → link **Storage Account** (required for default host).
2. **Develop in portal:** **Functions** → **Add** → HTTP trigger → **Code + Test** → run with **Test/Run**.
3. **Local:** Install **Azure Functions Core Tools** + **Azurite** for storage emulation; `func new` / `func start`.
4. **Bindings:** Add a **Queue**-triggered function; create queue in Storage Explorer; drop message and watch execution in **Monitor**.
5. **Application Insights:** Enable when creating the app or under **Application Insights**; view **Live Metrics** and failures.

**CLI sketch:**

```bash
az functionapp create -g rg-az204-func -n func-az204-demo \
  --storage-account staz204func --consumption-plan-location eastus \
  --functions-version 4 --runtime node --runtime-version 20
```

## Learn more

- [Azure Functions overview](https://learn.microsoft.com/en-us/azure/azure-functions/functions-overview)
- [Triggers and bindings concepts](https://learn.microsoft.com/en-us/azure/azure-functions/functions-triggers-bindings)
