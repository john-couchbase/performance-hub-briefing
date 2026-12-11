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
