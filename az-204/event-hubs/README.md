# Azure Event Hubs

**Exam:** AZ-204 — *Connect to and consume Azure services* → Develop event-based solutions (Event Hubs).

## What it is

**Event Hubs** is a **big data streaming** platform and **event ingestion** service — millions of events per second. Think **telemetry pipelines**, **stream processing** (with **Azure Stream Analytics**, Spark, etc.), **Kafka protocol** support on many tiers. Different from **Event Grid** (discrete routing) and **Service Bus** (enterprise messaging).

## Architecture (mental model)

```
Producers ──► Event Hubs namespace
                  └── Event hub (partitioned log)
                        ├── partitions (ordering scope per partition key)
                        └── consumer groups (independent readers)
```

- **Partitions** enable scale; **partition key** assigns related events to same partition.
- **Checkpointing** (via **Azure Blob** / processor SDK) tracks read position per consumer group.

## What to internalize for the exam

- **Namespace** vs **event hub**; **throughput units** / **processing units** (tier-dependent naming).
- **Send** events from app or **Kafka producer** API.
- **Consume** with **EventProcessorClient** (or Functions **Event Hubs trigger**).
- **Capture** to **ADLS Gen2** / Blob (awareness for analytics scenarios).

## Explore in Azure

1. **Portal:** **Event Hubs** → create **namespace** → create **event hub** → set **partition count** (fixed after create).
2. **Send:** Use **Data Explorer** in portal (if available) or [.NET send quickstart](https://learn.microsoft.com/en-us/azure/event-hubs/event-hubs-dotnet-standard-getstarted-send).
3. **Consume:** **Azure Function** with **Event Hubs trigger** binding to hub + **consumer group**.
4. **Metrics:** **Insights** → incoming/outgoing messages, throttling.

**CLI sketch:**

```bash
az eventhubs namespace create -g rg-az204-eh -n ehns-az204 -l eastus --sku Standard
az eventhubs eventhub create -g rg-az204-eh --namespace-name ehns-az204 -n hub-az204 --partition-count 4
```

## Learn more

- [Event Hubs overview](https://learn.microsoft.com/en-us/azure/event-hubs/event-hubs-about)
- [Azure Functions Event Hubs trigger](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-event-hubs)
