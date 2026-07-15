# Demo Drug Set

Five drugs used to demo the platform, chosen so the prior-authorization rules aren't all the same shape — a good showcase needs the criteria engine to handle more than one kind of requirement.

| Drug | Class | What it's used for | Why it's a good demo case |
|---|---|---|---|
| **Ozempic** (semaglutide) | GLP-1 receptor agonist | Type 2 diabetes | Most recognizable name; typical diagnosis-confirmation + step-therapy criteria (tried metformin first, etc.) |
| **Humira** (adalimumab) | Biologic | Autoimmune conditions (e.g. rheumatoid arthritis, Crohn's) | The classic "try other, cheaper treatments first" example — multiple prior-therapy requirements |
| **Repatha** (evolocumab) | PCSK9 inhibitor | High cholesterol | Requires a specific lab number (LDL threshold after a statin trial) — a numeric-value rule, not just "did you try X" |
| **Xolair** (omalizumab) | Biologic | Asthma / chronic urticaria | Combines a confirmed diagnosis with a lab-value requirement (IgE level) |
| **Trikafta** (elexacaftor/tezacaftor/ivacaftor) | CFTR modulator | Cystic fibrosis | Requires a specific genetic test result — a completely different kind of rule from the others |

## Sourcing real criteria documents

The prior-authorization criteria used for each drug should come from real, publicly available payer policy bulletins or formulary documents (e.g., published PA-criteria PDFs from major insurers or PBMs) — not fabricated. Patient-side documents (prescriptions, chart notes, lab results) are synthetic.

As each drug's criteria set is built and demoed, this file will be updated with:
- A link/citation to the specific public policy document used as the source
- A link to the resulting demo artifact under `demo-artifacts/` (the synthetic input documents + the platform's generated PA package for that case), once produced

| Drug | Source policy document | Demo artifact |
|---|---|---|
| Ozempic | [Cigna National Formulary CNF360 — Diabetes / GLP-1 Agonists PA Policy](https://static.cigna.com/assets/chcp/pdf/coveragePolicies/cnf/cnf_360_coveragepositioncriteria_glucagon-like_peptide-1_agonists_pa.pdf) ([local copy](demo-artifacts/source-policies/cigna_ozempic_pa_policy.pdf)) | criteria_set published (v1, 3 criteria) |
| Humira | [Cigna National Formulary CNF428 — Inflammatory Conditions / Adalimumab Products PA Policy](https://static.cigna.com/assets/chcp/pdf/coveragePolicies/cnf/cnf_428_coveragepositioncriteria_inflammatory_conditions_adalimumab_products_pa.pdf) ([local copy](demo-artifacts/source-policies/cigna_humira_pa_policy.pdf)) | criteria_set published (v1, 3 criteria) |
| Repatha | [Cigna National Formulary CNF605 — PCSK9 Inhibitors / Repatha PA Policy](https://static.cigna.com/assets/chcp/pdf/coveragePolicies/cnf/cnf_605_coveragepositioncriteria_proprotein_convertase_subtilisin_kexin_type_9_inhibitors_repatha_pa.pdf) (rev. 05/2026, [local copy](demo-artifacts/source-policies/cigna_repatha_pa_policy.pdf)) | [generated PA package](demo-artifacts/repatha_pa_package.json) + [synthetic chart](demo-artifacts/repatha_chart.pdf) |
| Xolair | [Cigna National Formulary CNF423 — Immunologicals / Xolair PA Policy](https://static.cigna.com/assets/chcp/pdf/coveragePolicies/cnf/cnf_423_coveragepositioncriteria_immunologicals_xolair_pa.pdf) ([local copy](demo-artifacts/source-policies/cigna_xolair_pa_policy.pdf)) | criteria_set published (v1, 6 criteria) |
| Trikafta | [Cigna National Formulary CNF356 — Cystic Fibrosis / Trikafta PA Policy](https://static.cigna.com/assets/chcp/pdf/coveragePolicies/cnf/cnf_356_coveragepositioncriteria_cystic_fibrosis_trikafta_pa.pdf) ([local copy](demo-artifacts/source-policies/cigna_trikafta_pa_policy.pdf)) | criteria_set published (v1, 6 criteria) |
