# Performance Hub briefing

Version 1.1.0. December 11, 2026.

Start with the current plan below, then consult the detailed reference layers. This is a proposal, not a claim of deployed services.

---

# Performance Hub: current plan

Version 1.1.0, December 11, 2026. Proposed rollout; the current website is a simulation. This text matches the editable plan; its private URL is shared separately.

## Overview

### Performance Hub: the full plan

### Where we are

Today, answering a performance question means finding a study, tracking down a raw result or running a test from scratch. Performance Hub brings those pieces into one workflow, starting with a small internal pilot.

### The problem

We have no shared place to match a performance claim to its workload, data, configuration and raw evidence. That makes answers slow and repeats work.

### The idea

One place to find proof, ask a sourced question, request a bounded test and review the result. Performance Hub focuses on measured workloads; Compete remains a separate briefing for competitive positioning.

### What we have already proven

- The website already demonstrates Overview, Ask, Find proof, Run a test, Team, My work and Proof pack using sample data. Its banner says simulation only, no live tests or AI calls.

- Existing benchmark evidence can seed the library, but a browser demo is not proof that a shared backend, access controls or remote workers are connected.

- The pilot must import one real benchmark and let a second authorized user inspect its raw evidence.

- Every proposed stage below has separate acceptance checks; none is marked complete because its screen exists.

### The short version

1. Pilot: three people, a working version, and the first test.

2. Team: company hosting, real documents, and weekly use.

3. Field: approved answers that customers can see.

4. Scale: every claim backed by a test anyone can rerun.

### How to read this plan

Start with the Pilot tab to see what three people would use first. The later stages show what changes when the team relies on it, when results reach customers, and when tests grow larger. These are proposed stages, not a claim that the whole platform is already built.

### Website example: the starting screen

Recent work, review requests and source changes appear together. Simulation screenshot; sample content.

### The path from pilot to scale

Proposed flow for this section.

Open the website: https://couchbase-performance-hub-demo.vercel.app/

## Where AIDP fits

### Where AIDP fits

AIDP would power the AI work behind Performance Hub. The website gives people a simple way to ask, run and review; our backend controls access and budgets; Couchbase holds the evidence, job state and results. This is the proposed architecture, not a claim that every layer is connected today.

### The pilot: use only the layers we need

Search and exact lookup: find the relevant evidence in Couchbase before asking a model to write an answer. Use exact lookup for known IDs and evaluate keyword or vector retrieval for natural-language questions.

Model Service: use the selected model for the sourced answer. Begin with a smaller model only if it meets our quality checks; send difficult cases to a stronger model when justified.

Agent Tracer: capture the steps behind each answer so we can investigate errors and slow requests. Join traces with usage records; a trace alone is not a billing receipt.

Our application still owns sign-in, permission checks, the job queue, exact caching and spending limits. AIDP does not replace those controls.

### Later stages: add a layer for a specific job

Team: consider Workflows for approved ingestion and vectorization once prerequisites are verified. Use AI Functions for batch classification or summaries where the measured quality and cost justify them.

Field: use scoped MCP tools when an agent needs to retrieve current records or request an approved action. Code checks permissions and verifies receipts before reporting success.

Memory: add Agent Memory only when remembering a user’s preferences or context across sessions helps. It is not a replacement for document search, and we do not assume it improves answer accuracy or saves money.

Scale: benchmark retrieval, models and tools in isolated temporary environments. Freeze prompts, tools, datasets and versions in the run record; add governance services only after their fit is verified.

### Where we expect to save money

Reuse work: return a valid saved result when the dataset, questions, model, settings, access scope and freshness match. This avoids a new run, but database reads and hosting still cost money.

Send less text: retrieve the necessary passages instead of sending the full library to the model. Measure whether fewer input tokens preserve answer quality.

Process changes only: keep embeddings and reusable preparation, updating changed content rather than rebuilding everything. Include storage, index and refresh costs in the comparison.

Choose models by the job: compare small and larger models on the same checks. A cheap answer that is wrong is not a saving.

Control idle cost: price baseline services separately from usage, and remove temporary benchmark infrastructure after verified cleanup. Do not assume every managed service can pause or scale to zero.

### How we prove the savings

Compare the same questions and quality gates with and without each optimization. Record correct answers, refusals, latency, model tokens, cache hits and estimated cost per accepted answer. Keep baseline and optimized results separately.

Monthly total includes hosting, database and indexes, enabled AIDP services, model usage, storage, networking and observability. The $450 pilot planning envelope is not a verified quote. Record estimated, reserved and billed amounts separately; prove savings against the same answer-quality gates.

### Example: a repeated performance question

First request: ask which indexed configuration met a workload’s latency and quality target, retrieve its run and cite the exact conditions. Reuse only when dataset, versions, permissions and freshness match. A changed source triggers review. Exact reuse comes first; semantic caching needs a separate quality test.

### What we can tell the team

We plan to use AIDP to connect our evidence, models and agent tools in one managed workflow. Savings should come from reusing work, sending less context and choosing the right model, and we will measure the total cost against answer quality before claiming a win.

Product reference: Couchbase AI Data Plane documentation

## Hosting by stage

### Hosting by stage

We start the pilot on John’s Vercel account so three named people can try the workflow. If the pilot proves useful, we move ownership and operations to a Couchbase-approved company environment. IT has not yet confirmed the company hosting platform, so the destinations below are proposed rather than already connected.

### Today: the browser demo

- Vercel serves the existing website with sample data and simulated runs. This does not establish a shared production backend or real benchmark execution.

### Stage 1: the pilot

Use John’s Vercel account for the website and private API, subject to approval for any internal data. Keep the first implementation small and easy to move.

- Website and API: John’s Vercel project, server-side secrets and access restricted to three named pilot users.

- Data and AI: a dedicated Capella evidence store with the selected AIDP services, scoped credentials and a verified network connection.

- Test execution: a durable worker in an approved AWS account, with isolated temporary test targets and scoped artifact storage. Long tests do not depend on a browser or a single Vercel request staying open.

- Cost: the $450 monthly planning envelope covers $350 operations and $100 small tests. It is not a quote. Price the actual configuration before creating paid services.

### Stage 2: company-owned team service

Ask IT which hosting, identity, cloud account and support standards Couchbase already uses. Move to those approved systems while keeping the familiar interface and evidence records.

- Preferred route: a company-owned Vercel team if IT approves it; transfer the project, domain, billing and operational ownership.

- Alternative route: deploy the frontend and backend on IT’s approved application platform. That might be an existing AWS service or another company standard; no specific platform is confirmed.

- Company controls: managed sign-in, role groups, secrets, network access, monitoring, backups and retention. Keep Capella and AIDP in approved company accounts and regions.

- Migration check: verify login, scoped data access, citations, job recovery and budget enforcement on the new deployment before switching users. Reprice hosting and usage for the team.

### Stage 3: reviewed field access

The internal workspace stays private. Only selected, approved result versions reach an external page managed through the company’s publishing process.

- Host public results through the web team’s approved destination. Do not expose the internal API, raw artifacts or credentials.

- Assign a reviewer, publishing owner and review date. Price external traffic and retention separately before enabling them.

### Stage 4: larger isolated tests

Keep everyday Hub traffic on the shared service. Run larger benchmarks in their own temporary environments so test load does not distort normal usage.

- Create only approved test resources with a per-run quote, budget reservation, workload definition and shutdown deadline.

- Export raw evidence, verify cleanup and return the reviewed result to the shared library. More concurrent tests require separate capacity and approval.

### If company hosting is not decided yet

Continue only the approved, limited pilot on John’s Vercel account using approved data. Do not expand it into a team production service by default. Keep deployment configuration portable, confirm a company owner and compare IT-approved alternatives before migration.

### What we need from IT

- Approved hosting platform and company account owner.

- Identity provider and groups; region, retention and network requirements.

- Permission to use internal evidence; billing visibility and operational support owner.

## Stage 1: Pilot

### Stage 1: the pilot

The pilot is small on purpose. Three people use it on real questions, so we learn what works before anyone else depends on it. It runs on Vercel to start, which lets us move fast without waiting on new infrastructure.

### Goal

Show a small, working version to three people.

### What someone would see

A signed-in workspace with three choices: Ask, Run and Results. Ask explains an answer using saved evidence. Run starts a permitted test when more evidence is needed. Results makes previous work easy to find and review.

### Website example: an answer with sources

The Find proof screen shows evidence cards and filters. These are actual website screenshots with sample content, not proof of external approval.

## Scope & first test

### What it includes

- Website on Vercel

- Performance Hub agent built on Couchbase Capella AIDP

- Answers with sources

- Small tests, one large test at a time

- Reuse valid saved results; rerun when evidence, settings, permissions or freshness change.

### The first test

Three people ask real questions at the same time. Each answer shows where it came from. One small test runs end to end, and its result is saved for the next person who asks.

### Where the work goes

The browser sends requests to the website’s private backend. That backend checks access before using Couchbase for evidence, search, model calls and saved results. Credentials stay on the backend. Long tests need durable scheduling and saved progress; splitting a job into 100-call chunks alone does not guarantee it will finish within hosting limits.

### Isolated execution

Vercel hosts the UI and private API. Capella stores evidence and job state. A durable AWS worker claims a job lease and runs the approved harness on separate temporary targets. Raw artifacts go to controlled object storage. A deadline watchdog removes only job-owned resources after evidence is exported.

## Success criteria

### Done when

- Answers come back in under 10 seconds

- No one sees what they should not

- No test goes over its cost cap

- Every answer and test is traced

### What we would check

Use the same three named pilot accounts throughout the acceptance test. Measure answer quality and sources alongside response time, test access restrictions, and verify usage logs against completed work. Under 10 seconds is a target to measure, not a guarantee. Reusing a result should avoid new model calls, but hosting and database reads can still cost money.

### How the pilot earns a pass

Proposed flow for this section.

## Pilot cost assumptions

### What it costs

We keep costs small and visible at every stage. Nothing large runs without a price and a cap first.

### Pilot

Planning envelope: $350 a month for operations plus $100 for small tests, $450 total. These are allocations pending a configuration quote, not a verified price or new spending approval.

### What the estimate means

Monthly allocations: Capella control cluster $150; Vercel/API $50; small worker and object storage $50; AIDP usage $50; logs, backups and ancillary costs $50. Small test allowance $100. Assumes three users, roughly 1,000 questions a month and one heavy job at a time. Labor, taxes, enterprise SSO, private networking and dedicated model servers are excluded until quoted.

### Website example: cost visibility

The Run a test screen illustrates job sizing and cost visibility. Its sample figures are not a provider quote or actual spend.

### What the pilot budget covers

Proposed flow for this section.

## Decisions before starting

### Decisions we need

Each stage needs a few decisions before it can start. None of them block the pilot from being built with sample data today.

### Now

- Approval to use internal data in the pilot

- The names of the first three people

### What approval unlocks

Begin with sample data until internal-data handling is approved. Limit access to the three named pilot users, rather than allowing everyone with a company email address. Confirm who owns the hosting account, who can approve a test, and who responds if the budget or access checks fail.

### What must be decided first

Proposed flow for this section.

## Stage 2: Team

### Stage 2: the team uses it

Once the pilot works, the next step is trust. The team needs it on a company account, with company sign-in, and with our real documents inside. We add people a few at a time, so problems show up while they are still small.

### Goal

Move from a demo to a tool our team relies on every week.

### What changes for everyday users

The existing Overview, Ask, Find proof, Run a test and Proof pack flow stays recognizable. Company hosting, managed identity, permission-aware sources and operational ownership turn it into a shared team service.

### From pilot to a team tool

Proposed flow for this section.

Website example: the team overview. Simulation only; sample activity and statuses.

## Team scope & success

### What changes

- Move to a company hosting account that IT approves

- Company sign-in for everyone on the team

- Load our real internal documents

- Add more people, a few at a time

### New pieces

- Approved ingestion for benchmark JSON, CSV and report files. Native Workflows and S3/PDF ingestion remain conditional on verified prerequisites.

- Roles: viewer, test runner, reviewer, admin

- Budget alerts for the whole team

### Done when

- The team uses it every week

- Repeat questions are answered without a new test

- Monthly cost stays inside the budget

### How documents stay useful

Each source needs an owner, a checked date and an access rule. Loading a document should not make it visible to every user. Show when an import is waiting, running or failed so someone can recover it without guessing. Native S3 and Workflow readiness must be confirmed before promising that route.

### How a document becomes evidence

Proposed flow for this section.

## Team cost & decisions

### Team

Stage 2 has no approved numeric quote. Start from the $450 pilot planning envelope, then price added users, managed identity, retention, indexes, concurrency and support from measured usage. Do not present the pilot allocation as a team-scale price.

### Before Stage 2

- Company hosting account and sign-in

- Confirm production S3 permissions and attributable billing exports; benchmark upload access already works.

### What IT needs to confirm

Confirm the approved hosting platform, identity provider, data region, retention policy and network access. Then size the service from measured usage. Separate the steady monthly hosting cost from model calls and benchmark jobs, with an owner for each budget alert.

### How IT shapes the team budget

Proposed flow for this section.

## Stage 3: Field

### Stage 3: the field uses it

The real payoff is in front of customers. Sales engineers and account teams should be able to find an approved, dated answer in minutes instead of waiting on a reply. Nothing reaches a customer without a reviewer, and anything that names a competitor gets a legal check first.

### Goal

Help sales engineers and account teams answer customers faster.

### What a sales engineer would see

A searchable library of approved answers with sources, a checked date and limits on the claim. The sales engineer can use the approved wording or request a new test. An external link exposes only the reviewed result, not the internal workspace.

## Field scope & success

### What changes

- Approved answers become ready to share with customers

- A reviewer signs off on every external answer

- Legal reviews anything that names a competitor

### New pieces

- Answer library of approved, dated answers

- Public results page published through the web team

- Feedback from the field on which answers helped

### Done when

- Field teams find approved answers on their own

- Every external answer has a reviewer and a date

- Fewer questions come back to our team

### How sharing works

Keep a draft internal until a reviewer approves the specific wording and evidence. Record who approved it and when. If a source or result changes, flag the published answer for review instead of silently presenting old evidence as current.

### From field question to approved answer

Proposed flow for this section.

## Review & decisions

### Before Stage 3

- Who reviews external answers

- Legal guidance on competitor results

### Who owns the decision

Name a reviewer for technical accuracy and a publishing owner for external pages. Agree when legal review is needed for competitor claims. Give published answers a review date and a way to withdraw or replace an outdated result.

### Website example: finding evidence for review

Find proof shows the evidence library and its sample filters. A real review and publication process still needs implementation and testing.

### Who approves what

Proposed flow for this section.

### Field cost assumptions

Stage 3 adds review time, publishing, external traffic and retention. No numeric quote is established. The reviewer and web team must approve the public surface and its budget; internal source data stays private.

## Stage 4: Scale

### Stage 4: scale and proof

By now people rely on the answers, so the proof behind them has to hold up at real scale. Large performance tests move to their own environment, so they never slow down the everyday tool. Every claim we make should link to a test anyone can rerun.

### Goal

Back every answer with tests at real scale.

### Where large tests run

Everyday questions continue on the application environment. Large performance tests use a separate, temporary environment so the test does not distort the experience for other users. Each run keeps its dataset, settings and results together, making comparisons easier to reproduce.

### Keep large tests away from daily use

Proposed flow for this section.

Website example: choosing a test in the Performance Hub. Simulation only; these options are not proof that every test is implemented.

## Scale scope & success

### What changes

- A separate environment for large performance tests

- Choose dataset size from the question being tested. Freeze the exact corpus and coverage; price every larger workload separately instead of extrapolating latency from a smaller run.

- Characterize the AI Functions errors under heavy load and document supported operating limits.

### New pieces

- Test library anyone on the team can rerun with one click

- Cost per test shown before it starts

- Model comparison: small and larger models on the same questions

### Done when

- Each claim we make links to a test we ran

- Large tests never slow down the everyday tool

- Results are repeatable by anyone on the team

### How to compare fairly

Freeze the questions, data and scoring before the run. Change one setting at a time when testing a suspected improvement. Report speed, answer quality, errors and cost together. If the service reaches a limit, publish the limit rather than promising it will be fixed.

### One fair comparison at a time

Proposed flow for this section.

## Large-test costs

### Large tests

Priced one at a time, with their own cap, before they run.

### What gets priced before launch

Estimate cluster hours, data loading, embeddings, model calls, grading and storage before starting. Show the spending limit and planned shutdown time with the job. Report measured usage separately from allowances and estimates, and verify temporary resources are removed afterward.

### Control the cost of a large test

Proposed flow for this section.

### Cost model

Per-run estimate = target and worker hourly rates × active hours, plus loading, embeddings, model and judge tokens, storage, network transfer and teardown margin. The proposed pilot job cap is $25; larger runs need their own approved cap. Never copy a simulated node price into a quote.

## Trust & operations

### How we keep it honest

A tool like this is only useful if people trust it. That means being clear about what was tested, what was not, and when an answer was last checked.

### Every test

- Fixed questions and data, saved before it runs

- Failures are kept, never hidden

- Costs are labelled as estimate or billed

### Every answer

- Shows where it came from

- Says when it does not know

- Carries the date it was checked

### Every release

- Three people try it before more people get it

- Anything shared outside is reviewed first

### Risks and how we handle them

### Too much load

One heavy job runs at a time on isolated resources. Interactive questions have separate admission limits; queueing behavior must be measured before promising a response time.

### Cost surprises

Every test is priced and capped before it starts. Missing costs show as unknown, never as zero.

### Wrong answers

Every answer shows its sources, a reviewer approves anything shared, and the agent says "I don't know" when the evidence is missing.

### Repeat work

Every test has a fingerprint. If the same test already ran, we reuse the saved result instead of paying for it again.

### What users see when something goes wrong

Show a plain status such as Waiting, Running, Paused or Failed, with the last saved step and the next action. Keep partial results and error details for review. Unknown cost stays unknown. Access and spending checks belong in application code, not only in a model instruction.

### What happens when a job stalls

Proposed flow for this section.



---

# 1. Plan and current status

Performance Hub helps a sales engineer answer a buyer's performance question using evidence another person can inspect and reproduce. It organizes results by workload and conditions, rather than presenting a single winner or a context-free benchmark number.

## Documented browser-demo snapshot

As described in the December 11, 2026 source briefing, the React demo supports evidence cards, questions, sample run history and local imports. Add Results accepts YCSB output, VectorDBBench JSON and Hub JSON and saves imported records in the browser as internal evidence. Related material is ranked locally. A seeded simulator generates example runs. Published references retain their original source and scope.

A same-day review by the package owner additionally observed the live UI labelled “Simulation only,” sample data and no AI calls. This confirms the interface disclosure, not hidden backend capability. This skill author has not independently retested that deployed interface. Production sign-in, shared persistence, remote benchmark workers and paid inference are not established by the supplied source. Browser imports are not evidence that another teammate can retrieve the same records.

## Proposed delivery stages

| Stage | Purpose | Exit evidence |
|---|---|---|
| 1. Pilot | Three named users, John's Vercel, one shared evidence workflow and bounded job | Sourced answers, access checks, raw artifacts, cost limits and cleanup |
| 2. Team | Company-approved hosting, identity and real approved sources | Weekly team use, valid reuse and measured monthly cost |
| 3. Field | Selected reviewed results through company publishing | Exact version, reviewer, date and no private-data exposure |
| 4. Scale | Larger reproducible tests on isolated temporary targets | Frozen workloads, repeatability, per-run costs and cleanup |

These are proposed rollout stages, not completed deployments or a promised four-week delivery. The current browser simulation precedes Stage 1. Read [hosting by stage](references/11-hosting-by-stage.md) for account ownership, migration and the IT-dependent fallback.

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

Before a pilot, decide the monthly envelope, per-job limit, simultaneous-job limit, retention period, cleanup deadline and owner of overruns. The proposed pilot is three users, one heavy job at a time and a $25 per-job cap within the $450 monthly planning envelope. These still need approval of an actual configuration quote. Team and Field costs depend on IT and publishing choices; Scale is quoted per run. None inherits an unlimited pilot allowance.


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

## Four-stage rollout

Pilot, Team, Field and Scale are the rollout stages. The steps below describe implementation within that progression, not a second competing roadmap. Stage 1 begins on John’s Vercel account; Stage 2 moves to company-approved hosting after IT confirms the platform. Later-stage costs require separate quotes.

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


---

# Hosting by stage

We start the pilot on John’s Vercel account so three named people can try the workflow. If the pilot proves useful, we move ownership and operations to a Couchbase-approved company environment. IT has not yet confirmed the company hosting platform, so the destinations below are proposed rather than already connected.

## Today: the browser demo

- Vercel serves the existing website with sample data and simulated runs. This does not establish a shared production backend or real benchmark execution.

## Stage 1: the pilot

Use John’s Vercel account for the website and private API, subject to approval for any internal data. Keep the first implementation small and easy to move.

- Website and API: John’s Vercel project, server-side secrets and access restricted to three named pilot users.

- Data and AI: a dedicated Capella evidence store with the selected AIDP services, scoped credentials and a verified network connection.

- Test execution: a durable worker in an approved AWS account, with isolated temporary test targets and scoped artifact storage. Long tests do not depend on a browser or a single Vercel request staying open.

- Cost: the $450 monthly planning envelope covers $350 operations and $100 small tests. It is not a quote. Price the actual configuration before creating paid services.

## Stage 2: company-owned team service

Ask IT which hosting, identity, cloud account and support standards Couchbase already uses. Move to those approved systems while keeping the familiar interface and evidence records.

- Preferred route: a company-owned Vercel team if IT approves it; transfer the project, domain, billing and operational ownership.

- Alternative route: deploy the frontend and backend on IT’s approved application platform. That might be an existing AWS service or another company standard; no specific platform is confirmed.

- Company controls: managed sign-in, role groups, secrets, network access, monitoring, backups and retention. Keep Capella and AIDP in approved company accounts and regions.

- Migration check: verify login, scoped data access, citations, job recovery and budget enforcement on the new deployment before switching users. Reprice hosting and usage for the team.

## Stage 3: reviewed field access

The internal workspace stays private. Only selected, approved result versions reach an external page managed through the company’s publishing process.

- Host public results through the web team’s approved destination. Do not expose the internal API, raw artifacts or credentials.

- Assign a reviewer, publishing owner and review date. Price external traffic and retention separately before enabling them.

## Stage 4: larger isolated tests

Keep everyday Hub traffic on the shared service. Run larger benchmarks in their own temporary environments so test load does not distort normal usage.

- Create only approved test resources with a per-run quote, budget reservation, workload definition and shutdown deadline.

- Export raw evidence, verify cleanup and return the reviewed result to the shared library. More concurrent tests require separate capacity and approval.

## If company hosting is not decided yet

Continue only the approved, limited pilot on John’s Vercel account using approved data. Do not expand it into a team production service by default. Keep deployment configuration portable, confirm a company owner and compare IT-approved alternatives before migration.

## What we need from IT

- Approved hosting platform and company account owner.

- Identity provider and groups; region, retention and network requirements.

- Permission to use internal evidence; billing visibility and operational support owner.