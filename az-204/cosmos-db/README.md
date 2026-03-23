# Azure Cosmos DB

**Exam:** AZ-204 — *Develop for Azure storage* → Develop solutions that use Azure Cosmos DB.

## What it is

**Cosmos DB** is a globally distributed **NoSQL** / multi-model database service with **SLA-backed** latency and availability. APIs include **Core (SQL)**, MongoDB, Cassandra, Gremlin, Table — AZ-204 emphasis is typically **Core (SQL) API** from a developer angle.

## Architecture (mental model)

```
App (SDK) ──► Cosmos account
                  ├── databases
                  │     └── containers (partition key!)
                  │            └── items (JSON documents)
                  └── consistency, multi-region (session/bounded staleness/…)
```

- **Partition key** = drives distribution and query efficiency; hot partitions hurt RU/s.
- **Request units (RU/s)** = throughput currency; provisioned vs autoscale.
- **Consistency levels:** strong, bounded staleness, session, consistent prefix, eventual — pick per operation sensitivity.

## What to internalize for the exam

- **CRUD** via SDK (create item, read by id + partition key, query).
- **Partition key** choice and **cross-partition queries** cost.
- **Change feed** — processor pattern, lease container, reacting to inserts/updates.
- **Consistency** for read operations (e.g., session token for session consistency).

## Explore in Azure

1. **Portal:** Create **Cosmos DB** → **Core (SQL)** API → note **account name**, **URI**, **keys**.
2. **Data Explorer:** Create **database** + **container** (set **partition key**, e.g., `/category`).
3. **Items:** Add JSON documents; run **queries**; observe **RU charge** (if displayed).
4. **Change feed:** In Data Explorer or sample app, enable **change feed** processor (Microsoft Learn labs walk through this).
5. **SDK:** Use quickstart in your language ([.NET](https://learn.microsoft.com/en-us/azure/cosmos-db/nosql/quickstart-dotnet), [Node](https://learn.microsoft.com/en-us/azure/cosmos-db/nosql/quickstart-nodejs), etc.).

**Minimal .NET pattern (concept):** `CosmosClient` → `GetContainer` → `CreateItemAsync`, `ReadItemAsync`, `GetItemQueryIterator`.

## Learn more

- [Cosmos DB introduction](https://learn.microsoft.com/en-us/azure/cosmos-db/introduction)
- [Change feed](https://learn.microsoft.com/en-us/azure/cosmos-db/nosql/change-feed)
- [Consistency levels](https://learn.microsoft.com/en-us/azure/cosmos-db/consistency-levels)
