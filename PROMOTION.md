# Beta → Prod promotion procedure

Beta and Prod are structurally identical infrastructure (same CDK code in `PriorAuthAutomation-infra`, `stage_name` parameterized) deployed as separate stacks in the same AWS account — not a copy of Beta, a second real environment. The standing rule going forward: **every change lands in Beta first, gets verified there, then gets promoted to Prod.** Nothing is deployed to Prod that wasn't already running in Beta.

## 1. Code changes (infra, backend, frontend)

1. Make the change, deploy the affected stack(s) to Beta only:
   ```
   cdk deploy PriorAuth-Beta/<StackName>
   ```
2. Verify it in Beta — through the actual UI/API against Beta's live resources, not just a code read. (Every feature in this project was verified this way before being considered done.)
3. Once verified, deploy the identical stack(s) to Prod:
   ```
   cdk deploy PriorAuth-Prod/<StackName>
   ```
4. Spot-check the same thing against Prod.

Frontend changes: Vercel builds from whichever branch/commit is connected to the Vercel project. There's no separate "Beta frontend" deployment today — the frontend is developed and manually checked against the local dev server (pointed at Beta) before a change is pushed to the branch Vercel deploys, which serves Prod.

## 2. Reference and criteria data

Reference data (`drug`, `payer_plan`, `diagnosis`) and criteria (`criteria_set`, `criterion`) are **not** copied byte-for-byte between databases — Beta and Prod are separate Aurora clusters with independently-generated UUIDs for every row. Moving data means:

1. **Reference data**: seeded independently in each environment via `scripts/seed_reference_data.py` (same drugs/plans/diagnoses, different primary keys).
2. **Criteria**: authored and reviewed in Beta first — the curator runs the criteria-authoring agent against Beta (this is also where the costly Textract + Bedrock authoring pipeline runs), reviews the draft, and publishes it (`status: draft → active`).
3. Once published in Beta, run `PriorAuthAutomation-backend/scripts/promote_criteria_to_prod.py` with **both** Beta's and Prod's Aurora connection details in the environment (e.g. `source scripts/beta_env.sh && source scripts/prod_env.sh` — sourcing both this way keeps Beta's ARNs available under `BETA_AURORA_CLUSTER_ARN`/`BETA_AURORA_SECRET_ARN` while Prod's `AURORA_CLUSTER_ARN`/`AURORA_SECRET_ARN` are what's live from the second source). The script:
   - reads every `criteria_set` with `status = 'active'` from Beta, plus its `criterion` rows
   - matches each one's `drug`/`payer_plan`/`diagnosis` to Prod's rows **by natural key** (name/code), never by copying the Beta UUID directly, since the two databases don't share primary keys
   - skips (with a printed message) anything whose drug/payer-plan isn't yet seeded in Prod, or that already has an active criteria_set there
   - inserts fresh rows in Prod with `source_chunk_id`/`source_policy_document_id` set to `NULL` — the source policy PDF and its retrieval chunks intentionally stay Beta-only, since per-request evaluation never reads them (only the published `criterion` rows), so there's nothing evaluation-relevant to move
4. This never re-runs the authoring pipeline against Prod — authoring (and its AI/OCR cost) happens exactly once, in Beta.

## 3. First-time Prod stand-up (already done, kept here for reference)

The order that worked for standing Prod up from nothing:

1. Deploy `Network` → `Data` → `Identity` → `AgentCore` → `Compute` → `Edge`, in that order (each depends on outputs from the ones before it — see `pipeline_stage.py`).
2. Seed Prod's reference data.
3. Promote Beta's published criteria (step 2 above).
4. Seed Prod's demo practice + an admin Cognito user.
5. Run the real demo scenarios (upload → Step Functions → AgentCore evaluation → dashboard) against Prod directly, so Prod's data is genuinely evaluated, not copied rows with dangling references to things that only exist in Beta (S3 objects, Textract output).
