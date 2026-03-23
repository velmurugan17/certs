# Azure Event Grid

**Exam:** AZ-204 — *Connect to and consume Azure services* → Develop event-based solutions (Event Grid).

## What it is

**Event Grid** is an **event routing** service for **publish–subscribe** at scale. **Topics** receive events; **subscriptions** (with filters) route to **endpoints**: Functions, Webhooks, Service Bus, Event Hubs, Storage queues, etc. Suited for **reactive** Azure and custom **domain** events.

## Architecture (mental model)

```
Event sources (Blob, RG, subscription, custom topic, partner topics)
        │
        ▼
   Event Grid topic
        │ subscriptions (filters: subject begins with, data fields)
        ▼
  Handlers (Function, Logic App, Webhook, …)
```

- **CloudEvents** schema vs **Event Grid** schema — know both appear in docs.
- **At-least-once** delivery; handlers must be **idempotent**.

## What to internalize for the exam

- Create **topic** (custom) or use **system topics** (e.g., storage).
- **Event subscription** — endpoint types, **dead-letter** (storage blob), **retry** behavior.
- **Filtering** (subject prefix, advanced filters on data).
- **Azure Functions** Event Grid trigger vs HTTP webhook with validation handshake.

## Explore in Azure

1. **Portal:** **Event Grid Topics** → **Custom topic** → note **topic endpoint** and **access key** (prefer **MI** in production).
2. **Event subscriptions** → **Azure Function** or **Web Hook** → add **subject filter** (e.g., begins with `orders/`).
3. **Test:** **Send sample event** from portal or CLI `az eventgrid event publish`.
4. **Storage events:** Storage account → **Events** → subscribe to **Blob created** → Function handler.

**CLI sketch:**

```bash
az eventgrid topic create -g rg-az204-eg -n topic-az204 -l eastus
az eventgrid event publish -n topic-az204 -g rg-az204-eg \
  --subject "orders/1" --event-type OrderCreated --data '{"id":1}'
```

## Learn more

- [Event Grid overview](https://learn.microsoft.com/en-us/azure/event-grid/overview)
- [Event handlers](https://learn.microsoft.com/en-us/azure/event-grid/event-handlers)
