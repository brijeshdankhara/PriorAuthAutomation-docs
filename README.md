# PriorAuthAutomation-docs

> Part of a 4-repo portfolio project: [infra](https://github.com/brijeshdankhara/PriorAuthAutomation-infra) · [backend](https://github.com/brijeshdankhara/PriorAuthAutomation-backend) · [frontend](https://github.com/brijeshdankhara/PriorAuthAutomation-frontend) · **docs** (this repo)
>
> This is a portfolio/demo project (synthetic data only, no real patients or providers). Live demo: `www.brijeshdankhara.com/auto-pa-test`.

Design docs and demo materials for an AI-assisted prior-authorization (PA) platform: it reviews a submitted PA request's clinical documentation against a payer's published criteria for a drug, produces a citation-backed determination per criterion, and routes the overall outcome to a human reviewer — approve, or a full manual review if anything is indeterminate or evidence is missing. A separate agent helps a curator turn a payer's policy PDF into that published criteria checklist in the first place.

## Reading order

1. **[BRD.md](BRD.md)** — the business requirements: what problem this solves, for whom, and why
2. **[REQUIREMENTS.md](REQUIREMENTS.md)** — the functional requirements (FR-1..FR-15) the system is built against
3. **[ARCHITECTURE.md](ARCHITECTURE.md)** — the technical design: why two agents instead of one, why per-request evaluation is a deterministic lookup rather than RAG (retrieval is used only in criteria authoring, never in per-request evaluation), where each agent actually runs as an AWS resource, and the Beta/Prod stage model
4. **[DATA_MODEL.md](DATA_MODEL.md)** — the core entities and how tenancy (row-level security by practice) works
5. **[DEMO_DRUGS.md](DEMO_DRUGS.md)** — the five demo drugs and the real (if synthetic-patient) payer policy each one's criteria set is drawn from
6. **[DEMO.md](DEMO.md)** — a click-through script for running the live demo end-to-end
7. **[PROMOTION.md](PROMOTION.md)** — the standing Beta→Prod procedure: how a change (code or reference/criteria data) moves from Beta, where it's built and verified, to Prod, which is what the public demo actually points at

## Demo artifacts (`demo-artifacts/`)

- `source-policies/` — the real payer policy PDFs (Cigna PA policies for the five demo drugs) that the criteria-authoring agent actually drafted checklists from
- `repatha_chart.pdf` / `repatha_pa_package.json` — a synthetic patient chart and PA package used in the walkthrough in `DEMO.md`

All patient/provider data referenced anywhere in this project is synthetic. The payer policy documents are real, publicly published policies used only as source material for the criteria-authoring agent.
