# Azure Service Bus

**Exam:** AZ-204 — *Connect to and consume Azure services* → Develop message-based solutions (Service Bus).

## What it is

**Service Bus** is a **brokered messaging** platform: **queues** (point-to-point) and **topics/subscriptions** (pub/sub). Features include **sessions** (ordered processing per session), **dead-letter queue**, **duplicate detection**, **scheduled** messages — stronger **enterprise** semantics than **Storage Queues**.

## Architecture (mental model)

```
Sender ──► Queue ──► Receiver

Sender ──► Topic ──┬── subscription A ──► receiver
                   └── subscription B ──► receiver (filters, rules)
```

- **Namespace** hosts queues/topics (Standard vs **Premium** for performance/isolation).
- **DLQ** holds messages that fail processing or exceed **MaxDeliveryCount**.

## What to internalize for the exam

- **Connection** via connection string (labs) or **Managed identity** + **Azure RBAC** (`Azure Service Bus Data Sender` / `Receiver`).
- **Receive modes:** **Peek-lock** (complete/abandon/defer) vs **receive and delete**.
- **Topics:** **filters/rules** on subscriptions.
- **Service Bus trigger** in **Functions**; **message lock** duration and **renewal**.

## Explore in Azure

1. **Portal:** **Service Bus** → create **namespace** → create **queue** (enable **dead lettering** on message expiration for experiments).
2. **Service Bus Explorer** (in portal) → **Send messages** → **Receive** (peek-lock) → **Complete** / **Dead-letter**.
3. **Topic:** Create **topic** + two **subscriptions** with different **filters**; send messages matching each.
4. **Functions:** Create function with **Service Bus queue** trigger; send message from explorer.

**CLI sketch:**

```bash
az servicebus namespace create -g rg-az204-sb -n sb-az204 -l eastus --sku Standard
az servicebus queue create -g rg-az204-sb --namespace-name sb-az204 -n orders
```

## Learn more

- [Service Bus overview](https://learn.microsoft.com/en-us/azure/service-bus-messaging/service-bus-messaging-overview)
- [Service Bus queues vs Storage queues](https://learn.microsoft.com/en-us/azure/service-bus-messaging/service-bus-azure-and-service-bus-queues-compared-contrasted)
