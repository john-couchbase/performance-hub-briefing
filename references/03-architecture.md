# 3. Architecture

## Current browser demo

Published references and local imports → browser evidence cards → local Ask/reports.

The source describes a React application with browser-held activity and imports, local ranking and seeded simulated runs. It does not establish a shared backend or production identity system. A public page being reachable does not prove private data synchronization.

## Proposed shared pilot

```mermaid
flowchart TD
  U[Engineer browser] --> API[Private application API]
  API --> AUTH[Identity and authorization]
  API --> DB[Capella evidence and job metadata]
  API --> SEARCH[Authorized keyword and vector retrieval]
  SEARCH --> MODEL[Model Service answer with citations]
  API --> ART[Restricted raw artifact storage]
  API --> Q[Durable job queue]
  Q --> W[Isolated benchmark worker]
  W --> TARGET[Temporary test resources]
  W --> ART
  W --> DB
  DB --> REVIEW[Human publication review]
  REVIEW --> SHARE[Approved expiring customer view]
```

The diagram is a design proposal. API hosting, queue technology, artifact storage and identity provider remain deployment decisions. Choose compatible networking for the actual server runtime; a laptop's access does not automatically authorize a hosted backend.

## Data records

An evidence card should contain a stable ID, workload, result status, run/date/operator, dataset provenance/license, configuration hash, software versions, concurrency, metrics with units, raw artifact digest/location, methodology, limitations, visibility and review history. A source reference points to the original publication and records whether a number was imported, measured locally or merely illustrative.

A run request has an immutable input version, owner, allowed resources, budget reservation, deadline and acceptance rules. A job attempt adds lifecycle timestamps, worker identity, request/error receipts, usage and teardown proof. A publication record points to a specific approved card version; editing a card must not silently change an already approved customer claim.

## Measurement isolation

Keep Hub application traffic and benchmark load on separate resources. Do not run an evidence query against the same cluster being timed and describe the test as isolated. Record load-generator location, networking, warm-up, cache state, client concurrency and background work. Shared hosting may suit the Hub; it does not make shared benchmark targets methodologically sound.

Long jobs need durable dispatch and checkpoints outside a browser tab or one web request. Use idempotent job IDs, leases and explicit lost-worker reconciliation. Infrastructure teardown must have an independent deadline watcher; a user closing a laptop is not a reliable cleanup mechanism.

High availability, regional placement and worker count are unpriced decisions, not proven capacities. Start with one accepted workload and bound concurrent jobs before expanding.
