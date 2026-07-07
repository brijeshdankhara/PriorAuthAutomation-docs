# Data Model

This describes the core database tables (Postgres, via Aurora Serverless v2) and what each one is for. See [ARCHITECTURE.md](./ARCHITECTURE.md) for how these get used in the request flow.

Two general rules that apply across all of these:
- Every table that holds practice-specific data has a `tenant_id` column, and the database enforces that a request for one tenant can never see another tenant's rows (row-level security).
- Nothing is ever hard-deleted. Old versions and past actions are kept, because being able to reconstruct "why did this case turn out this way, and under what rules" is a core requirement, not an afterthought.

## Identity & tenancy

**`practice`** — a medical practice (a "tenant" in the system). Fields: id, name, status.

**`user_account`** — a person who can log in. Tied to their Cognito identity. Fields: id, cognito_sub, email, status. Not tenant-scoped itself — the same person could belong to more than one practice.

**`practice_membership`** — links a user to a practice with a role (`provider`, `staff`, or `admin`). This is what actually controls what a logged-in user can see and do, separate from their login identity — so access can be revoked instantly by removing this row, without waiting on anything token-related.

## The PA request itself

**`pa_request`** — one prior-authorization case. Fields: id, tenant_id, which drug/plan/diagnosis it's for, which criteria checklist version was applied, status (e.g. intake received → evaluating → pending review → approved/edited/overridden), whether it was forced into full manual review, and the final outcome (ready to submit / gap identified / likely not coverable).

**`document`** — an uploaded file (prescription, chart notes) tied to a `pa_request`. Fields: id, tenant_id, where it's stored in S3, file type, page count.

**`document_extraction`** — the text Textract pulled out of a document, per page, including where on the page it was found (so a later citation can point to a specific spot, not just "somewhere in this file").

## The rulebook (criteria library)

**`drug`**, **`payer_plan`**, **`diagnosis`** — reference data. Not tenant-specific; a drug or an insurance plan isn't owned by one practice.

**`criteria_set`** — one version of the checklist of requirements for a specific (drug, plan, diagnosis) combination. Has a status (`draft` while a curator is still reviewing it, `active` once published, `superseded` once a newer version replaces it) and an effective date. Old versions are kept forever — if a plan's rules change, we don't overwrite anything, we publish a new version, so a past decision can always be traced back to the exact rules that applied at the time.

**`criterion`** — one specific requirement within a `criteria_set` (e.g., "patient must have tried and failed generic X for 30 days," or "LDL must be above Y after a statin trial"). If it was drafted by the Criteria-Authoring Agent, it also references the source passage in the policy document it came from.

## Evaluation results

**`criterion_evaluation`** — the AI agent's judgment on one `criterion` for one `pa_request`: met / not met / indeterminate, a confidence level, the specific citation (which document, which page/passage) backing that judgment, and which AI model/agent version produced it (so we can always say which version of the AI made a given historical call, not just "the AI" in the abstract).

**`review_action`** — a record of a human reviewing a case: approve, edit, or override, what specifically they changed, and why. This never overwrites a `criterion_evaluation` in place — it's a new row that says what a human did about it, so the AI's original judgment and the human's decision are both preserved.

## Audit trail

**`audit_event`** — the permanent, append-only log. Every meaningful thing that happens (document uploaded, criteria resolved, AI judgment made, human review action, criteria set published) gets a row here: what happened, who or what did it (a person, or the system/AI), and when. The database itself is configured so this table can only ever have rows added to it — not edited or deleted — so it's a trustworthy record, not just a convention that the application code happens to follow.

## Retrieval index (for the rule-authoring agent)

**`policy_document`** — a payer policy PDF a curator has uploaded.

**`policy_document_chunk`** — a small passage of that PDF, along with its location (for citations) and a vector embedding used for semantic search. This is the one place vector-based retrieval is used in the whole system — for helping a curator find relevant passages while drafting a `criteria_set`, never for the per-request evaluation itself.
