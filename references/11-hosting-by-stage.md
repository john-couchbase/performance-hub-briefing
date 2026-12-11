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