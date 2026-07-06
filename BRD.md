# Business Requirements Document (BRD)
## AI-Powered Prescription Prior-Authorization Platform

**Document Owner:** [B]
**Version:** Draft v1
**Date:** July 2026
**Status:** For review

---

## 1. Executive Summary

Prior authorization (PA) is one of the highest-friction administrative processes in US outpatient care. Small and medium physician practices lack the dedicated staff that large health systems use to manage PA volume, resulting in delayed therapy starts, abandoned prescriptions, staff burnout, and lost revenue.

This document defines the business requirements for an AI-powered platform that automates the preparation, submission-readiness, and tracking of prescription prior authorizations for small/medium physician practices (1–15 providers). The platform ingests a prescription and supporting clinical documentation, evaluates it against payer formulary and medical-necessity criteria, and produces either a submission-ready PA package or a clear explanation of what is missing — with every determination traceable to the specific payer rule applied.

**Positioning note:** The system prepares and supports PA decisions; it does not replace payer adjudication or clinical judgment. All outputs are human-reviewed before submission. This framing matters both for market trust and regulatory posture.

---

## 2. Business Objectives

| # | Objective | Measure |
|---|---|---|
| BO-1 | Reduce staff time spent per PA request | From industry-typical ~20–40 min manual effort per PA to under 10 min of human review time |
| BO-2 | Reduce PA turnaround time (Rx received → submission-ready) | Same-day package preparation for >90% of requests |
| BO-3 | Reduce PA-related prescription abandonment | Measurable drop in "never submitted / never picked up" rate at pilot practices |
| BO-4 | Improve first-pass approval rate | Fewer denials caused by missing documentation or unmet step-therapy criteria |
| BO-5 | Create a recurring-revenue SaaS/service business | Pilot → paid conversion; per-provider or per-PA pricing validated |

---

## 3. Problem Statement

**Current state (small/medium practices):**
- PA requests arrive via fax, portal, phone, and e-prescribing rejections, with no unified queue
- Staff manually locate payer criteria (which vary by plan, drug, and state), gather chart documentation, and complete payer-specific forms
- Criteria knowledge lives in individual staff members' heads; turnover destroys it
- Denials for administrative reasons (missing documentation, unmet step-therapy proof) are common and largely preventable
- Practices have no visibility into PA status, aging, or denial patterns

**Consequences:**
- Delayed patient therapy starts and treatment abandonment
- Provider and staff time diverted from clinical work
- Revenue leakage from abandoned prescriptions and unbilled follow-up
- Patient dissatisfaction and attrition

---

## 4. Proposed Solution (Business View)

A platform that:
1. **Ingests** prescriptions and supporting documents (uploaded PDFs/images)
2. **Identifies** the applicable payer criteria for the drug + plan + diagnosis combination
3. **Evaluates** the clinical documentation against those criteria automatically
4. **Produces** one of three outcomes, each with a plain-language, rule-cited explanation:
   - **Ready to submit** — complete PA package assembled
   - **Gap identified** — specific missing documentation or unmet criterion, with recommended next step for the practice
   - **Likely not coverable** — criterion cannot be met (e.g., non-formulary with no exception pathway), with alternatives surfaced
5. **Tracks** every request through its lifecycle with a full audit trail
6. **Reports** practice-level analytics: volume, turnaround, denial reasons, payer patterns

---

## 5. Stakeholders

| Stakeholder | Interest / Role |
|---|---|
| Practice physicians | Faster therapy starts, less administrative burden, final clinical accountability |
| Practice admin / MA / PA coordinators | Primary daily users; queue management and review |
| Practice owners / office managers | ROI, staffing leverage, reporting |
| Patients | Faster access to therapy (indirect beneficiary) |
| Payers / PBMs | Recipients of PA submissions (external; not customers) |
| Platform operator (the business) | Product, compliance, support |
| Legal/compliance counsel | HIPAA, Anti-Kickback Statute, state CPOM considerations |

---

## 6. Scope

### 6.1 In scope (Phase 1)
- Prescription drug prior authorizations (pharmacy benefit), outpatient setting
- Document intake via secure upload and e-fax
- Criteria evaluation for an initial payer/drug coverage set (top drugs by PA volume in pilot practices' payer mix)
- Human-in-the-loop review queue with approve/edit/override
- Explanation and citation for every determination
- Audit trail and basic practice analytics
- HIPAA-compliant infrastructure (BAA-ready), role-based access

### 6.2 Out of scope (Phase 1)
- Medical benefit PAs (procedures, imaging, DME)
- Direct electronic submission to payers (ePA integration, e.g., CoverMyMeds/Surescripts) — Phase 2
- Direct EHR integrations (HL7/FHIR) — Phase 2; Phase 1 uses upload/e-fax
- Autonomous submission without human review — explicitly excluded in all phases
- Clinical decision support / therapy recommendations
- Patient-facing application

### 6.3 Phase 2 candidates
- ePA network integration for direct submission
- FHIR-based EHR integration (aligning with CMS interoperability and ePA regulatory direction)
- Medical benefit PA expansion
- Appeals support (denial letter analysis → appeal package drafting)

---

## 7. Business Requirements

### 7.1 Intake & workflow
- BR-1: The system shall accept prescription and clinical documents via secure web upload and e-fax ingestion
- BR-2: The system shall maintain a unified work queue showing all PA requests with status, age, and priority
- BR-3: The system shall support multiple user roles per practice (provider, staff, admin) with role-based permissions

### 7.2 Criteria evaluation & explanation
- BR-4: The system shall determine applicable payer criteria for a given drug, plan, and diagnosis
- BR-5: The system shall evaluate submitted documentation against each criterion and classify each as met / not met / indeterminate
- BR-6: Every determination shall include a plain-language explanation citing the specific criterion and the specific evidence (or its absence)
- BR-7: The system shall never present an AI determination as final; all outputs require human review before any external use
- BR-8: When criteria are unmet, the system shall state the specific gap and recommended remediation (e.g., "document 30-day trial of generic X")

### 7.3 Audit, compliance & data handling
- BR-9: All PHI shall be encrypted in transit and at rest; access logged; infrastructure BAA-eligible
- BR-10: The system shall retain a complete, immutable audit trail of inputs, AI outputs, human edits, and final dispositions
- BR-11: The business shall execute BAAs with each practice; subprocessor agreements (cloud, AI vendors) shall be BAA-covered
- BR-12: Data shall be logically isolated per practice (multi-tenant with strict tenant separation)

### 7.4 Reporting
- BR-14: Practices shall have a dashboard: PA volume, status aging, turnaround time, gap/denial reasons, payer-level patterns
- BR-15: The platform operator shall have anonymized/aggregate operational metrics for model and criteria-library improvement

---

## 8. Success Metrics (Pilot)

| Metric | Target |
|---|---|
| Human review time per PA | < 10 minutes median |
| Same-day submission-ready rate | > 90% |
| Criteria-evaluation accuracy vs. human expert review | > 90% agreement on pilot case set |
| Documented gap → resubmission success | Track and report; establish baseline |

---

## 9. Assumptions

- A-2: Payer criteria for the initial drug set can be sourced from public formulary documents and plan policy bulletins, maintained as a curated internal library
- A-3: Phase 1 human-in-the-loop model is acceptable to practices as long as net time savings are real
- A-4: Cloud AI services used (e.g., AWS Bedrock) are available under BAA


## 10. Constraints

- C-1: HIPAA compliance is mandatory from first real-PHI usage — no pilot with real patient data before BAAs, access controls, and audit logging are in place
- C-3: No claim of payer approval prediction as a guarantee; marketing and UI language must reflect decision-support positioning
- C-5: Payer criteria change frequently; the criteria library requires an ongoing maintenance process (this is an operating cost, not a one-time build)

## 11. Risks

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| AI evaluation errors cause bad submissions | Medium | High | Mandatory human review; accuracy eval gate before any criteria set goes live; confidence thresholds route low-confidence cases to full manual |
| Criteria library staleness | High | Medium | Versioned criteria with effective dates; scheduled refresh cadence; flag stale criteria in UI |
| Regulatory exposure (AKS, HIPAA breach) | Low–Medium | Very High | Counsel review before commercial launch; BAA-covered stack; minimal PHI retention; security audit |


## 12. Cost-Benefit Snapshot (to validate in pilot)

**Practice-side value:** If a practice processes 100 PAs/month at ~30 min staff time each, that's ~50 staff-hours/month. Cutting review to 10 min saves ~33 hours/month — roughly $700–1,200/month in loaded staff cost, before counting recovered prescription revenue and reduced abandonment.

**Pricing hypotheses to test:** per-provider/month subscription vs. per-PA fee vs. tiered volume — subject to AKS/FMV review (flat administrative-service pricing is the safer structure than volume-linked incentives).

**Platform cost drivers:** cloud/AI inference (variable, low per-PA), criteria library maintenance (labor), compliance overhead (fixed), support (scales with practices).

---