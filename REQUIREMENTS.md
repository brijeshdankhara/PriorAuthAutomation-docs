# Requirements Extraction — Prior Authorization Platform

Derived from [BRD.md](./BRD.md) (v1 draft, July 2026), plus decisions made during kickoff on 2026-07-06.

## 1. Kickoff Decisions (supersede/resolve BRD assumptions)

| Area | Decision |
|---|---|
| Stack | TypeScript full-stack — Node.js backend, React frontend, Postgres |
| AI provider | AWS Bedrock (confirms BRD assumption A-4) |
| Initial data | Synthetic prescriptions, patient charts, and payer coverage documents — no real PHI in beta. This relaxes the BAA-before-first-use constraint (C-1) for the build/beta phase, but the system must still be architected as if PHI is flowing from day one, since retrofitting encryption/audit/isolation later is far more expensive than building it in. |
| Pilot practices / payer set | Not yet chosen. MVP will target a small illustrative set (e.g., 2-3 drugs, 1-2 payers) built for easy extension. |
| E-fax vendor | Not yet chosen — intake layer must abstract the fax provider. |
| Repo layout | Multiple repos, prefixed `PriorAuthAutomation-`: `-docs`, `-infra` (CDK), `-backend`, `-frontend`. |

## 2. Functional Requirements (from BRD §7, traced)

### Intake & Workflow
- FR-1 (BR-1): Accept prescriptions + clinical docs via secure web upload and e-fax.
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

## 5. Open Questions / Gaps Carried Forward

These don't block architecture, but need answers before the criteria library and pilot scope are finalized:

1. BRD requirement numbering has gaps (no BR-13, A-1, C-2, C-4) — confirm nothing was meant to be there.
2. Who curates the initial payer-criteria library, and from what source documents (public formulary/policy bulletins per A-2)? Is this manual, licensed, or AI-assisted extraction?
3. What's the target set of drugs/payers for the synthetic MVP build? (To be decided before criteria library work starts.)
4. E-fax vendor selection (Sfax, SRFax, Twilio, etc.) — needed before intake integration work, not before architecture.
5. Pricing model (per-provider vs. per-PA vs. tiered) is explicitly subject to AKS/FMV legal review (§12) — not an engineering concern but flagged so it doesn't get baked into billing architecture prematurely.
