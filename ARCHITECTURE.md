# Architecture

## What this system does

Someone uploads a prescription plus supporting patient documents. The system figures out what a specific insurance plan requires to approve that drug, checks whether the uploaded documents satisfy each requirement, and shows a human reviewer a verdict — **ready to submit**, **gap identified** (something specific is missing), or **likely not coverable** — with a citation back to the exact rule and the exact evidence used. A human always approves before anything is final; the AI never has the last word.

This is a portfolio/demo build: no real patients, no real insurance submissions, no real PHI. It's built as if it *were* handling real patient data (encryption, access control, permanent audit logs) because that rigor is part of the point — but the data used is synthetic patient information paired with real, publicly published insurance policy documents. See [DEMO_DRUGS.md](./DEMO_DRUGS.md) for the 5 drugs used to demo it.

## The journey, step by step

1. **Upload.** A staff member uploads a prescription and chart notes through the website. Files land in S3 (cloud file storage). Web upload is the only intake path — no fax.
2. **Extraction.** Amazon Textract pulls the text out of the PDF/scan, including *where* on the page each piece of text is. That location matters later — it's what lets us point to the exact evidence, not just claim it exists.
3. **Rule lookup.** For a given (drug, plan, diagnosis), there's a specific, pre-written checklist of requirements, stored as structured rows in the database — **not** something the AI searches for at evaluation time. If the AI had to search raw policy text every time to find "the rule," it could grab the wrong paragraph — a wrong citation here is a real problem, not a minor accuracy issue. So criteria resolution is a deterministic database lookup, never a similarity search.
4. **Evaluation.** An AI agent, hosted on **Amazon Bedrock AgentCore** (AWS's managed runtime for multi-step AI agents), reads the extracted document text against each requirement and decides: met, not met, or indeterminate — always backed by a citation to a specific page/passage. A validation step confirms the cited spot actually exists in the document before it's shown to a human.
5. **Forced manual review on uncertainty.** Any indeterminate result, or any result below a confidence threshold, forces the whole case into full manual review. This is a hard rule in code, not a UI hint, and the threshold in effect at the time is logged.
6. **Human review.** A staff member approves, edits, or overrides the AI's suggested verdict. Whatever they decide is recorded.
7. **Audit trail.** Every step — document arrival, AI decision, human edit, timestamps — is written to a permanent, append-only log.
8. **Keeping the rulebook current.** A second, separate AI agent handles the *authoring* side: a curator uploads a payer policy PDF, the system finds the relevant passages via retrieval (this is the one place in the system that legitimately uses search-based retrieval, because a human reviews the draft before it becomes a real rule), and the agent drafts candidate checklist items with citations back to the source PDF. A curator reviews and publishes it before it's ever used in step 3. Same "AI proposes, human approves" pattern as the main flow, applied to rule-writing instead of rule-applying.

## Why these specific technology choices

| Choice | Why |
|---|---|
| Serverless (AWS Lambda, Step Functions) | Code only runs — and only costs money — when something actually happens. Right-sized for a low-traffic demo app; no server running 24/7. |
| Amazon Bedrock AgentCore | Managed hosting for the two AI agents (evaluation, authoring), so we're not building our own infrastructure for reliable multi-step AI reasoning. |
| Aurora Serverless v2 (Postgres) | Real Postgres, but scales down to near-zero cost when idle. Also hosts the vector search index (`pgvector`) used by the authoring agent's retrieval step. |
| Amazon SNS | An "announcement board" — when a document is uploaded or an evaluation finishes, it broadcasts that fact so other parts of the system react, instead of being tightly wired together. |
| Two stages, "Beta" and "Prod," one AWS account | Beta is where the app (including the review/approval workflow) gets built and exercised; Prod is the stable version. Kept in one account, separated by naming, to avoid the cost/complexity of separate accounts for a demo project. |
| Python (backend + infrastructure code) | One language for the API, the AI agents, and the cloud setup scripts. |
| React + TypeScript (frontend) | The website itself. A Python backend behind a React frontend is a common, easily understood split. |
| Row-level security (multi-tenant isolation) | Even with one demo tenant today, the data model assumes multiple medical practices could use this, and the database itself — not application code — guarantees one practice's data is invisible to another. |

## System components

- **Frontend** (`PriorAuthAutomation-frontend`): React + TypeScript + Vite. Work queue, request detail/review screen, criteria library viewer, basic dashboard. Talks to the backend over a REST API. Authentication via Amazon Cognito.
- **Backend** (`PriorAuthAutomation-backend`): Python. A FastAPI app (running on AWS Lambda via the Lambda Web Adapter) serves the REST API. Two AI agents — built with the Strands Agents SDK — run on Bedrock AgentCore Runtime: the **PA Evaluation Agent** and the **Criteria-Authoring Agent**. A Step Functions workflow orchestrates the multi-step evaluation pipeline (extract → look up rules → run agent → route by confidence → log outcome).
- **Infrastructure** (`PriorAuthAutomation-infra`): AWS CDK, written in Python. Defines the cloud resources — network, database, storage, identity, the AgentCore agents, the Lambda functions and Step Functions workflow, SNS topics, and the CloudFront/API Gateway edge. One CDK app produces two independent deployments: Beta and Prod, in the same AWS account.
- **Docs** (`PriorAuthAutomation-docs`): This document, the data model, requirements, and demo artifacts (sample input documents and generated PA packages, saved for portfolio purposes once the first working slice is built).

## Data flow for one evaluation, end to end

```
Web upload → S3 (raw file) → SNS "document uploaded"
   → Step Functions workflow starts:
       1. Textract extracts text + page locations
       2. Look up the active criteria checklist for (drug, plan, diagnosis)
       3. PA Evaluation Agent (on Bedrock AgentCore) judges each requirement,
          citing specific evidence; a validation step checks each citation is real
       4. Confidence check: any uncertain result forces full manual review
       5. Outcome computed: ready to submit / gap identified / likely not coverable
   → SNS "evaluation complete"
   → Review queue shows the case to a human
   → Human approves/edits/overrides → recorded
   → Every step above is written to the permanent audit log
```

The rule-authoring flow is separate and asynchronous — it's how the "checklist" used in step 2 above gets written and kept current, not something that runs per-request:

```
Curator uploads a policy PDF → S3 → ingested into a Bedrock Knowledge Base
   (chunked, embedded, stored in the same Postgres database via pgvector)
   → Curator asks the Criteria-Authoring Agent to draft rules for a drug/plan
   → Agent retrieves relevant passages and drafts checklist items with citations
   → Curator reviews, edits, and publishes → becomes the active checklist version
   → SNS "criteria set published"
```

## Multi-tenant isolation

All tenant-scoped data lives in one Postgres database with **row-level security**: every relevant table carries a `tenant_id` column, and the database itself refuses to return rows for any tenant other than the one set on the current request/job (`SET LOCAL app.current_tenant_id`, enforced by a Postgres policy, with the application's database role explicitly denied permission to bypass it). This is the actual enforcement mechanism, not just an application-level filter that could be forgotten in one code path.

## Human-in-the-loop, everywhere

Both AI agents — evaluation and authoring — follow the same rule: **AI proposes, a human disposes.** Nothing either agent produces is ever treated as final. This is enforced in code (confidence thresholds force manual review; drafts require explicit publish actions), not just described in the UI copy.
