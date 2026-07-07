# Requirements Extraction — Prior Authorization Platform

Derived from [BRD.md](./BRD.md) (v1 draft, July 2026), plus decisions made during kickoff on 2026-07-06 and a subsequent scope revision on 2026-07-07 (this platform is a portfolio/demo build, not a commercial launch — see [ARCHITECTURE.md](./ARCHITECTURE.md)).

## 1. Decisions (supersede/resolve BRD assumptions)

| Area | Decision |
|---|---|
| Purpose | Portfolio/demonstration build, not a commercial product. No real practices, no real PHI, no pricing/billing work. |
| Stack | Python backend + infrastructure (serverless: Lambda, Step Functions, Bedrock AgentCore), React + TypeScript frontend, Postgres (Aurora Serverless v2) |
| AI provider | AWS Bedrock, via Bedrock AgentCore-hosted agents (confirms BRD assumption A-4) |
| Initial data | Synthetic patient documents (prescriptions, charts) paired with real, publicly available payer policy documents for the criteria library — no real PHI ever. System is still architected as if PHI is flowing (encryption, RLS, audit trail), since that rigor is part of the point of the demo. |
| Demo drug/payer set | 5 drugs chosen for variety of criterion type — see [DEMO_DRUGS.md](./DEMO_DRUGS.md) |
| Intake | Secure web upload only. E-fax is out of scope entirely (not deferred). |
| Repo layout | Multiple repos, prefixed `PriorAuthAutomation-`: `-docs`, `-infra` (CDK, Python), `-backend` (Python), `-frontend` (React/TS). |
| Environments | Two stages, `Beta` and `Prod`, as independent CloudFormation stacks in one AWS account. |

## 2. Functional Requirements (from BRD §7, traced)

### Intake & Workflow
- FR-1 (BR-1, revised): Accept prescriptions + clinical docs via secure web upload. (E-fax dropped from scope — see decisions above.)
- FR-2 (BR-2): Unified work queue — all PA requests, with status, age, priority.
- FR-3 (BR-3): Multiple roles per practice (provider, staff, admin) with RBAC.

### Criteria Evaluation & Explanation
- FR-4 (BR-4): Resolve applicable payer criteria for a given (drug, plan, diagnosis) tuple.
- FR-5 (BR-5): Evaluate submitted documentation per-criterion → met / not met / indeterminate.
- FR-6 (BR-6): Every determination includes a plain-language explanation citing the specific criterion + specific evidence (or absence of it).
- FR-7 (BR-7): No AI output is ever presented as final — human review gate is mandatory before external use.
- FR-8 (BR-8): On unmet criteria, state the specific gap + recommended remediation.
- FR-9: Three canonical outcomes per request: **Ready to submit**, **Gap identified**, **Likely not coverable** (with alternatives surfaced).

### Audit, Compliance & Data Handling
- FR-10 (BR-9): PHI encrypted in transit + at rest; access logged; BAA-eligible infra.
- FR-11 (BR-10): Immutable audit trail — inputs, AI outputs, human edits, final dispositions.
- FR-12 (BR-11): BAAs with each practice; subprocessors (cloud, AI vendors) BAA-covered.
- FR-13 (BR-12): Strict per-practice tenant isolation (multi-tenant, logically separated).

### Reporting
- FR-14 (BR-14): Practice dashboard — PA volume, status aging, turnaround time, gap/denial reasons, payer patterns.
- FR-15 (BR-15): Operator-level anonymized/aggregate metrics for model + criteria-library improvement.

## 3. Non-Functional Requirements

- NFR-1: Human review time < 10 min median per PA (BO-1 / success metric).
- NFR-2: Same-day submission-ready rate > 90% (BO-2).
- NFR-3: Criteria-evaluation agreement with human expert > 90% on eval set (accuracy gate before any criteria set goes live, per Risk table).
- NFR-4: Low-confidence AI evaluations route to full manual review (confidence thresholding, per Risk mitigation).
- NFR-5: Criteria library is versioned with effective dates; staleness is flagged in UI (Risk mitigation, C-5).
- NFR-6: HIPAA-compliant infra, BAA-ready, from first real-PHI usage (C-1) — architecturally required even while running on synthetic data.

## 4. Explicit Out of Scope (Phase 1)

- Medical-benefit PAs (procedures, imaging, DME)
- Direct ePA submission (CoverMyMeds/Surescripts) — Phase 2
- Direct EHR integration (HL7/FHIR) — Phase 2
- Autonomous submission without human review — excluded in **all** phases, not just Phase 1
- Clinical decision support / therapy recommendations
- Patient-facing application

## 5. Open Questions — Resolved

1. BRD requirement numbering gaps (no BR-13, A-1, C-2, C-4) — confirmed to be harmless gaps, nothing was meant to be there.
2. Criteria library curation — handled by an AI agent (the Criteria-Authoring Agent) that drafts checklist items from uploaded real policy PDFs via retrieval, always reviewed and published by a human before use. See [ARCHITECTURE.md](./ARCHITECTURE.md).
3. Target drug/payer set for the demo — 5 drugs, see [DEMO_DRUGS.md](./DEMO_DRUGS.md).
4. E-fax — dropped from scope entirely, not deferred.
5. Pricing model — out of scope entirely; this is a portfolio/demo build, not a commercial product, so AKS/FMV pricing considerations from BRD §12 don't apply.
