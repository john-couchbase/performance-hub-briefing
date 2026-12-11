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
