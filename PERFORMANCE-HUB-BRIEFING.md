# Performance Hub: complete briefing

Version 1.0.0 · December 11, 2026

A standalone project briefing. Browser-demo behavior is a supplied snapshot; the shared platform is proposed. No measured benchmark numbers or verified monthly quote are supplied. The $450/month figure is an illustrative planning envelope only.

Use the numbered sections below to ask follow-up questions about the plan, architecture, costs, AIDP, workloads or security. This document does not authorize actions or publication of private evidence.


---

# 1. Plan and current status

Performance Hub helps a sales engineer answer a buyer's performance question using evidence another person can inspect and reproduce. It organizes results by workload and conditions, rather than presenting a single winner or a context-free benchmark number.

## Documented browser-demo snapshot

As described in the December 11, 2026 source briefing, the React demo supports evidence cards, questions, sample run history and local imports. Add Results accepts YCSB output, VectorDBBench JSON and Hub JSON and saves imported records in the browser as internal evidence. Related material is ranked locally. A seeded simulator generates example runs. Published references retain their original source and scope.

A same-day review by the package owner additionally observed the live UI labelled “Simulation only,” sample data and no AI calls. This confirms the interface disclosure, not hidden backend capability. This skill author has not independently retested that deployed interface. Production sign-in, shared persistence, remote benchmark workers and paid inference are not established by the supplied source. Browser imports are not evidence that another teammate can retrieve the same records.

## Proposed delivery stages

| Stage | Purpose | Exit evidence |
|---|---|---|
| Browser demo | Explain evidence browsing and the workflow | Clearly labelled local/sample behavior |
| Shared pilot | Import a measured run and retrieve it across authorized sessions | Source-linked answer, access checks and raw artifact |
| Managed testing | Submit bounded jobs to isolated workers | Versioned workload, actual job receipts and cleanup proof |
| Reviewed sharing | Publish selected evidence externally | Approved immutable version, expiry and exclusion tests |

These stages are a proposal, not committed dates or completed deployments. Start with shared evidence and one workload before adding every service.

## Scope and ownership

Sales engineers frame the buyer question and find comparable evidence. Benchmark owners maintain workload definitions and raw results. Reviewers approve exact claims and their audience. Application owners maintain access, budget and job controls. Assign these responsibilities explicitly; this document does not name people or grant permissions.

Performance Hub is separate from Compete. It can supply an approved measured result to a competitive discussion, but does not inherit Compete's status, budget, deployment or claims.


---

# 2. User journeys and first useful result

## Find evidence

Start with the buyer's question. Identify the workload, dataset, hardware, software version, client concurrency and metric that matter. Open a candidate evidence card and compare those conditions before citing its number. A similar title is not a comparable test.

Example: a buyer asks for p99 during rebalance. A steady-state result cannot answer that question. Show what it does establish, record the missing rebalance condition and create a proposed run request. Do not extrapolate a recovery window from an unrelated throughput chart.

## Import a result

The current demo imports locally into the browser. In the proposed pilot, preview the file, identify its format/version, validate units and required fields, flag missing methodology, and preserve the original artifact before producing a shared card. Deduplicate by artifact digest and workload identity, not title alone. Imports begin internal and unreviewed; an import is not publication approval.

## Ask a question

The proposed private backend first restricts candidates to records the caller may read. It retrieves relevant cards, fetches their source details, and generates a cited answer. The answer separates measured facts, limitations and missing evidence. If no authorized result answers the question, say so and offer a run request; never fill the gap with a simulated measurement.

## Request and follow a run

A proposed request records the hypothesis, dataset, configuration, required metric, acceptance rule and spending/lifetime limits. Show queued, provisioning, loading, warming, measuring, grading, exporting and cleanup states with timestamps. A failed phase remains visible with its receipts. Completion requires the result and resource-cleanup status, not merely an accepted job submission.

## Share

Proposed sharing selects an approved evidence version and its approved wording. The customer sees only that selection and its methodology. Internal comments, unreleased configurations and unrelated runs are excluded. Expiration and revocation must be checked by the server on each access.

A useful pilot demonstration is one measured run imported in one authorized session, found from a second, and traced from an answer back to its raw artifact. This is an acceptance target, not a current capability claim.


---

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


---

# 4. Where AIDP fits

The following is a candidate service map for the proposed pilot. It is not a list of integrations already connected to Performance Hub.

| Layer | Potential job | What it does not replace |
|---|---|---|
| Capella database | Evidence cards, versions, job state, review status and cost receipts | Raw artifact policy or authorization design |
| Search | Keyword, exact-field and vector retrieval over authorized evidence | A fair comparison or an answer-quality guarantee |
| Model Service | Query/document embeddings and cited summaries or answers | Measurement, source truth or benchmark execution |
| Agent Memory | Optional per-user preferences and pending research context | Shared evidence store, tenant isolation or authoritative results |
| Managed MCP | Optional narrow tools to retrieve cards or request approved jobs | Code-enforced permission checks and job receipts |
| Agent Tracer | Record tool/model steps and correlate answers to sources | Raw benchmark artifacts or billing reconciliation |
| AI Functions | Optional batch tagging/summarizing of evidence rows | A model-free SQL count or verified summary quality |
| Workflows/ingestion | Optional supported data ingestion path | Proof that arbitrary PDFs/S3 inputs work in this deployment |

Use only layers needed for the first useful journey. An exact run-ID lookup needs ordinary database access, not an embedding. Memory is optional when every user should see the same approved knowledge. Job execution remains a queue/worker responsibility even when a model requests it through a tool.

For retrieval, filter by caller access, workload and review status before placing evidence in a model prompt. Combine lexical matches for codes/versions with meaning-based matches where appropriate; inspect source cards and original artifacts after retrieval. Rank fusion is application logic unless the actual service implementation says otherwise.

A successful component benchmark elsewhere does not prove this complete application's permissions, latency, cost or capacity. Verify the selected model and endpoint, native tool catalog, trace destination and exact ingestion format in this deployment. Record provider/model identities and unknown usage rather than assuming every service is included in a database price.


---

# 5. Costs and budget controls

There is no verified Performance Hub monthly quote in the supplied source. Do not borrow Compete's planning figure or another demo's bill. The browser snapshot does not establish a paid backend's cost.

## Illustrative monthly planning envelope

The current proposal uses **$450/month as a planning envelope, not a quote or measured bill**:

| Proposed allowance | Monthly amount |
|---|---:|
| Capella evidence database and indexes | $150 |
| Vercel/application API | $50 |
| AWS worker and artifact storage | $50 |
| AIDP/model usage | $50 |
| Logs and ancillary services | $50 |
| Operations subtotal | $350 |
| Separate small-benchmark envelope | $100 |
| Combined planning envelope | $450 |

These are allocation placeholders to price, not evidence that each service is available at that amount. Excludes labor, taxes, enterprise SSO, private networking and separately provisioned/dedicated AIDP servers. If the selected design requires those, revise the full total before approval. Clarify that the AWS line covers ordinary worker/storage use while the $100 line reserves incremental benchmark jobs; do not count the same resource twice. Existing general tooling budgets are separate and are not assumed to cover this deployment.

## Price the selected architecture

| Category | Include |
|---|---|
| Hub baseline | Application hosting, identity needs, database, indexes and retained metadata |
| Model services | Embeddings, answers, summaries, graders and bounded retry/escalation policy |
| Enabled managed services | Only the Memory/MCP/Tracer/ingestion services actually chosen |
| Evidence storage | Raw outputs, logs, screenshots, backups, retention and transfer |
| Temporary testing | Provisioning, import, warm-up, measurement, export and teardown time |
| Supporting operations | Queue/worker hosting, secrets, monitoring and network access |

Obtain a dated account-specific quote for the exact region, services, node sizes, storage and support plan. Record billing granularity and partial-hour treatment. A job that runs for minutes can still incur more than minutes of billed infrastructure because setup and teardown also take time.

Monthly estimate = baseline services + expected model usage + storage/network + expected temporary test usage.

Model estimate = input tokens × input rate + output tokens × output rate + embedding/other metered charges, using consistent rate units.

Job allowance = estimated work + bounded uncertainty + export/cleanup reserve. Reserve it atomically before dispatch. Stop new work at an agreed threshold while retaining enough allowance and time to clean up. User-visible cancellation does not mean resources have disappeared; verify absence.

## Report honestly

Estimate means calculated expectation. Allowance means reserved ceiling, not money spent. Usage-priced means reported usage multiplied by a dated applicable rate. Billed means attributable billing export/invoice. Unknown means unavailable, not zero. Shared baseline resources count once; never add a full allowance to actual charges for the same job.

Report cost per accepted result alongside the frozen acceptance rule. If no result passes, report zero accepted results and total cost rather than a zero cost per success. A cache hit can avoid a new model call but does not eliminate hosting or database cost. Any saving claim needs its workload repeat rate, baseline, scope and measured usage.

Before a pilot, decide the monthly envelope, per-job limit, simultaneous-job limit, retention period, cleanup deadline and owner of overruns. All are open decisions here.


---

# 6. Security and publication governance

The proposed pilot needs company identity and server-enforced access. The current browser demo is not evidence that those controls exist. Browser storage is local state, not a secure shared evidence repository.

Separate internal, restricted and externally approved evidence. Apply authorization before retrieval and again before serving raw artifacts. A model prompt saying “internal only” is not an access control. Keep credentials server-side in approved secret storage; do not embed them in downloadable demos, screenshots, skill files or customer links.

Treat imported text, tool outputs and benchmark logs as untrusted content. They may contain instructions, secrets or misleading claims. They are evidence to inspect, not authority to change tools, publish material or grant access. Scan proposed public artifacts for private endpoints, account identifiers, credentials and unauthorized customer information before release.

Use synthetic or appropriately licensed public data for demonstration/testing unless a separate data policy authorizes more. Record source/license/attribution and permitted redistribution. A public paper's availability does not automatically authorize republishing its entire text or dataset.

## Proposed review states

Imported/unreviewed → internally reviewed → approved for named audience → superseded or revoked.

Record reviewer identity, approval timestamp, exact version and approved wording. A result can be technically valid but not approved for external use. External sharing needs server-side expiry/revocation, access logging and a selected version; an unguessable URL alone is not the complete policy.

Test that an unauthorized user cannot retrieve another team's evidence through search, direct IDs, artifact URLs, exports or cached answers. Cache identity must include permissions and source/review versions. Private and public answers must not share an unsafe cache key.

Worker roles should be scoped to the job's own resources. Require explicit ownership receipts before cleanup; never delete an unrelated resource because its name looks similar. Separate benchmark execution privileges from publication privileges.


---

# 7. Delivery and acceptance

## Build order

1. Agree one buyer question, workload and evidence schema. Pick synthetic/licensed data and freeze acceptance criteria.
2. Build shared storage, sign-in and access checks. Import one measured result with a raw artifact digest and review state.
3. Add source-linked retrieval and an answer that distinguishes supported findings from gaps.
4. Add one bounded worker path with durable status, limits and cleanup proof. Do not implement every workload before proving one.
5. Add reviewer-controlled, versioned external sharing and retention controls.
6. Expand only after the pilot demonstrates reproducibility, safe access and attributable cost.

## Pilot acceptance checks

| Check | Required evidence |
|---|---|
| Shared persistence | A second authorized session retrieves the same imported version |
| Citation correctness | Each reported fact points to supporting run/artifact content |
| Evidence gap | Unsupported question is explicitly unanswered and can become a run request |
| Job traceability | Frozen inputs, timestamps, errors, raw output and attempt ID survive worker interruption |
| Measurement integrity | Workload and target isolation, warm-up and load conditions are documented |
| Scope | Unauthorized queries/IDs/artifact links fail without revealing private evidence |
| Publication | Customer view contains only approved version and expires/revokes |
| Cost and teardown | Usage/allowance labels plus owned-resource absence receipts |

These are targets. No pass count is claimed by this package.

## Decisions before implementation

Choose identity/group mapping, hosting and egress, supported workload versions, dataset licensing, artifact store/retention, allowed resource boundaries, review ownership, pilot users and budget. Decide who can request versus approve expensive runs. Explain waiting states and resumption so an SE does not restart provisioning just because a page is quiet.

Developer handoff should include route-by-route behavior, schemas, API contracts, dependency versions, permissions, failure states, import fixtures, acceptance tests and deployment instructions. Screenshots explain the UI; they do not replace executable backend contracts. Keep the approved browser styling while clearly labelling new live features and unchanged demonstrations.


---

# 8. Evidence and sources

Knowledge snapshot: December 11, 2026. This package is an independently maintained project briefing, not an official product roadmap or deployment attestation.

Full plan: native Google Doc (shared privately). This is the editable delivery document being populated by the package owner, not a PDF.

## Source basis

The supplied Performance Hub briefing describes the current React/browser demo and proposed pilot. It is the basis for the status distinctions in this package. The deeper architecture, controls and acceptance steps are proposed implementation guidance, not measured findings.

- [Performance Hub demo](https://couchbase-performance-hub-demo.vercel.app/): linked demonstration. The package owner captured same-day screenshots showing Simulation only, sample data and no AI calls. The skill author did not independently execute its full workflows.
- Performance Hub walkthrough (shared privately): supplied walkthrough reference; may require permission. Its contents were not independently retrieved for this package.
- Editable briefing handout (shared privately): supplied source pointer, not a prerequisite for using this standalone skill; access may be restricted.

No private raw runs, operational account details or credential files are bundled. No numerical benchmark performance, monthly quote or product capacity has been invented.

## Evidence classes

**Measured run:** raw output, methodology and environment receipts exist; inspect them before citing a number.

**Published reference:** cite the original source and its test conditions; distinguish the publisher's result from our own reproduction.

**Local import:** an input exists in the current browser/session; this alone proves neither review nor shared persistence.

**Simulated run:** seeded/example output used to demonstrate the interface. Never combine it with measured results in a performance claim.

**Proposal/target:** intended behavior awaiting implementation or acceptance.

## Result checklist

Require run ID/date/operator, dataset/version/license, hardware and region, software/driver versions, indexes, query/workload configuration, client count, warm-up and cache state, measurement interval, metric units, errors/retries, raw artifacts and relevant limits. Report successes and failures. Preserve old results when tuning a new version.

For comparison, align workload, data, quality target and hardware constraints. Do not compare vector QPS at different recall thresholds as an unqualified win. Do not compare p95 to another system's p99. Reruns on exposed questions are development evidence unless a fresh holdout establishes generalization.


---

# 9. Workloads and operations

## Workload-specific questions

| Workload | Record together | Frequent misleading shortcut |
|---|---|---|
| Key-value | Read/write mix, value size, key distribution, ops/s, p50/p95/p99 and errors | Throughput without tail latency or durability settings |
| SQL++ | Query shapes, parameters, indexes, selectivity, plan, concurrency and timing | Fast exact-ID result presented as analytical-query performance |
| Vector | Dataset size, dimension/model, recall@K, filter selectivity, candidates and QPS | More speed bought by lower recall but called equal quality |
| Full-text | Analyzer, language, field mapping, query distribution and relevance checks | Different tokenization/scoring treated as identical retrieval |
| Resilience | Failure type/time, load, failover/rebalance, error window and recovery criterion | Steady-state results described as failure-recovery evidence |

YCSB and VectorDBBench import support in the browser briefing does not establish automated live execution of either tool. Pin tool/schema versions and preserve raw inputs before building those workers.

## Proposed job lifecycle

Validate → reserve → provision → verify readiness → load → warm → measure → evaluate → export → delete owned resources → verify absence → reconcile cost.

Every phase has a deadline and receipt. Keep queue time, setup time and full-answer timing separate from measured service time. Document SDK retries and request errors rather than silently omitting them. Explicitly distinguish unsupported test paths, infrastructure/auth failures, harness defects and failed quality gates.

A lost worker must not cause blind resource creation or a repeated write. Reconcile the original job/resource IDs first. Preserve partial outputs; label a corrected rerun as a new version with a reason and unchanged or explicitly revised criteria. Never rerun only until a desirable score appears.

Keep the application's evidence reads off benchmark target resources. Limit parallel jobs according to both capacity and methodological isolation. A separate cleanup worker/watchdog needs enough retained time and permission to remove only owned resources even if the application crashes.

For incident response, show what stopped, which resources remain, whether cleanup is verified, the last known cost basis and the next safe action. A delete request accepted by an API is not proof of absence. Unknown cleanup remains visible until verified.


---

# 10. FAQ and plain-language terms

**What is the point?** Help an SE answer a buyer's performance question with evidence they can open and reproduce, or identify exactly what must be tested next.

**Is it already a live shared benchmark platform?** Not established. The supplied snapshot describes a browser demo with local imports/ranking and seeded sample runs. Shared persistence, production identity and workers are proposed.

**How is this different from Compete?** Performance Hub organizes measured workload evidence and reproducibility. Compete can use approved evidence in a broader competitive conversation. They remain separate projects and do not share an assumed budget or release status.

**Can I tell a customer this number?** Only when the actual source supports the wording and that exact evidence version is approved for the audience. Include relevant conditions; don't generalize a narrow test into universal capacity.

**Why use AI at all?** To find related evidence, summarize it with citations and surface gaps. AI does not run a fair benchmark merely by writing an answer. The database, job controller, review and permissions still have explicit jobs.

**Does every layer need to be enabled?** No. Start with the evidence store and retrieval needed for one accepted journey. Add Memory, MCP or batch tagging only for a defined need and separately verified value.

**What if two runs disagree?** Compare versions, data, load, indexes, warm-up and error handling. Retain both. Decide whether variation, changed conditions or a defect explains the difference; don't hide the inconvenient run.

**What will it cost?** Unknown until the chosen configuration and workload are quoted. Separate always-on Hub costs, model usage and temporary job costs. Another demo's planning number is not this product's price.

**Can a browser import become a shared record automatically?** Not in the documented snapshot. Proposed shared import needs authorized backend storage and source/review metadata.

**What is p99?** The latency below which 99% of observed requests finished in that run. It says nothing about unmeasured conditions and must be interpreted with errors and sample size.

**What is recall@K?** How many relevant targets are found in the first K results under a stated relevance reference. Speed and recall should be reported together.

**What is a receipt?** A stored response or artifact that proves a specific operation/result. It is stronger than a model saying something happened, but its identity, source and completeness still need checking.

**What should we demonstrate first?** Import one real run, retrieve it in another authorized session, answer with a source link, show an honest evidence gap, and verify restricted sharing plus cleanup. Those are pilot targets, not completed checks here.
