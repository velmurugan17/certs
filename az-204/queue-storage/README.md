# Azure Queue Storage

**Exam:** AZ-204 — *Connect to and consume Azure services* → Develop message-based solutions (Queue Storage).

## What it is

**Azure Queue Storage** provides **simple, durable** message queues inside a **Storage Account**. Messages are **text** (often JSON), up to size limits; consumers **peek**, **get** (with visibility timeout), **delete** after processing. Different product from **Service Bus** (ordering, sessions, dead-letter, topics).

## Architecture (mental model)

```
Producer ──► Queue (storage account)
                │
                ▼ visibility timeout / dequeue count
            Consumer (Function, WebJob, worker)
```

- **At-least-once** delivery; design for **idempotency**.
- **Poison messages** — handle via dequeue count or move to another queue (pattern).

## What to internalize for the exam

- **REST/SDK:** create queue, send message, receive, delete, update message (extend visibility).
- **Authentication:** connection string (legacy labs), **MI** + RBAC (**Storage Queue Data Contributor**), or **SAS** scoped to queue.
- **When to choose** Queue Storage vs **Service Bus** (ordering, duplicate detection, topics, enterprise features).

## Explore in Azure

1. **Portal:** Storage account → **Queues** → **+ Queue** → **Add message**.
2. **Peek** vs **Dequeue** behavior in portal; note **visibility timeout**.
3. **Functions:** Queue-triggered function reading from this queue (see [azure-functions](../azure-functions/)).
4. **Storage Explorer:** Send/receive messages; inspect **dequeue count**.
5. **Code:** Use **Azure.Storage.Queues** (.NET) or equivalent; run against **Azurite** locally.

## Learn more

- [Queue storage overview](https://learn.microsoft.com/en-us/azure/storage/queues/storage-queues-introduction)
- [Compare Storage Queues and Service Bus](https://learn.microsoft.com/en-us/azure/service-bus-messaging/service-bus-azure-and-service-bus-queues-compared-contrasted)
