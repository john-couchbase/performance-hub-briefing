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

These are proposed rollout stages, not completed deployments or a promised four-week delivery. The current browser simulation precedes Stage 1. Read [hosting by stage](11-hosting-by-stage.md) for account ownership, migration and the IT-dependent fallback.

## Scope and ownership

Sales engineers frame the buyer question and find comparable evidence. Benchmark owners maintain workload definitions and raw results. Reviewers approve exact claims and their audience. Application owners maintain access, budget and job controls. Assign these responsibilities explicitly; this document does not name people or grant permissions.

Performance Hub is separate from Compete. It can supply an approved measured result to a competitive discussion, but does not inherit Compete's status, budget, deployment or claims.
