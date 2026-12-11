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

