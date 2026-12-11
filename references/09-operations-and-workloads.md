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
