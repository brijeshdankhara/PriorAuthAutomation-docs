# Running the browser demo

A click-through of the whole flow: sign in → create a PA request → upload a
patient chart → watch the AI evaluate it against the published Repatha
criteria → approve/edit/override as a human reviewer.

Everything runs against the live **Beta** AWS environment on synthetic data.

## Prerequisites (one-time)

The Beta stack is deployed and seeded (practice, demo user, reference data,
and the published Repatha criteria set). If starting fresh, see the seed
scripts under `PriorAuthAutomation-backend/scripts/`.

Generate the sample patient charts to upload:

```
cd PriorAuthAutomation-backend
uv run --group scripts python scripts/make_sample_charts.py
```

This writes three PDFs to `~/Downloads/priorauth-sample-charts/`:

| File | Expected outcome |
|---|---|
| `qualifies.pdf` | **ready to submit** — meets every criterion |
| `missing_statin.pdf` | **gap identified** — no statin trial documented |
| `ldl_too_low.pdf` | **likely not coverable** — LDL already below the threshold |

## Start the two servers

**Terminal 1 — API** (sources the Beta env, enables dev login, runs on :8000):

```
cd PriorAuthAutomation-backend
./scripts/run_demo_api.sh
```

**Terminal 2 — frontend** (Vite dev server on :5173):

```
cd PriorAuthAutomation-frontend
npm install   # first time only
npm run dev
```

Open http://localhost:5173.

## The walkthrough

1. **Sign in.** Email is prefilled (`demo-staff@priorauth.example.com`); the
   password is `DEMO_USER_PASSWORD` from `PriorAuthAutomation-backend/scripts/beta_env.sh`.
2. **Work Queue.** Existing requests are listed. Click **+ New PA request**.
3. **New request.** Repatha / demo plan / E78.00 are preselected. Choose one of
   the sample charts from `~/Downloads/priorauth-sample-charts/` and click
   **Upload & evaluate**. The chart uploads straight to encrypted S3, Textract
   extracts it, and the evaluation agent judges each criterion — about a minute.
4. **Review screen.** Each criterion shows the AI's determination
   (met / not met / indeterminate), a plain-language explanation, the quoted
   evidence it cited, and its confidence vs. the threshold. Try
   **Approve / Edit / Override** — nothing is final until you act.

Upload the three different charts to see the three different outcomes.

## Notes

- **Aurora cold start.** The database scales to zero when idle (a deliberate
  cost choice). The API warms it on startup, but if the app sits idle for a few
  minutes mid-demo the next click may show “Failed to fetch” while the cluster
  resumes — just click again after a few seconds. For a completely seamless
  live demo, set the cluster's `serverless_v2_min_capacity` to `0.5` in the
  infra `DataStack` and redeploy (small ongoing cost).
- **Model.** The agents currently run on Claude Opus 4.6 via Bedrock; flip
  `BEDROCK_EVALUATION_MODEL_ID` / `BEDROCK_DRAFTING_MODEL_ID` to
  `us.anthropic.claude-opus-4-8` once that account access finishes propagating.
- **Dev login.** `POST /auth/dev-login` exchanges the password for a real
  Cognito token server-side, gated behind `DEV_LOGIN_ENABLED=true`. It exists
  only for the local demo — a deployed build uses the Cognito Hosted UI.
