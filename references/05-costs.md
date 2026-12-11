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
