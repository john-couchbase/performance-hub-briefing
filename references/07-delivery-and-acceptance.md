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
