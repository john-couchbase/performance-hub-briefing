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
