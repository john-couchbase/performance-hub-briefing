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
