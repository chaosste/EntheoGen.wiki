```
Repository: chaosste/entheogen
Commit: 719ee831c5603caae58e3922187ce1fcd4754ee9
Files analyzed: 197

Estimated tokens: 307.9k
```

```
Directory structure:
└── chaosste-entheogen/
    ├── README.md
    ├── README.txt
    ├── 2. Updated-at automation
    ├── AGENTS.md
    ├── AUTOMATION_GOVERNANCE.md
    ├── AUTOMATION_PHASE_1_BACKLOG.md
    ├── AUTOMATION_README.md
    ├── CHANGELOG.md
    ├── index.html
    ├── LICENSE
    ├── metadata.json
    ├── package.json
    ├── substances.csv
    ├── tsconfig.json
    ├── vite.config.ts
    ├── wrangler.jsonc
    ├── .env.example
    ├── docs/
    │   ├── AUTOMATION_WORKFLOW.md
    │   ├── governance.md
    │   ├── REPO_LAYOUT.md
    │   ├── schema.md
    │   ├── automation/
    │   │   ├── AGENT_AND_SAFETY_OUTPUTS.md
    │   │   ├── AUTOMATION_AGENTS.md
    │   │   ├── BACKEND_AND_DATA_FOUNDATIONS.md
    │   │   ├── BACKEND_INTERFACE.md
    │   │   ├── DATASET_INTERACTION_FLOW.md
    │   │   ├── INTAKE_AND_INTEGRATION.md
    │   │   ├── QUALITY_AND_RELIABILITY.md
    │   │   ├── RAPID_MANUAL_INTAKE.md
    │   │   ├── SUBMISSION_HOW_TO.md
    │   │   ├── SUBMISSION_INTAKE_FLOW.md
    │   │   ├── SUPABASE_PHASE1_CSV_PIPELINE.md
    │   │   └── WORKSPACE_BASELINE.md
    │   ├── metabase/
    │   │   ├── README.md
    │   │   ├── class_interaction_matrix.sql
    │   │   ├── interactions_enriched.sql
    │   │   ├── PAIR_AND_BUCKET_DEFINITIONS.md
    │   │   ├── supabase-install-class-interaction-matrix-view.sql
    │   │   └── supabase-install-interactions-enriched-view.sql
    │   ├── private-student-beta/
    │   │   ├── README.md
    │   │   ├── ENVIRONMENTS.md
    │   │   ├── GITLAB_GUARDRAILS.md
    │   │   ├── LINEAR_JIRA_SYNC_POLICY.md
    │   │   └── LINEAR_WORKFLOW_LINKS.md
    │   ├── testing/
    │   │   └── TEST_SUITE_MAP.md
    │   └── workflows/
    │       ├── handover-next-session.md
    │       └── submission-to-review.md
    ├── exports/
    │   └── supabase_gjfwjuxnwymaqeocubuw_2026-05-03/
    │       └── README.md
    ├── knowledge-base/
    │   ├── README.md
    │   ├── archive/
    │   │   └── absorbed-updates/
    │   │       └── README.md
    │   ├── extracted/
    │   │   ├── claims/
    │   │   │   ├── .gitkeep
    │   │   │   ├── pending/
    │   │   │   │   ├── alma_ayahuasca_interactions_dataset.claims.json
    │   │   │   │   ├── Benjamin-Malcolm-PharmD-MPH-2023-Ayahuasca-and-Drug-Interaction.claims.json
    │   │   │   │   ├── gillman_2005_maoi_opioid_serotonin_toxicity.claims.json
    │   │   │   │   ├── Halman-et-al-2023-Drug-drug-interactions-involving-classic-psychedelics-a-systematic-review.claims.json
    │   │   │   │   ├── perplexity_ayahuasca_interactions_synthesis_2026.claims.json
    │   │   │   │   ├── Ruffell-et-al-2020-The Pharmacological-interaction-of-compounds-in-ayahuasca-a-systemic-review.claims.json
    │   │   │   │   ├── schmid_2015_bupropion_mdma_interactions.claims.json
    │   │   │   │   └── .gitkeep
    │   │   │   ├── rejected/
    │   │   │   │   └── .gitkeep
    │   │   │   └── reviewed/
    │   │   │       └── .gitkeep
    │   │   ├── contraindications/
    │   │   │   └── .gitkeep
    │   │   ├── mechanisms/
    │   │   │   └── .gitkeep
    │   │   └── risk-guidance/
    │   │       └── .gitkeep
    │   ├── indexes/
    │   │   ├── citation_registry.json
    │   │   ├── deterministic-mappings.json
    │   │   ├── source_manifest.json
    │   │   └── source_tags.json
    │   ├── reports/
    │   │   ├── json_consolidation_report.json
    │   │   ├── perplexity_ingestion_report.json
    │   │   └── provisional_interactions_insert_report.json
    │   ├── schemas/
    │   │   ├── claim.schema.json
    │   │   └── source.schema.json
    │   └── sources/
    │       ├── Reference_List.md
    │       ├── academic-papers/
    │       │   ├── gillman_2005_maoi_opioid_serotonin_toxicity.md
    │       │   ├── Halman-et-al-2023-Drug-drug-interactions-involving-classic-psychedelics-a-systematic-review.md
    │       │   ├── Ruffell-et-al-2020-The Pharmacological-interaction-of-compounds-in-ayahuasca-a-systemic-review.md
    │       │   ├── schmid_2015_bupropion_mdma_interactions.md
    │       │   └── .gitkeep
    │       ├── clinical-guidelines/
    │       │   └── .gitkeep
    │       ├── expert-guidelines/
    │       │   ├── alma_ayahuasca_interactions_dataset.md
    │       │   ├── Benjamin-Malcolm-PharmD-MPH-2023-Ayahuasca-and-Drug-Interaction.md
    │       │   ├── perplexity_ayahuasca_interactions_synthesis_2026.md
    │       │   └── .gitkeep
    │       ├── legal-policy/
    │       │   └── .gitkeep
    │       ├── pharmacology-reference/
    │       │   └── .gitkeep
    │       └── traditional-contexts/
    │           └── .gitkeep
    ├── packages/
    │   └── agents/
    │       ├── knowledge_steward/
    │       │   ├── README.md
    │       │   ├── output-contract.json
    │       │   ├── system.md
    │       │   └── examples/
    │       │       └── interaction-draft.example.json
    │       ├── safety_rules/
    │       │   ├── README.md
    │       │   ├── rules.json
    │       │   └── examples/
    │       │       └── high-risk-interaction.example.json
    │       └── safety_sentinel/
    │           ├── README.md
    │           ├── output-contract.json
    │           ├── system.md
    │           └── examples/
    │               └── safety-signal.example.json
    ├── public/
    │   └── public.html
    ├── scripts/
    │   ├── addProvisionalInteractions.ts
    │   ├── audit_claims_pending.ts
    │   ├── badges.ts
    │   ├── betaDatasetMapping.ts
    │   ├── buildAppDatasetFromBeta.ts
    │   ├── checkWorkspaceBaseline.ts
    │   ├── consolidateJsonUpdates.ts
    │   ├── datasetPaths.ts
    │   ├── extract_claims.py
    │   ├── extract_claims.ts
    │   ├── generateDatasetChangelog.ts
    │   ├── generateInteractionReports.ts
    │   ├── ingest_alma_interactions.ts
    │   ├── ingest_perplexity_research.ts
    │   ├── kb-utils.ts
    │   ├── link_claims_to_interactions.ts
    │   ├── migrateInteractionsToV2.ts
    │   ├── parseInteractionReports.ts
    │   ├── perplexity-utils.ts
    │   ├── promote_eligible_reviewed_claims.ts
    │   ├── promote_reviewed_claims.ts
    │   ├── run_kb_tests.ts
    │   ├── testAlmaIngestion.ts
    │   ├── testBetaDatasetMapping.ts
    │   ├── testConsolidateJsonUpdatesReporting.ts
    │   ├── testDatasetChangelog.ts
    │   ├── testDatasetPaths.ts
    │   ├── testInteractionClassification.ts
    │   ├── testKnowledgeBasePipeline.ts
    │   ├── testParseInteractionReports.ts
    │   ├── testPerplexityIngestion.ts
    │   ├── testUIInteractionsAdapter.ts
    │   ├── validateInteractionsV2.ts
    │   ├── validateKnowledgeBase.ts
    │   ├── verifyKnowledgeStewardContract.ts
    │   ├── verifySafetyAgentContracts.ts
    │   ├── automation/
    │   │   ├── supabasePhase1CsvPipeline.ts
    │   │   ├── generated/
    │   │   │   └── .gitkeep
    │   │   └── sql/
    │   │       ├── 01_backup_phase1_tables.sql
    │   │       ├── 02_staging_ddl_and_helper.sql
    │   │       └── 03_swap_from_staging.sql
    │   ├── slack/
    │   │   ├── slackApi.test.ts
    │   │   ├── slackApi.ts
    │   │   ├── slackEnv.ts
    │   │   └── slackPost.ts
    │   └── workflow/
    │       ├── interactionUpdateWorkflow.ts
    │       ├── linearWorkflowAlignment.test.ts
    │       ├── linearWorkflowAlignment.ts
    │       ├── stateMachine.test.ts
    │       ├── stateMachine.ts
    │       ├── transitionInteractionUpdateState.test.ts
    │       ├── transitionInteractionUpdateState.ts
    │       └── writePathGuard.test.ts
    ├── src/
    │   ├── App.tsx
    │   ├── index.css
    │   ├── main.tsx
    │   ├── unknown.csv
    │   ├── audit/
    │   │   └── missing-evidence.csv
    │   ├── components/
    │   │   └── ResearchModePanel.tsx
    │   ├── curation/
    │   │   ├── examples/
    │   │   │   ├── ketamine-serotonergic-opioids-report.md
    │   │   │   └── ketamine-serotonergic-opioids.expected.json
    │   │   ├── nl-reports/
    │   │   │   ├── failed/
    │   │   │   │   └── .gitkeep
    │   │   │   ├── incoming/
    │   │   │   │   └── .gitkeep
    │   │   │   └── parsed/
    │   │   │       ├── sample-ketamine-opioids.md
    │   │   │       └── .gitkeep
    │   │   └── prompts/
    │   │       ├── 2cx-ndris-opioids.json
    │   │       ├── @cx-ndris-opioids.json
    │   │       ├── nl-report-to-jsonl.md
    │   │       └── rapé-ndris-opioids.json
    │   ├── data/
    │   │   ├── aggregateNodeDecomposition.ts
    │   │   ├── evidenceEpistemics.ts
    │   │   ├── formal_interaction_rule_layer.json
    │   │   ├── interactionDataset.ts
    │   │   ├── interactionSchemaV2.ts
    │   │   ├── priorityInteractionOverrides.ts
    │   │   ├── researchMode.ts
    │   │   ├── sourceLinking.ts
    │   │   ├── substances_snapshot.json
    │   │   └── uiInteractions.ts
    │   ├── services/
    │   │   └── geminiService.ts
    │   └── types/
    │       ├── assets.d.ts
    │       └── markdown.d.ts
    ├── supabase/
    │   └── migrations/
    │       ├── 20260501130742_phase1_hardening_interactions.sql
    │       ├── 20260501130905_phase2_v2_tables_bootstrap.sql
    │       ├── 20260504080000_public_interactions_enriched_view.sql
    │       └── 20260504083000_public_class_interaction_matrix_view.sql
    ├── .cursor/
    │   ├── Dockerfile
    │   ├── environment.json
    │   ├── rules/
    │   │   └── entheogen-rapid-manual-intake.mdc
    │   └── skills/
    │       ├── doppler-workspace/
    │       │   └── SKILL.md
    │       └── entheogen-supabase-phase1/
    │           └── SKILL.md
    └── .github/
        ├── copilot-instructions.md
        ├── FUNDING.yml
        ├── PULL_REQUEST_TEMPLATE.md
        ├── ISSUE_TEMPLATE/
        │   ├── bug_report.md
        │   └── feature_request.md
        └── workflows/
            ├── azure-deploy.yml
            └── ci.yml
```


================================================
FILE: README.md
================================================
<div align="center">

![Dataset](https://img.shields.io/badge/Dataset-beta--0.1-blue)
![Interactions](https://img.shields.io/badge/Interactions-~794-informational)
![Substances](https://img.shields.io/badge/Substances-~41-informational)
![App data](https://img.shields.io/badge/App%20data-static%20JSON%20snapshot-lightgrey)
![TypeScript](https://img.shields.io/badge/TypeScript-compile%20pass-brightgreen)

# EntheoGen — plant medicine interaction guide

**Evidence-grounded, deterministic interaction readouts for intentional psychedelic contexts.**

Live demos: [entheogen.newpsychonaut.com](https://www.entheogen.newpsychonaut.com/) · [Azure](https://entheogen.azurewebsites.net)

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](LICENSE)
</div>

---

## Important
# Important!

EntheoGen does **not** provide clinical medical advice.

For expert harm-reduction guidance, consult a qualified medical professional.

# What is EntheoGen?

EntheoGen is a substance interaction guidance app focussed on intentional use of psychedelics. 

The web application estimates the effects of mixing the two substances entered into the drop-down menus. 

Data is personal and not stored remotely (i.e., not recorded or held by us). 

EntheoGen's data model is mapped specifically to sacramental substances often used in psychedelic ceremonies, pharmaceutical medications, and commonly used consciousness-altering substances.

# Why EntheoGen is different:

- Ceremonial-context interaction coverage for plant-medicine and psychedelic use cases
- Deterministic interaction rules and static app data snapshots
- Evidence status, confidence, mechanism, and source-link metadata in the dataset
- Human review before proposed evidence changes are treated as publication-ready
- Local validation scripts for knowledge-base and interaction-dataset changes
- Privacy-first app behavior: substance selections are not stored remotely by the app

⸻

## EntheoGen v3 — Impact Statement

Transitions from a static dataset to a **strictly evidence-gated knowledge system**

Enforces **human-reviewed, citation-backed claims** before any interaction is linked

Introduces **deterministic validation + transparent audit pipelines** (no silent failures)

Separates **mechanistic inference from verified evidence** to preserve harm-reduction integrity

Establishes a foundation for **clinically and ceremonially credible interaction intelligence**

[Full version release notes and more in project wiki](https://github.com/chaosste/EntheoGen/wiki).

# We need YOUR entheogenic knowledge

Unlike generative AI tools, EntheoGen interaction classifications remain strictly rule-based and evidence-grounded.

Academic literature is still sparse in some areas of plant-medicine interaction pharmacology.

EntheoGen is **educational**, not clinical advice. For harm reduction and medical decisions, consult a qualified professional.

---

## What this version is

**Beta‑0‑1 (app)** still ships as **static JSON** built from curated CSVs—no live database required for the public interaction guide. See [Beta‑0‑1 release notes (wiki)](https://github.com/chaosste/EntheoGen/wiki/EntheoGen-Beta%E2%80%900%E2%80%901).

**Since that baseline**, the repo has gained clearer **automation and data-operation docs**, optional **Supabase Phase 1** alignment for analytics and exports (not a runtime dependency for the SPA), and operational notes for **parallel programmes** (e.g. private beta launch) without changing the core “snapshot in, UI out” contract.

---

## Data flow (unchanged core)

| Artifact | Role |
|----------|------|
| `interactions.csv`, `substances.csv` | Workspace inputs for regeneration |
| `npm run dataset:build-beta -- .` | Builds `src/data/substances_snapshot.json`, `src/exports/interaction_pairs.json` |
| `src/data/uiInteractions.ts` | Adapter to `UIInteraction` for the UI |

After CSV edits, rebuild snapshots and commit JSON before you treat a branch as release-ready.

---
# Tech Stack
| Layer | Technology Frontend |
| --- | --- |
| Frontend | React + TypeScript + Vite |
| Risk Engine | Deterministic pharmacological rule engine |
| Dataset Pipeline | Node + TypeScript ingestion, validation, and migration scripts |
| Verification | TypeScript, knowledge-base validation, interaction validation, adapter regression checks |
| AI | Google Gemini API (explanatory summarization only) |
| Design | Tailwind CSS, Lucide Icons |
| Deployment | Vite build output; Cloudflare config in `wrangler.jsonc`; Azure workflow in `.github/workflows/azure-deploy.yml` |

## Developer quickstart

```bash
npm install
npm run dataset:build-beta -- .
npm run typecheck
npm test
npm run dev
```

## Verification commands

Build:
```
npm run build
```
Broader CI-style gate: npm run ci:checks (see docs/automation/QUALITY_AND_RELIABILITY.md).

## Where to read more

| Topic | Doc |
|----------|------|
| **Supabase: install `interactions_enriched` view (paste in SQL Editor)** | **docs/metabase/supabase-install-interactions-enriched-view.sql** |
| Automation roles and safety | docs/automation/AUTOMATION_AGENTS.md, docs/automation/AGENT_AND_SAFETY_OUTPUTS.md |
| Intake and submissions | docs/automation/INTAKE_AND_INTEGRATION.md, docs/automation/SUBMISSION_HOW_TO.md |
| Backend / data foundations | docs/automation/BACKEND_AND_DATA_FOUNDATIONS.md |
| Repo layout | docs/REPO_LAYOUT.md |
| Private student beta (ops) | docs/private-student-beta/README.md |
| Contributor / agent rules | AGENTS.md |
Typecheck:
```
npm run lint
```

Knowledge-base and interaction validation:
```
npm test
```

Targeted knowledge-base script checks:
```
npm run kb:test
```

Wiki and discussions
[Project wiki](https://github.com/chaosste/EntheoGen/wiki) — release notes and narrative history
[Discussions](https://github.com/chaosste/EntheoGen/discussions/1) — feedback and community input

---



================================================
FILE: README.txt
================================================
ENTHEOGEN HANDOVER NOTES
========================

Project rename
--------------
- SeshGuard -> NTT -> EntheoGen

Core behavior changes
---------------------
- Interaction guidance is now deterministic and evidence-grounded.
- No free-form "combined effects prediction" engine.
- Unknown evidence returns explicit UNK classification instead of guessed output.

Main files
----------
- /src/App.tsx
  UI branding, privacy text, evidence snapshot rendering, links to newpsychonaut breadcrumbs.
- /src/data/drugData.ts
  Ceremonial entities, risk legend, and pairwise evidence rules.
- /src/services/geminiService.ts
  Replaced model calls with rule-based markdown generation.

Privacy position
----------------
- Accurate claim: local favorites are stored in browser localStorage.
- Do not claim "we store nothing anywhere" without infra proof.
- Transparent wording included: hosting/CDN/provider logs may still exist.

RAG feasibility (practical view)
--------------------------------
- Realistic and strong next step if you want expert-grounded depth without hallucinated pair effects.
- Suggested architecture:
  1) Curate trusted corpus (papers, protocols, expert notes) with citation metadata.
  2) Chunk + embed, store in vector DB.
  3) Retrieval + strict citation requirement for generated output.
  4) Keep final risk classification constrained to your rule layer; use RAG for rationale/context only.
  5) Add confidence gates: if retrieval confidence low -> return "insufficient evidence."

Swiss hosting / anonymity note
------------------------------
- Swiss hosting helps jurisdiction/compliance posture but does not imply anonymity.
- True anonymity requires explicit logging controls, IP handling policy, and infrastructure configuration.
- Keep claims precise and auditable.



================================================
FILE: 2. Updated-at automation
================================================
2. Updated-at automation  



================================================
FILE: AGENTS.md
================================================
## Repo Guidance

Work directly when the task is clear, bounded, and low-risk. Keep diffs small,
reviewable, and reversible, and prefer the repository's existing patterns over
new abstractions.

Do not commit secrets, tokens, private keys, or live credentials. Use placeholder
values in examples and documentation.
For Doppler-first workspace layout (private hub repo, `doppler run`, keys never
in git), follow `.cursor/skills/doppler-workspace/SKILL.md`.

Do not revert user or branch changes unless explicitly asked. If unrelated
changes are present, leave them alone; if they affect the task, work with them
and call out any remaining risk.

Dependencies may be added when they are needed for requested work,
verification, or existing tooling. Keep additions narrow and explain why they
are needed.

Technical checks must verify that the code, data, build, or runtime behavior
works. Do not make technical checks depend on project-management or process
ceremony such as Linear issue references, PR-template wording, branch names,
provenance fields, checklist completion, agent/delegate identity, or
documentation anchors. Those details may be recorded as optional traceability
metadata, but their presence or absence must never block local work, tests, CI,
PR creation, merge review, workflow use, or repository operation unless the user
explicitly asks for that enforcement.

Use `guard`, `gate`, `enforce`, `required`, and `must` only for technical
invariants or explicit human instructions. For process metadata, prefer
`record`, `note`, `document`, `suggest`, or `prefer`.

Broad refactors should be protected with tests before behavior-changing edits.
Small obvious fixes, documentation edits, and simple tooling updates may be made
directly.

Commit messages should explain why the change was made. Structured trailers are
not required.

## Verification

Forbidden verification: do not add tests, scripts, CI checks, package commands,
or build steps that assert project-management ceremony. Tests may verify product
behavior, data validity, schemas, runtime contracts, type safety, build output,
and executable workflow logic. Tests must not verify Linear references,
PR-template wording, branch names, checklist completion, provenance fields,
issue labels, agent identity, or documentation anchors.

Before adding any test, script, CI check, or package command, confirm:

- It proves runtime, code, data, schema, build, or executable workflow behavior.
- It cannot fail because optional process metadata is missing or worded
  differently.
- It cannot block useful work that otherwise functions.

If any check would fail because of project-management ceremony, do not add it.

Use the real commands available in this repo:

- `npm run typecheck` for TypeScript verification.
- `npm run build` for production build verification.
- `npm test` for the knowledge-base and interaction validation suite.
- `npm run ci:checks` for the full PR-aligned gate (typecheck, validators,
  submission-intake, alignment suite, build); see
  `docs/automation/QUALITY_AND_RELIABILITY.md`.
- Targeted scripts such as `npm run test:slack`, `npm run kb:validate`, or
  `npm run validate:interactions:v2` when they directly cover the change.

Run the checks that are directly relevant to the files changed. Do not invent
fake verification.

## OMX Runtime

Use direct execution for routine, bounded repo work.

Use OMX runtime workflows such as `ralph`, `ralplan`, `team`, or `ultrawork`
only when the user explicitly asks for them, or when the task is large,
ambiguous, multi-agent, or needs durable staged coordination.

Do not require PRDs, test-spec gates, team overlays, or runtime state updates
for small fixes, documentation edits, simple scripts, dependency/tooling fixes,
or ordinary verification.

## Automation Components

For EntheoGen automation components, follow
`docs/automation/AUTOMATION_AGENTS.md`. That specification defines the live
automation role boundaries, output contracts, and human-approval constraints.
Agent package locations, safety contracts, and verifier commands are summarized
in `docs/automation/AGENT_AND_SAFETY_OUTPUTS.md`.

For **Linear-first tone and submission boundaries** versus repo Markdown, see
`AUTOMATION_README.md` (*Documentation direction*).
Automation may use scoped approved tools such as Azure, Supabase,
Cloudflare/Wrangler, Slack, GitHub, Linear, Cursor, GitHub Copilot, and other
approved local or hosted tools when they support the requested work and preserve
human approval boundaries.

## Learned User Preferences

- Prefer minimal, isolated patches over broad refactors.
- Keep provenance/auth systems untouched during interaction UI/data-layer work
  unless explicitly requested.
- Remove dead code only when TypeScript explicitly confirms it is unused.
- Keep new filtering logic centralized in a single composable helper.
- Use normalized `UIInteraction` fields for UI behavior and rendering instead of
  raw dataset fields.
- Keep retained memory artifacts and Slack channel record artifacts local-only
  (gitignored), not committed; when `.env` gains new local-only keys or paths,
  extend `.gitignore` so those additions are not committed.
- Treat legacy `interactions_enriched` CSV exports as reference-only, not
  canonical against the live `interactions` table.
- When normalizing Phase 1 imports or split migrations, map short codes and
  `UNK` into existing `INFERRED`/`THEORETICAL` conventions instead of ad hoc
  enum values.
- After live Supabase Phase 1 edits, refresh CSVs from the base tables: exports
  are typically named **`interactions_rows.csv`** and **`substances_rows.csv`**.
  Align them into workspace-root **`interactions.csv`** and **`substances.csv`**
  (same columns the build expects), then run `npm run dataset:build-beta -- .`
  so branch snapshots match production before relying on them. When swapping
  bulk rows through the Supabase SQL Editor only (no local `psql`), prefer a
  staging table plus `INSERT … SELECT` matched to the live table’s exact column
  list over ad hoc or CLI-only import paths.
- Remove throwaway one-off CSV or dataset patch scripts after a successful run
  instead of leaving them in the repo.
- Comments posted through Cursor’s Linear integration appear as the
  authenticated Linear user (OAuth); expect that attribution unless a separate
  automation identity is wired.
- When the user attaches an implementation plan with todos already created, do
  not edit the plan file itself; mark existing todos in progress instead of
  recreating them.
- Metabase / Phase 1 dashboards: exclude **self-pairs** from analysis by default
  (**`is_comparable_pair = true`** on `interactions_enriched`; self rows remain
  in the model); use
  **`risk_score` on a 1–5 numeric axis**, not 0–1;
  show **NULL as “N/A”** where easy; use **natural UI labels** on most charts
  when straightforward; prefer **best use of the current dataset** without
  blocking on sign-off for routine exclusions or display conventions (see
  `docs/metabase/README.md`). When validating exports or saved questions against
  `interactions_enriched.sql`, map **normalized** `substance_1_id` /
  `substance_2_id` (LEAST/GREATEST order), not raw `substance_a` / `substance_b`
  row order, and keep **`risk_bucket`** consistent with that SQL/README cutoffs
  (or rename divergent calculated tiers so they are not confused with
  `risk_score`).

## Learned Workspace Facts

- The UI interaction adapter is centered in `src/data/uiInteractions.ts`.
- Research Mode filtering is centralized in `src/data/researchMode.ts`.
- A dev regression assertion script exists at
  `scripts/testUIInteractionsAdapter.ts`.
- Continual-learning state is tracked locally via
  `.cursor/hooks/state/continual-learning-index.json`.
- Private student beta launch runbooks and cross-tool alignment notes live under
  `docs/private-student-beta/` (environments, GitLab guardrails, Linear/Jira
  sync, workflow links).
- Supabase Phase 1 exposes `interactions` and `substances` base tables; canonical
  pair analytics SQL is **`public.interactions_enriched`** (see
  `docs/metabase/interactions_enriched.sql` and
  `supabase/migrations/*_public_interactions_enriched_view.sql`). Some environments
  may still use `public.analytics_interactions_v2` until Phase 2 migrations add
  `interaction_pairs_v2` and related normalized tables.
- Multi-mechanism Metabase questions should explode `mechanism_categories` with
  `jsonb_array_elements_text` in native SQL.
- Dataset Beta Docker Compose runs Metabase as `metabase_local` with Postgres
  `metabase_metadata_db`; use `docker compose -f` pointed at that repo when not
  in its working directory. If `docker compose up` fails because the metadata
  container name is already in use, remove or rename the conflicting container
  before starting the stack again. In EntheoGen, `docs/metabase` is model SQL
  and README only (no Compose stack there); live analytics use a Metabase
  database connection to Supabase Phase 1, and local `interactions.csv` truth
  reaches Metabase through the Phase 1 CSV pipeline, not by dropping CSVs into
  `docs/metabase`. When replacing **`public.interactions_enriched`** in Postgres,
  **`CREATE OR REPLACE VIEW`** cannot change existing column names or order
  (**`42P16`**); use **`DROP VIEW … CASCADE`** then **`CREATE VIEW`** (as in the
  repo migration) or keep the prior signature identical.
- `npm run dataset:build-beta -- .` reads workspace-root **`interactions.csv`**
  and **`substances.csv`** (not the Supabase default export names
  `interactions_rows.csv` / `substances_rows.csv` unless renamed or copied) and
  rebuilds `src/data/substances_snapshot.json` and
  `src/exports/interaction_pairs.json`; the export’s per-pair mechanism field
  reflects **`primary_mechanism_category`**, while CSV **`mechanism_categories`**
  arrays can be richer for downstream and Metabase until exports mirror them.
- Legacy aggregate substance id `mdma_2cx_dox_nbome` decomposes to `mdma`,
  `two_c_x`, `dox`, and `nbome_series` in aggregate decomposition maps.
- Phase 1 `public.interactions`: `classification_confidence` is **text** tiers
  (`low`/`medium`/`high`/etc.), **`risk_score`** is an integer scale (typically
  **1–5** plus null/`is_self_pair` quirks), not 0–1 probabilities—for ad hoc SQL
  and Metabase, bucket and cast accordingly; joined substance labels must attach
  to **`LEAST`/`GREATEST`**-sorted IDs when canonicalizing `(a,b)` order.
- `npm run test:suite:alignment` includes `npm run test:ui-adapter` as part of
  the alignment suite leveraged by `ci:checks`; Cursor Cloud Agent base images
  for this repo are defined under `.cursor/` (`environment.json` and
  `Dockerfile`); private repos listed in `environment.json`
  **`repositoryDependencies`** must be cloneable by the GitHub account linked to
  Cloud Agent or remote agent provisioning may fail.



================================================
FILE: AUTOMATION_GOVERNANCE.md
================================================
# EntheoGen Governance Model

This document defines decision authority, approval rules, escalation paths,
workflow control, and automation boundaries for work on EntheoGen.

Governance applies to work within and on EntheoGen, including maintenance,
implementation, integrations, dataset evaluation, reliability work, and system
changes. It should protect real decision points without blocking investigation,
hands-on testing, or normal development.

Current governance surfaces in this repo include Linear issue states, GitHub
review history, `.github/workflows/azure-deploy.yml`,
`scripts/workflow/stateMachine.ts`,
`scripts/workflow/transitionInteractionUpdateState.ts`,
`scripts/workflow/linearWorkflowAlignment.ts`, dataset validators, and the
automation documents under `docs/automation/`.

## Governance Model

EntheoGen uses a hybrid governance model:

- Humans retain authority over critical decisions (in the usual setup, one
  owner may carry every role label in Linear; that does not move approval to
  automation).
- Systems provide structure, consistency, validation, and audit support.
- Automation helps build, inspect, test, summarize, and prepare reviewable work.

Governance defines who decides, how risk is controlled, and which actions need
approval. It should not turn every local edit, test run, or exploratory review
into ceremony.

## Core Principles

### Human Authority

Humans retain final authority over:

- ethics approval
- safety classification approval
- evidence interpretation
- publication decisions
- participant welfare
- consequential product scope

Automation may prepare evidence, drafts, summaries, reports, and review packets.
It may not approve its own consequential outputs or override human decisions.

### Explicit Accountability

Consequential workflow, dataset, approval, publication, and production-affecting
actions must have a clear owner and be attributable.

Local development work, repo inspection, verification commands, draft notes, and
hands-on UI testing do not need publication-grade audit ceremony unless they
produce or approve a consequential change.

### Separation Of Responsibilities

| Layer | Responsibility |
| --- | --- |
| Linear | workflow state, ownership, approval tracking |
| GitHub | version control, pull requests, review, change history |
| Azure | current live application deployment target |
| Supabase | scoped persistence, validation, auth, audit, or data services when used |
| Codex | implementation, inspection, verification, and reviewable outputs |
| Cursor | optional reasoning, drafting, transformation, and editing support |
| GitHub Copilot | optional implementation acceleration |
| Humans | final decisions and approvals |

These tools support governance. They do not replace human authority.

### Auditability

Meaningful workflow events should be logged, timestamped, attributable, and
reconstructable. This includes approvals, rejections, publication events,
production-affecting changes, dataset changes accepted into review, and state
transitions that affect release or publication.

Not every development action needs governance logging. A developer using the UI,
running a validation script, checking an `UNK` entry, or making a reviewable doc
edit should not be blocked by audit theater.

### Conservative Defaults

When uncertainty affects safety, publication, participant welfare, or production
behavior, treat risk as higher, confidence as lower, and escalate for human
review.

When uncertainty affects investigation or triage, preserve the uncertainty and
keep evaluating. Do not block discovery just because the record is incomplete.

## Decision Authority By Role

### Product Lead

Owns scope, roadmap, release timing, and dataset inclusion policy.

Approves publication readiness and release decisions.

### Ethics Advisor

Owns risk acceptability, participant safety standards, consent, and data ethics.

Has veto authority over unsafe content and unethical workflows.

### Data Curator

Owns evidence quality, interaction accuracy, and schema-aligned correctness.

Approves structured record integrity and readiness for safety review.

### Technical Lead

Owns system integrity, reliability, deployment behavior, and data handling
consistency.

Approves changes affecting runtime, stability, infrastructure, auth, database
schema, or production behavior.

### Beta Coordinator

Owns participant lifecycle, communication, and feedback handling.

Escalates safety concerns and participant distress.

### UX/UI Designer

Owns usability, clarity, and accessibility.

Advises on interface-related risk, confusion, and evaluation quality.

## Workflow Governance

### Sources Of Truth

| System | Role |
| --- | --- |
| Linear | workflow state and responsibility |
| GitHub | execution artifacts and review history |
| Azure | current live deployment target |
| Supabase | scoped enforced data state and persistence when used |

These systems should remain consistent where their responsibilities overlap.

### Execution Model

Typical consequential change flow:

```text
Linear or explicit scoped task
-> Codex implementation and verification
-> GitHub branch, PR, or reviewable working-tree diff
-> Human review and approval
-> Approved deployment path
-> Live Azure application
```

For small docs, scripts, tests, local tooling, and evaluation support, a
reviewable working-tree diff is enough unless the user asks for a branch or PR.

### Workflow States

Linear is the control plane for implementation work. The current issue states
are:

| Linear state | Meaning |
| --- | --- |
| Backlog | Accepted work that is not scheduled for active execution. |
| Todo | Ready work that can be picked up next. |
| In Progress | Work actively being implemented or investigated. |
| In Review | Work waiting for human, PR, or issue review. |
| Done | Work completed and verified for the requested scope. |
| Canceled | Work intentionally stopped without completion. |
| Duplicate | Work represented by another issue. |

These Linear states describe work execution. They do not approve dataset,
publication, safety, or production outcomes by themselves.

Dataset and review records may use domain states such as:

- submitted
- structured
- curator_review
- safety_review
- approved
- published
- archived
- blocked

State names are workflow aids, not shackles. A record may move to `blocked`,
`archived`, or back to review when evidence changes or a correction is needed.

### Transition Rules

- Linear issue transitions should reflect the actual work status and keep
  ownership visible.
- Publication and approval transitions must follow the defined workflow.
- Exceptions and corrective transitions must be documented.
- High-risk flags, missing data, and uncertainty must be surfaced clearly for
  review instead of hidden or silently normalized.
- Transitions that affect review, release, or publication must be logged.

## Dataset Evaluation And `UNK` Records

The dataset is not public. The deployed dataset is the current authoritative
baseline, but it is not assumed to be final, complete, or correct.

Large groups of `UNK` or unknown-rated entries are not governance failures by
themselves. They are triage targets.

Developer use and hands-on UI testing are valid and necessary ways to evaluate
dataset risk, safety, clarity, and practical behavior. Governance must not block
the work needed to find howling errors, distinguish them from reasonable
inference, or improve the dataset.

Dataset records may remain in draft, intake, triage, or review states when:

- required fields are missing
- peer-reviewed evidence is absent
- provenance is incomplete
- confidence is low
- the entry is a reasonable mechanistic inference
- the entry needs UI-based risk/safety evaluation

Those conditions should not automatically block publication, approval,
inspection, comparison, UI testing, issue creation, curator review, or targeted
correction work. They should be visible enough that humans can judge the record
in context and improve it over time.

Automation and developers should preserve uncertainty notes and make the reason
for `UNK` explicit when possible:

- unsupported by specific peer-reviewed study
- evidence not yet linked
- mechanistic inference
- contradictory evidence
- unclear source provenance
- possible data error
- needs human curator review
- needs hands-on UI safety/risk evaluation

## Approval Requirements

| Transition | Required Role |
| --- | --- |
| structured -> curator_review | Data Curator or accepted automation intake rule |
| curator_review -> safety_review | Data Curator |
| safety_review -> approved | Ethics Advisor |
| approved -> published | Product Lead, with publication note linking approval artifact (for example PR/review reference) |
| production-impacting technical change | Technical Lead |

Automation can prepare transition packets and identify warnings, gaps, and
escalation notes. It does not grant final approval.

## Escalation Model

Escalation is required when a finding affects safety, publication, participant
welfare, production behavior, ownership, or data integrity in a way the current
actor cannot resolve.

| Condition | Escalate To |
| --- | --- |
| Safety risk | Ethics Advisor |
| Evidence conflict | Data Curator |
| Workflow ambiguity | Product Lead |
| System issue | Technical Lead |
| Participant distress | Beta Coordinator + Ethics Advisor |
| UI confusion affecting safety interpretation | UX/UI Designer + Ethics Advisor |

## Blocking Rules

Surface prominently during review when:

- required publication fields are missing
- no supporting evidence or rationale is present
- safety concerns are unresolved
- schema-aligned structure is invalid
- provenance is incomplete for a claim that needs provenance
- approval history is missing

These conditions are warnings and triage signals, not automatic stop signs.
They should not block investigation, UI testing, triage, issue creation, draft
review, publication, or approval by default. That is exactly when the work needs
to happen.

## Automation Governance

### General Rule

Automation supports roles but does not make consequential decisions.

### Codex

Codex may:

- inspect the repository
- use the UI for hands-on dataset and safety evaluation
- generate code and documentation
- create tests and verification scripts
- run relevant checks
- create branches, PRs, summaries, and review packets
- implement scoped changes

Codex must:

- produce reviewable outputs
- preserve uncertainty when evidence is incomplete
- avoid real secrets
- surface approval requirements for high-impact actions

Codex must not:

- mutate production without explicit scope and approval
- publish autonomously
- bypass required human approval gates
- silently alter canonical dataset records outside controlled workflows

### Cursor And Copilot

Cursor and GitHub Copilot may support drafting, reasoning, transformation, and
implementation acceleration.

Their outputs are useful work products, not governance authority.

### Knowledge Steward

The Knowledge Steward may structure data, generate draft summaries, identify
gaps, compare evidence, and prepare changelogs.

It may not assign final evidence judgement or overwrite the canonical dataset
without review.

### Safety Sentinel

The Safety Sentinel may flag risks, surface issues, identify missing context,
and recommend escalation.

It may not declare content safe or approve progression.

## Publication Governance

Publication governance is a visibility and accountability layer, not an
automatic eligibility blocker.

Before publication or approval, the workflow should show the responsible human:

- whether required publication fields are complete
- whether structure has been validated
- known risks and uncertainty notes
- known evidence, provenance, or rationale gaps
- known `UNK` reasons or unresolved triage notes
- available Data Curator, Ethics Advisor, and Product Lead review status

For now, incomplete fields, weak evidence, missing provenance, `UNK` status, or
unresolved triage notes are not automatic blockers. Humans may approve or
publish with known warnings visible.

Current repository enforcement path for publication-aligned workflow:

1. Workflow state transitions must pass guard rules:
   - `scripts/workflow/stateMachine.ts`
   - `scripts/workflow/transitionInteractionUpdateState.ts`
   - publication transitions (`approved -> published`) require a non-empty
     review note in transition context
2. Human approval and review occur through GitHub branch/PR review.
3. Deployment to live environment is controlled through:
   - `.github/workflows/azure-deploy.yml`
   - Azure App Service target `https://entheogen.azurewebsites.net`

This repository does not currently contain an `/apps/api/routes/publish.*`
backend route. Publication governance is therefore represented by workflow
state enforcement plus PR/deployment controls, not a standalone publish route.

This repository also does not currently contain an
`/apps/api/routes/submission.*` backend route. Submission intake is represented
by parser + workflow files:

- `scripts/parseInteractionReports.ts`
- `src/curation/interaction-updates.jsonl`
- `scripts/workflow/transitionInteractionUpdateState.ts`

Linear status/owner alignment for workflow states is centralized in:

- `scripts/workflow/linearWorkflowAlignment.ts`

The system should still prevent:

- automatic publishing
- bypassing required approval stages
- direct unreviewed dataset mutation
- unlogged publication-affecting changes
- suppression of risk signals

## Audit Requirements

For consequential workflow records, maintain transformation history, review
history, and state transitions.

Audit entries should include:

- actor
- actor_type: `human`, `automation`, `system`, or `integration`
- actor_detail: for example `codex`, `cursor`, `github`, `slack`, `supabase`,
  or `linear`
- timestamp
- reason or rationale

## Governance Enforcement

Governance is enforced through:

- Linear for workflow state and ownership
- GitHub for PR review and change control
- Azure as the current live deployment target
- Supabase for scoped persistence, validation, auth, audit, or data services
  when used
- UI and developer testing for practical dataset risk/safety evaluation

Governance is embedded in workflow execution. It should make good work safer and
more visible, not prevent the work required to discover and fix problems.

## Operational Constraints

- No autonomous approvals.
- No autonomous publishing.
- No unapproved production mutation.
- No unscoped schema, database, auth, or infrastructure changes.
- No suppression of risk signals.
- No pretending uncertainty is certainty.

These constraints apply to consequential outcomes. They do not prohibit normal
building, debugging, UI testing, scripts, documentation, verification, or
dataset triage.

## Governance Success Criteria

Governance is functioning when:

- every consequential decision has a clear owner
- approval and publication transitions are traceable
- unsafe content cannot reach publication without review
- workflow is visible enough to coordinate work
- system behavior is consistent and enforceable
- Codex outputs are reviewable
- Cursor and Copilot outputs remain attributable when used
- incomplete dataset records can be evaluated and improved instead of frozen

## Verification And Residual Risk

For guidance-only governance updates, verify the edited text with:

```sh
git diff --check
```

Expected output: the command exits successfully with no whitespace errors.

Residual risks:

- Governance text does not replace executable workflow checks in
  `scripts/workflow/`.
- Linear state, PR review, and deployment history remain separate systems that
  can drift until humans or automation reconcile them.
- Incomplete evidence, `UNK` records, and missing provenance remain review
  signals rather than automatic blockers.

## Core Principle

Governance defines control over consequential decisions.

Linear defines work.
Codex builds and verifies.
Humans decide.
Systems enforce approved outcomes.



================================================
FILE: AUTOMATION_PHASE_1_BACKLOG.md
================================================
# EntheoGen Phase 1 Automation Backlog

This backlog defines practical automation and workflow alignment tasks for the
current EntheoGen repository.

The system is live and operational, but it is still being improved. Phase 1
should preserve stability while allowing normal product, dataset, tooling,
documentation, and reliability work.

This backlog is repo-grounded:

- Use current repository paths.
- Inspect before changing.
- Do not create imagined `/apps` or `/packages` structures to satisfy a plan.
- Do not assume a source workspace layout applies here.
- Do not treat incomplete dataset records or `UNK` ratings as blockers by
default.
- Make warnings, uncertainty, and review signals visible so the dataset can be
evaluated and improved.

## How To Use This Backlog

Each item includes:

- **Linear alignment**: the likely issue family or owner.
- **Current touchpoints**: real files or directories in this repo.
- **Codex task**: the bounded work to perform.
- **Do not invent**: architecture or ceremony to avoid.
- **Acceptance signal**: how to know the task is useful.
- **Verification**: real commands or checks available in this repo.

Consequential changes should be traceable through Linear and reviewable through
GitHub when appropriate. Small docs, scripts, tests, local tooling, and
evaluation-support changes may be made directly as reviewable working-tree
diffs when requested.

## Canonical Issue Crosswalk (NEW ↔ ENT)

Use this as the source of truth for cross-references between current Linear
issues (`NEW-*`) and prior scoped references (`ENT-*`).

| Area | Linear issue(s) | ENT reference(s) | Notes |
| --- | --- | --- | --- |
| Workflow state alignment | NEW-24 | ENT-003, ENT-019 | NEW-24 consolidates ENT-003 + ENT-019 scope. |
| Workflow transition enforcement follow-up | NEW-42 | ENT-003, ENT-019 (via NEW-24) | Implementation follow-up to ensure guarded state transitions in mutation paths. |
| Canonical dataset helper alignment | NEW-25 | ENT-020 | Dataset helper/docs alignment without data model change. |
| Publication workflow alignment | NEW-26 | ENT-021 | Publication flow alignment with approvals + PR review representation. |
| Review/workflow umbrella | NEW-35 | (no direct ENT mapping in this backlog) | Parent workflow/review alignment family. |
| Parent coordination umbrella | NEW-36 | (parent container) | Parent issue for NEW-24/25/26 in current plan shape. |
| Workspace drift/baseline hygiene follow-up | NEW-43 | (no direct ENT mapping) | Branch hygiene and task-start baseline checks. |

## EPIC 1 - Governance And Automation Documentation

### P1-1 Lean Automation Guidance

**Linear alignment:** NEW-33, Product Lead

**Current touchpoints:**

- `AGENTS.md`
- `AUTOMATION_README.md`
- `AUTOMATION_GOVERNANCE.md`
- `docs/automation/AUTOMATION_AGENTS.md`

**Codex task:**

- Keep the docs aligned with the actual repository.
- Remove brittle absolutes and ceremony that blocks normal work.
- Preserve human authority for consequential decisions.
- Keep explicit allowances for Azure, Supabase, Cloudflare/Wrangler, Slack,
GitHub, Linear, Cursor, Copilot, and other approved tools.

**Do not invent:**

- PRD gates for small fixes.
- Mandatory Linear issues for every local edit.
- Fake architecture diagrams or non-existent services.

**Acceptance signal:**

- Docs explain how to work safely without preventing investigation, UI testing,
or normal development.

**Verification:**

- `git diff --check`

### P1-2 Reference Hygiene

**Linear alignment:** NEW-35, Product Lead

**Current touchpoints:**

- Root automation docs.
- Existing docs under `docs/`.

**Codex task:**

- Ensure cross-references point to files that actually exist.
- Remove stale references to old source-workspace docs unless they are created
in this repo.

**Do not invent:**

- Placeholder docs just to make references look complete.

**Acceptance signal:**

- A reader can follow every referenced local file.

**Verification:**

- `rg -n "docs/|AUTOMATION_|AGENTS.md" *.md docs`

## EPIC 2 - TypeScript And Package Verification

### P1-3 TypeScript Verification Alias

**Linear alignment:** NEW-37, Technical Lead

**Current touchpoints:**

- `package.json`
- `tsconfig.json`
- `src/**/*.ts`
- `src/**/*.tsx`
- `scripts/**/*.ts`

**Codex task:**

- Keep `npm run typecheck` as the explicit TypeScript verification command.
- Keep `npm run lint` aligned if it remains a typecheck alias.
- Fix type errors caused by new work.

**Do not invent:**

- Fake lint commands.
- A new test framework unless the change actually needs one.

**Acceptance signal:**

- TypeScript verification has an obvious command and passes.

**Verification:**

- `npm run typecheck`

### P1-4 Package Test Surface

**Linear alignment:** NEW-37, Technical Lead

**Current touchpoints:**

- `package.json`
- `scripts/validateKnowledgeBase.ts`
- `scripts/validateInteractionsV2.ts`
- `scripts/run_kb_tests.ts`
- `scripts/testUIInteractionsAdapter.ts`
- `scripts/slack/slackApi.test.ts`

**Codex task:**

- Keep package scripts focused on real checks.
- Add targeted test aliases only when they run real scripts.
- Prefer small deterministic tests for new executable behavior.

**Do not invent:**

- Placeholder test scripts.
- Mandatory all-check pipelines for docs-only changes.

**Acceptance signal:**

- Relevant checks are discoverable and runnable from `package.json`.

**Verification:**

- `npm test`
- `npm run test:slack` when Slack bridge behavior changes.

## EPIC 3 - Dataset Visibility And UI Evaluation

### P1-5 `UNK` And Uncertainty Triage

**Linear alignment:** NEW-33, NEW-37, Data Curator

**Current touchpoints:**

- `src/data/interactionDatasetV2.json`
- `src/data/evidenceEpistemics.ts`
- `src/data/uiInteractions.ts`
- `src/data/sourceLinking.ts`
- `src/audit/low-confidence.csv`
- `src/audit/missing-evidence.csv`
- `src/unknown.csv`
- `scripts/validateInteractionsV2.ts`

**Codex task:**

- Make unknown, low-confidence, missing-evidence, and provenance gaps easier to
inspect.
- Preserve the distinction between howling errors, missing links, unsupported
entries, and reasonable mechanistic inference.
- Prefer visibility and triage over automatic blocking.

**Do not invent:**

- A governance rule that freezes `UNK` entries.
- A requirement that every entry has peer-reviewed support before it can be
evaluated or published.
- Direct mutation of canonical data without a reviewable diff.

**Acceptance signal:**

- Developers and curators can identify why an entry is unknown and what kind of
follow-up it needs.

**Verification:**

- `npm run validate:interactions:v2`
- Targeted script tests if new triage scripts are added.

### P1-6 Hands-On UI Safety Review

**Linear alignment:** NEW-33, NEW-37, UX/UI Designer, Ethics Advisor

**Current touchpoints:**

- `src/App.tsx`
- `src/components/ResearchModePanel.tsx`
- `src/data/uiInteractions.ts`
- `src/data/researchMode.ts`
- `docs/assets/`

**Codex task:**

- Treat UI-based dataset evaluation as first-class work.
- Improve surfaces that help developers inspect interaction risk, uncertainty,
evidence status, and safety messaging.
- Capture concrete UI findings as issues or review notes.

**Do not invent:**

- A separate admin app unless explicitly requested.
- Automatic safety approval.
- UI blockers that prevent examining incomplete records.

**Acceptance signal:**

- A developer can use the UI to find confusing, risky, unsupported, or obviously
wrong records and turn them into actionable fixes.

**Verification:**

- `npm run typecheck`
- `npm run build`
- Browser/UI verification when UI changes are made.

### P1-7 UI Interaction Adapter Regression Safety

**Linear alignment:** NEW-37, Technical Lead

**Current touchpoints:**

- `src/data/uiInteractions.ts`
- `scripts/testUIInteractionsAdapter.ts`

**Codex task:**

- Keep UI interaction behavior centralized in the adapter.
- Add regression assertions when adapter behavior changes.
- Use normalized `UIInteraction` fields for rendering behavior.

**Do not invent:**

- Parallel UI data models.
- Raw dataset field branching in components when adapter fields exist.

**Acceptance signal:**

- Adapter changes are covered by a targeted script or TypeScript check.

**Verification:**

- `tsx scripts/testUIInteractionsAdapter.ts`
- `npm run typecheck`

## EPIC 4 - Workflow And Review Signals

### P1-8 Workflow Signal Documentation

**Linear alignment:** NEW-35, NEW-24, NEW-42, Product Lead

**Current touchpoints:**

- `AUTOMATION_README.md`
- `AUTOMATION_GOVERNANCE.md`
- `docs/automation/AUTOMATION_AGENTS.md`

**Codex task:**

- Keep workflow language focused on visibility, reviewability, and human
judgement.
- Ensure warnings and uncertainty are not described as automatic blockers.

**Do not invent:**

- A workflow engine.
- Hard-coded state transition enforcement without an explicit implementation
task.

**Acceptance signal:**

- Docs distinguish warnings from blockers and review signals from approvals.

**Verification:**

- `git diff --check`

### P1-9 Review Action Alignment

**Linear alignment:** NEW-35, NEW-26, Data Curator, Product Lead

**Current touchpoints:**

- Existing docs.
- Dataset validation scripts.
- Future review helpers if explicitly requested.

**Codex task:**

- Define or improve review output shapes only where they are consumed.
- Prefer simple fields such as `needs_review`, `review_note`, `uncertainty`,
`source_gap`, and `suggested_follow_up` when they match current data flow.

**Do not invent:**

- `/packages/review/`.
- A formal approval engine.
- Automatic publication blockers.

**Acceptance signal:**

- Review signals help humans triage records without freezing the dataset.

**Verification:**

- Relevant script tests if executable behavior changes.
- `npm run typecheck`

## EPIC 5 - Slack And External Workflow Bridges

### P1-10 Slack Bridge

**Linear alignment:** NEW-33, NEW-35, Technical Lead

**Current touchpoints:**

- `scripts/slack/slackEnv.ts`
- `scripts/slack/slackApi.ts`
- `scripts/slack/slackPost.ts`
- `scripts/slack/slackApi.test.ts`
- `.env.example`
- `package.json`

**Codex task:**

- Keep Slack bridge behavior small, explicit, and testable.
- Use placeholder env docs only.
- Support posting, DMs, threads, and permalink fallback.

**Do not invent:**

- A Slack governance layer.
- Real credentials.
- Workspace-wide claims from incomplete Slack context.

**Acceptance signal:**

- The bridge can be tested without real Slack credentials and used with
configured credentials when explicitly requested.

**Verification:**

- `npm run test:slack`
- `npm run typecheck`

### P1-11 External Service Allowances

**Linear alignment:** NEW-33, Technical Lead

**Current touchpoints:**

- `AUTOMATION_README.md`
- `AUTOMATION_GOVERNANCE.md`
- `docs/automation/AUTOMATION_AGENTS.md`
- `vite.config.ts`
- `package.json`

**Codex task:**

- Keep Azure as the current live deployment target.
- Allow scoped Supabase, Cloudflare/Wrangler, Slack, GitHub, Linear, Cursor,
Copilot, and other approved integrations.
- Prefer dry runs and local verification for high-impact service work.

**Do not invent:**

- Supabase as the runtime unless the repo actually implements it.
- Cloudflare as the live deployment target unless explicitly changed.
- Live mutations without explicit scope and approval.

**Acceptance signal:**

- Docs allow useful integrations without creating automatic authority or fake
infrastructure assumptions.

**Verification:**

- `git diff --check`

## EPIC 6 - Curation And Knowledge Pipeline

### P1-12 Knowledge Base Script Clarity

**Linear alignment:** NEW-37, NEW-25, Data Curator

**Current touchpoints:**

- `scripts/validateKnowledgeBase.ts`
- `scripts/run_kb_tests.ts`
- `scripts/extract_claims.ts`
- `scripts/link_claims_to_interactions.ts`
- `scripts/promote_reviewed_claims.ts`
- `scripts/promote_eligible_reviewed_claims.ts`
- `scripts/audit_claims_pending.ts`
- `src/curation/`

**Codex task:**

- Document or improve the existing knowledge-base script flow.
- Keep extracted facts, inferred suggestions, missing information, and
uncertainty separate.
- Add focused tests when script behavior changes.

**Do not invent:**

- A new agent package tree.
- A database-backed workflow if file-based scripts are enough.

**Acceptance signal:**

- A developer can tell which script validates, extracts, links, promotes, or
audits curation data.

**Verification:**

- `npm run kb:validate`
- `npm run kb:test` when script behavior changes.

### P1-13 Interaction Report Flow

**Linear alignment:** NEW-33, Data Curator

**Current touchpoints:**

- `scripts/generateInteractionReports.ts`
- `scripts/parseInteractionReports.ts`
- `scripts/testParseInteractionReports.ts`
- `src/curation/nl-reports/`
- `src/curation/examples/`

**Codex task:**

- Keep report generation and parsing practical and testable.
- Preserve uncertainty and missing information in parsed outputs.

**Do not invent:**

- Required publication gates for report parsing.
- Hidden data mutation.

**Acceptance signal:**

- Reports can be generated, parsed, and tested with clear outputs.

**Verification:**

- `npm run updates:test-parser`

## EPIC 7 - Build, Deployment, And Quality

### P1-14 Build Verification

**Linear alignment:** NEW-37, Technical Lead

**Current touchpoints:**

- `package.json`
- `vite.config.ts`
- `src/`

**Codex task:**

- Keep build verification real and current.
- Treat large bundle warnings as follow-up signals unless the task is about
performance or deployment.

**Do not invent:**

- A CI requirement that does not exist.
- A deployment gate for docs-only work.

**Acceptance signal:**

- Production build passes after app or package changes.

**Verification:**

- `npm run build`

### P1-15 CI And GitHub Workflow Discovery

**Linear alignment:** NEW-37, Technical Lead

**Current touchpoints:**

- `.github/workflows/` if present.
- `package.json`.

**Codex task:**

- Inspect existing GitHub workflows before proposing CI changes.
- Align CI with real package scripts.

**Do not invent:**

- `.github/workflows/ci.yml` unless explicitly requested or clearly needed.
- Checks that cannot run in this repo.

**Acceptance signal:**

- CI docs or workflow changes match actual commands.

**Verification:**

- `rg --files .github package.json`
- Relevant package scripts.

## Suggested Execution Order

Use the smallest useful slice, not a waterfall:

1. Keep root guidance and automation docs lean.
2. Confirm TypeScript and package verification.
3. Improve dataset visibility for `UNK`, missing evidence, and uncertainty.
4. Use the UI to evaluate risk/safety behavior and capture actionable fixes.
5. Tighten targeted scripts and tests around changed behavior.
6. Improve Slack or external bridges only when they support current workflow.
7. Add CI/deployment changes only after inspecting what exists.

## Codex Execution Rules

Codex should:

- inspect this repository before planning changes
- use current paths and scripts
- keep diffs small and reversible
- produce reviewable outputs
- run real verification for changed behavior
- preserve uncertainty instead of hiding it
- support hands-on UI and dataset evaluation

Codex should not:

- create fake package/app structures to match old plans
- require Linear issues or PRs for every local edit
- treat `UNK`, missing evidence, or incomplete provenance as automatic blockers
- mutate production without explicit scope and approval
- add real secrets
- bypass human approval for consequential decisions

## Phase 1 Completion Criteria

Phase 1 is healthy when:

- docs reflect the actual repo and live Azure deployment
- TypeScript and relevant package checks are easy to run
- dataset uncertainty is visible and triageable
- UI-based evaluation is supported instead of blocked
- Slack and external service bridges are scoped and testable
- automation improves flow without taking over human authority
- no fictional architecture is introduced just to satisfy the backlog



================================================
FILE: AUTOMATION_README.md
================================================
# EntheoGen Automation & Workflow Execution

This document describes how EntheoGen uses workflow automation, role
augmentation, and PR-based execution around the live application and dataset.

The current system is treated as live and operational. Work should preserve
stability and avoid unnecessary foundational redesign, while still allowing
normal product, data, tooling, and reliability improvements.

## Documentation direction (NEW-31)

Canonical **tone**, **submission framing**, and **boundary** language for
product-facing work live in Linear:

- [Tone and direction guidance](https://linear.app/new-psychonaut/document/tone-and-direction-guidance-51ab8ce0ad71)
- [Submission intake how-to](https://linear.app/new-psychonaut/document/submission-intake-how-to-e14174e53d28)

Repo Markdown should stay aligned with those documents and with **current
paths** in `docs/automation/BACKEND_AND_DATA_FOUNDATIONS.md`,
`docs/automation/INTAKE_AND_INTEGRATION.md`, and
`docs/automation/QUALITY_AND_RELIABILITY.md`. Automation **supports** proposals,
parsing, verification, and review packets; **the human owner** retains final
approval for consequential dataset, safety, and deployment outcomes (see
`docs/governance.md`).

## Scope

This is not a build or setup guide. It defines how work is executed, how roles
interact, and how automation operates within the live workflow.

Included:

- Linear-driven workflow execution.
- Codex implementation and maintenance work.
- GitHub PR-based review for consequential system and dataset changes.
- Role-aligned automation responsibilities.
- Dataset interaction through controlled, reviewable workflows.
- Integrations with approved tools and services.

Current concrete surfaces named by this guide:

- `scripts/parseInteractionReports.ts`
- `src/curation/interaction-updates.jsonl`
- `scripts/workflow/stateMachine.ts`
- `scripts/workflow/transitionInteractionUpdateState.ts`
- `scripts/workflow/linearWorkflowAlignment.ts`
- `scripts/datasetPaths.ts`
- `scripts/buildAppDatasetFromBeta.ts`
- `scripts/consolidateJsonUpdates.ts`
- `scripts/generateDatasetChangelog.ts`
- `.github/workflows/azure-deploy.yml`
- `.github/workflows/ci.yml`
- `docs/automation/AUTOMATION_AGENTS.md`
- `docs/automation/QUALITY_AND_RELIABILITY.md`
- `docs/automation/AGENT_AND_SAFETY_OUTPUTS.md`
- `docs/automation/BACKEND_AND_DATA_FOUNDATIONS.md`
- `docs/automation/INTAKE_AND_INTEGRATION.md`
- `docs/automation/SUBMISSION_HOW_TO.md`

Not included:

- Autonomous replacement of human decision authority.
- Unreviewed production mutation.
- Unscoped database, schema, or infrastructure redesign.
- Bypassing safety, evidence, publication, or deployment gates.

## Core Principles

### Human Authority

Humans retain final authority over ethics, safety, evidence interpretation,
publication, participant welfare, and consequential product scope.

Automation may draft, extract, compare, summarize, flag, test, and implement
reviewable changes. It does not approve its own consequential outputs.

### Workflow Over Autonomy

Automation improves coordination, throughput, visibility, and quality. It does
not replace judgement, approval, or accountability.

### PR-Based Execution

Consequential system and dataset changes should be produced as reviewable
artifacts, normally GitHub branches and pull requests. Humans review and approve
before deployment.

Small local fixes, documentation edits, scripts, tests, and verification updates
may be made directly in the working tree when requested. They still need to be
reviewable and reversible.

### Linear As Workflow Authority

Linear defines work, ownership, state, and approval requirements. It is the
workflow authority, not a substitute for human judgement and not an execution
engine by itself.

The current Linear issue states are `Backlog`, `Todo`, `In Progress`,
`In Review`, `Done`, `Canceled`, and `Duplicate`. These states track work
execution and review readiness. They do not grant dataset approval, publication
approval, safety approval, or production deployment authority.

### Bounded Execution

Codex should stay within the intent of assigned work. It may inspect the repo,
run relevant verification, and make small adjacent fixes when needed to complete
the task safely.

If a task requires meaningful scope expansion, Codex should document the reason
and keep the resulting change reviewable.

## Operational Architecture

The workflow uses several tools. These tools support delivery; they do not
create independent authority.

- **Linear**: workflow control, state, ownership, and approvals.
- **Codex**: repo inspection, implementation, verification, and reviewable
  output.
- **Cursor**: optional reasoning, drafting, transformation, and editing support.
- **GitHub Copilot**: optional implementation acceleration.
- **GitHub**: version control, pull requests, review, and change history.
- **Azure**: current deployment target for the live application at
  `https://entheogen.azurewebsites.net/`.
- **Supabase**: allowed data, auth, storage, and database integration surface
  when explicitly scoped and safely verified.
- **Cloudflare/Wrangler**: allowed worker, edge, tooling, and deployment-support
  surface when explicitly scoped and safely verified.
- **Slack**: allowed communication, notification, triage, and workflow bridge
  surface when explicitly scoped.
- **Other approved tools**: allowed when they support the requested work, follow
  the same approval boundaries, and do not introduce unreviewed authority.

## Integration Allowances

Automation may interact with external services when the interaction is scoped to
the task, uses already-approved credentials or local configuration, and produces
reviewable output.

Allowed examples:

- Reading workflow state, issues, PRs, logs, diagnostics, or channel context.
- Running health checks, dry runs, local validation, and type checks.
- Posting or drafting Slack updates when explicitly requested.
- Preparing Supabase migrations, policies, queries, or schema changes for human
  review.
- Running Wrangler or Cloudflare commands for local development, validation, dry
  runs, and explicitly approved deployment-support work.
- Generating branches, PR descriptions, changelogs, summaries, and structured
  review packets.

Boundaries:

- Do not add or expose real secrets.
- Do not mutate production without explicit scope and approval.
- Do not publish autonomously.
- Do not modify schemas, databases, auth rules, or infrastructure unless the
  work is explicitly scoped and reviewable.
- Prefer dry runs, local verification, and PR-based changes before live effects.
- If a service action is high-impact or irreversible, stop and surface the
  approval requirement.

## Current Error Behavior

This repository does not currently centralize errors under a dedicated
`/packages/errors/` subsystem. Error handling is intentionally surface-specific:

- Deployed browser UI (`src/App.tsx`) uses React `error: string | null` plus a
  single user-facing readout message; diagnostics go to `console.error` (no
  shared JSON error envelope in the SPA).
- Workflow transitions and guards throw plain `Error` messages that are printed
  by CLI wrappers on failure.
- Validation scripts emit prefixed diagnostics (`ERROR:`, `WARN:`, `INFO:`),
  then summary counts and non-zero exit codes when errors exist.
- Slack integration helper (`scripts/slack/slackApi.ts`) throws on missing
  tokens or non-2xx HTTP; on HTTP 2xx it returns Slack JSON including `ok` /
  `error` fields without throwing when Slack sets `ok: false` (callers check
  `.ok` where required).
- Slack posting CLI emits JSON success/failure payloads (`ok: true/false`) for
  integration-safe consumption.
- Agent-oriented automation payloads may include `errors` arrays for
  report-level issues; those are not a universal runtime exception envelope.

For canonical automation-agent contract wording, see
`docs/automation/AUTOMATION_AGENTS.md`.

## Execution Flow

Typical consequential change flow:

```text
User or team need
↓
Linear issue or explicit scoped task (Backlog/Todo)
↓
Codex implementation and verification (In Progress)
↓
GitHub branch or reviewable working-tree diff (In Review when ready)
↓
Human review and approval
↓
Approved deployment pipeline (after human approval)
↓
Live Azure application
```

Approval and deployment gates must not be skipped for consequential changes.
Small non-production docs, scripts, tests, and local verification fixes do not
need ceremony beyond clear scope and reviewable diffs.

Current publication workflow surfaces in this repository:

- Workflow-state transition guard logic:
  - `scripts/workflow/stateMachine.ts`
  - `scripts/workflow/transitionInteractionUpdateState.ts`
  - `approved -> published` requires a non-empty transition note so publication
    state changes carry a review/approval reference
- Review and merge control:
  - GitHub branch + PR review process (human approval required)
- Deployment enforcement surface:
  - `.github/workflows/azure-deploy.yml` (build + deploy pipeline)
  - live target: `https://entheogen.azurewebsites.net`

There is no in-repo backend route at `/apps/api/routes/publish.*` in this
repository layout. Publication flow here is enforced through the workflow state
machine, review controls, and deployment pipeline above.

There is also no in-repo backend route at `/apps/api/routes/submission.*`.
Submission intake is currently file-first via:

- `scripts/parseInteractionReports.ts`
- `src/curation/interaction-updates.jsonl`
- `scripts/workflow/transitionInteractionUpdateState.ts`
- `scripts/workflow/linearWorkflowAlignment.ts` for recommended Linear state and
  owner-role sync guidance

## Role-Based Automation

Automation is aligned to human roles. It supports role responsibilities without
replacing role authority.

### Product Lead

Automation supports summaries, release visibility, planning context, issue
drafting, and workflow tracking.

The Product Lead retains scope decisions, approval authority, and governance
ownership.

### Data Curator

Automation supports structured drafts, **duplicate surfacing** (V2 validator
checks, consolidation `duplicate_signals` / `review_conflicts`, intake source-id
dedupe — not a `packages/agents/deduplication/` package), normalization,
formatting, evidence comparison, and changelog preparation.

The Data Curator retains scientific judgement and final content approval.

### Ethics Advisor

Automation supports risk flag surfacing, structured summaries, missing-context
identification, and escalation packets.

The Ethics Advisor retains ethical judgement and approval authority.

### Technical Lead

Automation supports implementation, CI/CD, testing, diagnostics, integration
work, and reliability improvements.

The Technical Lead retains architecture ownership and system integrity
authority.

### Beta Coordinator / UX

Automation supports intake, classification, summarization, issue creation, and
feedback synthesis.

The Beta Coordinator / UX role retains human interaction and experience
judgement.

## Dataset Interaction Model

The deployed dataset is the current authoritative baseline. It is not assumed to
be final or complete.

Dataset updates should be reviewable:

```text
proposed change -> branch or diff -> PR/review -> approval -> merge -> deployment
```

Automation may draft, extract, normalize, and compare dataset changes. Humans
approve scientific interpretation, safety classification, and publication.

Canonical dataset files should be named in the task or issue when a change
depends on them. Do not assume a source workspace's file layout matches this
repository.

Current canonical dataset helper surfaces in this repo are:

- `scripts/datasetPaths.ts` for canonical source path resolution
  (`getCanonicalDatasetSourcePaths`) and app export path resolution
  (`getAppDatasetExportPaths`).
- `scripts/buildAppDatasetFromBeta.ts` (`npm run dataset:build-beta`) for
  Beta CSV export (`substances.csv`, `interactions.csv`) into app snapshots.
- `scripts/consolidateJsonUpdates.ts` (`npm run json:consolidate`) for merging
  update artifacts into canonical dataset/index/schema files.
- `scripts/generateDatasetChangelog.ts` (`npm run changelog:dataset`) for
  PR-linked canonical change summaries used during review.

Canonical dataset files currently used by those helpers:

- `src/data/interactionDatasetV2.json`
- `knowledge-base/indexes/source_manifest.json`
- `knowledge-base/indexes/source_tags.json`
- `knowledge-base/indexes/citation_registry.json`
- `knowledge-base/schemas/source.schema.json`
- `knowledge-base/schemas/claim.schema.json`

App dataset export files currently written by those helpers:

- `src/data/substances_snapshot.json`
- `src/exports/interaction_pairs.json`

## Automation Components

Automation operates as role-aligned functions.

### Knowledge Steward

The Knowledge Steward structures data into schema-aligned drafts, separates
extracted facts from inferred suggestions, preserves uncertainty notes, and
generates summaries or changelogs.

Outputs are review material, not final approval.
For dataset-facing draft proposals (`src/curation/interaction-updates.jsonl`),
`reviewer_notes` should remain sectioned as `Extracted`, `Inferred`,
`Uncertainty`, and `Draft-only`.

### Safety Sentinel

The Safety Sentinel identifies risk signals, missing context, and escalation
needs.

Outputs are flags and recommendations, not final decisions.

### Workflow Integration

Linear tracks work and responsibility. GitHub tracks execution artifacts. Azure
is the current live deployment target. Supabase, Cloudflare/Wrangler, Slack, and
other approved tools may support the workflow within the boundaries above.

## Non-Automated Decisions

The following decisions remain human-controlled:

- Ethics approval.
- Safety classification approval.
- Publication approval.
- Participant welfare decisions.
- Final scientific claim interpretation.
- High-impact production or infrastructure changes.

Automation may prepare the materials that inform these decisions, but it does
not make or approve them.

## Definition Of Done

Automation alignment is healthy when:

- Linear, an explicit user request, or another scoped maintenance context
  defines the work and owner.
- Codex can build, fix, verify, and document bounded changes.
- Consequential changes are reviewable through GitHub or equivalent review.
- Human approval gates are preserved.
- The approved deployment pipeline controls live deployment.
- The dataset remains a protected authoritative baseline.
- Automation improves workflow without taking over authority.

## Acceptance And Verification

This guidance is aligned when a reader can identify:

- the present-tense repo surfaces involved in automation work
- what automation may do without extra ceremony
- what humans must approve before consequential outcomes
- what automation is prohibited from doing autonomously
- the command or observable evidence that verifies a change
- any residual risk, limitation, or missing infrastructure

For documentation-only guidance updates, verification is:

```sh
git diff --check
```

Expected output: the command exits successfully with no whitespace errors.

Residual limitation: this document describes current repo behavior and approval
boundaries. It does not prove production safety, dataset correctness, clinical
truth, publication readiness, or external-service health.

## Ongoing Work

Ongoing work may include workflow alignment, documentation clarity, automation
refinement, role-based execution improvements, product changes, dataset
corrections, integration work, reliability fixes, and normal implementation.

Foundational redesign should be explicitly scoped and reviewed, not smuggled
into routine automation work.

## References

- `AGENTS.md`
- `docs/automation/AUTOMATION_AGENTS.md`
- `docs/automation/DATASET_INTERACTION_FLOW.md`
- `docs/automation/SUBMISSION_INTAKE_FLOW.md`
- `AUTOMATION_GOVERNANCE.md`
- `AUTOMATION_PHASE_1_BACKLOG.md`

## Core Principle

Codex builds within EntheoGen. It does not govern EntheoGen.

Codex executes bounded work, produces reviewable outputs, verifies its changes,
and leaves consequential approval to humans and the approved workflow.



================================================
FILE: CHANGELOG.md
================================================
### Changelog (after Beta‑0‑1 wiki, **non‑exhaustive**)

## Unreleased

## After Beta‑0‑1 (wiki 2026-04-28) — repo highlights

### Documentation and governance
- Expanded automation documentation (intake/integration hub, backend and data foundations, quality and CI map, agent and safety outputs).
- Clarified Supabase’s role (Phase 1 analytics / exports) vs static SPA data.
- Added `docs/private-student-beta/` for parallel programme workflow: environments, GitLab guardrails, Linear-first linking, Jira sync policy, and Supabase CSV import notes under `exports/…/README.md`.
- `AGENTS.md` updated with durable workspace facts (e.g. dataset build vs `mechanism_categories`, Cloud Agent repo deps) and contributor preferences.

### Data and curation
- Interaction mechanism / field updates tied to dataset tickets (e.g. NEW-60 / NEW-61).
- `use field_notes and timing_guidance` reflected in pipeline/consumption where applicable.

### Housekeeping
- Continual-learning index and memory-updater–driven `AGENTS.md` refinements.
- Git ignore rules for local Supabase CSV snapshot duplicates under `exports/supabase_*/*.csv`.
- Routine merge / branch sync commits (PRs #15–27 and related).



================================================
FILE: index.html
================================================
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>EntheoGen</title>
    <meta
      name="description"
      content="Plant medicine interaction database for harm reduction guidance."
    />
    <link rel="canonical" href="https://www.entheogen.newpsychonaut.com" />
    <meta property="og:title" content="EntheoGen" />
    <meta
      property="og:description"
      content="Plant medicine interaction database for harm reduction guidance."
    />
    <meta property="og:type" content="website" />
    <meta property="og:url" content="https://www.entheogen.newpsychonaut.com" />
    <meta
      property="og:image"
      content="https://www.entheogen.newpsychonaut.com/entheogen-release-image-1.png"
    />
    <meta
      property="og:image"
      content="https://entheogen.azurewebsites.net/entheogen-release-image-1.png"
    />
    <meta property="og:image:width" content="1471" />
    <meta property="og:image:height" content="796" />
    <meta property="og:image:alt" content="EntheoGen release image" />
    <meta name="twitter:card" content="summary_large_image" />
    <meta name="twitter:title" content="EntheoGen" />
    <meta
      name="twitter:description"
      content="Plant medicine interaction database for harm reduction guidance."
    />
    <meta
      name="twitter:image"
      content="https://www.entheogen.newpsychonaut.com/entheogen-release-image-1.png"
    />
    <meta name="twitter:image:alt" content="EntheoGen release image" />
  </head>
  <body>
    <div id="root"></div>
    <script type="module" src="/src/main.tsx"></script>
  </body>
</html>



================================================
FILE: LICENSE
================================================
MIT License

Copyright (c) 2026 Steve Langsford Beale

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.



================================================
FILE: metadata.json
================================================
{
  "name": "EntheoGen",
  "description": "Evidence-based ceremonial psychedelic interaction guidance with explicit risk scales, source traceability, and transparent uncertainty handling.",
  "requestFramePermissions": []
}



================================================
FILE: package.json
================================================
{
  "name": "entheogen",
  "private": true,
  "version": "0.2.0",
  "type": "module",
  "scripts": {
    "dev": "vite --port=3000 --host=0.0.0.0",
    "build": "vite build",
    "preview": "npm run build && wrangler dev",
    "clean": "rm -rf dist",
    "lint": "npm run typecheck",
    "typecheck": "tsc --noEmit",
    "dataset:build-beta": "tsx scripts/buildAppDatasetFromBeta.ts",
    "dataset:paths": "tsx scripts/buildAppDatasetFromBeta.ts --print-paths",
    "changelog:dataset": "tsx scripts/generateDatasetChangelog.ts",
    "test:changelog": "tsx scripts/testDatasetChangelog.ts",
    "test:dataset-paths": "tsx scripts/testDatasetPaths.ts",
    "test:beta-mapping": "tsx scripts/testBetaDatasetMapping.ts",
    "test:dataset-helpers": "npm run test:dataset-paths && npm run test:beta-mapping",
    "test": "npm run test:validators",
    "migrate:interactions:v2": "tsx scripts/migrateInteractionsToV2.ts",
    "validate:interactions:v2": "npm run test:interactions:validate",
    "test:interactions:validate": "tsx scripts/validateInteractionsV2.ts",
    "test:interactions:v2": "tsx scripts/testInteractionClassification.ts",
    "test:validators": "npm run test:kb:validate && npm run test:interactions:validate",
    "test:validation-alignment": "npm run test:validators",
    "kb:extract": "tsx scripts/extract_claims.ts",
    "kb:promote": "tsx scripts/promote_reviewed_claims.ts",
    "claims:audit": "tsx scripts/audit_claims_pending.ts",
    "claims:promote-reviewed": "tsx scripts/promote_eligible_reviewed_claims.ts",
    "kb:link": "tsx scripts/link_claims_to_interactions.ts",
    "kb:validate": "npm run test:kb:validate",
    "test:kb:validate": "tsx scripts/validateKnowledgeBase.ts",
    "kb:test": "npm run test:kb:pipeline",
    "test:kb:pipeline": "tsx scripts/run_kb_tests.ts",
    "test:ui-adapter": "tsx scripts/testUIInteractionsAdapter.ts",
    "test:slack": "tsx scripts/slack/slackApi.test.ts",
    "test:workflow-states": "tsx scripts/workflow/stateMachine.test.ts",
    "test:workflow-transition-integration": "tsx scripts/workflow/transitionInteractionUpdateState.test.ts",
    "test:workflow-linear-alignment": "tsx scripts/workflow/linearWorkflowAlignment.test.ts",
    "test:workflow-write-path-guards": "tsx scripts/workflow/writePathGuard.test.ts",
    "test:workflow": "npm run test:workflow-states && npm run test:workflow-transition-integration && npm run test:workflow-write-path-guards",
    "json:consolidate": "tsx scripts/consolidateJsonUpdates.ts",
    "kb:ingest:alma": "tsx scripts/ingest_alma_interactions.ts",
    "kb:ingest:perplexity": "tsx scripts/ingest_perplexity_research.ts",
    "interactions:add-provisional": "tsx scripts/addProvisionalInteractions.ts",
    "reports:interactions": "tsx scripts/generateInteractionReports.ts",
    "reports:parse": "tsx scripts/parseInteractionReports.ts",
    "reports:transition-workflow": "tsx scripts/workflow/transitionInteractionUpdateState.ts",
    "updates:test-parser": "tsx scripts/testParseInteractionReports.ts",
    "test:submission-intake": "npm run updates:test-parser && npm run test:workflow-transition-integration",
    "agents:verify-knowledge-steward": "tsx scripts/verifyKnowledgeStewardContract.ts",
    "agents:verify-safety": "tsx scripts/verifySafetyAgentContracts.ts",
    "test:json-consolidation-reporting": "tsx scripts/testConsolidateJsonUpdatesReporting.ts",
    "test:suite:alignment": "npm run test:dataset-helpers && npm run test:workflow && npm run updates:test-parser && npm run kb:test && npm run test:ui-adapter && npm run test:slack && npm run test:workflow-linear-alignment",
    "ci:checks": "npm run typecheck && npm run test:validation-alignment && npm run test:submission-intake && npm run test:suite:alignment && npm run build",
    "workspace:baseline": "tsx scripts/checkWorkspaceBaseline.ts",
    "supabase:phase1-csv-pipeline": "tsx scripts/automation/supabasePhase1CsvPipeline.ts",
    "slack:post": "tsx scripts/slack/slackPost.ts",
    "agents:verify-knowledge-steward": "tsx scripts/verifyKnowledgeStewardContract.ts",
    "agents:verify-safety": "tsx scripts/verifySafetyAgentContracts.ts",
    "deploy": "npm run build && wrangler deploy"
  },
  "dependencies": {
    "@entheogen/shared-dataset": "github:chaosste/EntheoGen-Shared-Dataset#d39375b6d085a0d5dee08635317aaff880265d77",
    "@google/genai": "^1.29.0",
    "@tailwindcss/typography": "^0.5.19",
    "@tailwindcss/vite": "^4.1.14",
    "@vitejs/plugin-react": "^5.0.4",
    "better-sqlite3": "^12.4.1",
    "dotenv": "^17.2.3",
    "express": "^4.21.2",
    "lucide-react": "^0.546.0",
    "motion": "^12.23.24",
    "react": "^19.0.0",
    "react-dom": "^19.0.0",
    "react-markdown": "^10.1.0"
  },
  "devDependencies": {
    "@cloudflare/vite-plugin": "^1.31.0",
    "@types/express": "^4.17.21",
    "@types/node": "^22.14.0",
    "@types/pg": "^8.20.0",
    "autoprefixer": "^10.4.21",
    "pg": "^8.20.0",
    "tailwindcss": "^4.1.14",
    "tsx": "^4.21.0",
    "typescript": "~5.8.2",
    "vite": "^6.2.0",
    "wrangler": "^4.80.0"
  }
}



================================================
FILE: substances.csv
================================================
id,name,class,mechanism_tag,notes,deprecated,superseded_by,source_schema_version,source_generated_at
alcohol,Alcohol,Non Ceremonial,CNS depressant,Explicitly advised against with ayahuasca in provided text.,false,NULL,v2,2026-04-25 12:28:03.51+00
amphetamine_stims,Amphetamine Stimulants,Pharmaceutical Or Recreational,Monoamine releasing stimulant,Explicitly high risk with MAOI context; potential hypertensive crisis/serotonin toxicity.,false,NULL,v2,2026-04-25 12:28:03.51+00
antihypertensives,Antihypertensives,Pharmaceutical Class,Blood pressure modulation,Mentioned as risk area and also emergency management context.,false,NULL,v2,2026-04-25 12:28:03.51+00
antipsychotics,Antipsychotics,Pharmaceutical Class,Dopamine/serotonin modulation,Mixed source signals; treat as elevated caution/high risk with ayahuasca.,false,NULL,v2,2026-04-25 12:28:03.51+00
atypical_ad,Atypical Antidepressants,Pharmaceutical Class,Mixed serotonergic mechanisms,"Buspirone, trazodone, mirtazapine in psilocybin chart mostly blunted.",false,NULL,v2,2026-04-25 12:28:03.51+00
ayahuasca,Ayahuasca,Ceremonial Psychedelic,MAOI + DMT,Contains harmala alkaloids; interaction profile strongly MAOI-mediated.,false,NULL,v2,2026-04-25 12:28:03.51+00
belladonna,Belladonna,Deliriant,Anticholinergic deliriant,Marked distinct per request; no explicit risk ratings in provided documents.,false,NULL,v2,2026-04-25 12:28:03.51+00
benzodiazepines,Benzodiazepines,Pharmaceutical Class,GABAergic sedatives,Listed as generally low-risk emergency management option in supplied slides.,false,NULL,v2,2026-04-25 12:28:03.51+00
beta_blockers,Beta-Blockers,Pharmaceutical Class,Cardiovascular rate control,Rate-limiting beta-adrenergic antagonists; distinct from calcium-channel blockers.,false,NULL,v2,2026-04-25 12:28:03.51+00
beta_blockers_ccb,Beta-Blockers / Rate-Controlling CCBs,Pharmaceutical Class,Cardiovascular rate and pressure control,Aggregate node preserved for backward compatibility; superseded by beta-blockers and calcium channel blockers.,false,NULL,v2,2026-04-25 12:28:03.51+00
brugmansia,Brugmansia,Deliriant,Anticholinergic deliriant,Marked distinct per request; no explicit risk ratings in provided documents.,false,NULL,v2,2026-04-25 12:28:03.51+00
calcium_channel_blockers,Calcium Channel Blockers,Pharmaceutical Class,Cardiovascular rate and pressure control,Distinct class from beta-blockers; includes agent-specific differences in conduction and vasodilation.,false,NULL,v2,2026-04-25 12:28:03.51+00
cannabis,Cannabis,Ceremonial Or Recreational,Cannabinoid,Listed in lower-risk ayahuasca combinations.,false,NULL,v2,2026-04-25 12:28:03.51+00
clonidine,Clonidine,Pharmaceutical Class,Alpha-2 agonist sympatholytic,More sedating and hypotensive than guanfacine in many settings.,false,NULL,v2,2026-04-25 12:28:03.51+00
clonidine_guanfacine,Clonidine / Guanfacine,Pharmaceutical Class,Alpha-2 agonist sympatholytic,Aggregate node preserved for backward compatibility; superseded by clonidine and guanfacine.,false,NULL,v2,2026-04-25 12:28:03.51+00
cocaine,Cocaine,Recreational Stimulant,Monoamine reuptake inhibition,Contraindication list item with ayahuasca in source slides.,false,NULL,v2,2026-04-25 12:28:03.51+00
dox,DOx,Recreational Serotonergic,Psychedelic amphetamine series,Split from legacy aggregate node mdma_2cx_dox_nbome.,false,NULL,v2,2026-05-01 13:42:43.198765+00
five_meo_dmt,5-MeO-DMT,Ceremonial Psychedelic,Serotonergic tryptamine,Specifically flagged as dangerous with MAOIs in supplied sources.,false,NULL,v2,2026-04-25 12:28:03.51+00
guanfacine,Guanfacine,Pharmaceutical Class,Alpha-2 agonist sympatholytic,Similar class to clonidine but often somewhat less sedating.,false,NULL,v2,2026-04-25 12:28:03.51+00
kambo,Kambo,Ceremonial Adjunct,Ceremonial adjunct,Caution advised around co-presentation with ayahuasca.,false,NULL,v2,2026-04-25 12:28:03.51+00
ketamine,Ketamine,Pharmaceutical Or Clinical Psychedelic,NMDA-antagonist dissociative,"No formal ayahuasca interaction trials; concern is mainly confusion, sedation, and autonomic instability.",false,NULL,v2,2026-04-25 12:28:03.51+00
lamotrigine,Lamotrigine,Pharmaceutical Class,Anticonvulsant / sodium-channel modulation,Observational data suggest lower seizure concern than lithium with classic psychedelics.,false,NULL,v2,2026-04-25 12:28:03.51+00
lithium,Lithium,Pharmaceutical Class,Mood stabilizer / second-messenger modulation,Strong seizure signal reported in observational psychedelic co-use data.,false,NULL,v2,2026-04-25 12:28:03.51+00
lsd,LSD,Ceremonial Psychedelic,Serotonergic psychedelic,Included in lower-risk ayahuasca combination examples.,false,NULL,v2,2026-04-25 12:28:03.51+00
maoi_pharma,Pharmaceutical MAOIs,Pharmaceutical Class,Monoamine oxidase inhibition,Major contraindication category around ayahuasca and serotonergic combinations.,false,NULL,v2,2026-04-25 12:28:03.51+00
mdma,MDMA,Recreational Serotonergic,Serotonergic entactogen,Split from legacy aggregate node mdma_2cx_dox_nbome.,false,NULL,v2,2026-05-01 13:42:43.198765+00
mdma_2cx_dox_nbome,MDMA / 2C-x / DOx / NBOMe,Recreational Serotonergic,Serotonergic stimulant/psychedelic cluster,"Contraindication cluster with ayahuasca in source slides. Deprecated after entactogen split into mdma, two_c_x, dox, nbome_series.",true,mdma,v2,2026-05-01 13:42:43.198765+00
mescaline_peyote,Mescaline / Peyote,Ceremonial Psychedelic,Phenethylamine psychedelic,Listed with spacing guidance relative to ayahuasca.,false,NULL,v2,2026-04-25 12:28:03.51+00
methylphenidate,Methylphenidate,Pharmaceutical,Catecholaminergic stimulant,Contraindication list item with ayahuasca in source slides.,false,NULL,v2,2026-04-25 12:28:03.51+00
nbome_series,NBOMe Series,Recreational Serotonergic,NBOMe phenethylamine series,Split from legacy aggregate node mdma_2cx_dox_nbome.,false,NULL,v2,2026-05-01 13:42:43.198765+00
ndri_bupropion,NDRI (Bupropion),Pharmaceutical Class,Norepinephrine + dopamine reuptake inhibition,Psilocybin chart flags reduced seizure threshold and individualized risk.,false,NULL,v2,2026-04-25 12:28:03.51+00
nn_dmt,"N,N-DMT",Ceremonial Psychedelic,Serotonergic tryptamine,Referenced as generally lower risk with ayahuasca context than 5-MeO-DMT.,false,NULL,v2,2026-04-25 12:28:03.51+00
psilocybin,Psilocybin Mushrooms,Ceremonial Psychedelic,Serotonergic psychedelic,Classical psychedelic; medication interactions include blunting/intensification.,false,NULL,v2,2026-04-25 12:28:03.51+00
salvia,Salvia divinorum,Ceremonial Psychedelic,Atypical dissociative/dysphoric profile,Marked distinct per request; no explicit risk ratings in provided documents.,false,NULL,v2,2026-04-25 12:28:03.51+00
serotonergic_opioids,Serotonergic Opioids (Tramadol/Methadone/Meperidine/Tapentadol),Pharmaceutical Class,Opioid + serotonergic action,Contraindication list item with ayahuasca in source slides.,false,NULL,v2,2026-04-25 12:28:03.51+00
snri,SNRIs,Pharmaceutical Class,Serotonin + norepinephrine reuptake inhibition,Psilocybin chart: blunted effects; ayahuasca contraindication list includes SNRIs.,false,NULL,v2,2026-04-25 12:28:03.51+00
ssri,SSRIs,Pharmaceutical Class,Serotonin reuptake inhibition,Psilocybin chart: blunted effects; ayahuasca: serotonin syndrome risk.,false,NULL,v2,2026-04-25 12:28:03.51+00
tobacco_rape,Tobacco / Rapé,Ceremonial Adjunct,Nicotinic stimulant (traditional adjunct),Generally noted as acceptable with caveats on admixtures.,false,NULL,v2,2026-04-25 12:28:03.51+00
tricyclic_ad,Tricyclic Antidepressants,Pharmaceutical Class,Mixed monoamine reuptake effects,Psilocybin chart: intensified effects; specific tricyclics listed as contraindicated with ayahuasca.,false,NULL,v2,2026-04-25 12:28:03.51+00
two_c_x,2C-x,Recreational Serotonergic,Phenethylamine psychedelic series,Split from legacy aggregate node mdma_2cx_dox_nbome.,false,NULL,v2,2026-05-01 13:42:43.198765+00
yopo,Yopo,Ceremonial Psychedelic,5-MeO-DMT + bufotenine containing seeds,Source notes caution due active constituents.,false,NULL,v2,2026-04-25 12:28:03.51+00



================================================
FILE: tsconfig.json
================================================
{
  "compilerOptions": {
    "target": "ES2022",
    "experimentalDecorators": true,
    "useDefineForClassFields": false,
    "module": "ESNext",
    "lib": [
      "ES2022",
      "DOM",
      "DOM.Iterable"
    ],
    "skipLibCheck": true,
    "moduleResolution": "bundler",
    "isolatedModules": true,
    "moduleDetection": "force",
    "allowJs": true,
    "jsx": "react-jsx",
    "paths": {
      "@/*": [
        "./*"
      ]
    },
    "allowImportingTsExtensions": true,
    "noEmit": true
  }
}



================================================
FILE: vite.config.ts
================================================
import tailwindcss from '@tailwindcss/vite';
import react from '@vitejs/plugin-react';
import dotenv from 'dotenv';
import path from 'path';
import {defineConfig, loadEnv} from 'vite';

import { cloudflare } from "@cloudflare/vite-plugin";

export default defineConfig(({mode}) => {
  const sharedEnv = process.env.SHARED_ENV_PATH
    ? dotenv.config({ path: process.env.SHARED_ENV_PATH }).parsed ?? {}
    : {};
  const localEnv = loadEnv(mode, '.', '');
  const geminiApiKey =
    process.env.GEMINI_API_KEY ||
    localEnv.GEMINI_API_KEY ||
    sharedEnv.GEMINI_API_KEY ||
    sharedEnv.GOOGLE_API_KEY ||
    '';

  return {
    plugins: [react(), tailwindcss(), cloudflare()],
    define: {
      'process.env.GEMINI_API_KEY': JSON.stringify(geminiApiKey),
    },
    resolve: {
      alias: {
        '@': path.resolve(__dirname, '.'),
      },
    },
    server: {
      // HMR is disabled in AI Studio via DISABLE_HMR env var.
      // Do not modifyâfile watching is disabled to prevent flickering during agent edits.
      hmr: process.env.DISABLE_HMR !== 'true',
    },
  };
});



================================================
FILE: wrangler.jsonc
================================================
{
  "$schema": "node_modules/wrangler/config-schema.json",
  "name": "entheogen",
  // Rapid/manual submission intake is repository-file-first, not a Worker API
  // route. See docs/automation/SUBMISSION_HOW_TO.md before adding runtime
  // submission endpoints or deployment-side mutation behavior.
  "compatibility_date": "2026-04-05",
  "observability": {
    "enabled": true
  },
  "assets": {
    "not_found_handling": "single-page-application"
  },
  "compatibility_flags": [
    "nodejs_compat"
  ]
}



================================================
FILE: .env.example
================================================
GEMINI_API_KEY=
GOOGLE_API_KEY=
SHARED_ENV_PATH=
DISABLE_HMR=

APP_ID=
CLIENT_ID=
CHANNEL_ID=
CLIENT_SECRET=
SLACK_SIGNING_SECRET=
VERIFICATION_TOKEN=
OAUTH_TOKEN=
USER_OAUTH_TOKEN=
BOT_USER_OAUTH_TOKEN=
SLACK_APP_TOKEN=
SLACK_BOT_TOKEN=
SLACK_CHANNEL_ID=

# Optional: Postgres URL for `npm run supabase:phase1-csv-pipeline -- export`
# (Supabase direct or pooler; never commit real credentials).
# DATABASE_URL=postgresql://postgres:YOUR_PASSWORD@db.PROJECT_REF.supabase.co:5432/postgres



================================================
FILE: docs/AUTOMATION_WORKFLOW.md
================================================
# Automation Workflow Notes

This repo uses automation to prepare reviewable changes; humans keep authority
over safety interpretation, publication, and high-impact dataset decisions.

## Scope

Automation may work on concrete repo surfaces:

- app code in `src/`
- source/index/schema artifacts in `knowledge-base/`
- runtime snapshot artifacts in `src/data/` and `src/exports/`
- repeatable commands in `scripts/` and `package.json`
- reviewer-facing docs in `README.md`, `docs/`, and `.github/`

If a system, path, or external workspace is not present in this repository, do
not treat it as an operational dependency.

## Automation May Do

- Open scoped branches and PRs with reviewable diffs.
- Run local verification commands such as `npm run typecheck`,
- Run local verification commands such as `npm run lint`,
  `npm run validate:interactions:v2`, `npm run kb:validate`, and targeted
  `tsx scripts/...` checks.
- Generate candidate claims, provisional interaction updates, reports, and
  changelog-style summaries for reviewer approval.
- Record residual risks when evidence is sparse, generated artifacts were not
  rebuilt, or a command could not be run.
- Use the rapid/manual submission path documented in
  `docs/automation/SUBMISSION_HOW_TO.md` when Steve or Linear delegates a
  specific urgent interaction correction.

## Humans Must Approve

- Publication, release notes, and deployment interpretation.
- Safety classifications, evidence upgrades, and claims of clinical relevance.
- Promotion of pending claims into reviewed/rejected state.
- Any changelog entry that represents source-surface changes or reviewer
  context.

## Prohibited

- Do not commit secrets, private tokens, local credentials, or personal machine
  paths.
- Do not use AI synthesis as sole authority for risk grading or evidence
  upgrades.
- Do not bypass executable workflow-state or validation checks. Direct bypasses
  are defects to fix in code, not exceptions to document away.
- Do not describe absent infrastructure as active repo behavior.

## Source and Export Boundaries

- Source surfaces: `knowledge-base/sources/`, `knowledge-base/extracted/`,
  `knowledge-base/indexes/`, `knowledge-base/schemas/`, and the scripts that
  validate or transform them.
- App export/runtime surfaces: `src/data/interactionDatasetV2.json`,
  `src/data/substances_snapshot.json`, `src/exports/interaction_pairs.json`,
  and adapters such as `src/data/uiInteractions.ts`.

Changelog or report generation should name which surface changed. A source
claim update and an app snapshot rebuild are related, but they are not the same
review event.

## Acceptance Criteria

A change is ready for review when:

- The diff is scoped to the requested surfaces.
- Generated or local-only drift is either committed intentionally or removed.
- Relevant verification commands pass, or the PR summary explains exactly what
  was not run and why.
- Safety/evidence changes include traceability metadata or reviewer notes.
- Remaining limitations are explicit enough for a reviewer to decide what to do
  next.

## Verification Commands

Use the narrowest commands that cover the change:

```bash
npm run test:submission-intake
npm run typecheck
npm run validate:interactions:v2
npm run kb:validate
npm run test:ui-adapter
npm run lint
npm run validate:interactions:v2
npm run kb:validate
npx tsx scripts/testUIInteractionsAdapter.ts
```

## Output Expectations

Automation output should be PR-reviewable: changed files, commands run, command
results, and residual risks. It should not imply autonomous approval, release,
or clinical authority.

## Known Limitations

- Some source evidence is sparse or provisional.
- AI-generated research synthesis can help discovery, but not authority.
- App snapshots may lag source-surface updates until the relevant build or
  migration script is run.



================================================
FILE: docs/governance.md
================================================
# Governance And Escalation (Current Repo)

Purpose: this document defines how governance and escalation currently operate in this repository using Linear-controlled workflow state and PR-based execution.

## Scope

This document is scoped to concrete, live surfaces in this repo:

- Workflow policy and transition guards:
  - `scripts/workflow/stateMachine.ts`
  - `scripts/workflow/interactionUpdateWorkflow.ts`
  - `scripts/workflow/transitionInteractionUpdateState.ts`
- Linear role/state alignment helper:
  - `scripts/workflow/linearWorkflowAlignment.ts`
- Submission intake and draft update queue:
  - `scripts/parseInteractionReports.ts`
  - `src/curation/interaction-updates.jsonl`
- Governance and automation references:
  - `AUTOMATION_GOVERNANCE.md`
  - `AUTOMATION_README.md`
  - `docs/automation/AUTOMATION_AGENTS.md`
- Review and execution controls:
  - GitHub branches + pull requests
  - package scripts in `package.json`

Terminology note: `Linear` here means the Linear workflow application (issue and ownership control plane), not a mathematical concept.

## Operational Model

- Linear is the workflow control plane for issue state, ownership, and review readiness.
- GitHub is the execution and review plane for consequential changes (branch, PR, merge history).
- Workflow scripts enforce dataset transition rules and transition-history integrity.
- Humans retain approval authority for safety, publication, and production-impacting outcomes.

**Single-owner default:** one person may hold every Linear role in practice; the
role names still describe accountability **lanes** in
`scripts/workflow/linearWorkflowAlignment.ts`, not implied headcount. Automation
does not grant those approvals on anyone’s behalf.

Typical consequential flow:

```text
Linear issue or explicit scoped task
-> Codex implementation + verification
-> GitHub PR or reviewable diff
-> Human review/approval
-> approved deployment path
```

## Pre-Beta Operational Handoff (Development Pre-Beta Test)

This section applies to the pre-beta run of the Development Pre-Beta Test
project. Use the project documentation and Linear as the source of truth for
workflow progress, ownership, and review status.

Role boundaries for this pre-beta cycle:

- **Linear**: workflow progress and ownership tracking authority.
- **sb1397**: sole human approval and review owner for this test.
- **cursor**: structuring, drafting, and analysis support only.
- **codex**: codebase alteration tasks and verification.
- **githubcopilot**: PR drafting and review support (summaries, checklists,
  diff organization).

Lightweight handoff sequence:

```text
Linear issue or scoped task
-> cursor drafts/analysis (if needed)
-> codex implements + verifies changes
-> githubcopilot prepares PR-ready summary/diff
-> sb1397 reviews and approves
-> Linear status updated + next step recorded
```

Handoff rules (keep explicit and reviewable):

- Every handoff records the current owner and next action in Linear.
- Link any PR, doc edit, or verification output in the Linear update.
- Keep diffs small and reversible; call out any risk or uncertainty.
- No automation claims approval authority; sb1397 provides final review.

## Role Responsibilities (Current)

- Product Lead: scope, release timing, and publication approval ownership.
- Data Curator: evidence quality and structured record readiness.
- Ethics Advisor: safety/ethics review and approval gates.
- Technical Lead: system integrity and blocker resolution.
- Beta Coordinator / UX: intake triage and early workflow routing.

## Workflow State And Escalation Alignment

The dataset/workflow states currently enforced in code are:
`submitted`, `structured`, `curator_review`, `safety_review`, `approved`, `published`, `archived`, `blocked`.

State alignment and escalation routing should follow current script mappings:

| Workflow state | Linear state | Primary owner role | Escalate when | Escalate to | GitHub PR flow expectation |
| --- | --- | --- | --- | --- | --- |
| `submitted` | `Todo` | Beta Coordinator / UX | intake is ambiguous or evidence shape is incomplete | Data Curator | `not_required` |
| `structured` | `In Progress` | Data Curator | evidence conflicts or schema concerns appear | Data Curator + Technical Lead (if structural) | `recommended` |
| `curator_review` | `In Progress` | Data Curator | unresolved evidence conflict or safety concern appears | Ethics Advisor (safety), Product Lead (scope) | `recommended` |
| `safety_review` | `In Review` | Ethics Advisor | risk is unresolved or additional approval context is needed | Product Lead + Data Curator | `recommended` |
| `approved` | `In Review` | Product Lead | publication evidence link is missing | Product Lead | `required_for_publication` |
| `published` | `Done` | Product Lead | post-publication correction is required | Data Curator + Ethics Advisor (if safety related) | `already_published_or_retired` |
| `archived` | `Canceled` | Product Lead | record must be re-opened due to new evidence | Data Curator + Product Lead | `already_published_or_retired` |
| `blocked` | `Todo` | Technical Lead | blocker cannot be resolved in current lane | Technical Lead + Product Lead | `not_required` |

These workflow or Linear states indicate execution status; they do not independently grant publication, safety, or production approval.

## Governance Boundaries

Automation may:

- parse and structure draft records
- apply valid workflow transitions through governed scripts
- produce transition audit payloads and review-context output
- propose role-aligned review actions and PR flow expectations

Humans must approve:

- safety and ethics outcomes
- publication decisions (`approved -> published` lane intent)
- consequential production-impacting system changes
- final interpretation when evidence is conflicting or uncertain

Prohibited:

- bypassing workflow transition guards
- treating Linear state changes as approval artifacts
- publishing autonomously
- mutating production outside explicit scope and approval

## Risk-Based Guidance

Use conditional guidance rather than universal mandates:

- If a change is docs-only or local tooling-only, a reviewable diff with targeted checks is usually sufficient.
- If a change affects workflow, dataset records, or publication state, use PR-based review and preserve transition evidence.
- If uncertainty affects safety or publication, escalate early and keep uncertainty explicit in draft outputs.
- If uncertainty affects triage only, continue investigation while preserving review notes and ownership visibility.

## Acceptance Criteria (Testable Now)

- Governance responsibilities match current role ownership described in workflow alignment scripts.
- Escalation routes are consistent with the current workflow states and transition policy.
- Linear and PR-flow expectations reflect current code-level mappings.
- The document does not claim non-existent routes or unsupported automation authority.

## Verification

Run:

```bash
npm run test:workflow-linear-alignment
npm run test:workflow-transition-integration
npm run test:workflow
```

Expected outputs:

- `workflow-linear alignment assertions passed`
- `Interaction update workflow transition integration tests passed.`
- `Workflow state machine tests passed.` and `Workflow write-path guard passed.`

Residual risks and limitations:

- This document tracks current repo surfaces; role assignments and escalation routes must be updated when script mappings change.
- Linear state names represent workflow progress, not legal/scientific authority.
- Some escalation decisions remain context-specific and require human judgment beyond scripted validation.



================================================
FILE: docs/REPO_LAYOUT.md
================================================
# EntheoGen Repository Layout

This guide describes the source-controlled repository layout contributors and
automation should expect in this repo today. It focuses on checked-in project
structure and intentionally omits generated/vendor files such as `node_modules/`,
`dist/`, `.git/`, `.DS_Store`, local secrets, and cache output.

## System Map

```mermaid
flowchart LR
  sources["knowledge-base/sources<br/>human-curated source material"]
  claims["knowledge-base/extracted<br/>structured claims and review state"]
  indexes["knowledge-base/indexes<br/>registries and deterministic mappings"]
  scripts["scripts/<br/>ingestion, validation, migration, reports"]
  data["src/data<br/>app datasets and interaction adapters"]
  app["src/App.tsx + src/components<br/>React interaction UI"]
  public["public/ + docs/assets<br/>static public assets"]
  deploy["wrangler.jsonc + .github/workflows<br/>Cloudflare/Azure deployment surfaces"]

  sources --> scripts
  scripts --> claims
  claims --> indexes
  indexes --> scripts
  scripts --> data
  data --> app
  public --> app
  app --> deploy
```

## Repository Tree

```text
EntheoGen/
|-- AGENTS.md                         # repo guidance for coding agents
|-- README.md                         # public project overview and quickstart
|-- README.txt                        # plain-text project overview copy
|-- LICENSE                           # MIT license
|-- package.json                      # npm scripts, runtime deps, dev tooling
|-- package-lock.json                 # locked npm dependency graph
|-- tsconfig.json                     # TypeScript compiler configuration
|-- vite.config.ts                    # Vite app and Cloudflare plugin config
|-- wrangler.jsonc                    # Cloudflare deployment configuration
|-- index.html                        # Vite HTML entry point
|-- metadata.json                     # project metadata consumed by tooling
|-- entheogen-release-image-1.png     # root-level release image asset
|
|-- src/                              # application source and shipped datasets
|   |-- main.tsx                      # React/Vite bootstrap
|   |-- App.tsx                       # primary interaction-guide UI shell
|   |-- index.css                     # global styles
|   |-- unknown.csv                   # source data artifact for unknown cases
|   |-- components/                   # reusable React UI components
|   |   `-- ResearchModePanel.tsx
|   |-- data/                         # normalized interaction data layer
|   |   |-- aggregateNodeDecomposition.ts
|   |   |-- drugData.ts
|   |   |-- evidenceEpistemics.ts
|   |   |-- formal_interaction_rule_layer.json
|   |   |-- interactionDataset.ts
|   |   |-- interactionDatasetV2.json
|   |   |-- interactionSchemaV2.ts
|   |   |-- priorityInteractionOverrides.ts
|   |   |-- researchMode.ts
|   |   |-- sourceLinking.ts
|   |   |-- substances_snapshot.json
|   |   `-- uiInteractions.ts
|   |-- services/                     # external service clients
|   |   `-- geminiService.ts
|   |-- types/                        # TypeScript ambient declarations
|   |   |-- assets.d.ts
|   |   `-- markdown.d.ts
|   |-- exports/                      # generated/exported interaction artifacts
|   |   `-- interaction_pairs.json
|   |-- curation/                     # human-in-the-loop interaction updates
|   |   |-- interaction-updates.jsonl
|   |   |-- examples/
|   |   |-- nl-reports/
|   |   |   |-- incoming/
|   |   |   |-- parsed/
|   |   |   `-- failed/
|   |   `-- prompts/
|   `-- audit/                        # audit CSVs for evidence quality
|       |-- low-confidence.csv
|       `-- missing-evidence.csv
|
|-- knowledge-base/                   # evidence corpus and validation inputs
|   |-- README.md                     # knowledge-base operating notes
|   |-- archive/
|   |   `-- absorbed-updates/
|   |-- extracted/                    # machine-readable extracted knowledge
|   |   |-- claims/
|   |   |   |-- pending/
|   |   |   |-- reviewed/
|   |   |   `-- rejected/
|   |   |-- contraindications/
|   |   |-- mechanisms/
|   |   `-- risk-guidance/
|   |-- indexes/                      # registries used by deterministic tooling
|   |   |-- citation_registry.json
|   |   |-- deterministic-mappings.json
|   |   |-- source_manifest.json
|   |   `-- source_tags.json
|   |-- reports/                      # generated ingestion/consolidation reports
|   |   |-- alma_ingestion_report.json
|   |   |-- json_consolidation_report.json
|   |   |-- perplexity_ingestion_report.json
|   |   `-- provisional_interactions_insert_report.json
|   |-- schemas/                      # JSON schemas for KB artifacts
|   |   |-- claim.schema.json
|   |   `-- source.schema.json
|   `-- sources/                      # human-readable source documents
|       |-- Reference_List.md
|       |-- academic-papers/
|       |-- clinical-guidelines/
|       |-- expert-guidelines/
|       |-- legal-policy/
|       |-- pharmacology-reference/
|       `-- traditional-contexts/
|
|-- scripts/                          # operational scripts and validation suite
|   |-- buildAppDatasetFromBeta.ts
|   |-- migrateInteractionsToV2.ts
|   |-- validateInteractionsV2.ts
|   |-- validateKnowledgeBase.ts
|   |-- testUIInteractionsAdapter.ts
|   |-- testProvisionalInteractions.ts
|   |-- ingest_alma_interactions.ts
|   |-- ingest_perplexity_research.ts
|   |-- extract_claims.ts
|   |-- promote_reviewed_claims.ts
|   |-- promote_eligible_reviewed_claims.ts
|   |-- link_claims_to_interactions.ts
|   |-- generateInteractionReports.ts
|   |-- parseInteractionReports.ts
|   |-- kb-utils.ts
|   |-- perplexity-utils.ts
|   `-- run_kb_tests.ts
|
|-- docs/                             # contributor and project documentation
|   |-- REPO_LAYOUT.md                # this repository layout guide
|   |-- AUTOMATION_WORKFLOW.md        # automation scope and review boundaries
|   |-- automation/
|   |   |-- SUBMISSION_HOW_TO.md       # contributor/model/agent submission guide
|   |   |-- SUBMISSION_INTAKE_FLOW.md  # standard file-first intake path
|   |   `-- RAPID_MANUAL_INTAKE.md    # urgent manual interaction intake path
|   `-- assets/                       # README/demo/release media
|
|-- public/                           # static files served by the app
|   |-- public.html
|
|-- .github/                          # GitHub metadata and CI/CD
|   |-- FUNDING.yml
|   |-- PULL_REQUEST_TEMPLATE.md
|   |-- copilot-instructions.md
|   |-- ISSUE_TEMPLATE/
|   `-- workflows/
|       `-- azure-deploy.yml
|
`-- .cursor/                          # local Cursor hook state
```

## Primary Ownership Areas

| Area | Primary audience | Purpose |
| --- | --- | --- |
| `src/` | app developers, reviewers | React UI, normalized datasets, data adapters, service clients |
| `src/data/` | data-layer maintainers | UI-facing interaction model, app snapshots, and deterministic rule inputs |
| `src/curation/` | research/curation operators | Proposed interaction updates, natural-language report intake, parsing prompts |
| `knowledge-base/` | evidence reviewers, dataset maintainers | Source corpus, extracted claims, schemas, indexes, ingestion reports |
| `scripts/` | maintainers, automation operators | Dataset builds, migrations, validation, ingestion, report generation |
| `public/` and `docs/assets/` | project/comms owners | Static public assets, demo media, release visuals |
| `.github/` | maintainers | GitHub issue templates and deployment workflow metadata |
| `.cursor/` | local operators | Machine-local editor state; do not treat as product data |

## Data Surfaces

- Source surfaces live under `knowledge-base/`: source notes in `sources/`,
  schemas in `schemas/`, claim candidates in `extracted/`, and registries in
  `indexes/`.
- App export/runtime surfaces live under `src/data/` and `src/exports/`:
  `src/data/interactionDatasetV2.json`, adapter modules such as
  `src/data/uiInteractions.ts`, and exported interaction artifacts.
- Scripts move data between those surfaces. The usual verification commands are
  `npm run kb:validate`, `npm run validate:interactions:v2`, and
  `npm run typecheck`.
  `npm run kb:validate`, `npm run validate:interactions:v2`, and `npm run lint`.

## Practical Data Path

```text
knowledge-base/sources/
  -> scripts/*ingest* and scripts/extract_claims.ts
  -> knowledge-base/extracted/
  -> knowledge-base/indexes/
  -> scripts/buildAppDatasetFromBeta.ts or migration/validation scripts
  -> src/data/interactionDatasetV2.json and src/exports/interaction_pairs.json
  -> src/data/uiInteractions.ts
  -> src/App.tsx and src/components/
```

## Conventions For Adding Files

- Put user-facing app behavior in `src/`, with UI normalization centered in
  `src/data/uiInteractions.ts`.
- Put evidence sources, claim artifacts, schemas, and generated KB reports under
  `knowledge-base/`.
- Put repeatable operational work in `scripts/`, then expose it through
  `package.json` when it becomes part of the standard workflow.
- Put stakeholder-facing docs in `docs/`.
- Keep secrets in local environment files only. Do not commit live credentials,
  API keys, private tokens, or personal machine paths.

## Acceptance Criteria

- New paths named in docs exist in the repo or are clearly marked as planned.
- Source-surface changes under `knowledge-base/` pass `npm run kb:validate`.
- App data changes under `src/data/` pass `npm run validate:interactions:v2`.
- TypeScript or UI behavior changes pass `npm run typecheck`, plus focused
  tests when a touched script already has a test entry.
- TypeScript or UI behavior changes pass `npm run lint`, plus focused tests when
  a touched script already has a test entry.

## Residual Limits

This file is a human-readable map, not an automated manifest. If the tree drifts,
update this guide in the same PR as the structural change or call out the drift
for reviewer follow-up.



================================================
FILE: docs/schema.md
================================================
# Schema Reference (Current Repo)

Purpose: this document describes the schema contracts currently used by the
deployed EntheoGen app, app snapshot exports, and canonical dataset artifacts.

## Scope

This schema reference is intentionally scoped to concrete in-repo surfaces:

- Runtime TypeScript schema contract:
  `src/data/interactionSchemaV2.ts`
- Canonical interaction dataset artifact:
  `src/data/interactionDatasetV2.json`
- App snapshot artifacts consumed by the deployed app:
  `src/exports/interaction_pairs.json` and
  `src/data/substances_snapshot.json`
- Runtime readers of dataset artifacts:
  `src/data/interactionDataset.ts`, `src/data/drugData.ts`, and
  `src/data/uiInteractions.ts`
- Knowledge-base JSON Schemas:
  `knowledge-base/schemas/source.schema.json` and
  `knowledge-base/schemas/claim.schema.json`
- Canonical knowledge-base artifacts:
  `knowledge-base/indexes/source_manifest.json` and
  `knowledge-base/indexes/citation_registry.json`
- Active schema/shape validators:
  `scripts/validateInteractionsV2.ts` and `scripts/validateKnowledgeBase.ts`
- Dataset path helper:
  `scripts/datasetPaths.ts`
- App snapshot build path:
  `scripts/buildAppDatasetFromBeta.ts`

Out of scope:

- schema redesign
- dataset content edits
- migration proposals not represented in current implementation
- database migration or Supabase table changes
- deployed backend/API route changes

## Current Contract Surfaces

| Surface | Role | Enforcement |
| --- | --- | --- |
| `src/data/interactionSchemaV2.ts` | Primary typed contract for interaction dataset V2 structures and enums | TypeScript compile-time checks plus script-level runtime validation |
| `src/data/interactionDatasetV2.json` | Canonical interaction dataset artifact used in repo workflows | `scripts/validateInteractionsV2.ts` |
| `knowledge-base/schemas/source.schema.json` | JSON Schema for source manifest entries | `scripts/validateKnowledgeBase.ts` |
| `knowledge-base/schemas/claim.schema.json` | JSON Schema for extracted claims | `scripts/validateKnowledgeBase.ts` |
| `src/exports/interaction_pairs.json` and `src/data/substances_snapshot.json` | App snapshot artifacts consumed at runtime | Generated via `scripts/buildAppDatasetFromBeta.ts`; typed through runtime readers |

The deployed app reads static bundled artifacts. It does not currently depend on
a runtime backend schema endpoint for interaction lookups.

## Current Artifact Roles

- Canonical interaction source: `src/data/interactionDatasetV2.json`.
- App interaction snapshot: `src/exports/interaction_pairs.json`.
- App substance snapshot: `src/data/substances_snapshot.json`.
- Knowledge-base source schema:
  `knowledge-base/schemas/source.schema.json`.
- Knowledge-base claim schema:
  `knowledge-base/schemas/claim.schema.json`.

The canonical dataset and app snapshots are related but not identical. The
canonical V2 dataset stores structured classification, evidence, provenance,
audit, and validation metadata. The app snapshots store the flattened fields the
deployed UI reads for interaction display and substance lookup.

## Validator CLI diagnostics (not a schema field)

Interaction and knowledge-base validators (`scripts/validateInteractionsV2.ts`,
`scripts/validateKnowledgeBase.ts`) report issues as **prefixed stdout lines**
(`ERROR:`, `WARN:`, `INFO:`), then a summary and a **non-zero exit code** when
errors exist. That format is the current automation-facing signal; it is **not**
the same shape as agent JSON payload `errors[]` or browser UI strings (see
`docs/automation/AUTOMATION_AGENTS.md`, *Error Handling Surfaces*).
**Duplicate canonical pair keys** and related pair-shape checks are part of this
validator surface (see `docs/automation/BACKEND_INTERFACE.md`, *Duplicate detection
and conflicts (current)* / Linear **NEW-17**).

## Canonical Dataset V2 Shape

Top-level object (`src/data/interactionDatasetV2.json`):

- `schema_version`: currently `v2`
- `generated_at`: ISO timestamp string
- `substances`: array of substance objects
- `pairs`: array of interaction pair objects
- `sources`: array of dataset source objects

`substances[]` (`SubstanceV2`):

- `id`: string
- `name`: string
- `class`: optional string
- `mechanism_tag`: optional string
- `notes`: optional string
- `deprecated`: optional boolean
- `superseded_by`: optional string array

`sources[]` (`SourceV2`):

- `id`: string
- `title`: string
- `source_type`: enum (`primary_source`, `secondary_source`,
  `field_guidance`, `internal_research_update`, `ai_synthesis`,
  `generated_placeholder`, `none`)
- `reliability`: currently `unknown`
- `fingerprint`: optional string

`pairs[]` (`InteractionPairV2`):

- `key`: canonical pair key string
- `substances`: tuple of two substance IDs
- `classification`: object:
  - `code`: `InteractionCodeV2`
  - `status`: `InteractionStatus`
  - `confidence`: `ConfidenceLevel`
  - `risk_score`: number or `null`
  - `label`: optional string
  - `risk_assessment`: optional object with `level` and optional `rationale`
- `clinical_summary`: object with required `headline`; optional `mechanism`,
  optional `timing_guidance`, optional `field_notes`
- `mechanism`: object with `primary_category` and `categories[]`
- `evidence`: object:
  - `tier`: `EvidenceTierV2`
  - `support_type`: singular `EvidenceSupportType`
  - `source_refs`: array of source/claim references
  - `evidence_strength`: optional `EvidenceStrengthV2`
  - `status`: optional `EvidenceStatusV2` in the TypeScript contract, required
    by the current validator for non-self pairs
  - `review_state`: optional `ReviewStateV2` in the TypeScript contract,
    required by the current validator for non-self pairs
  - `review_notes`: optional string or `null`
  - `evidence_gaps`: optional string or `null`
- `provenance`: derivation, source-linking, and migration metadata. The current
  validator requires `source`, `confidence_tier`,
  `source_linking_method`, and `source_linking_confidence` for non-self pairs.
- `override_metadata`: override tracking with required `applied` boolean
- `audit`: validation and review metadata with `validation_flags[]` and
  `review_status`
- `validation`: grouped validation flags by severity; the current validator
  requires this for non-self pairs (`SELF` pairs are the exception)
- optional passthrough fields currently used by data workflows:
  `source_text`, `source_fingerprint`

Current validator rules to preserve for downstream automation:

- pair keys must be the sorted canonical `a|b` form
- active non-deprecated pair keys must be unique
- pair substances must exist in `substances[]`
- non-self pairs may not use `UNKNOWN` classification or `risk_score: 0`
- `SELF` pairs must use `classification.code: SELF` and risk score `-1`
- `THEORETICAL` pairs must use `evidence.tier: theoretical`
- `INFERRED` pairs must have `risk_score: null`
- non-self pairs must have a non-`unknown` primary mechanism category
- `mechanism.primary_category` must be present in `mechanism.categories[]`
- source references must point to IDs in `sources[]`, except explicit
  provisional gap-fill handling
- grouped `validation.flags` must match flat `audit.validation_flags`

## Enumerated Values (Runtime Contract)

Primary enum sets are defined in `src/data/interactionSchemaV2.ts`:

- Interaction code: `SELF`, `UNKNOWN`, `INFERRED`, `THEORETICAL`,
  `DETERMINISTIC`, `LOW`, `LOW_MOD`, `CAUTION`, `UNSAFE`, `DANGEROUS`
- Interaction status: `confirmed`, `inferred`, `low_confidence`,
  `missing_evidence`, `unknown`, `not_applicable`
- Confidence: `high`, `medium`, `low`, `none`, `not_applicable`
- Review state: `unreviewed`, `machine_inferred`, `human_reviewed`,
  `requires_review`, `needs_verification`
- Evidence status: `not_reviewed`, `no_data`, `limited_data`,
  `conflicting_evidence`, `mechanistic_inference`, `supported`,
  `provisional_secondary`
- Evidence support type: `direct`, `indirect`, `mechanistic`,
  `field_observation`, `traditional_context`, `extrapolated`,
  `direct_literature`, `class_level_literature`, `mechanistic_literature`,
  `adjacent_domain_literature`, `provisional_gap_fill`, `ai_synthesis`, `none`
- Source match type: `direct_pair`, `single_agent`, `drug_class`, `mechanism`,
  `adjacent_domain`, `source_gap`, `provisional_gap_fill`, `ai_synthesis`
- Derivation type: `explicit_source`, `curated_inference`, `decomposition`,
  `fallback_rule`, `generated_unknown`, `self_pair`
- Source kind: `primary_source`, `secondary_source`, `field_guidance`,
  `internal_research_update`, `ai_synthesis`, `generated_placeholder`, `none`
- Validation severity buckets: `critical`, `warning`, `info`
- Validation flag set: defined by `VALIDATION_FLAGS_V2` and consumed by
  both flat `audit.validation_flags` and grouped `validation.flags`

Observed canonical dataset values as of the current artifact include
`CAUTION`, `DANGEROUS`, `DETERMINISTIC`, `INFERRED`, `LOW_MOD`, `SELF`,
`THEORETICAL`, and `UNSAFE` classification codes. The enum contract allows
additional values listed above even when a value is not present in the current
artifact.

## App Snapshot Contracts

`src/exports/interaction_pairs.json` is the flattened interaction snapshot read
through `src/data/interactionDataset.ts`, `src/data/drugData.ts`, and
`src/data/uiInteractions.ts`.

Each app interaction row currently uses:

- `substance_a_id`: string
- `substance_b_id`: string
- `pair_key`: canonical pair key string
- `origin`: `self`, `explicit`, `fallback`, or `unknown`
- `interaction_code`: app/runtime code such as `LOW`, `LOW_MOD`, `CAU`, `UNS`,
  `DAN`, `UNK`, `SELF`, `INFERRED`, `THEORETICAL`, or `DETERMINISTIC`
- `interaction_label`: display label string
- `risk_scale`: number
- `summary`: display summary string
- `confidence`: display/source confidence string; current snapshot values
  include `high`, `medium`, `low`, and `n/a`
- `mechanism`: string or `null`
- `mechanism_category`: category string used for UI normalization
- `timing`: string or `null`
- `evidence_gaps`: string or `null`
- `evidence_tier`: string or `null`
- `field_notes`: string or `null`
- `sources`: string
- `source_refs`: string array
- `source_fingerprint`: string

`src/data/substances_snapshot.json` is the flattened substance snapshot read by
`src/data/drugData.ts`.

Each app substance row currently uses:

- `id`: string
- `name`: string
- `class`: string
- `mechanismTag`: string
- `notes`: string
- `deprecated`: optional boolean
- `supersededBy`: optional string array

The UI normalization layer in `src/data/uiInteractions.ts` is the preferred
surface for display behavior. It turns raw app snapshot fields into
`UIInteraction` fields such as `riskDisplayLabel`, `mechanismDisplayLabel`, and
`confidenceLabel`; downstream UI code should prefer those normalized fields over
raw dataset fields.

## Knowledge-Base Schema Contracts

`knowledge-base/schemas/source.schema.json`:

- Required fields: `source_id`, `title`, `source_type`, `authority_level`,
  `evidence_domain`, `url_or_path`, `review_state`
- `source_type` enum includes `academic_paper`, `clinical_guideline`,
  `expert_guideline`, `expert_dataset`, `ai_synthesis`, `traditional_context`,
  `pharmacology_reference`, `legal_policy`
- `review_state` enum is `unreviewed`, `extracted`, `validated`, `rejected`
- `additionalProperties` is currently `true`

`knowledge-base/schemas/claim.schema.json`:

- Required fields: `claim_id`, `source_id`, `claim`, `claim_type`, `entities`,
  `review_state`
- Contains structured fields for `supports_pairs`, `clinical_actionability`,
  `provenance`, `source_specific`, and `evidence_status`
- `claim_type` enum is `mechanism`, `interaction`, `risk`, `contraindication`,
  `guidance`
- `review_state` enum is `machine_extracted`, `needs_verification`,
  `human_reviewed`, `rejected`, `needs_revision`
- `evidence_status` enum is `supported`, `mechanistic_inference`,
  `provisional_secondary`, `limited_data`, `no_data`, `not_reviewed`,
  `conflicting_evidence`
- `additionalProperties` is currently `true`

## Read/Write Pathways

Read pathways:

- App runtime reads `src/exports/interaction_pairs.json`,
  `src/data/interactionDatasetV2.json`, and `src/data/substances_snapshot.json`
  via `src/data/interactionDataset.ts`, `src/data/drugData.ts`, and
  `src/data/uiInteractions.ts`.
- Validation and ingestion scripts read canonical dataset and knowledge-base
  artifacts from `src/data/` and `knowledge-base/`.

Write pathways:

- App snapshot artifacts are written by `scripts/buildAppDatasetFromBeta.ts`.
- Canonical dataset/index/schema artifacts may be updated by scoped scripts such
  as `scripts/consolidateJsonUpdates.ts` and domain ingestion/linking scripts.
- Schema definition files are updated only when a scoped schema change issue is
  explicitly approved.
- Root `substances.csv` and `interactions.csv` can be used as snapshot build
  inputs when `npm run dataset:build-beta -- .` is intentionally in scope.

## Boundaries And Approvals

Automation may:

- validate schema conformance with the existing scripts
- generate schema-alignment documentation
- prepare review artifacts showing affected schema surfaces
- inspect current field sets and enum usage in canonical artifacts
- generate PR-linked changelog evidence for canonical source changes

Humans must approve:

- changes to schema files or enum contracts
- canonical dataset structure changes
- any migration that may impact deployed behavior or downstream automation
- interpretation-level classification or evidence changes
- production deployment decisions after schema-affecting work

Prohibited in this issue scope:

- introducing new schema subsystems
- modifying schema implementations while claiming docs-only alignment
- silently changing canonical artifact structure outside reviewable workflows
- changing app snapshot artifacts, CSV inputs, or knowledge-base artifacts as
  part of this documentation-only alignment

## Risk-Based Guidance

- Use targeted verification when changes are docs-only or contract-clarification
  only.
- Run full validation gates when a change touches schema definitions, validators,
  or canonical dataset artifacts.
- If a docs claim depends on runtime-required conditions, prefer validator truth
  over TypeScript optionality and record the condition explicitly.
- Treat fields with `additionalProperties: true` as extensible but not
  unconstrained; document observed usage before adding new keys.
- When downstream automation needs display behavior, use normalized
  `UIInteraction` fields instead of raw snapshot fields.
- When downstream automation needs canonical evidence or provenance behavior,
  use `InteractionDatasetV2` fields and validation scripts rather than app
  snapshot display fields.

## Acceptance Criteria (Testable Now)

- `docs/schema.md` maps directly to active schema sources in this repository.
- The doc distinguishes canonical V2 dataset schema from deployed app snapshot
  schemas.
- Field definitions are explicit and consistent with current TypeScript and JSON
  schema contracts.
- Validator-required conditions are called out separately from TypeScript
  optional fields where they differ.
- The doc states boundaries for automation, human approval, and prohibited
  actions.
- The doc includes runnable verification commands and expected outcomes.
- This documentation update changes no implementation, schema, dataset, CSV, or
  app snapshot artifacts.

## Verification

Run:

```bash
npm run typecheck
npm run test:interactions:validate
npm run test:kb:validate
npm run test:ui-adapter
```

Expected outputs:

- `npm run typecheck` completes without TypeScript errors.
- `npm run test:interactions:validate` prints
  `Validation complete. errors=0 ...` (warnings/info may be non-zero).
- `npm run test:kb:validate` prints
  `KB validation complete. errors=0 ...`.
- `npm run test:ui-adapter` prints
  `UI interaction adapter assertions passed.`

Residual risks and limitations:

- Runtime TypeScript contracts and JSON Schema contracts are complementary but
  not perfectly symmetrical.
- TypeScript optionality and validator-required conditions differ for some V2
  fields; downstream automation should treat validator behavior as the release
  gate.
- `additionalProperties: true` in knowledge-base schemas allows extension keys,
  so downstream consumers should rely on required/enumerated fields plus
  validator behavior.
- Record counts and timestamps in canonical artifacts change over time; this doc
  describes structure and enforcement surfaces, not fixed content values.
- Supabase migration files may define future or adjacent database surfaces, but
  this document describes the deployed app snapshot and canonical in-repo schema
  artifacts used by current validation.



================================================
FILE: docs/automation/AGENT_AND_SAFETY_OUTPUTS.md
================================================
# Agent and safety outputs (current)

Purpose: map **assisted agent and safety packages** to real repo surfaces,
review ownership, and **observable** verification commands. Aligns Linear
**NEW-34** (group) with completed child work (**NEW-16**, **NEW-17**, **NEW-18**,
**NEW-19**, **NEW-20**). This file is descriptive; it does not grant automation
any authority beyond what the contracts and workflow code already enforce.

## Authority model

- Outputs are **drafts** or **review-facing signals** only.
- **Data Curator** — structured dataset-facing proposals and evidence
  resolution (`structured`, `curator_review` in workflow alignment).
- **Ethics Advisor** — safety/ethics interpretation and escalation decisions
  (`safety_review`).
- **Product Lead** — publication staging and closure (`approved`, `published`,
  `archived`).
- Workflow ↔ Linear expectations: `scripts/workflow/linearWorkflowAlignment.ts`.

No package in `packages/agents/` performs autonomous merge, publish, or Linear
issue creation.

## Package inventory

| Component | Directory | Machine contract | Human-facing example | Verify |
| --- | --- | --- | --- | --- |
| Knowledge Steward | `packages/agents/knowledge_steward/` | `output-contract.json` | `examples/interaction-draft.example.json` | `npm run agents:verify-knowledge-steward` |
| Safety Rules | `packages/agents/safety_rules/` | `rules.json` | `examples/high-risk-interaction.example.json` | `npm run agents:verify-safety` |
| Safety Sentinel | `packages/agents/safety_sentinel/` | `output-contract.json` | `examples/safety-signal.example.json` | `npm run agents:verify-safety` |

Verifier scripts: `scripts/verifyKnowledgeStewardContract.ts`,
`scripts/verifySafetyAgentContracts.ts`.

## Dataset and intake surfaces (contract alignment)

Knowledge Steward and Safety Sentinel contracts stay compatible with:

- `src/data/interactionSchemaV2.ts` — enums and interaction shape used by
  validators and UI adapters.
- `src/curation/interaction-update` workflow fields on proposals produced by
  `scripts/parseInteractionReports.ts` and stored in
  `src/curation/interaction-updates.jsonl`.
- `scripts/workflow/stateMachine.ts` and
  `scripts/workflow/transitionInteractionUpdateState.ts` — allowed workflow
  states and transition guards.
- Knowledge-base JSON Schemas under `knowledge-base/schemas/`.

Repo intake how-to (operational): `docs/automation/SUBMISSION_HOW_TO.md`.

## Summary outputs (no `packages/agents/summarization/`)

Some Linear scope text referenced `packages/agents/summarization/`; **that
directory does not exist** in this repository. Summary-shaped behavior is
implemented at:

| Surface | Role |
| --- | --- |
| `src/services/geminiService.ts` | Rule-based markdown readouts for the deployed app (not a JSON agent envelope). |
| `scripts/parseInteractionReports.ts` | NL report → `InteractionUpdateProposal` with `reviewer_notes` and `proposed_changes` aligned to V2 field paths. |
| `scripts/generateInteractionReports.ts` | Generates curator-facing report text consumed upstream of parsing (when used in that flow). |

Regression coverage for parser / proposal shape: `npm run updates:test-parser`
(see `docs/testing/TEST_SUITE_MAP.md`, `agent_output_contracts`).

## Duplicate and conflict signals

Canonical duplicate detection and consolidation reporting: see
`docs/automation/BACKEND_INTERFACE.md` (*Duplicate detection and conflicts*) and
`docs/automation/AUTOMATION_AGENTS.md` (same heading). Knowledge Steward drafts
include `duplicate_conflict_checks` as **review-facing** hypotheses only.

## Safety rules ↔ Sentinel ↔ workflow

- `packages/agents/safety_rules/rules.json` defines `workflow_labels`,
  `review_owners`, `flag_categories`, and per-rule routing metadata.
- `scripts/verifySafetyAgentContracts.ts` checks that rules and Sentinel
  examples remain compatible with contract enums (workflow labels, owners,
  severities, flag categories).
- `packages/agents/safety_sentinel/output-contract.json` includes
  `linear_escalation` **draft** fields (routing context). Actual Linear issue
  creation and outcomes require human action; see
  `packages/agents/safety_sentinel/README.md` (*Linear Routing Fields*).
- `workflow_effect` and related Sentinel fields are recommendations for review,
  not autonomous workflow mutations.

## Product direction (external)

Tone and submission-intake guidance maintained in Linear (for example
[Submission intake how-to](https://linear.app/new-psychonaut/document/submission-intake-how-to-e14174e53d28)
and
[Tone and direction guidance](https://linear.app/new-psychonaut/document/tone-and-direction-guidance-51ab8ce0ad71))
informs how humans and agents **should** write drafts. Repo contracts do **not**
embed those URLs as machine-checkable gates (see `AGENTS.md`, *Verification*).

## Observable verification

```bash
npm run agents:verify-knowledge-steward
npm run agents:verify-safety
```

Expect **exit code 0** after any edit to agent contracts, examples, or
`rules.json`.



================================================
FILE: docs/automation/AUTOMATION_AGENTS.md
================================================
# EntheoGen Automation Agents

## Core Principle

Automation supports EntheoGen. It does not control EntheoGen.

Work may come from Linear, direct user instruction, maintenance context, or
other explicit sources. Codex executes tasks. Humans approve outcomes. The
system enforces technical results, not project-management ceremony.

Terminology note: `Linear` in this document always means the Linear workflow
application (issue/state orchestration layer). It does not refer to
mathematical "linear" concepts (for example linear regression).

Linear issue states are operational signals: `Backlog`, `Todo`, `In Progress`,
`In Review`, `Done`, `Canceled`, and `Duplicate`. Automation may move work
between these states when scoped to the issue, but those transitions are not
human approval for dataset, publication, safety, or production outcomes.

## Automation Role

Automation supports workflow execution, role augmentation, and structured output
generation. It does not replace human authority, approval, or governance.

Automation outputs must be reviewable and non-destructive. Consequential system
and dataset changes should be PR-based. Automation may use Linear as workflow
context when available and operates conservatively under uncertainty, but a
missing Linear issue number is not a blocker or approval signal.

Automation may interact with approved services and tools such as Azure,
Supabase, Cloudflare/Wrangler, Slack, GitHub, Linear, Cursor, GitHub Copilot,
and other approved local or hosted tools when the interaction is scoped, uses
approved credentials or local configuration, and preserves human approval
boundaries.

Technical verification must stay separate from project-management ceremony.
It is appropriate to test code behavior, data validity, workflow transition
logic, build output, and runtime contracts. It is not appropriate to add tests,
CI checks, scripts, or guards that fail because optional process metadata is
missing or worded differently, including Linear issue numbers, PR-template
anchors, branch names, provenance fields, checklist completion, or
agent/delegate labels. Those fields may support traceability, but they must not
impede execution, review, CI, merge, or normal repository use unless Stephen
explicitly asks for enforcement.

Before adding any test, script, CI check, or package command, confirm it proves
runtime, code, data, schema, build, or executable workflow behavior. If it would
fail because a Linear reference, PR-template field, branch name, checklist item,
provenance note, issue label, agent identity, or documentation anchor is missing
or worded differently, do not add it.

For Steve-directed rapid manual submissions and standard natural-language
report parsing, use `docs/automation/SUBMISSION_HOW_TO.md`. That guide is a
reference layer only; it does not replace the Knowledge Steward output
contract, parser scripts, workflow transition guards, or PR review.

For package paths, contracts, summary surfaces (no `summarization/` package),
safety rule alignment, and verification commands, see
`docs/automation/AGENT_AND_SAFETY_OUTPUTS.md` (Linear **NEW-34**).

For backend vs static app, dataset paths, validators, and audit/trace surfaces
(with explicit non-present `packages/*` paths), see
`docs/automation/BACKEND_AND_DATA_FOUNDATIONS.md` (Linear **NEW-32**).

For intake (file-first submission), Linear/GitHub control plane, and what is
**not** an in-repo integration package, see
`docs/automation/INTAKE_AND_INTEGRATION.md` (Linear **NEW-33**).

For **canonical tone and submission framing** (Linear) versus **repo-technical**
Markdown, see `AUTOMATION_README.md` (*Documentation direction*) and the links
there (Linear **NEW-31** alignment pass).

## Output Discipline

Automation outputs must:

- Distinguish extracted facts from inferred suggestions.
- Identify missing information.
- Preserve uncertainty notes.
- Surface errors explicitly; do not fail silently.

## Audit Compatibility

Automation records should include these audit-compatible fields as a target
contract:

- `item_id`
- `actor`
- `timestamp`
- `action_context`
- `rationale`

Current workflow transition enforcement today (`scripts/workflow/stateMachine.ts`
and `scripts/workflow/transitionInteractionUpdateState.ts`) guarantees:

- `actor` (via transition context)
- `timestamp` (stored as transition `at`)
- optional `note` for transition metadata

`item_id`, `action_context`, and `rationale` are recommended audit fields for
automation outputs and should be added by the producing component where
available.

## Hard Prohibitions

Automation must not:

- Mutate production without explicit scope and approval.
- Publish autonomously.
- Modify schemas, databases, auth rules, or infrastructure unless explicitly
  scoped by a user request, issue, PR, or approved maintenance lane and kept
  reviewable.
- Treat workflow-state updates as approval decisions.
- Bypass human approval gates.
- Bypass workflow transition guards for publication-aligned state changes.
- Add technical checks that enforce project-management ceremony or optional
  traceability metadata.

## Components

### Knowledge Steward

The Knowledge Steward supports the Data Curator and Product Lead by helping
extract, normalize, compare, and summarize knowledge artifacts. It may suggest
updates, identify conflicts, and prepare structured review material, but humans
approve changes.

Current repo output surfaces for this component are draft-focused:

- `scripts/parseInteractionReports.ts` writes `InteractionUpdateProposal` lines
  to `src/curation/interaction-updates.jsonl`
- `src/curation/prompts/nl-report-to-jsonl.md` defines the proposal prompt
  contract used for proposal drafting

```json
{
  "component": "knowledge_steward",
  "item_id": "NEW-000",
  "actor": "codex",
  "timestamp": "2026-04-30T00:00:00.000Z",
  "action_context": "summarize candidate interaction evidence",
  "rationale": "prepare reviewable curator input without changing source data",
  "extracted_facts": [
    {
      "source": "placeholder-source-id",
      "fact": "Extracted fact stated by the source.",
      "confidence": "medium"
    }
  ],
  "inferred_suggestions": [
    {
      "suggestion": "Suggested review action.",
      "basis": "Why the suggestion follows from the extracted facts.",
      "confidence": "low"
    }
  ],
  "missing_information": [
    "Information needed before approval."
  ],
  "uncertainty_notes": [
    "Known ambiguity or limitation."
  ],
  "review_required_by": [
    "Data Curator",
    "Product Lead"
  ],
  "review_draft": {
    "draft_type": "interaction_update_proposal",
    "target_artifact": "src/curation/interaction-updates.jsonl",
    "status": "proposed",
    "workflow_state": "submitted",
    "proposal_fields": {
      "pair": [
        "ketamine",
        "serotonergic_opioids"
      ],
      "requested_change": {
        "classification.code": "CAUTION",
        "classification.confidence": "medium"
      },
      "reviewer_notes": "Extracted: <facts>. Inferred: <candidate interpretation>. Uncertainty: <limitations>. Draft-only: humans must approve interpretation and downstream use."
    }
  },
  "errors": []
}
```

`reviewer_notes` in dataset-facing proposals should keep sectioned separation:
`Extracted`, `Inferred`, `Uncertainty`, and `Draft-only`.

### Safety Sentinel

The Safety Sentinel supports the Ethics Advisor, Product Lead, and Data Curator
by identifying safety risks, approval gaps, and uncertainty that should block or
escalate automation output. It may recommend review paths, but it does not make
governance decisions.

```json
{
  "component": "safety_sentinel",
  "item_id": "NEW-000",
  "actor": "codex",
  "timestamp": "2026-04-30T00:00:00.000Z",
  "action_context": "screen proposed automation output",
  "rationale": "surface safety and governance issues before human approval",
  "extracted_facts": [
    {
      "source": "placeholder-source-id",
      "fact": "Extracted safety-relevant fact.",
      "confidence": "high"
    }
  ],
  "risk_flags": [
    {
      "risk": "Potential safety concern.",
      "severity": "medium",
      "basis": "Evidence or policy reason for the flag."
    }
  ],
  "inferred_suggestions": [
    {
      "suggestion": "Escalate for ethics review.",
      "basis": "Why escalation is warranted.",
      "confidence": "medium"
    }
  ],
  "missing_information": [
    "Information needed before safe approval."
  ],
  "uncertainty_notes": [
    "Known ambiguity or limitation."
  ],
  "approval_gate": {
    "required": true,
    "owner": "Ethics Advisor",
    "reason": "Safety risk requires human review."
  },
  "errors": []
}
```

## Error Handling Surfaces (Current)

There is no single in-repo `/packages/errors/` subsystem in this repository
today. Error handling is surface-specific and should be documented/consumed
accordingly.

Current behavior by surface:

- Deployed browser UI (`src/App.tsx`) keeps readout failures in React state
  (`error: string | null`) with one user-facing string in the rule-based
  context panel; `console.error` is used for diagnostics. Favorites JSON
  load failures log only and do not populate `error`.
- Workflow transition CLI (`scripts/workflow/transitionInteractionUpdateState.ts`)
  and workflow modules (`scripts/workflow/*.ts`) throw plain `Error` messages
  for invalid input/transition/history conditions. The CLI prints the message to
  stderr and exits non-zero.
- Validation CLIs (`scripts/validateKnowledgeBase.ts`,
  `scripts/validateInteractionsV2.ts`) accumulate string diagnostics, print
  prefixed lines (`ERROR:`, `WARN:`, `INFO:`), then emit a summary and set a
  non-zero exit code when errors exist.
- Integration transport helper (`scripts/slack/slackApi.ts`) throws plain
  `Error` on missing credentials or non-2xx HTTP responses. On HTTP 2xx it
  returns the parsed Slack body as-is: Slack may set `ok: false` with an
  `error` string without an exception; callers must inspect `.ok` when they
  need to branch (for example `scripts/slack/slackPost.ts` after
  `chat.postMessage`).
- Integration CLI wrapper (`scripts/slack/slackPost.ts`) emits JSON output for
  automation consumers:
  - success: `{ "ok": true, ... }`
  - failure: `{ "ok": false, "error": "<message>" }`
- Agent output contracts in this document use an `errors` array for
  payload-level reporting. That field is not a global runtime exception
  envelope.

Future standardization of richer error envelopes is allowed, but not required
for current correctness.

## Duplicate detection and conflicts (current)

There is **no** `packages/agents/deduplication/` package in this repository.
Duplicate surfacing and conflict reporting are implemented in **validators**,
**consolidation tooling**, **intake parsing**, and **agent draft contracts** —
not a standalone deduplication microservice.

Current behavior by surface:

- **Canonical dataset gate:** `scripts/validateInteractionsV2.ts` rejects
  duplicate `pair.key` entries, duplicate **active** (non-deprecated) canonical
  pair keys, and inconsistent / duplicated validation flag groupings for a pair.
- **Knowledge-base consolidation:** `scripts/consolidateJsonUpdates.ts` emits
  `duplicate_signals` and `review_conflicts` on its JSON report so curators can
  review merges, suppressed duplicate refs, and blocked inserts without a new
  index store.
- **NL intake:** `scripts/parseInteractionReports.ts` deduplicates structured
  source refs when extracting proposals and dedupes non-empty note lines for
  reviewer-facing text hygiene.
- **Knowledge Steward drafts:** `packages/agents/knowledge_steward/` output
  contract requires `duplicate_conflict_checks` as **candidate** duplicate /
  conflict hypotheses for reviewers, not an automated merge decision.

Humans retain approval for canonical merges, conflict resolution, and final
record changes. For full file-level mapping and boundaries, see
`docs/automation/BACKEND_INTERFACE.md` (*Duplicate detection and conflicts*).

## Escalation Mapping

- Safety risk -> Ethics Advisor
- Data inconsistency -> Data Curator
- Workflow ambiguity -> Product Lead
- System issue -> Technical Lead

## Publication Path Notes

In this repository, publication-aligned workflow enforcement is represented by:

- workflow transition guards in `scripts/workflow/stateMachine.ts` and
  `scripts/workflow/transitionInteractionUpdateState.ts`
- explicit publication traceability: `approved -> published` requires a
  non-empty transition note (for example PR/review reference)
- GitHub branch/PR review
- Azure deployment workflow in `.github/workflows/azure-deploy.yml`
- rapid/manual and standard intake reference in
  `docs/automation/SUBMISSION_HOW_TO.md`
- submission intake path in `scripts/parseInteractionReports.ts` writing to
  `src/curation/interaction-updates.jsonl` and transitioning via
  `scripts/workflow/transitionInteractionUpdateState.ts`
- workflow-to-Linear status/owner mapping helper in
  `scripts/workflow/linearWorkflowAlignment.ts`

There is no `/apps/api/routes/publish.*` path in the current repo layout.
There is no `/apps/api/routes/submission.*` path in the current repo layout.

## Acceptance And Verification

This automation guidance is current when it:

- names real repo surfaces rather than inferred packages or services
- separates automation actions from human approval decisions
- keeps Azure, Supabase, Cloudflare/Wrangler, Slack, GitHub, Linear, Cursor,
  GitHub Copilot, and other approved tools available within scoped boundaries
- allows investigation, UI testing, validation, docs updates, and normal local
  development without requiring project-management ceremony
- reserves hard prohibitions for consequential outcomes, secrets, production
  mutation, publication, and approval bypasses

For documentation-only updates, verify with:

```sh
git diff --check
```

Expected output: the command exits successfully with no whitespace errors.

Residual limitations:

- This document describes operational boundaries; executable behavior is still
  proven by the relevant scripts, tests, builds, validators, or deployment
  logs.
- Human approval remains necessary for safety, publication, interpretation,
  production, and other consequential decisions.



================================================
FILE: docs/automation/BACKEND_AND_DATA_FOUNDATIONS.md
================================================
# Backend and data foundations (current)

Purpose: single **repo-reality** map for Linear **NEW-32** (group), tying together
completed child work (**NEW-9** backend interface, **NEW-10** dataset flow,
**NEW-11** validation, **NEW-12** audit) without inventing architecture. This
file does not add runtime behavior.

## What is not in this repository

These Linear/GitHub paths are **out of scope** as packages or servers today:

| Referenced path | Present? | Actual surfaces |
| --- | --- | --- |
| `apps/api/` | No | Static Azure-hosted Vite app; see `docs/automation/BACKEND_INTERFACE.md`. |
| `packages/dataset/` | No | `docs/automation/DATASET_INTERACTION_FLOW.md`, `scripts/datasetPaths.ts`, `scripts/buildAppDatasetFromBeta.ts`, canonical JSON under `src/data/` and `knowledge-base/`. |
| `packages/validation/` | No | `scripts/validateInteractionsV2.ts`, `scripts/validateKnowledgeBase.ts`, `npm test`; see `docs/schema.md` (*Validator CLI diagnostics*). |
| `packages/audit/` | No | Dataset **pair** `audit` metadata in `src/data/interactionSchemaV2.ts` / `interactionDatasetV2.json`; **workflow** audit events from `scripts/workflow/transitionInteractionUpdateState.ts` (structured JSON to stdout) and `transition_history` on proposals in `src/curation/interaction-updates.jsonl`. |

## Backend and deployment (pointer)

- **Authoritative doc:** `docs/automation/BACKEND_INTERFACE.md` (runtime shape,
  Azure, absence of server API routes, service boundaries).
- **Quality / CI commands:** `docs/automation/QUALITY_AND_RELIABILITY.md`.
- **Intake / Linear / GitHub control plane (no integration packages):**
  `docs/automation/INTAKE_AND_INTEGRATION.md` (Linear **NEW-33**).

## Dataset read/write (pointer)

- **Authoritative doc:** `docs/automation/DATASET_INTERACTION_FLOW.md` (CSV →
  snapshot JSON, canonical V2, PR/changelog path, consolidation).
- **Schema contract summary:** `docs/schema.md`.
- **Supabase → repo CSV names:** learned preference in `AGENTS.md` — table
  exports often arrive as `interactions_rows.csv` / `substances_rows.csv`;
  `dataset:build-beta` expects `interactions.csv` / `substances.csv` in the
  chosen data directory (repo root when using `-- .`).
- **Live DB ↔ workspace CSV + Metabase model bundle:** `docs/automation/SUPABASE_PHASE1_CSV_PIPELINE.md` and `npm run supabase:phase1-csv-pipeline`.

## Validation behavior (pointer)

- **Interaction V2 gate:** `npm run test:interactions:validate` →
  `scripts/validateInteractionsV2.ts` (`ERROR:` / `WARN:` / `INFO:` lines,
  non-zero exit on errors).
- **Knowledge-base gate:** `npm run test:kb:validate` →
  `scripts/validateKnowledgeBase.ts`.
- **Default npm test:** runs both validators (`package.json` `test:validators`).
- **Policy:** `AGENTS.md` (*Verification*) — no ceremony-only checks.

## Audit logging and traceability (pointer)

**Canonical dataset (V2 pairs)**

- Each pair carries typed **`audit`** metadata per `interactionSchemaV2.ts`
  (for example validation flags alignment with grouped flags). Validators
  enforce consistency; this is not a separate log service.

**Interaction update proposals (file-first workflow)**

- `scripts/workflow/stateMachine.ts` appends **`transition_history`** entries
  when transitions apply.
- `scripts/workflow/transitionInteractionUpdateState.ts` constructs a
  **`WorkflowTransitionAuditEvent`** and prints `Audit event: …` as JSON for
  operator/script capture (not a centralized audit database in-repo).
- `scripts/workflow/interactionUpdateWorkflow.ts` normalizes
  `transition_history` on merge paths.

**Automation target fields**

- `docs/automation/AUTOMATION_AGENTS.md` (*Audit Compatibility*) lists
  recommended fields (`item_id`, `actor`, `timestamp`, etc.) for future
  components; workflow transitions today guarantee `actor`, timestamp (`at`),
  and optional `note` per that section.

## Observable verification

```bash
npm run typecheck
npm test
npm run test:interactions:validate
npm run test:kb:validate
```

For PR parity and build, see `docs/automation/QUALITY_AND_RELIABILITY.md`.

## Residual risk

- Live Azure and Supabase behavior can drift; re-run read-only checks in
  `BACKEND_INTERFACE.md` before release-critical decisions.
- Audit JSON on stdout is only as durable as the calling environment captures
  it; there is no mandated central log store in this repo.



================================================
FILE: docs/automation/BACKEND_INTERFACE.md
================================================
# Backend Interface (Current Repo)

Purpose: this repository currently ships a Vite React app to Azure, with no
in-repo backend API package or server route layer.

For a grouped index of backend, dataset, validation, and audit **surfaces**
(with explicit “not present” paths such as `apps/api/`), see
`docs/automation/BACKEND_AND_DATA_FOUNDATIONS.md` (Linear **NEW-32**).

## Scope

The Linear issue references `/apps/api/`, but this repository currently has no
`apps/api/` directory. Scope is mapped to the real repo surfaces that define
runtime behavior, deployment, and service boundaries:

- `src/App.tsx` browser UI and interaction workflow entry point
- `src/data/*` and `src/exports/interaction_pairs.json` static app data read by
  the browser bundle
- `src/services/geminiService.ts` client-side explanatory text helper
- `vite.config.ts` build-time configuration and environment injection
- `wrangler.jsonc` Cloudflare assets/preview configuration
- `.github/workflows/azure-deploy.yml` Azure App Service deployment workflow
- `package.json` scripts for local dev, preview, build, deploy, and verification
- `scripts/*` local automation and data/workflow tooling
- live Azure target: `https://entheogen.azurewebsites.net`

Out of scope for this issue:

- new backend routes
- new API handlers
- new database writes
- new deployment behavior
- schema or dataset changes

## Current Runtime Shape

The deployed application is a static web app artifact built by Vite and deployed
to Azure App Service. The repo does not currently define Express, Fastify,
Next.js API routes, Azure Functions, Cloudflare Worker request handlers, or an
`apps/api/` package.

Supabase (and Metabase on top of it) is for analytics and graphs, not the live
runtime data plane for this SPA—the browser uses bundled static artifacts from
this repo’s build, not Supabase at request time.

Current application flow:

```text
browser request
  -> Azure App Service static artifact
  -> Vite/React app shell
  -> static dataset imports under src/data/ and src/exports/
  -> client-side interaction rendering in src/App.tsx
```

The production endpoint is the app origin:

- `GET https://entheogen.azurewebsites.net/`

Read-only checks on 2026-05-02 returned `200 text/html` for `/`, `/api/`,
`/apps/api/`, and `/health`, with matching response hashes. That behavior is
consistent with the deployed SPA fallback serving the app shell; it is not
evidence of separate backend API routes.

## Existing Endpoints And Routes

Documented runtime endpoints:

- `/` on `https://entheogen.azurewebsites.net`: serves the deployed app shell.
- Static asset paths emitted by `npm run build`: served as part of the Vite
  artifact.
- Client-side routes or unknown paths: currently resolve to the app shell in the
  observed Azure deployment.

Not present in the repo:

- `/apps/api/`
- `/apps/api/routes/*`
- `/api/*` server handlers
- `/health` server handler
- runtime submission route
- runtime publication route

Existing automation docs already reflect two important route boundaries:

- `docs/automation/SUBMISSION_INTAKE_FLOW.md` states there is no
  `/apps/api/routes/submission.*` route.
- `AUTOMATION_README.md` and `docs/automation/AUTOMATION_AGENTS.md` state there
  is no `/apps/api/routes/publish.*` route.

## Service Boundaries

Browser/runtime surfaces:

- `src/App.tsx` coordinates UI state, selected substances, interaction lookup,
  favorites, display rendering, and calls to local helper modules.
- `src/data/interactionDataset.ts` imports
  `src/exports/interaction_pairs.json` and `src/data/interactionDatasetV2.json`.
- `src/data/drugData.ts` imports `src/data/substances_snapshot.json` and
  resolves interaction metadata for the UI.
- `src/services/geminiService.ts` currently returns deterministic explanatory
  text from local inputs; it does not define a backend endpoint.

Build/deployment surfaces:

- `vite.config.ts` configures React, Tailwind, Cloudflare plugin support, path
  aliasing, and build-time environment values.
- `.github/workflows/azure-deploy.yml` runs install, typecheck, submission-intake
  guard, interaction-data guard, build, artifact upload, and Azure Web App
  deployment.
- `wrangler.jsonc` configures Cloudflare assets behavior for preview/deploy
  support. Its comments explicitly preserve the boundary that rapid/manual
  submission intake is file-first, not a Worker API route.

Automation/local integration surfaces:

- `scripts/parseInteractionReports.ts` parses file-first submission material
  into reviewable update proposals.
- `scripts/workflow/transitionInteractionUpdateState.ts` and
  `scripts/workflow/stateMachine.ts` enforce workflow transitions locally.
- `scripts/slack/slackApi.ts` is an outbound Slack API helper for local
  automation; it is not a deployed EntheoGen backend route.
- Dataset and knowledge-base scripts read and write local repo artifacts under
  `src/`, `knowledge-base/`, and `scripts/`.

## Error handling (current)

Linear **NEW-30** / **ENT-025** alignment: there is **no** in-repo
`/packages/errors/` package and **no** shared HTTP error envelope for the
deployed app. Behavior is **surface-specific**; do not assume a single JSON error
shape across browser, CLI, Slack, and agent payloads.

**Browser (deployed SPA)**

- `src/App.tsx` holds user-visible readout failures in React state
  (`error: string | null`) and renders a single plain-language message in the
  rule-based context panel.
- Readout text comes from `src/services/geminiService.ts` (deterministic,
  local inputs only); there is no live model API or typed error code path in
  that layer today.
- `console.error` is used for diagnostics (for example readout pipeline and
  favorites JSON parse failures); those paths do **not** expose structured
  errors to end users.

**Automation, validation, integrations**

- Canonical wording for CLI validation prefixes, workflow throws, Slack
  transport vs CLI JSON, and agent payload `errors[]` lives in
  `docs/automation/AUTOMATION_AGENTS.md` (section *Error Handling Surfaces*).
- `scripts/slack/slackApi.ts` `callSlackApi` returns the parsed Slack JSON on
  HTTP 2xx and **does not** throw only because Slack set `ok: false`; callers
  that need hard failures check `.ok` (see `scripts/slack/slackPost.ts`) or map
  errors explicitly.

## Duplicate detection and conflicts (current)

Linear **NEW-17** / **ENT-012** alignment: there is **no**
`packages/agents/deduplication/` package in this repository. Duplicate and
conflict behavior is **surface-specific**, targets the **current V2 dataset
shape**, and keeps **reviewable** artifacts for humans (especially the Data
Curator). No separate indexing or storage subsystem is introduced for
deduplication beyond existing canonical JSON files and reports.

**Canonical interaction dataset (`InteractionDatasetV2`)**

- `scripts/validateInteractionsV2.ts` enforces unique `pair.key` across all
  pairs, rejects **duplicate active** rows for the same canonical pair key when
  `provenance.deprecated` is false, checks grouped validation flags for
  internal duplicates, and aligns grouped flags with `audit.validation_flags`.
- Validation flags such as `duplicate_active_pair` (see
  `src/data/interactionSchemaV2.ts`) are part of the typed contract; validator
  output surfaces them via the standard `ERROR:` / `WARN:` / `INFO:` CLI
  diagnostics.

**Knowledge-base consolidation**

- `scripts/consolidateJsonUpdates.ts` merges structured update candidates into
  canonical `interactionDatasetV2`, source manifest, citation registry, and
  related artifacts. It records **`duplicate_signals`** (for example
  `existing_pair_match`, `source_ref_deduplicated`, `citation_deduplicated`,
  `claim_deduplicated`) and **`review_conflicts`** on the consolidation report
  for curator review. Signals describe what happened; they are **not** silent
  approval of scientific merges.

**NL submission intake**

- `scripts/parseInteractionReports.ts` deduplicates extracted **source_id**
  refs when building proposals (last write per id in a `Map`), and uses
  `dedupeNonEmpty` for reviewer-note section strings. Proposal `update_id`
  values are deterministic hashes for traceability; **append-only**
  `interaction-updates.jsonl` does not replace a global dedup engine for the
  canonical dataset (validators and curator workflow gate canonical truth).

**Agent draft contracts**

- Knowledge Steward drafts (`packages/agents/knowledge_steward/`) require
  `duplicate_conflict_checks` in `output-contract.json` as **review-facing**
  structured fields. That contract supports human judgement; it does not run
  the consolidation or V2 validators by itself.

## Decision Boundaries

Automation may:

- inspect route, deployment, and script surfaces
- run read-only live endpoint checks
- update documentation to match current repo behavior
- run build, typecheck, and targeted tests
- prepare reviewable diffs that describe missing backend surfaces honestly

Humans must approve:

- any new backend package or route layer
- any server-side mutation path
- any change to Azure deployment behavior or production release timing
- any change that affects publication, dataset approval, safety interpretation,
  or clinical-facing claims
- any use of secrets or live credentials beyond the established deployment path

Prohibited in this flow:

- describing `/apps/api/` as operational when it is not present
- adding backend logic under a documentation-only issue
- treating SPA fallback responses as API route evidence
- adding submission, publication, or dataset mutation endpoints without a
  separate approved implementation issue
- exposing secrets in docs, scripts, logs, or examples

## Risk-Based Guidance

- For documentation-only backend interface updates, verify file presence,
  existing route references, and live read-only endpoint behavior.
- For frontend-only changes that affect deployed behavior, run `npm run
  typecheck` and `npm run build`; add targeted tests when existing guards cover
  the changed surface.
- For any future backend route work, require a separate issue that names the
  route, authority model, deployment target, data writes, tests, and rollback
  expectations.
- For Azure deployment changes, review `.github/workflows/azure-deploy.yml`,
  preserve the existing guard steps unless intentionally changed, and require
  human approval before production release.
- For Cloudflare/Wrangler changes, treat `wrangler.jsonc` as preview/deployment
  support unless a separate issue explicitly introduces Worker request handling.

## Acceptance Criteria (Testable Now)

- The doc states that `/apps/api/` is not a current repo surface.
- Existing deployed behavior is described as Azure App Service serving a Vite
  app artifact, not as a server API.
- Existing endpoint behavior is documented for `/` and observed SPA fallback
  paths.
- Service boundaries are mapped to concrete files, scripts, workflows, and
  artifacts.
- Automation, human approval, and prohibited actions are separated.
- No backend logic, route files, schema files, dataset files, or deployment
  behavior changes are introduced by this documentation update.

## Verification

For GitHub Actions jobs, npm scripts, and a **PR-parity** local aggregate gate
(`npm run ci:checks`), see `docs/automation/QUALITY_AND_RELIABILITY.md`
(Linear **NEW-37**).

Run:

```bash
test ! -d apps/api && echo "apps/api absent"
find . -path ./node_modules -prune -o -path ./dist -prune -o \
  \( -path '*/apps/api*' -o -path '*/routes/*' \) -print
npm run typecheck
npm run build
curl -sS -I https://entheogen.azurewebsites.net/
curl -sS -I https://entheogen.azurewebsites.net/api/
curl -sS -I https://entheogen.azurewebsites.net/apps/api/
curl -sS -I https://entheogen.azurewebsites.net/health
```

Expected outputs:

- `test ! -d apps/api` prints `apps/api absent`.
- The `find` command prints no repo route paths outside ignored
  `node_modules` and `dist`.
- `npm run typecheck` completes without TypeScript errors.
- `npm run build` completes and writes the Vite production artifact.
- The `curl -I` checks return `200` and `content-type: text/html` for the app
  origin and observed fallback paths.

Residual risks and limitations:

- Live endpoint behavior can change after a deployment; rerun the read-only
  checks before relying on this document for release work.
- `200 text/html` on fallback paths confirms app-shell serving, not backend API
  semantics.
- This document describes the current repo and Azure deployment boundary; it
  does not decide whether a future backend API should be added.



================================================
FILE: docs/automation/DATASET_INTERACTION_FLOW.md
================================================
# Dataset Interaction Flow (Current Repo)

Purpose: this repository reads reviewed dataset CSV snapshots, writes app
runtime snapshot artifacts, and routes canonical dataset changes through
PR-based human review.

## Scope

The Linear issue references `/packages/dataset/`, but this repository currently
has no `packages/dataset/` directory. Scope is mapped to the real repo surfaces
that read, write, validate, or review dataset artifacts:

- `scripts/datasetPaths.ts` path resolution for CSV inputs and app/canonical
  outputs
- `scripts/buildAppDatasetFromBeta.ts` CSV-to-JSON snapshot export
- `scripts/generateDatasetChangelog.ts` PR-linked canonical change summary
- `scripts/consolidateJsonUpdates.ts` canonical dataset/index/schema merge path
- root `substances.csv` and `interactions.csv` snapshot inputs when
  `npm run dataset:build-beta -- .` is used (Supabase table exports often land
  as **`substances_rows.csv`** / **`interactions_rows.csv`**; rename or copy
  into the **`substances.csv`** / **`interactions.csv`** filenames the builder
  reads, unless the script contract is intentionally extended)
- `src/data/interactionDataset.ts` and `src/data/drugData.ts` app read surfaces
- `src/exports/interaction_pairs.json` and `src/data/substances_snapshot.json`
  app snapshot artifacts
- `src/data/interactionDatasetV2.json` and `knowledge-base/indexes/*` canonical
  review surfaces

Out of scope for this issue:

- schema redesign
- canonical data edits
- new storage/indexing systems

## Dataset Files And Roles

- CSV input: `substances.csv` is read by
  `scripts/buildAppDatasetFromBeta.ts`.
- CSV input currently consumed by the repo: `interactions.csv` is read by
  `scripts/buildAppDatasetFromBeta.ts`.
- Legacy or source-workspace input: `interactions_enriched.csv` may exist
  outside this repo or in earlier export flows, but the current script contract
  does not auto-discover it.
- Operational implication: when an upstream source provides
  `interactions_enriched.csv`, treat it as reference input until a human chooses
  the handling path. A reviewed path may be an explicit copy/rename to
  `interactions.csv`, a checked script change, or a decision to leave it out of
  scope.
- App snapshot output: `src/data/substances_snapshot.json`.
- App snapshot output: `src/exports/interaction_pairs.json`.
- Canonical source artifact in this repo: `src/data/interactionDatasetV2.json`.
- Canonical supporting indexes/schemas:
  `knowledge-base/indexes/source_manifest.json`,
  `knowledge-base/indexes/source_tags.json`,
  `knowledge-base/indexes/citation_registry.json`,
  `knowledge-base/schemas/source.schema.json`,
  `knowledge-base/schemas/claim.schema.json`

This document does not make `interactions_enriched.csv` a canonical in-repo
input. It records the current boundary: the app snapshot builder consumes
`interactions.csv` and `substances.csv`; enriched interaction exports need
explicit review before they affect app snapshots or canonical source files.

## Read/Write Pathways

1. CSV input detection and path resolution
- Command: `npm run dataset:paths`
- Source: `scripts/datasetPaths.ts`
- Behavior: prints resolved `beta_csv_inputs` and `app_dataset_exports` paths.

2. Snapshot export for app runtime
- Command: `npm run dataset:build-beta <beta-data-dir>`
- Source: `scripts/buildAppDatasetFromBeta.ts`
- Reads: `<beta-data-dir>/substances.csv` and
  `<beta-data-dir>/interactions.csv` (current script contract)
- Current repo-root refresh command after approved root CSV updates:
  `npm run dataset:build-beta -- .`
- Upstream compatibility note: if only
  `<beta-data-dir>/interactions_enriched.csv` exists, resolve that mismatch
  explicitly before this command is run.
- Writes: `src/data/substances_snapshot.json` and
  `src/exports/interaction_pairs.json`

3. App runtime dataset read
- Source: `src/data/interactionDataset.ts`
- Reads: `src/exports/interaction_pairs.json` and
  `src/data/interactionDatasetV2.json`
- Source: `src/data/drugData.ts`
- Reads: `src/data/substances_snapshot.json`

4. Canonical review and merge flow (conditional)
- For changes touching canonical dataset/index/schema surfaces:
  - prepare the change on a branch or reviewable diff
  - run `npm run changelog:dataset -- --pr "<PR reference>"`
  - include the generated `knowledge-base/reports/dataset_changelog.md` in the
    review context when it is relevant
  - run `npm run json:consolidate` only when update artifacts are intentionally
    being absorbed
- Behavior: generate PR-linked review evidence and apply explicit merges through
  tracked scripts. The script output supports review; it does not approve,
  publish, deploy, or clinically validate the change.

## PR-Based Update Flow

```text
approved source input or reviewed proposal
  -> branch or reviewable diff
  -> targeted script run
  -> generated changelog/reports when canonical files are affected
  -> PR review by humans
  -> merge/deployment decision outside automation
```

Use this flow when a change affects canonical dataset/index/schema files or app
snapshot artifacts. For documentation-only changes like this one, the PR should
show that no schema or data files changed and that relevant path/changelog tests
still pass.

## Decision Boundaries

Automation may:

- resolve and print dataset paths
- transform approved CSV inputs into app snapshot JSON artifacts
- generate canonical dataset changelog drafts for PR review
- surface conflicts or merge candidates for curator review

Humans must approve:

- any PR that changes canonical dataset/index/schema files
- interpretation-level classification/evidence changes
- any handling decision when upstream uses `interactions_enriched.csv` instead
  of `interactions.csv`
- any script change that modifies CSV filename contracts or canonical merge
  behavior

Prohibited in this flow:

- silent direct edits to canonical dataset files outside reviewed workflows
- treating automation output as publication approval
- introducing new schema/storage/indexing layers in this doc-alignment issue
- silently substituting `interactions_enriched.csv` for `interactions.csv`
  without a reviewed handling decision

## Risk-Based Guidance

- For docs-only or test-surface-only changes, run targeted checks and avoid
  broad all-check pipelines.
- For app snapshot refreshes, verify input file naming first, then run focused
  snapshot commands.
- If `interactions_enriched.csv` is present but `interactions.csv` is not,
  treat this as an explicit decision point instead of silently guessing.
- For canonical surface changes, require PR-linked changelog evidence and human
  review before merge/deploy decisions.
- For CSV input refreshes after approved source changes, preserve the current
  filename contract unless a PR intentionally changes it and updates tests.

## Acceptance Criteria (Testable Now)

- Dataset interaction flow is explicit across read/write surfaces and commands.
- PR-based canonical update mechanism is documented with concrete command and
  artifact references.
- Boundaries clearly separate automation actions, human approvals, and
  prohibited actions.
- The doc states that `/packages/dataset/` is not a current repo surface and
  maps the issue to existing scripts, commands, paths, and artifacts.
- The doc distinguishes `interactions.csv` as the consumed in-repo interaction
  CSV from `interactions_enriched.csv` as reference input requiring explicit
  handling before use.
- This documentation update changes no schema files, dataset CSVs, app snapshot
  JSON artifacts, or canonical dataset/index files.

## Verification

Run:

```bash
npm run dataset:paths
npm run test:dataset-paths
npm run test:changelog
```

Expected outputs:

- `npm run dataset:paths` prints JSON including `beta_csv_inputs` and
  `app_dataset_exports`.
- `npm run test:dataset-paths` prints `dataset path helper checks passed`.
- `npm run test:changelog` prints
  `dataset changelog generation assertions passed.`

Residual risks and limitations:

- The current snapshot build script does not automatically consume
  `interactions_enriched.csv`; upstream naming mismatches still require explicit
  handling before execution.
- `npm run dataset:build-beta` is mutating by design and should be run only when
  a snapshot refresh is intentionally in scope.
- This document describes current execution behavior and review boundaries; it
  does not redefine upstream dataset ownership or naming policy.



================================================
FILE: docs/automation/INTAKE_AND_INTEGRATION.md
================================================
# Intake and integration (current)

Purpose: describe the **actual** control plane for Linear **NEW-33**—traceable
work, human approval, and repo-local execution—without inventing backend or
`packages/integrations/*` layers. Child issues **NEW-13**, **NEW-14**,
**NEW-15**, and **NEW-38** are documented as completed in Linear; this file
consolidates the in-repo story (depends on **NEW-32** foundations).

## Paths that are not in this repository

| Referenced path | Role in Linear issues | In-repo reality |
| --- | --- | --- |
| `/apps/api/routes/submission.*` | HTTP submission API | **File-first** intake: `scripts/parseInteractionReports.ts` → `src/curation/interaction-updates.jsonl`. See `docs/automation/SUBMISSION_INTAKE_FLOW.md`. |
| `packages/integrations/linear/` | Packaged Linear SDK | **No** package. Workflow alignment lives in `scripts/workflow/linearWorkflowAlignment.ts`. Linear itself is the external app; Cursor/CLI/MCP may call it—nothing in `packages/` wraps it. |
| `packages/integrations/github/` | Packaged GitHub integration | **No** package. **GitHub** hosts branches and PRs; `.github/workflows/*.yml` runs CI/deploy; humans merge. Optional `gh` CLI per operator setup—not a repo integration module. |

## End-to-end execution model (present tense)

```text
Linear issue or explicit scoped task (traceability)
  -> implementation in Cursor / Codex / local tools (execution)
  -> GitHub branch + PR + CI (reviewable diff)
  -> human approval (merge, dataset, publication decisions)
  -> Azure deploy workflow on main when applicable (see BACKEND_INTERFACE)
```

Submission **content** still flows through parser + workflow CLI as in
`SUBMISSION_INTAKE_FLOW.md`; Linear tracks **who owns** the lane, not a server
that ingests HTTP uploads inside this repo.

## Authoritative doc map

| Topic | Document |
| --- | --- |
| File-first parser, dirs, CLI, audit lines | `docs/automation/SUBMISSION_INTAKE_FLOW.md` |
| Contributor / agent operating guide | `docs/automation/SUBMISSION_HOW_TO.md` |
| Rapid manual lane | `docs/automation/RAPID_MANUAL_INTAKE.md` |
| Linear ↔ workflow states, roles, PR expectations | `docs/workflows/submission-to-review.md` |
| Workflow transition code | `scripts/workflow/stateMachine.ts`, `transitionInteractionUpdateState.ts` |
| Alignment helper | `scripts/workflow/linearWorkflowAlignment.ts` |
| Automation policy (no ceremony gates) | `AGENTS.md`, `AUTOMATION_README.md`, `AUTOMATION_GOVERNANCE.md`, `AUTOMATION_AGENTS.md` (**NEW-38**) |
| Foundations (backend, data) | `docs/automation/BACKEND_AND_DATA_FOUNDATIONS.md` |
| Supabase Phase 1 CSV export, backup/staging SQL, Metabase guardrails | `docs/automation/SUPABASE_PHASE1_CSV_PIPELINE.md` |
| Documentation tone and submission product (Linear) | [Tone and direction guidance](https://linear.app/new-psychonaut/document/tone-and-direction-guidance-51ab8ce0ad71), [Submission intake how-to](https://linear.app/new-psychonaut/document/submission-intake-how-to-e14174e53d28) |

## Approval boundaries (explicit)

- **Linear** state and delegation are **workflow signals**, not automatic approval
  of dataset or safety outcomes (`AUTOMATION_AGENTS.md`).
- **Merge / publish / deploy** require human decisions on the GitHub and Azure
  paths documented elsewhere.
- Automation may **open, route, or update** work only within those approved
  surfaces and tools.

## Observable verification

```bash
npm run test:submission-intake
npm run test:workflow-linear-alignment
```

For full PR gates, see `docs/automation/QUALITY_AND_RELIABILITY.md`.



================================================
FILE: docs/automation/QUALITY_AND_RELIABILITY.md
================================================
# Quality and reliability (current)

Purpose: single map from **observable commands** to what they prove, aligned with
Linear **NEW-37** (quality / reliability group) and its completed child issues
(ENT-023 **NEW-28** CI, ENT-024 **NEW-29** tests, ENT-025 **NEW-30** errors,
**NEW-40** TypeScript, **NEW-41** package scripts). This file is descriptive only:
it does not add CI steps or tests by itself.

## TypeScript and lint surface

| Command | Definition | Evidence |
| --- | --- | --- |
| `npm run typecheck` | `tsc --noEmit` | TypeScript compiles without emit |
| `npm run lint` | alias → `npm run typecheck` | Same as typecheck (no separate ESLint) |

## Default test and validation entrypoints

| Command | Runs | Evidence |
| --- | --- | --- |
| `npm test` | `npm run test:validators` | KB JSON Schema + interaction V2 validators over canonical artifacts |
| `npm run test:validation-alignment` | same as `npm test` | Explicit alias for alignment wording |

## Pull-request CI (`.github/workflows/ci.yml`)

Triggers: `pull_request` to `main` or `auto-dev`; `push` to `auto-dev`;
`workflow_dispatch`. Job `verify` (Node 22, `npm ci`):

| Step | Command |
| --- | --- |
| Typecheck | `npm run typecheck` |
| Validation alignment | `npm test` |
| Submission intake guard | `npm run test:submission-intake` |
| Alignment suite | `npm run test:suite:alignment` |
| Build | `npm run build` |

**Local parity with PR CI** (run in order):

```bash
npm run typecheck
npm test
npm run test:submission-intake
npm run test:suite:alignment
npm run build
```

## Production deploy build (`.github/workflows/azure-deploy.yml`)

Triggers: `push` to `main`; `workflow_dispatch`. Job `build` (Node 22, `npm ci`):

| Step | Command |
| --- | --- |
| Typecheck | `npm run typecheck` |
| Submission intake guard | `npm run test:submission-intake` |
| Interaction data guard | `npm run validate:interactions:v2` |
| Build | `npm run build` |

Note: the deploy workflow does **not** run `npm test` or `npm run test:suite:alignment`; PR CI is the broader pre-merge gate.

## Local aggregate gate

| Command | Definition |
| --- | --- |
| `npm run ci:checks` | `typecheck` → `test:validation-alignment` → `test:submission-intake` → `test:suite:alignment` → `build` |

Use this before pushing when you want a single command that tracks the **PR**
`verify` job (see `package.json` for the exact chain).

## Test layout and module map

- There is **no** top-level `/tests/` directory; executable checks live under
  `scripts/**/*.ts` (often `*.test.ts`).
- Command → module mapping and coverage labels: `docs/testing/TEST_SUITE_MAP.md`.

## Error and integration surfaces

- Error shapes and duplicate/conflict reporting are **surface-specific**; see
  `docs/automation/BACKEND_INTERFACE.md` (*Error handling*, *Duplicate detection*)
  and `docs/automation/AUTOMATION_AGENTS.md` (*Error Handling Surfaces*,
  *Duplicate detection and conflicts*).

## Agent package verifiers (optional targeted)

| Command | Role |
| --- | --- |
| `npm run agents:verify-knowledge-steward` | Contract + example JSON for Knowledge Steward |
| `npm run agents:verify-safety` | Safety Rules + Safety Sentinel contract checks |

Full agent/safety output map and review boundaries:
`docs/automation/AGENT_AND_SAFETY_OUTPUTS.md` (Linear **NEW-34**).

## Forbidden verification (repo policy)

Do not add checks that assert Linear IDs, PR template wording, branch names,
checklist completion, or other process-only anchors. See `AGENTS.md`
(*Verification*).



================================================
FILE: docs/automation/RAPID_MANUAL_INTAKE.md
================================================
# Rapid Manual Interaction Intake

Purpose: provide Steve with a fast manual path for correcting obvious
interaction readout errors and filling clear dataset holes before the planned
Knowledge Steward agent is in service.

For the cross-workflow contributor/model/agent reference, see
`docs/automation/SUBMISSION_HOW_TO.md`.

This is a human-directed workflow: the owner retains final sign-off for
consequential outcomes. Codex, Cursor, Codex CLI, or a delegated Linear issue may
structure the evidence and draft the change, but they do not approve safety
interpretation, publication, or release.

## Priorities

1. Fix howlers: inappropriate or misleading user-facing interaction readouts.
2. Fill obvious holes: known substance-pair gaps where supplied evidence is
   sufficient for the current interaction schema.
3. Preserve provenance: keep the submitted research note, source references,
   model decision, preview readout, and review timestamp visible in the PR.

## When To Use

Use this path when Steve provides:

- an in-house research note, paper, guideline, source excerpt, or source IDs
- a specific substance pair or missing substance/pair target
- a request to rapidly assess whether the material satisfies entry criteria

Do not use this path when:

- the substance pair is ambiguous and cannot be resolved to existing IDs
- the evidence would require schema redesign or new storage/indexing work
- the change needs clinical, legal, or publication approval outside a PR review
- the supplied material cannot support the required fields even conservatively

## Required Model Response

The first model response must make one of these determinations:

```text
I can satisfy the required substance and/or interaction fields from the
provided information.
```

or:

```text
There is not enough information provided to satisfy the required substance
and/or interaction fields from the provided information.
```

If sufficient, the response must also include:

- normalized pair IDs, if known
- proposed classification, confidence, mechanism category, evidence tier, and
  source support type
- missing or weak fields that require reviewer attention
- an example UI readout as it would appear if processed and added now

If insufficient, the response must include:

- the missing fields or unresolved substance mappings
- the minimum extra evidence needed to continue
- whether the issue should stay open as a research gap

## Minimum Field Gate

A candidate can proceed only when the supplied material can support:

| Field | Minimum requirement |
| --- | --- |
| Pair | Two known substance IDs or a clear request to add/resolve a substance |
| Classification | One conservative candidate code: `LOW`, `LOW_MOD`, `CAUTION`, `UNSAFE`, `DANGEROUS`, or `UNKNOWN` |
| Confidence | `low`, `medium`, or `high`, capped by source strength |
| Mechanism | Primary category plus concise mechanism rationale |
| Guidance | Practical user-facing harm-reduction guidance |
| Evidence | Source refs or explicit `source_gap` with reviewer-visible limitations |
| Provenance | Submitted note/source path, timestamp, and model/tool author |

High-confidence or dangerous claims require direct evidence, guideline support,
or explicit human reviewer agreement. Source-gap-only proposals remain low
confidence and draft-only.

## Fast Path

1. Capture the submission.
   - Put long-form notes in `src/curation/nl-reports/incoming/`.
   - For Linear-delegated work, paste the note into the issue or attach the
     source path and ask the model to apply this runbook.
2. Decide sufficiency using the required response wording above.
3. If sufficient, draft one proposal in the shape documented by
   `src/curation/prompts/nl-report-to-jsonl.md`.
4. Run the parser path when using markdown reports:

```bash
npm run reports:parse
```

5. Preview the user-facing readout using the proposed fields before applying
   the dataset change.
6. Apply only the narrow dataset/readout fix needed for the howler or hole.
7. Open a PR with the minimal provenance template.

## Linear Delegation Prompt

Use this when the Linear workflow application delegates the issue to a model:

```text
Apply docs/automation/RAPID_MANUAL_INTAKE.md.

Submission timestamp: <ISO timestamp>
Target pair or substance: <name/id>
Priority: howler | dataset-hole
Source material: <paste note, attach path, or list source IDs>

Determine whether the supplied material satisfies the required fields. If yes,
draft the interaction update and provide the example UI readout. If no, list the
missing fields and the smallest evidence addition needed. Do not approve,
publish, or imply clinical authority.
```

## Example UI Readout Format

```text
Classification: <label/code>
Confidence: <low|medium|high>
Core interpretation: <one-sentence headline>
Mechanism of concern: <concise mechanism>
Practical guidance: <what the user should do or avoid>
Remaining uncertainty: <evidence gap or limitation>
Safety boundary: educational harm-reduction information, not medical advice.
```

## Verification

For report parsing or workflow initialization changes:

```bash
npm run test:submission-intake
```

For dataset/readout changes:

```bash
npm run validate:interactions:v2
npm run test:ui-adapter
```

For app-facing behavior changes:

```bash
npm run typecheck
npm run build
```

Record only commands actually run in the PR.

## Residual Limits

- This path bypasses the planned Knowledge Steward agent, not human approval.
- The model may draft structure and readout previews; Steve or an appointed
  reviewer remains responsible for accepting interpretation changes.
- Missing evidence should be recorded as a research gap instead of being filled
  by speculation.



================================================
FILE: docs/automation/SUBMISSION_HOW_TO.md
================================================
# Submission Intake How To

Purpose: give developers, contributors, models, and coding agents one
reference for EntheoGen submission intake without replacing the existing
agentic workflows, prompts, scripts, or approval gates.

Canonical **tone** and **submission product** boundaries in Linear:
[Tone and direction guidance](https://linear.app/new-psychonaut/document/tone-and-direction-guidance-51ab8ce0ad71),
[Submission intake how-to](https://linear.app/new-psychonaut/document/submission-intake-how-to-e14174e53d28).
This file stays the **repo-technical** companion (paths, commands, tests).

This guide points to two related paths:

- rapid manual intake for Steve-directed urgent fixes:
  `docs/automation/RAPID_MANUAL_INTAKE.md`
- standard file-first submission intake:
  `docs/automation/SUBMISSION_INTAKE_FLOW.md`

Both paths create reviewable candidate changes. Neither path grants clinical,
publication, deployment, or dataset approval by itself.

## Which Path To Use

Use rapid manual intake when:

- Steve is correcting an obvious interaction readout howler.
- Steve is filling a clear substance-pair knowledge hole.
- A Linear issue delegates a specific pair/source package to a model or agent.
- Speed matters more than waiting for the planned Knowledge Steward agent.

Use standard submission intake when:

- A markdown report should be parsed through the existing file-first workflow.
- You need `InteractionUpdateProposal` JSONL output in
  `src/curation/interaction-updates.jsonl`.
- You are exercising workflow state transitions from submitted to review states.
- You want the current parser and transition tests to define the contract.

Use neither path when:

- The task is only a UI bug with no interaction-data implication.
- The request needs schema redesign, new infrastructure, or new runtime APIs.
- The evidence is too thin to support required fields even conservatively.

## Rapid Manual Intake Path

Primary reference: `docs/automation/RAPID_MANUAL_INTAKE.md`.

Inputs may be:

- an in-house research note
- academic papers or source IDs
- a Linear issue with attached evidence
- a direct Steve request naming a substance pair

Required first response:

```text
I can satisfy the required substance and/or interaction fields from the
provided information.
```

or:

```text
There is not enough information provided to satisfy the required substance
and/or interaction fields from the provided information.
```

If sufficient, draft:

- normalized pair IDs
- proposed classification and confidence
- mechanism category and evidence tier
- source support type and evidence gaps
- practical guidance
- example UI readout preview

If insufficient, record:

- unresolved substance IDs
- missing required fields
- the smallest extra source/evidence addition needed
- whether the work should remain a research gap

## Standard Submission Intake Path

Primary reference: `docs/automation/SUBMISSION_INTAKE_FLOW.md`.

Current file path:

```text
src/curation/nl-reports/incoming/<report>.md
-> npm run reports:parse
-> src/curation/interaction-updates.jsonl
-> scripts/workflow/transitionInteractionUpdateState.ts
```

Prompt contract:

```text
src/curation/prompts/nl-report-to-jsonl.md
```

Parser and workflow verification:

```bash
npm run test:submission-intake
```

The parser-generated proposal must remain draft-only:

- `status` is `proposed`
- workflow state starts as `submitted`
- `reviewer_notes` separates `Extracted`, `Inferred`, `Uncertainty`, and
  `Draft-only`
- missing source IDs use explicit `source_gap`

## Model And Agent Instructions

Models and agents should:

- preserve the user's source material and provenance timestamp
- identify whether they are using rapid manual intake or standard submission
  intake
- use existing scripts before inventing new workflow behavior
- distinguish extracted facts from inferred suggestions
- provide an example UI readout only as a preview
- avoid claiming approval, publication, deployment, or clinical authority

Models and agents should not:

- bypass `scripts/parseInteractionReports.ts` when the task is specifically to
  test or use the standard parser path
- bypass `scripts/workflow/transitionInteractionUpdateState.ts` for governed
  workflow transitions
- create Cloudflare Worker routes, Azure behavior, GitHub Actions behavior, or
  database writes just to process a manual submission
- replace the planned Knowledge Steward agent or existing prompt contracts

## Developer Checklist

Before opening a PR:

- Decide the intake path and name it in the PR.
- Keep the diff scoped to the affected report, proposal, dataset, docs, or UI
  readout surface.
- Include the example UI readout when the change affects app behavior.
- Run the narrowest verification commands that prove the change.
- Record commands actually run and any residual evidence gaps.

For parser/report-only work:

```bash
npm run test:submission-intake
```

For interaction data changes:

```bash
npm run validate:interactions:v2
npm run test:ui-adapter
```

For app-facing changes:

```bash
npm run typecheck
npm run build
```

## Workflow And Deployment Awareness

GitHub Actions:

- CI runs `npm run test:submission-intake` so intake parser and workflow
  transition contracts are visible in pull-request checks.
- CI also runs the broader alignment suite; the explicit intake guard exists so
  failures point reviewers at the submission path quickly.

Azure:

- The Azure deployment workflow runs `npm run test:submission-intake` and
  `npm run validate:interactions:v2` before build/deploy.
- A dataset/readout PR should pass these checks before production deployment is
  expected to succeed.

Cloudflare Workers / Wrangler:

- Current Cloudflare behavior is static app assets with SPA fallback.
- There is no runtime submission API route in `wrangler.jsonc`.
- Do not add Worker-side mutation or submission routes unless a separate issue
  explicitly scopes that infrastructure change.

Linear:

- Linear may delegate a rapid manual intake issue by attaching evidence and
  asking the model to follow `docs/automation/RAPID_MANUAL_INTAKE.md`.
- Linear status remains workflow progress, not scientific or publication
  approval.

## PR Provenance

Use `.github/PULL_REQUEST_TEMPLATE.md` and fill:

- title
- provenance timestamp
- source path or Linear issue
- priority
- target pair or surface
- intake path
- preview readout or reviewer-facing summary
- verification commands actually run

The PR is the provenance record for the manual workflow. Keep it plain, small,
and reviewable.



================================================
FILE: docs/automation/SUBMISSION_INTAKE_FLOW.md
================================================
# Submission Intake Flow (Current Repo)

This repository does not contain a backend route at
`/apps/api/routes/submission.*`. Intake is file-first and workflow-governed.

Product tone and submission boundaries in Linear:
[Tone and direction guidance](https://linear.app/new-psychonaut/document/tone-and-direction-guidance-51ab8ce0ad71),
[Submission intake how-to](https://linear.app/new-psychonaut/document/submission-intake-how-to-e14174e53d28).

## Scope

- Source reports: `src/curation/nl-reports/incoming/`
- Parsed reports: `src/curation/nl-reports/parsed/`
- Failed reports: `src/curation/nl-reports/failed/`
- Update queue: `src/curation/interaction-updates.jsonl`
- Canonical dataset reference: `src/data/interactionDatasetV2.json`

## Current Intake Path

```text
Submission report markdown
-> parseInteractionReports.ts
-> workflow-initialized proposal (state=submitted)
-> interaction-updates.jsonl
-> transitionInteractionUpdateState.ts
-> review/approval states
-> publication lane (approved -> published requires review note)
```

Linear remains the workflow control plane. The repository includes a workflow
state-to-Linear status/owner mapping helper in
`scripts/workflow/linearWorkflowAlignment.ts` so issue state can stay aligned
to record state without inventing a backend orchestration layer.

Current CLI behavior in `scripts/workflow/transitionInteractionUpdateState.ts`
prints:

- the applied workflow transition result
- a structured audit event payload that includes workflow transition fields and
  role-action mapping (`owner_role`, `linear_state`, `review_action`,
  `github_pr_flow`)

On failure, the CLI currently prints a plain error message (stderr) and exits
non-zero; it does not emit a global structured error envelope.

For parser-generated proposal drafts, `reviewer_notes` should stay explicitly
sectioned as `Extracted`, `Inferred`, `Uncertainty`, and `Draft-only` to keep
candidate interpretation separate from source-grounded data.

## Rapid Manual Variant

For urgent Steve-directed corrections, use
`docs/automation/RAPID_MANUAL_INTAKE.md`. That path is intended for fast
manual handling of obvious interaction readout howlers and clear dataset holes
through Codex, Cursor, Codex CLI, or a Linear-delegated issue. It bypasses the
planned Knowledge Steward agent, but it does not bypass human review,
provenance, validation, or PR approval.

For a contributor/model/agent-facing operating guide covering both this path
and the rapid manual variant, use `docs/automation/SUBMISSION_HOW_TO.md`.

## Commands

```bash
# Parser contract + workflow initialization assertions
npm run test:submission-intake

# Parse incoming markdown reports into update proposals
npm run reports:parse

# Apply a governed transition for one proposal
npx tsx scripts/workflow/transitionInteractionUpdateState.ts \
  --update-id <update_id> \
  --to structured \
  --actor "codex"
```

For `--to published`, include `--note "<PR/review reference>"`.



================================================
FILE: docs/automation/SUPABASE_PHASE1_CSV_PIPELINE.md
================================================
# Supabase Phase 1 CSV pipeline (repo automation)

This repo ships a **local automation** for keeping workspace-root **`interactions.csv`** / **`substances.csv`** in sync with live **`public.interactions`** and **`public.substances`**, backing up on Supabase, reloading through **staging tables**, and refreshing the **Metabase `interactions_enriched`** model SQL copy.

## Commands

| Command | What it does |
|---------|----------------|
| `npm run supabase:phase1-csv-pipeline -- export` | `SELECT` from Supabase/Postgres → writes **`interactions.csv`** and **`substances.csv`** at the **repo root**. |
| `npm run supabase:phase1-csv-pipeline -- emit-bundle` | Copies committed Metabase model SQL from **`docs/metabase/`** into **`scripts/automation/generated/`** (gitignored local bundle), including **`interactions_enriched.sql`** and **`class_interaction_matrix.sql`**. Removes a stale **`interactions_enriched_v2.sql`** in that folder if present. No DB access. |
| `npm run supabase:phase1-csv-pipeline -- all` | Runs **export** then **emit-bundle**. |

**Environment (export only):** set **`DATABASE_URL`** or **`SUPABASE_DB_URL`** in **`.env.local`** (gitignored). Use a connection string that can `SELECT` from `public` (pooled or direct). Do not commit secrets.

## Supabase SQL roundtrip (manual steps in dashboard)

SQL files live under [scripts/automation/sql](../../scripts/automation/sql):

1. **`01_backup_phase1_tables.sql`** — Copies live rows into **`_phase1_backup_*`** tables (re-runnable; overwrites prior backups).
2. **`02_staging_ddl_and_helper.sql`** — Creates **`_staging_substances_csv`** / **`_staging_interactions_csv`** (all `text`) plus **`_staging_mechanism_categories_to_jsonb(text)`** for CSV → `jsonb`.
3. **Import** repo-root CSVs into those staging tables (Table Editor → Import).
4. **`03_swap_from_staging.sql`** — `TRUNCATE` live tables, **`INSERT … SELECT`** from staging with `NULL` / boolean / numeric / `jsonb` casting.

After a successful swap, run **`npm run dataset:build-beta -- .`** so JSON snapshots match the database you just loaded.

## Metabase model SQL

- Canonical query: [docs/metabase/interactions_enriched.sql](../metabase/interactions_enriched.sql) (normalized pair ids, `pair_key` hygiene, `is_comparable_pair`, `risk_severity_bucket`, `risk_bucket` alias).
- Class matrix query: [docs/metabase/class_interaction_matrix.sql](../metabase/class_interaction_matrix.sql) (built from `interactions_enriched`, class values from normalized pair ids, heatmap-ready class pair rollups).
- After `emit-bundle`, model files are written under `scripts/automation/generated/` for packaging with the generated runbook.

Metabase UI steps and model naming: [docs/metabase/README.md](../metabase/README.md).

---

## Guidelines: Linear / generic draft corrections (Metabase & analytics)

When adapting **generic “interaction dashboard” SQL** (e.g. Linear doc *Metabase table, graph and model layer creation*) to **EntheoGen Phase 1**, apply these corrections so charts and models stay honest:

| Wrong assumption in drafts | Phase 1 reality |
|----------------------------|-----------------|
| **`risk_score` is 0–1** or thresholds like `>= 0.7` | **`risk_score`** is **`numeric`**, typically **integer-like 1–5** (plus **null** and **self-pair** cases such as **-1**). Bucket with **integer cutpoints** (e.g. ≥5 critical, ≥4 high, ≥3 moderate) or derive buckets from **`classification_code`** / **`risk_label`**, not probabilities. |
| **`classification_confidence` is numeric** or `ROUND(..., 1)` | It is **`text`**: `high` / `medium` / `low` / `none` / `not_applicable`. Map with **`CASE lower(...)`** or discrete categories only. |
| **`mechanism_categories` is a string; use `LIKE '%,%'`** for “multi mechanism” | Column is **`jsonb` array**. Use **`jsonb_array_length`**, **`jsonb_array_elements_text`**, or containment operators. |
| Join **names** using only `substance_a_id` / `substance_b_id` row order | For undirected analytics, attach labels to **`LEAST(substance_a_id, substance_b_id)`** and **`GREATEST(...)`** (matches **`pair_key`** canonical rule in migrations). |
| **`substances.category`** | Column is **`class`** (text). |
| **`severity` column** | Use **`risk_label`**, **`risk_score`**, and/or **`classification_code`**. |

The committed **`interactions_enriched.sql`** model already encodes the rows above (normalized pair ids, text confidence bucket, integer-style `risk_severity_bucket` / `risk_bucket`, `jsonb` mechanism counts, deprecated filter). Pair semantics and bucket cutpoints for sign-off: [PAIR_AND_BUCKET_DEFINITIONS.md](../metabase/PAIR_AND_BUCKET_DEFINITIONS.md) (**NEW-88**).

---

## Safety

- Run backups (`01_…`) immediately before destructive steps.
- Prefer a **maintenance window**; `TRUNCATE` removes all live Phase 1 rows until the swap `INSERT` completes.
- **RLS:** SQL editor must use a role that can bypass or satisfy RLS for `public` maintenance (often the **postgres** user in Supabase).
- Validate **row counts** and a few **spot `pair_key`s** after swap before pointing Metabase or the app at the DB.



================================================
FILE: docs/automation/WORKSPACE_BASELINE.md
================================================
# Workspace Baseline And Drift Triage

Last updated: 2026-04-30

Historical-snapshot note: the drift inventory in this file is a point-in-time
record, not guaranteed current workspace truth. Always rely on fresh command
output (`git status --short` and `npm run workspace:baseline`) for current
state.

## Purpose

Keep feature diffs issue-scoped and reviewable by requiring a clean (or explicitly acknowledged) workspace baseline at task start.

## Baseline Process

1. Run `git status --short`.
2. Run `npm run workspace:baseline`.
3. If drift exists, classify each file as one of:
- `keep` (part of the active issue)
- `split` (move into a dedicated issue/PR)
- `revert` (discard local-only noise)
4. Do not begin unrelated feature edits until drift is either split/reverted or explicitly documented.

## Local-Only State Guard

The following files are local tooling memory and should remain untracked:

- `.cursor/hooks/state/continual-learning.json`
- `.cursor/hooks/state/continual-learning-index.json`

If they appear in `git status`, remove them from the index (without deleting local copies):

```bash
git rm --cached .cursor/hooks/state/continual-learning.json .cursor/hooks/state/continual-learning-index.json
```

## Drift Inventory Snapshot (2026-04-30)

| Path | Current status | Classification | Notes |
| --- | --- | --- | --- |
| `.cursor/hooks/state/continual-learning.json` | resolved | untracked local-only | Removed from git index; now governed by `.gitignore`. |
| `.cursor/hooks/state/continual-learning-index.json` | resolved | untracked local-only | Removed from git index; now governed by `.gitignore`. |
| `AUTOMATION_PHASE_1_BACKLOG.md` | modified | split | Documentation update in separate scope from workflow state machine delivery. |
| `docs/REPO_LAYOUT.md` | modified | split | Documentation layout update; keep isolated from code behavior changes. |
| `package-lock.json` | modified | keep/split | Can be kept only when directly caused by intentional `package.json` script/dependency changes; otherwise split. |
| `package.json` | modified | keep/split | Contains both scoped NEW-24/NEW-42 scripts and unrelated edits; split before final delivery PR. |
| `scripts/slack/slackHealthcheck.ts` | deleted | split/revert | Unrelated Slack surface change; isolate or restore in dedicated issue. |

## Notes

- `workspace:baseline` supports allowlists for scoped runs:
  - `npm run workspace:baseline -- --allow path/to/file`
  - `npm run workspace:baseline -- --allow-prefix scripts/workflow/`
- This process is a hygiene gate, not a publication blocker.



================================================
FILE: docs/metabase/README.md
================================================
# Metabase on EntheoGen Phase 1 (Supabase)

End-to-end CSV backup, staging reload, and Metabase SQL copy: see [SUPABASE_PHASE1_CSV_PIPELINE.md](../automation/SUPABASE_PHASE1_CSV_PIPELINE.md).

## Pair normalization and buckets (NEW-88)

Confirmed definitions and how they map to SQL columns: **[PAIR_AND_BUCKET_DEFINITIONS.md](./PAIR_AND_BUCKET_DEFINITIONS.md)**.

## `interactions_enriched` model (NEW-89)

The Linear draft in [Metabase table, graph and model layer creation](https://linear.app/new-psychonaut/document/metabase-table-graph-and-model-layer-creation-34b332599de1) used **0–1 `risk_score`** and **numeric `classification_confidence`**. Phase 1 Postgres uses:

- **`risk_score`**: numeric, typically **1–5** (plus nulls and **self-pair `-1`** semantics).
- **`classification_confidence`**: **text** (`high` / `medium` / `low` / `none` / `not_applicable`).
- **`mechanism_categories`**: **jsonb** array — use `jsonb_array_length` or `jsonb_array_elements_text` for multi-label analytics.

Canonical pair labels for joins: **`LEAST` / `GREATEST`** on substance ids (see [AGENTS.md](../../AGENTS.md) learned workspace facts).

### Install `public.interactions_enriched` on Supabase

If the Table Editor only shows **`interactions_enriched_current`** (or nothing with the exact name **`interactions_enriched`**), use the **obviously named** install script (not buried under migration timestamps):

1. Open **Supabase** → **SQL** → **New query**.
2. Paste the full contents of **[`docs/metabase/supabase-install-interactions-enriched-view.sql`](./supabase-install-interactions-enriched-view.sql)** and **Run**.
3. Refresh **Table Editor**. You should see **`interactions_enriched`**. The script also redefines **`interactions_enriched_current`** as `SELECT * FROM public.interactions_enriched` so anything that still points at `_current` stays valid.

The same SQL lives under `supabase/migrations/20260504080000_public_interactions_enriched_view.sql` for **`supabase db push`** / linked-remote workflows only—**for hand pasting, use the `docs/metabase/supabase-install-…` file above.**

If PostgREST or a client cannot read the new view, grant explicitly, for example: `GRANT SELECT ON public.interactions_enriched TO authenticated, service_role;` (adjust roles to your policy).

### Create the model in Metabase

1. Connect Metabase to the Supabase Postgres database (read-only user recommended).
2. **New** → **SQL query** → paste the contents of [interactions_enriched.sql](./interactions_enriched.sql).
3. Run the query; confirm row count matches expectations (non-deprecated substances only).
4. **Save** → choose **Turn this into a model** (or your Metabase version’s equivalent: save as **Model** with collection + friendly name `interactions_enriched`).
5. Set **primary key** / entity keys in the model UI to `pair_key` if Metabase prompts for grain.
6. Build charts from the **model** so pair normalization, buckets, and deprecated filtering stay consistent.

### Single canonical SQL (NEW-89 / NEW-90)

Older Metabase/CSV exports (for example **2026-04-28** snapshots) often used **fractional `risk_score`**, a **`risk_bucket` label that did not match** Phase 1 integer cutpoints, **empty text `classification_confidence`**, or **names not aligned to normalized ids**. Phase 1 Postgres and the app use **integer-like `risk_score` (1–5, null, self-pair -1)**, **text confidence**, and **canonical `pair_key`**.

**[interactions_enriched.sql](./interactions_enriched.sql)** is the only maintained definition. Use it for Metabase models, Supabase `VIEW`s, and runbooks:

1. **New** → **SQL query** → paste `interactions_enriched.sql` → run.
2. Confirm row count: the query **drops** rows where `pair_key` ≠ `least(id)|greatest(id)` (data hygiene). If the count is unexpectedly low, fix `pair_key` in `public.interactions` first.
3. Save as a model named **`interactions_enriched`** (or `CREATE OR REPLACE VIEW public.interactions_enriched AS …` with the same body).
4. In questions, group on **`substance_1_id` / `substance_1_name`** (normalized), not raw `substance_a_id`, unless you intentionally want row storage order.
5. Prefer **`risk_severity_bucket`** for new charts; **`risk_bucket`** is the same value (alias for older saved questions). Do not reuse legacy export columns named `Risk Bucket` that used different semantics.

`npm run supabase:phase1-csv-pipeline -- emit-bundle` copies **`interactions_enriched.sql`** into `scripts/automation/generated/` for packaging with the generated runbook.

### Dashboard and display conventions (Phase 1)

These are **defaults for analytics quality**, not a governance gate: routine chart tweaks and exclusions do **not** need explicit sign-off.

- **Self-pairs:** The model keeps self rows but exposes **`is_comparable_pair`** (`true` when not a self-pair). Set a **default Metabase segment / filter** `is_comparable_pair = true` on most charts so pair analytics stay comparable; self rows remain available for reference. If you maintain a Supabase **`VIEW`**, refresh its body when this repo’s SQL changes.
- **`risk_score`:** Use the Phase **1–5** (integer-style) numeric axis and aggregations. **Do not** remap to **0–1** for charts or exports — that scale dropped most of the signal in older pipelines.
- **Nulls:** Show **`NULL`** as **“N/A”** (or equivalent) in Metabase column display names / custom expressions where it is quick to do.
- **Labels:** Prefer **natural, UI-friendly** column titles and category labels on charts (Metabase field display names, axis labels) where it is straightforward.
- **Dataset scope:** Prefer getting the **best insight from the current Phase 1 dataset** over blocking dashboards on future schema work.

### Optional follow-on models

Once `interactions_enriched` exists as a Metabase model, downstream saved questions can use:

- **Substance risk profile**: `GROUP BY substance_1_id, substance_1_name` with `avg(risk_score)`, counts, `high` share — **union** both ends of the pair if you need undirected substance totals (or aggregate on `substance_1_id` only if you adopt a fixed undirected convention).
- **Mechanism × risk**: `GROUP BY primary_mechanism_category, risk_severity_bucket` (or `risk_bucket`; same values).
- **Class × class**: use **[class_interaction_matrix.sql](./class_interaction_matrix.sql)**. It starts from `interactions_enriched`, uses class values joined from normalized `LEAST` / `GREATEST` pair ids, and exposes `matrix_row_class` / `matrix_column_class` for heatmap axes.

### `class_interaction_matrix` model (NEW-93)

Use this when building class-level heatmaps or matrix-style charts.

1. Make sure **`interactions_enriched`** exists first.
2. **New** → **SQL query** → paste [class_interaction_matrix.sql](./class_interaction_matrix.sql).
3. Run the query and save it as a model named **`class_interaction_matrix`**.
4. Use **`matrix_row_class`** and **`matrix_column_class`** as the heatmap dimensions; use **`interaction_pair_count`**, **`avg_risk_score`**, or **`high_or_critical_pair_share`** as the metric.

For Supabase view installs, run [supabase-install-class-interaction-matrix-view.sql](./supabase-install-class-interaction-matrix-view.sql) after [supabase-install-interactions-enriched-view.sql](./supabase-install-interactions-enriched-view.sql).

### Deprecated / legacy rows

The base query **excludes** rows where either joined substance is `deprecated`. For legacy analytics, copy the SQL, remove the `WHERE not s_low.deprecated` clause (or branch with a parameter once Metabase supports it), and save as a separate model (e.g. `interactions_enriched_with_deprecated`).



================================================
FILE: docs/metabase/class_interaction_matrix.sql
================================================
-- Metabase model: class_interaction_matrix (Phase 1 Supabase)
--
-- Depends on the corrected core model:
--   public.interactions_enriched
--
-- Semantics:
--   - Starts from interactions_enriched so substance class values come from
--     LEAST/GREATEST-normalized pair ids, not raw substance_a/substance_b order.
--   - Excludes self-pairs by default via is_comparable_pair.
--   - Canonicalizes class pairs for order-independent class-to-class analysis.
--   - Use matrix_row_class and matrix_column_class as heatmap axes.
--
-- Paste into Metabase -> Native query -> model name class_interaction_matrix
-- Or: CREATE OR REPLACE VIEW public.class_interaction_matrix AS <this select>

with normalized_class_pairs as (
  select
    coalesce(nullif(trim(substance_1_class), ''), 'Unclassified') as normalized_substance_1_class,
    coalesce(nullif(trim(substance_2_class), ''), 'Unclassified') as normalized_substance_2_class,
    risk_score,
    risk_severity_bucket,
    confidence_bucket
  from public.interactions_enriched
  where is_comparable_pair
),
canonical_class_pairs as (
  select
    least(normalized_substance_1_class, normalized_substance_2_class) as matrix_row_class,
    greatest(normalized_substance_1_class, normalized_substance_2_class) as matrix_column_class,
    risk_score,
    risk_severity_bucket,
    confidence_bucket
  from normalized_class_pairs
)
select
  concat_ws('|', matrix_row_class, matrix_column_class) as class_pair_key,
  matrix_row_class,
  matrix_column_class,
  (matrix_row_class = matrix_column_class) as is_same_class_pair,
  count(*) as interaction_pair_count,
  count(*) filter (where risk_score is not null) as scored_pair_count,
  count(*) filter (where risk_score is null) as unknown_risk_pair_count,
  round(avg(risk_score) filter (where risk_score is not null), 2) as avg_risk_score,
  min(risk_score) filter (where risk_score is not null) as min_risk_score,
  max(risk_score) filter (where risk_score is not null) as max_risk_score,
  count(*) filter (where risk_severity_bucket = 'critical') as critical_pair_count,
  count(*) filter (where risk_severity_bucket = 'high') as high_pair_count,
  count(*) filter (where risk_severity_bucket = 'moderate') as moderate_pair_count,
  count(*) filter (where risk_severity_bucket = 'low') as low_pair_count,
  count(*) filter (
    where risk_severity_bucket in ('critical', 'high')
  ) as high_or_critical_pair_count,
  round(
    (
      count(*) filter (where risk_severity_bucket in ('critical', 'high'))
    )::numeric / nullif(count(*), 0),
    4
  ) as high_or_critical_pair_share,
  count(*) filter (where confidence_bucket = 'high') as high_confidence_pair_count,
  count(*) filter (where confidence_bucket = 'medium') as medium_confidence_pair_count,
  count(*) filter (where confidence_bucket = 'low') as low_confidence_pair_count
from canonical_class_pairs
group by
  matrix_row_class,
  matrix_column_class
order by
  matrix_row_class,
  matrix_column_class;



================================================
FILE: docs/metabase/interactions_enriched.sql
================================================
-- Metabase model: interactions_enriched (Phase 1 Supabase)
-- NEW-88 / NEW-89 / NEW-90 — pair + bucket definitions: docs/metabase/PAIR_AND_BUCKET_DEFINITIONS.md
--
-- Canonical name in repo and Supabase: public.interactions_enriched (one definition).
--
-- Semantics:
--   - pair_key must match least(a,b) || '|' || greatest(a,b) (non-matching rows excluded).
--   - Raw row order: substance_a_id / substance_b_id; normalized analytics: substance_1_* / substance_2_* via LEAST/GREATEST joins.
--   - is_comparable_pair: filter Metabase dashboards with is_comparable_pair = true to exclude self-pairs from pair charts (self rows remain in the result set).
--   - risk_severity_bucket: critical|high|moderate|low|unknown|self_pair (Phase 1 numeric risk_score 1–5; use a 1–5 axis in charts, not 0–1).
--   - risk_bucket: same value as risk_severity_bucket (legacy name for existing saved questions).
--   - classification_confidence TEXT → confidence_bucket
--   - mechanism_categories JSONB array
--
-- Paste into Metabase → Native query → model name interactions_enriched
-- Or: CREATE OR REPLACE VIEW public.interactions_enriched AS <this select>

select
  enriched.*,
  enriched.risk_severity_bucket as risk_bucket
from (
  select
    i.pair_key,
    i.substance_a_id,
    i.substance_b_id,
    least(i.substance_a_id, i.substance_b_id) as substance_1_id,
    greatest(i.substance_a_id, i.substance_b_id) as substance_2_id,
    s_low.name as substance_1_name,
    s_high.name as substance_2_name,
    s_low.class as substance_1_class,
    s_high.class as substance_2_class,
    not coalesce(i.is_self_pair, false) as is_comparable_pair,
    i.classification_code,
    i.classification_confidence,
    case lower(coalesce(i.classification_confidence, ''))
      when 'high' then 'high'
      when 'medium' then 'medium'
      when 'low' then 'low'
      when 'none' then 'none'
      when 'not_applicable' then 'not_applicable'
      else 'unknown'
    end as confidence_bucket,
    i.risk_score,
    i.risk_label,
    case
      when i.is_self_pair then 'self_pair'
      when i.risk_score is null then 'unknown'
      when i.risk_score >= 5 then 'critical'
      when i.risk_score >= 4 then 'high'
      when i.risk_score >= 3 then 'moderate'
      else 'low'
    end as risk_severity_bucket,
    case
      when i.is_self_pair then 'Same substance (not a pair)'
      when i.risk_score is null then 'N/A'
      else trim(to_char(i.risk_score, 'FM999999990.009'))
    end as risk_score_display,
    case
      when i.is_self_pair then coalesce(s_low.name, i.substance_a_id) || ' (self)'
      else coalesce(s_low.name, '') || ' and ' || coalesce(s_high.name, '')
    end as pair_label_natural,
    i.headline,
    i.mechanism_summary,
    i.timing_guidance,
    i.field_notes,
    i.primary_mechanism_category,
    i.mechanism_categories,
    coalesce(jsonb_array_length(i.mechanism_categories), 0) as mechanism_category_count,
    (coalesce(jsonb_array_length(i.mechanism_categories), 0) > 1) as is_multi_mechanism,
    i.evidence_gaps,
    i.provenance_confidence_tier,
    i.provenance_rationale
  from public.interactions i
  join public.substances s_low
    on s_low.id = least(i.substance_a_id, i.substance_b_id)
  join public.substances s_high
    on s_high.id = greatest(i.substance_a_id, i.substance_b_id)
  where not s_low.deprecated
    and not s_high.deprecated
    and i.pair_key = concat_ws(
      '|',
      least(i.substance_a_id, i.substance_b_id),
      greatest(i.substance_a_id, i.substance_b_id)
    )
) enriched;



================================================
FILE: docs/metabase/PAIR_AND_BUCKET_DEFINITIONS.md
================================================
# Pair normalization and bucket definitions (NEW-88)

This document **confirms** how [interactions_enriched.sql](./interactions_enriched.sql) implements the working assumptions for **Phase 1** analytics. Column names can differ from older exports; behavior below is what matters.

## Pair normalization

| Decision | Implementation |
|----------|------------------|
| Canonical pair identity | **`pair_key`** must equal `least(a,b) \|\| '\|' \|\| greatest(a,b)` (text ids). Rows failing the check are **excluded** from the model (bad data hygiene). |
| Undirected analytics | **`substance_1_id` / `substance_2_id`** and joined **`substance_1_*` / `substance_2_*`** use **`LEAST` / `GREATEST`** so labels always attach to sorted ids (matches DB constraint intent). |
| Raw storage order | **`substance_a_id` / `substance_b_id`** kept as in `public.interactions` for traceability. |
| Self-pairs in dashboards | Rows **remain** in the model. Use **`is_comparable_pair = true`** as the default filter on pair charts so self rows do not skew “combination” analytics. |

## Risk score and buckets

| Decision | Implementation |
|----------|------------------|
| Scale | **`risk_score`** is **numeric**, **integer-like 1–5** in normal pairs; **null** when unknown; **self-pairs** may carry **-1** but are bucketed as **`self_pair`** first. **Not** a 0–1 probability scale. |
| Buckets | **`risk_severity_bucket`** (and alias **`risk_bucket`**): `self_pair` → `unknown` (null score) → `critical` (≥5) → `high` (≥4) → `moderate` (≥3) → **`low`** (everything else, including 1–2). |
| Charts | Prefer a **1–5** numeric axis using **`risk_score`** where not null; use **`risk_severity_bucket`** for discrete colour / breakdown. |
| Null / N/A for humans | **`risk_score_display`** is text: **`N/A`** when score is null (and not self), a short self explanation when self-pair, otherwise a trimmed numeric string for labels. |

## Classification confidence

| Decision | Implementation |
|----------|------------------|
| Type | **`classification_confidence`** is **TEXT** (`high`, `medium`, `low`, `none`, `not_applicable`). |
| Bucket column | **`confidence_bucket`** maps those tiers (plus **`unknown`** for empty / unexpected). **No** numeric rounding on confidence. |

## Natural language helpers

| Field | Use |
|-------|-----|
| **`pair_label_natural`** | “A and B” (or “Name (self)” for self-pairs) for chart titles and tooltips without rebuilding strings in Metabase. |

## Mechanisms

| Decision | Implementation |
|----------|------------------|
| Storage | **`mechanism_categories`** is **JSONB array**. |
| Multi-label | **`mechanism_category_count`**, **`is_multi_mechanism`**; for exploded analytics use **`jsonb_array_elements_text(mechanism_categories)`** in native SQL questions. |

## Deprecated substances

Rows where either side’s substance is **`deprecated`** are **excluded** from this model (same as before).

---

**Sign-off:** When `public.interactions` satisfies the canonical `pair_key` constraint and row counts look right after deploy, treat this definition as **stable for Phase 1** unless the numeric risk scale or confidence domain changes in Postgres.



================================================
FILE: docs/metabase/supabase-install-class-interaction-matrix-view.sql
================================================
-- Human-friendly duplicate (paste in dashboard): install class_interaction_matrix.
-- Keep this file aligned with:
--   docs/metabase/class_interaction_matrix.sql
--   supabase/migrations/20260504083000_public_class_interaction_matrix_view.sql
--
-- Requires public.interactions_enriched to exist first.
drop view if exists public.class_interaction_matrix;

create view public.class_interaction_matrix
with (security_invoker = true) as
with normalized_class_pairs as (
  select
    coalesce(nullif(trim(substance_1_class), ''), 'Unclassified') as normalized_substance_1_class,
    coalesce(nullif(trim(substance_2_class), ''), 'Unclassified') as normalized_substance_2_class,
    risk_score,
    risk_severity_bucket,
    confidence_bucket
  from public.interactions_enriched
  where is_comparable_pair
),
canonical_class_pairs as (
  select
    least(normalized_substance_1_class, normalized_substance_2_class) as matrix_row_class,
    greatest(normalized_substance_1_class, normalized_substance_2_class) as matrix_column_class,
    risk_score,
    risk_severity_bucket,
    confidence_bucket
  from normalized_class_pairs
)
select
  concat_ws('|', matrix_row_class, matrix_column_class) as class_pair_key,
  matrix_row_class,
  matrix_column_class,
  (matrix_row_class = matrix_column_class) as is_same_class_pair,
  count(*) as interaction_pair_count,
  count(*) filter (where risk_score is not null) as scored_pair_count,
  count(*) filter (where risk_score is null) as unknown_risk_pair_count,
  round(avg(risk_score) filter (where risk_score is not null), 2) as avg_risk_score,
  min(risk_score) filter (where risk_score is not null) as min_risk_score,
  max(risk_score) filter (where risk_score is not null) as max_risk_score,
  count(*) filter (where risk_severity_bucket = 'critical') as critical_pair_count,
  count(*) filter (where risk_severity_bucket = 'high') as high_pair_count,
  count(*) filter (where risk_severity_bucket = 'moderate') as moderate_pair_count,
  count(*) filter (where risk_severity_bucket = 'low') as low_pair_count,
  count(*) filter (
    where risk_severity_bucket in ('critical', 'high')
  ) as high_or_critical_pair_count,
  round(
    (
      count(*) filter (where risk_severity_bucket in ('critical', 'high'))
    )::numeric / nullif(count(*), 0),
    4
  ) as high_or_critical_pair_share,
  count(*) filter (where confidence_bucket = 'high') as high_confidence_pair_count,
  count(*) filter (where confidence_bucket = 'medium') as medium_confidence_pair_count,
  count(*) filter (where confidence_bucket = 'low') as low_confidence_pair_count
from canonical_class_pairs
group by
  matrix_row_class,
  matrix_column_class
order by
  matrix_row_class,
  matrix_column_class;

comment on view public.class_interaction_matrix is
  'Class-to-class risk matrix built from public.interactions_enriched with normalized pair-id class joins.';



================================================
FILE: docs/metabase/supabase-install-interactions-enriched-view.sql
================================================
-- =============================================================================
-- Supabase → SQL → New query → paste this whole file → Run.
--
-- Path: docs/metabase/supabase-install-interactions-enriched-view.sql
-- (Obvious name so you are not hunting timestamped migration filenames.)
--
-- Supabase CLI migrations mirror this body:
--   supabase/migrations/20260504080000_public_interactions_enriched_view.sql
-- If you change the view, update BOTH files to match.
-- =============================================================================

-- Postgres 42P16: CREATE OR REPLACE VIEW cannot change column names/order vs an
-- existing view. Drop dependents first, then recreate.
drop view if exists public.interactions_enriched_current cascade;
drop view if exists public.interactions_enriched cascade;

-- Canonical analytics view: public.interactions_enriched
-- Definition must stay aligned with docs/metabase/interactions_enriched.sql
-- (Metabase paste + Supabase Table Editor).

create view public.interactions_enriched
with (security_invoker = true) as
select
  enriched.*,
  enriched.risk_severity_bucket as risk_bucket
from (
  select
    i.pair_key,
    i.substance_a_id,
    i.substance_b_id,
    least(i.substance_a_id, i.substance_b_id) as substance_1_id,
    greatest(i.substance_a_id, i.substance_b_id) as substance_2_id,
    s_low.name as substance_1_name,
    s_high.name as substance_2_name,
    s_low.class as substance_1_class,
    s_high.class as substance_2_class,
    not coalesce(i.is_self_pair, false) as is_comparable_pair,
    i.classification_code,
    i.classification_confidence,
    case lower(coalesce(i.classification_confidence, ''))
      when 'high' then 'high'
      when 'medium' then 'medium'
      when 'low' then 'low'
      when 'none' then 'none'
      when 'not_applicable' then 'not_applicable'
      else 'unknown'
    end as confidence_bucket,
    i.risk_score,
    i.risk_label,
    case
      when i.is_self_pair then 'self_pair'
      when i.risk_score is null then 'unknown'
      when i.risk_score >= 5 then 'critical'
      when i.risk_score >= 4 then 'high'
      when i.risk_score >= 3 then 'moderate'
      else 'low'
    end as risk_severity_bucket,
    case
      when i.is_self_pair then 'Same substance (not a pair)'
      when i.risk_score is null then 'N/A'
      else trim(to_char(i.risk_score, 'FM999999990.009'))
    end as risk_score_display,
    case
      when i.is_self_pair then coalesce(s_low.name, i.substance_a_id) || ' (self)'
      else coalesce(s_low.name, '') || ' and ' || coalesce(s_high.name, '')
    end as pair_label_natural,
    i.headline,
    i.mechanism_summary,
    i.timing_guidance,
    i.field_notes,
    i.primary_mechanism_category,
    i.mechanism_categories,
    coalesce(jsonb_array_length(i.mechanism_categories), 0) as mechanism_category_count,
    (coalesce(jsonb_array_length(i.mechanism_categories), 0) > 1) as is_multi_mechanism,
    i.evidence_gaps,
    i.provenance_confidence_tier,
    i.provenance_rationale
  from public.interactions i
  join public.substances s_low
    on s_low.id = least(i.substance_a_id, i.substance_b_id)
  join public.substances s_high
    on s_high.id = greatest(i.substance_a_id, i.substance_b_id)
  where not s_low.deprecated
    and not s_high.deprecated
    and i.pair_key = concat_ws(
      '|',
      least(i.substance_a_id, i.substance_b_id),
      greatest(i.substance_a_id, i.substance_b_id)
    )
) enriched;

comment on view public.interactions_enriched is
  'Phase 1 pair analytics (normalized LEAST/GREATEST, pair_key hygiene, risk buckets). Mirror docs/metabase/interactions_enriched.sql.';

-- Legacy name used in older dashboards / Table Editor: same rows as canonical view.
create view public.interactions_enriched_current
with (security_invoker = true) as
select * from public.interactions_enriched;

comment on view public.interactions_enriched_current is
  'Alias of public.interactions_enriched for backward compatibility; prefer interactions_enriched.';



================================================
FILE: docs/private-student-beta/README.md
================================================
# Private student beta (workflow docs)

Operational references for the **Private student beta test launch** initiative: environments, GitLab safety, Linear-centric linking, and Jira sync policy.

| Doc | Contents |
|-----|----------|
| [ENVIRONMENTS.md](./ENVIRONMENTS.md) | Dev / staging / production layers, branches, URLs (fill-in), who deploys |
| [GITLAB_GUARDRAILS.md](./GITLAB_GUARDRAILS.md) | Branch protection, CI variable naming, pipeline rules checklist |
| [LINEAR_WORKFLOW_LINKS.md](./LINEAR_WORKFLOW_LINKS.md) | Issue fields (Jira, Confluence, GitLab MR) and linking discipline |
| [LINEAR_JIRA_SYNC_POLICY.md](./LINEAR_JIRA_SYNC_POLICY.md) | Linear-first vs bidirectional sync; when to simplify |

GitLab repo: [private-student-beta-test-launch](https://gitlab.com/new-psychonaut/private-student-beta-test-launch).

## Canonical project links (workspace)

| Surface | Link | Role |
|---------|------|------|
| **Linear** | [Private (student) Beta Test Launch](https://linear.app/new-psychonaut/project/private-student-beta-test-launch-b463284ce5ed/overview) | Source of truth for status, milestones, engineering discussion. |
| **Jira board** | [PSBTL board](https://newpsychonaut.atlassian.net/jira/software/projects/PSBTL/boards) | Mirrors milestone structure; reporting / ceremony. |
| **Jira epic** | [PSBTL-1](https://newpsychonaut.atlassian.net/browse/PSBTL-1) | Parent task; description links to Confluence hub pages. |
| **Confluence (stakeholder hub)** | [Private (student) Beta Test Launch](https://newpsychonaut.atlassian.net/wiki/spaces/~71202004f7183a64314c4abe4ce332b12ef0fb/pages/2719971) | **Readable hub** for stakeholders—scope, resources, work breakdown, Jira links. Prefer this URL when sharing outside Linear. |
| **Confluence (governance)** | [Optimising Project Management: Linear, Jira, and Confluence Integration](https://newpsychonaut.atlassian.net/wiki/spaces/~71202004f7183a64314c4abe4ce332b12ef0fb/pages/2719961) | Internal policy: how the three systems relate. |
| **Confluence (FAQ)** | [FAQ: Private Student Beta Test Launch](https://newpsychonaut.atlassian.net/wiki/spaces/~71202004f7183a64314c4abe4ce332b12ef0fb/pages/2719881) | Overview, doc links, milestones. |
| **Confluence (index)** | [Index](https://newpsychonaut.atlassian.net/wiki/spaces/~71202004f7183a64314c4abe4ce332b12ef0fb/pages/2556094) | Space index and supporting materials. |

**Project window (Linear):** start May 3, target May 5. **Status:** Backlog; **priority:** High. When milestones begin moving, reconcile Jira sub-task status with Linear (see [LINEAR_JIRA_SYNC_POLICY.md](./LINEAR_JIRA_SYNC_POLICY.md)).



================================================
FILE: docs/private-student-beta/ENVIRONMENTS.md
================================================
# Private student beta: environments

Canonical GitLab project: [private-student-beta-test-launch](https://gitlab.com/new-psychonaut/private-student-beta-test-launch).

Linear project (organisational hub): [Private student beta test launch](https://linear.app/new-psychonaut/project/private-student-beta-test-launch-b463284ce5ed/overview). Jira (**PSBTL**), Confluence hub pages, and stakeholder vs governance Confluence roles are listed in [README.md](./README.md).

Fill in URLs below when each **deployed app** environment is provisioned. **Do not** use production URLs for experimentation or deploy resets.

## Layers

| Layer | Purpose | Safe to reset | Typical audience |
|-------|---------|---------------|------------------|
| **Dev** | Local or personal sandbox; feature work | Yes (individual) | Engineers |
| **Staging** | Pre-production integration; MR previews; deploy experiments | Yes (team-owned) | Engineers + internal testers |
| **Production** | Live private beta users | **No** without change control | Beta cohort |

## Branch → environment mapping

Document your chosen convention and keep it aligned with GitLab protected branches and CI jobs.

| Branch / tag pattern | Deploy target | Notes |
|---------------------|---------------|--------|
| `main` (or `production`) | **Production** | Protected; merge via MR only; deploy from tagged releases or manual pipeline when ready. |
| `staging` (or `develop`) | **Staging** | Default integration branch for staging deploys and destructive experiments. |
| `feature/*`, MR pipelines | **Preview** (optional) | Per-MR environment if enabled in GitLab; otherwise merge to `staging` to verify. |

Adjust branch names to match the repo; update this table when you rename branches.

## URLs (fill in)

| Environment | Base URL | Deployed ref (branch/tag/commit) |
|-------------|----------|----------------------------------|
| Dev | _local / Codespace / not deployed_ | N/A |
| Staging | `_______________________________` | `staging` @ `________________` |
| Production | `_______________________________` | tag `________` or `main` @ `________` |

## Who deploys

| Action | Role | Channel / gate |
|--------|------|----------------|
| Merge to default integration branch | Maintainers / designated engineers | MR approval per [GITLAB_GUARDRAILS.md](./GITLAB_GUARDRAILS.md) |
| Deploy to **staging** | Same | CI job or manual job scoped to staging variables only |
| Deploy to **production** | Release owner (name: `____________`) | Explicit approval + production pipeline; no “run latest on prod” from dev laptops |
| Emergency production fix | Release owner + on-call | Document incident + post-deploy MR back to `main` |

## Reset behaviour

- **Staging:** Document the repeatable reset (compose/infra commands, DB seed, env file copy). Reset **staging** when testing destructive changes; never use production for this.
- **Production:** No “reset”; roll forward with migrations and fixes.

## Related

- [GITLAB_GUARDRAILS.md](./GITLAB_GUARDRAILS.md) — branch protection and CI variable separation.
- [LINEAR_WORKFLOW_LINKS.md](./LINEAR_WORKFLOW_LINKS.md) — issue metadata and cross-tool links.



================================================
FILE: docs/private-student-beta/GITLAB_GUARDRAILS.md
================================================
# Private student beta: GitLab guardrails

Apply these in the [GitLab project](https://gitlab.com/new-psychonaut/private-student-beta-test-launch). This document is the implementation checklist; GitLab UI/API changes must be done by someone with **Maintainer** (or equivalent) access.

## 1. Branch protection

In **Settings → Repository → Protected branches** (paths may vary slightly by GitLab version):

| Branch | Allowed to merge | Allowed to push | Allowed to force push |
|--------|-------------------|-----------------|------------------------|
| `main` (production) | Maintainers + MR approval | No direct push | **Off** |
| `staging` / integration branch | Developers via MR | Optional: Maintainers only | **Off** unless emergency policy |

**Goals:** production branch never receives unreviewed commits; no force-push on protected branches.

Optional: **Approval rules** (Premium/Ultimate) requiring N approvals on MRs targeting `main`.

## 2. Separate CI/CD variables (staging vs production)

**Rule:** Production secrets and endpoints must never be loaded in jobs that deploy to staging (and vice versa), unless you use a single multi-env job that selects **one** target explicitly via rules.

### Naming convention

Use explicit prefixes so accidents show up in review:

| Prefix | Use |
|--------|-----|
| `STAGING_*` | Staging URLs, API keys, DB URLs, deploy tokens for non-production |
| `PRODUCTION_*` | Production-only; referenced **only** in production deploy jobs |

Avoid generic names like `DATABASE_URL` at project level unless scoped to one environment.

### GitLab Environments

In **Operate → Environments**, define at least:

- `staging`
- `production`

Assign variables per **environment** where GitLab supports it (Environment scopes), so `DATABASE_URL` can exist twice with different scopes.

### Pipeline rules

- Jobs that deploy to **production** must include `rules:` or `only:` that restrict to `main`, tags, or manual production triggers—not every pipeline on every branch.
- Staging deploy jobs should run from `staging`/`develop` or MR pipelines **without** production credentials.

### Example `.gitlab-ci.yml` pattern (adapt to your stack)

```yaml
# Illustrative only — replace with your real jobs/images.

.deploy_template:
  script:
    - echo "Deploy using scoped variables for ${DEPLOY_ENV}"

deploy_staging:
  extends: .deploy_template
  environment:
    name: staging
    url: $STAGING_APP_URL
  rules:
    - if: $CI_COMMIT_BRANCH == "staging"

deploy_production:
  extends: .deploy_template
  environment:
    name: production
    url: $PRODUCTION_APP_URL
  rules:
    - if: $CI_COMMIT_TAG =~ /^v\d+\.\d+\.\d+$/ # example: semver tags only
  when: manual
```

Store `STAGING_*` and `PRODUCTION_*` in GitLab CI/CD variables with **environment scope** matching `staging` / `production`.

## 3. Verification checklist

After configuration:

- [ ] MR required to merge into `main`; direct push disabled.
- [ ] Production deploy is manual or tag-gated; not automatic on every push.
- [ ] Staging pipeline succeeds without accessing `PRODUCTION_*` variables (inspect job log masks / variable presence in dry run).
- [ ] Rollback path documented (redeploy previous tag / revert MR).

## Related

- [ENVIRONMENTS.md](./ENVIRONMENTS.md) — who deploys and branch mapping.



================================================
FILE: docs/private-student-beta/LINEAR_JIRA_SYNC_POLICY.md
================================================
# Private student beta: Linear ↔ Jira sync policy

## Current snapshot (project kickoff)

As of the May 3 project update: Jira parent **PSBTL-1** and sub-tasks **PSBTL-2 … PSBTL-6** mirror the five Linear milestones; Confluence stakeholder landing includes Jira board and epic links; governance page defines Linear-first flow. While everything remains **To Do** / unmoved in Linear, status alignment is trivial—revisit this policy when states diverge.

## Evaluation

**Bidirectional** Linear ↔ Jira sync often creates:

- Duplicate issues and mismatched IDs after edits in one tool only.
- Status drift when workflows differ (Linear cycles vs Jira columns).
- Ongoing cleanup cost that competes with shipping the beta.

**Recommendation:** Default to **Linear-first** for the delivery team. Treat Jira as **ceremonial or reporting** when the org requires it: either **link-only** (paste Linear URL into Jira, update Jira status at milestones only) or **one-way automation** from Linear → Jira if your integration is reliable and owned by someone who fixes breakage.

## Policy

| Situation | Action |
|-----------|--------|
| Sync works reliably; minimal drift | Keep automation; review quarterly for duplicate noise. |
| Frequent duplicate tickets, wrong assignees, or manual merges | **Pause bidirectional sync.** Use Linear as source of truth; mirror status to Jira manually at sprint boundaries **or** use one-way Linear → Jira if available. |
| Jira required only for executives / SAFe reporting | Create **lightweight** Jira epics; link to Linear project; **do not** duplicate every sub-task in both tools. |
| Confluence needed | Single canonical doc per initiative; link from Linear and optionally from Jira **description** once. |

## When to “give up” on tight alignment

If maintaining Jira in lockstep with Linear costs more than **~30 minutes per week** of reconciliation, switch explicitly to:

1. **Linear** — day-to-day issues, priorities, and engineering discussion.
2. **Jira** — high-level epic keys only; status rolled up manually or via one-way export.
3. **Confluence** — narrative and runbooks; embed Linear **project** link at top of space index page.

Announce that policy in the team channel so stakeholders know where to look.

## Related

- [LINEAR_WORKFLOW_LINKS.md](./LINEAR_WORKFLOW_LINKS.md)



================================================
FILE: docs/private-student-beta/LINEAR_WORKFLOW_LINKS.md
================================================
# Private student beta: Linear workflow and cross-tool links

**Linear** is the operational hub for this project. Jira and Confluence stay useful for reporting and narrative; link them from Linear instead of duplicating full specs in multiple tools.

Linear project: [Private student beta test launch](https://linear.app/new-psychonaut/project/private-student-beta-test-launch-b463284ce5ed/overview).

## Which Confluence URL to share

Per your governance model: **stakeholder-facing** shares should use the **stakeholder landing page** ([Private (student) Beta Test Launch](https://newpsychonaut.atlassian.net/wiki/spaces/~71202004f7183a64314c4abe4ce332b12ef0fb/pages/2719971))—scope, target window, resources, work breakdown, and Jira board / PSBTL-1 links. The **governance** page ([Optimising Project Management…](https://newpsychonaut.atlassian.net/wiki/spaces/~71202004f7183a64314c4abe4ce332b12ef0fb/pages/2719961)) explains *how* the tools relate; keep it as internal policy, not the primary navigation centre.

## Jira ↔ Linear milestones (PSBTL)

Parent epic: [PSBTL-1](https://newpsychonaut.atlassian.net/browse/PSBTL-1). Sub-tasks align to Linear milestones (all **To Do** until work starts—no sync conflict while both stay at zero progress).

| Jira key | Summary |
|----------|---------|
| [PSBTL-2](https://newpsychonaut.atlassian.net/browse/PSBTL-2) | Minimum viable Beta |
| [PSBTL-3](https://newpsychonaut.atlassian.net/browse/PSBTL-3) | Volunteer experience standards |
| [PSBTL-4](https://newpsychonaut.atlassian.net/browse/PSBTL-4) | Collaborator experience standards |
| [PSBTL-5](https://newpsychonaut.atlassian.net/browse/PSBTL-5) | Communications strategy |
| [PSBTL-6](https://newpsychonaut.atlassian.net/browse/PSBTL-6) | Influencer communications strategy |

## Issue fields to add in Linear

Configure these as **custom fields** or standard **links**, depending on what your Linear workspace tier supports. Prefer URL fields or link integrations so issues stay scannable.

| Field label | Type | Purpose |
|-------------|------|---------|
| **Jira link** | URL | Pointer to the mirrored or parent Jira issue when one exists (reporting/ceremony). Empty if Jira not created yet. |
| **Confluence link** | URL | Spec, runbook, or **stakeholder landing** page—default to [2719971](https://newpsychonaut.atlassian.net/wiki/spaces/~71202004f7183a64314c4abe4ce332b12ef0fb/pages/2719971) for project-level issues unless a deeper doc applies. |
| **GitLab MR** | URL | Primary merge request for implementation (use MR link, not bare branch name). |
| **Deployment notes** | Short text (optional) | One line: staging verified / prod release tag—avoid duplicating GitLab pipeline history. |

### How to add them (Linear UI)

1. **Workspace settings → Custom fields** (or **Team settings → Fields**): create URL-type fields for Jira, Confluence, and GitLab MR where available.
2. For the **Private student beta** project, add these fields to the default **issue layout** so every new issue prompts for links when relevant.
3. Optionally create **issue templates** for “Feature”, “Bug”, and “DevOps” that pre-fill instructions: “Link Jira if required by org; link Confluence doc; paste MR when opened.”

## Linking discipline

- **One source of status:** Engineering progress and blocking discussion stay in **Linear** comments and state.
- **Jira:** Update Jira only if required for org SLAs; otherwise paste **Linear issue URL** into Jira description once and maintain status in Linear only (see [LINEAR_JIRA_SYNC_POLICY.md](./LINEAR_JIRA_SYNC_POLICY.md)).
- **Confluence:** Link **out** from Linear to Confluence for long-form specs; avoid copying full specs into Linear descriptions—use a summary + link.
- **GitLab:** MR is the implementation record; Linear issue links **to** MR; close Linear when MR merges and staging acceptance is done (define done in your team).

## Example issue description footer

Paste at the bottom of substantial issues for consistency:

```text
Links:
- Jira: 
- Confluence: 
- GitLab MR: 
```

## Related

- [ENVIRONMENTS.md](./ENVIRONMENTS.md)
- [GITLAB_GUARDRAILS.md](./GITLAB_GUARDRAILS.md)



================================================
FILE: docs/testing/TEST_SUITE_MAP.md
================================================
# Test Suite Map

This map aligns live test commands to current EntheoGen modules.

## Coverage Labels

| Coverage label | Command | Modules covered |
| --- | --- | --- |
| `changelog_alignment` | `npm run test:changelog` | `scripts/generateDatasetChangelog.ts` review-draft generation over canonical dataset file paths + PR reference requirement |
| `dataset_helpers` | `npm run test:dataset-helpers` | `scripts/datasetPaths.ts`, `scripts/buildAppDatasetFromBeta.ts`, `scripts/betaDatasetMapping.ts` |
| `workflow_modules` | `npm run test:workflow` | `scripts/workflow/stateMachine.ts`, `scripts/workflow/transitionInteractionUpdateState.ts`, `scripts/workflow/interactionUpdateWorkflow.ts` |
| `workflow_linear_alignment` | `npm run test:workflow-linear-alignment` | `scripts/workflow/linearWorkflowAlignment.ts` canonical mapping from dataset workflow states to Linear states, owner roles, review actions, and GitHub PR flow expectations |
| `workflow_write_path_guards` | `npm run test:workflow-write-path-guards` | `scripts/workflow/writePathGuard.test.ts` (guards direct `workflow.state` write paths outside approved surfaces) |
| `agent_output_contracts` | `npm run updates:test-parser` | `scripts/parseInteractionReports.ts` proposal output shape and workflow initialization, including `reviewer_notes` separation (`Extracted`/`Inferred`/`Uncertainty`/`Draft-only`) |
| `submission_intake` | `npm run test:submission-intake` | parser + workflow transition integration for `submission -> structured/review` handling without backend route assumptions |
| `knowledge_base_pipeline` | `npm run kb:test` | `scripts/testKnowledgeBasePipeline.ts`, `scripts/testAlmaIngestion.ts`, `scripts/testPerplexityIngestion.ts` |
| `ui_interaction_adapter` | `npm run test:ui-adapter` | `scripts/testUIInteractionsAdapter.ts` normalized UI readout behavior for legacy and current interaction rows |
| `external_bridge_slack` | `npm run test:slack` | `scripts/slack/slackApi.ts` request/response bridge behavior |
| `validation_surface` | `npm test` | `scripts/validateKnowledgeBase.ts`, `scripts/validateInteractionsV2.ts` |
| `validation_alignment` | `npm run test:validation-alignment` | explicit validation gate over current dataset + schema expectations |

## Full Alignment Suite

Use this when validating test-surface alignment across dataset helpers, workflow
modules, agent output contracts, UI normalization, and external bridge checks:

```bash
npm run test:suite:alignment
```

## Notes

- There is no `/tests/` directory in this repository; executable tests live under `scripts/`.
- When touching docs or issues, update command references manually if they
  become stale. Do not add tests that assert documentation wording, issue
  fields, PR-template anchors, or other project-management ceremony.
- Add or remove coverage labels only when the associated command changes.
- Obsolete construction-stage tests that depend on removed fixtures should be
  deleted instead of kept as broken placeholders.
- Approved exceptions for direct `workflow.state` object literals are limited to:
  `scripts/parseInteractionReports.ts` (new proposal initialization at
  `submitted`) and `scripts/workflow/interactionUpdateWorkflow.ts` (governed
  transition helper output).



================================================
FILE: docs/workflows/handover-next-session.md
================================================
# Handover — EntheoGen (pre-beta / dataset)

**Date context:** 2026-05-03  
**Branch/workspace:** local `EntheoGen`; dataset rebuild uses `npm run dataset:build-beta -- .` (workspace-root `interactions.csv` + `substances.csv`).

## Done in the prior session

### NEW-63 — Ayahuasca + cardiovascular meds (short path)

- **`interactions.csv`**: Refined copy + `primary_mechanism_category` / `mechanism_categories` for antihypertensives/beta-blockers/CCBs/clonidine/guanfacine/clonidine_guanfacine (depressor vs pressor framing; removed misleading tags where needed; risk/confidence bumps where agreed).
- Rebuilt **`src/exports/interaction_pairs.json`** (and substances snapshot) via `dataset:build-beta`.

### NEW-62 — MAOI-centered ayahuasca tightening (short path)

- **`interactions.csv`**: Batch alignment to three conceptual pathways using **existing** `MechanismCategory` values only (no new schema keys):
  - **Serotonergic:** e.g. SSRI, SNRI, TCA, serotonergic opioids, 5-MeO-DMT, MDMA, DOx, 2C-x, NBOMe, yopo, atypical AD copy/categories.
  - **Sympathomimetic:** amphetamine+ayahuasca, cocaine, methylphenidate, NDRI/bupropion, mescaline primary emphasis where appropriate.
  - **Demoted mis-tags:** antipsychotics+ayahuasca (primary no longer `serotonergic_toxicity` vs headline); cannabis (dropped vague `maoi_potentiation`-only framing); alcohol broadened beyond single tag.
- Ketamine / psilocybin / pharmahuasca-style rows: expanded **category lists** + mechanism prose so serotonergic vs hemodynamic vs operational layers are explicit.
- Re-ran **`dataset:build-beta -- .`** and **`npm run test:ui-adapter`** (passed).

### Other context

- **Linear:** [NEW-63](https://linear.app/new-psychonaut/issue/NEW-63/review-cardiovascular-interaction-layer-for-ayahuasca-pairs), [NEW-62](https://linear.app/new-psychonaut/issue/NEW-62/review-maoi-centered-ayahuasca-interaction-fixes); docs referenced in issues include cardiovascular layer + MAOI tightening writeups.
- **Cloud Agent / Linear:** prior note that Cursor may post Linear activity as the connected user; delegate field exists for agents.
- **Continual learning:** last memory-updater run reported **no high-signal AGENTS.md changes**; index refreshed.

## Deferred (user intent)

- **Full path:** New mechanism/taxonomy enums (e.g. `pressor_conflict`, `maoi_interaction_type` JSON), V2 schema + UI chips — file as separate upgrade work.
- **Commit:** Uncommitted changes expected in `interactions.csv`, `src/exports/interaction_pairs.json`, possibly `src/data/substances_snapshot.json`, and this handover file.

## Quick verify

```bash
npm run dataset:build-beta -- .
npm run test:ui-adapter
npm run typecheck   # optional; was passing after prior export
```

## Conventions to keep

- Prefer **existing** `MechanismCategory` strings in CSV until taxonomy work lands.
- App export still uses **single** `primary_mechanism_category` → `interaction_pairs.json` `mechanism_category`; CSV `mechanism_categories` array is for consistency / downstream, not fully mirrored in that JSON today.



================================================
FILE: docs/workflows/submission-to-review.md
================================================
# Submission To Review Workflow (Current Repo)

Purpose: this repository currently uses Linear as the preferred workflow
control plane, Codex for scoped implementation and verification, GitHub for
reviewable change history, humans for approval, and Azure for approved
deployment.

Grouped index (absent `packages/integrations/*`, submission route myths):
`docs/automation/INTAKE_AND_INTEGRATION.md` (Linear **NEW-33**).

Canonical tone and submission product language:
[Tone and direction guidance](https://linear.app/new-psychonaut/document/tone-and-direction-guidance-51ab8ce0ad71),
[Submission intake how-to](https://linear.app/new-psychonaut/document/submission-intake-how-to-e14174e53d28).

## Scope

This document is scoped to the real repo surfaces that currently define
submission, review, PR execution, and deployment boundaries:

- Linear issue state, ownership, and delegation metadata
- `scripts/workflow/stateMachine.ts` workflow transition policy
- `scripts/workflow/transitionInteractionUpdateState.ts` governed transition
  CLI and audit payload output
- `scripts/workflow/linearWorkflowAlignment.ts` workflow-to-Linear role/status
  mapping
- `scripts/parseInteractionReports.ts` parser for file-first submission intake
- `src/curation/interaction-updates.jsonl` reviewable proposal queue
- `docs/automation/SUBMISSION_INTAKE_FLOW.md`
- `docs/automation/SUBMISSION_HOW_TO.md`
- `docs/governance.md`
- `.github/workflows/ci.yml` PR and `auto-dev` verification
- `.github/workflows/azure-deploy.yml` approved Azure deployment path
- `package.json` scripts for workflow, submission, validation, typecheck, and
  build verification

Out of scope for this issue:

- new workflow states
- new backend routes
- new dataset/schema changes
- new deployment behavior
- changing Linear, GitHub, Azure, Codex, or Cursor permissions

## Operating Model

Use this model for consequential submission-to-review work:

```text
Linear issue or explicit user-scoped task
  -> Codex implementation, parsing, or verification
  -> GitHub branch, PR, or reviewable working-tree diff
  -> human review and approval
  -> approved merge path
  -> Azure deployment workflow or backend/workflow enforcement surface
```

Linear is the preferred control plane for work state, owner visibility,
delegation, and review readiness. A direct user instruction may override Linear
when the Linear app is unavailable, a Codex or Cursor cloud environment cannot
access the needed issue context, or urgent work must proceed before the control
plane can be synchronized. When that happens, keep the override explicit in the
work summary or PR context and update Linear when access returns.

Codex and Cursor are execution and reasoning surfaces, not approval authorities.
They may produce drafts, diffs, tests, summaries, and review packets. They do
not approve their own consequential outputs.

GitHub is the review and change-history surface. For consequential workflow,
dataset, deployment, or publication-affecting changes, prefer a branch and PR
so reviewers can inspect the diff, tests, and approval evidence before merge.

Azure is the current live deployment target. The deployment workflow runs only
through `.github/workflows/azure-deploy.yml` on `main` pushes or manual
dispatch, and it retains explicit guard steps before deployment.

## Submission Path

Current file-first submission flow:

```text
source report markdown
  -> scripts/parseInteractionReports.ts
  -> workflow-initialized proposal in src/curation/interaction-updates.jsonl
  -> scripts/workflow/transitionInteractionUpdateState.ts
  -> role-aligned review states
  -> PR/review evidence when changes become consequential
```

There is no current `/apps/api/routes/submission.*` backend route. Submission
intake is represented by parser scripts, workflow transition guards, reviewable
repo artifacts, and Linear/GitHub coordination.

For urgent Steve-directed corrections, use the rapid manual path documented in
`docs/automation/RAPID_MANUAL_INTAKE.md` and the broader operating guide in
`docs/automation/SUBMISSION_HOW_TO.md`. That path can move faster, but it does
not bypass provenance, validation, PR review, or human approval.

## Review And Role Responsibilities

Current workflow states are enforced in `scripts/workflow/stateMachine.ts`:

- `submitted`
- `structured`
- `curator_review`
- `safety_review`
- `approved`
- `published`
- `archived`
- `blocked`

Current role and state alignment is centralized in
`scripts/workflow/linearWorkflowAlignment.ts`:

| Workflow state | Linear state | Primary owner | GitHub PR expectation |
| --- | --- | --- | --- |
| `submitted` | `Todo` | Beta Coordinator / UX | `not_required` |
| `structured` | `In Progress` | Data Curator | `recommended` |
| `curator_review` | `In Progress` | Data Curator | `recommended` |
| `safety_review` | `In Review` | Ethics Advisor | `recommended` |
| `approved` | `In Review` | Product Lead | `required_for_publication` |
| `published` | `Done` | Product Lead | `already_published_or_retired` |
| `archived` | `Canceled` | Product Lead | `already_published_or_retired` |
| `blocked` | `Todo` | Technical Lead | `not_required` |

These states describe execution status and review readiness. They do not grant
dataset approval, safety approval, publication approval, or deployment approval
by themselves.

Role responsibilities:

- Product Lead owns scope, release timing, and publication approval.
- Data Curator owns evidence quality and structured record readiness.
- Ethics Advisor owns safety and ethics review gates.
- Technical Lead owns system integrity, workflow blockers, and deployment
  behavior questions.
- Beta Coordinator / UX owns early intake triage and contributor flow clarity.
- Codex may implement, inspect, parse, test, and prepare reviewable outputs
  within the issue scope.
- Cursor may assist drafting, reasoning, and transformation when outputs remain
  attributable and reviewable.

## PR-Based Execution

Use PR-based execution when a change affects:

- workflow transition behavior
- canonical dataset or schema artifacts
- publication or approval state
- production deployment behavior
- frontend behavior visible to users
- backend/API/deployment boundaries

For small docs-only changes, a reviewable working-tree diff with targeted
verification is usually sufficient until the user asks for a PR. For
consequential work, the PR should include:

- Linear issue reference or explicit user override context
- summary of changed repo surfaces
- verification commands and outputs
- approval boundaries and any residual risks
- links to generated reports or changelog artifacts when relevant

The CI workflow in `.github/workflows/ci.yml` verifies PRs to `main` and
`auto-dev`, and pushes to `auto-dev`, with typecheck, validation,
submission-intake guard, alignment suite, and build steps.

The Azure deployment workflow in `.github/workflows/azure-deploy.yml` deploys
the built `dist` artifact to `https://entheogen.azurewebsites.net` after its
guard steps pass. Deployment remains a human-governed release decision, not an
automatic approval created by Linear state or automation output.

## Decision Boundaries

Automation may:

- read Linear issues and docs when connected
- parse file-first submission reports into reviewable proposals
- apply valid workflow transitions through guarded scripts
- run local tests, typecheck, validation, and build commands
- create branches, PR descriptions, summaries, changelogs, and review packets
- note when a user override was necessary because Linear, Codex cloud, or
  Cursor cloud access could not provide the needed control-plane context

Humans must approve:

- publication decisions and `approved -> published` intent
- safety and ethics conclusions
- final dataset interpretation when evidence is uncertain or conflicting
- production deployment timing and production-impacting changes
- any new backend/API route or server-side mutation path
- any override that materially changes issue scope, authority, or release risk

Prohibited in this flow:

- treating Linear state changes as human approval
- bypassing workflow transition guards
- skipping PR review for consequential dataset, workflow, deployment, or
  publication changes
- publishing autonomously
- adding backend enforcement or deployment behavior under a documentation-only
  issue
- hiding Codex or Cursor environment limitations that required a user override

## Risk-Based Guidance

- If Linear is available and accurate, use it as the coordination source for
  issue state, owner, and review readiness.
- If Linear is unavailable or incomplete, proceed from the user's explicit
  scoped request, record the override, and sync Linear later when possible.
- If Codex or Cursor cloud environments cannot access repo, issue, secret, or
  runtime context, keep work local and make that limitation visible in the
  handoff or PR.
- If a change is docs-only, use targeted documentation and workflow checks.
- If a change affects transition policy, run workflow tests before calling it
  complete.
- If a change affects deployment or user-visible behavior, run typecheck, build,
  and the relevant targeted tests before requesting review.
- If a change affects safety, publication, or canonical data, preserve PR
  evidence and require human approval before merge or deployment.

## Acceptance Criteria (Testable Now)

- The doc states Linear is the preferred control plane and describes when an
  explicit user override is appropriate.
- The Linear -> Codex -> GitHub PR -> human approval -> Azure deployment /
  backend enforcement model is explicit.
- PR-based execution is described with concrete repo workflows and review
  expectations.
- Role responsibilities match current workflow alignment code.
- Automation, human approval, and prohibited actions are separated.
- The doc points to real repo surfaces and does not introduce backend logic,
  schema changes, data changes, or deployment changes.

## Verification

Run:

```bash
test -f docs/workflows/submission-to-review.md && echo "workflow doc present"
rg -n "Linear|Codex|GitHub|Azure|user override|PR-based" docs/workflows/submission-to-review.md
npm run test:workflow-linear-alignment
npm run test:workflow-transition-integration
npm run test:submission-intake
```

Expected outputs:

- `workflow doc present`
- `rg` finds the control-plane, override, PR, and deployment language in this
  document.
- `npm run test:workflow-linear-alignment` prints
  `workflow-linear alignment assertions passed`.
- `npm run test:workflow-transition-integration` prints
  `Interaction update workflow transition integration tests passed.`
- `npm run test:submission-intake` completes parser and workflow transition
  assertions successfully.

Residual risks and limitations:

- Linear, Codex cloud, Cursor cloud, and GitHub availability can vary; explicit
  user override remains necessary when the preferred control plane is
  temporarily incomplete or inaccessible.
- This document describes current repo behavior. Update it with
  `scripts/workflow/*`, GitHub workflows, and deployment docs when those
  surfaces change.
- Workflow state alignment supports coordination and review readiness; it does
  not replace human approval for safety, publication, production, or dataset
  interpretation.



================================================
FILE: exports/supabase_gjfwjuxnwymaqeocubuw_2026-05-03/README.md
================================================
# Phase 1 CSVs for Supabase project `gjfwjuxnwymaqeocubuw`

The bundled `*.csv` files here are copies of the workspace-root canonical tables used by `npm run dataset:build-beta -- .`. On **2026-05-03** they were checked against live `public.substances` / `public.interactions` in project `gjfwjuxnwymaqeocubuw` (Supabase MCP): **41** substances and **794** interaction **records** (the interactions file has more physical lines because some fields contain embedded newlines inside quoted cells).

**Dashboard:** [Supabase project](https://supabase.com/dashboard/project/gjfwjuxnwymaqeocubuw)

## Files

| File | Rows (excl. header) | Notes |
|------|---------------------|--------|
| [substances.csv](./substances.csv) | 41 | Import **before** interactions (FK targets). |
| [interactions.csv](./interactions.csv) | 794 | `mechanism_categories` uses repo CSV conventions; DB column is `jsonb`—use SQL import or cast if the Table Editor is strict. |

## Import tips

1. **Order:** `substances` first, then `interactions` (foreign keys on `substance_a_id` / `substance_b_id`).
2. **RLS:** Table editor / `anon` may be blocked by RLS; use the **SQL editor** with a role that bypasses RLS (e.g. `postgres`) or temporarily adjust policies for maintenance windows—follow your security runbook.
3. **Idempotent refresh:** Prefer `DELETE`/`TRUNCATE` staging tables or use `INSERT ... ON CONFLICT` on `pair_key` / `id` if you have unique constraints, rather than duplicating keys.
4. **After upload:** Re-run app dataset build from these same files locally (`npm run dataset:build-beta -- .`) so snapshots stay aligned with production.

## Regenerate later

To refresh from the dashboard DB again, use Supabase SQL export, Table Editor CSV export, or a local script with the **service role** connection string (never commit it). The MCP-linked Cursor Supabase integration can also run `SELECT` queries for spot checks.



================================================
FILE: knowledge-base/README.md
================================================
# Knowledge Base Pipeline

This directory stores source material, extracted claim candidates, review state,
indexes, schemas, and validation reports for the EntheoGen interaction data.

## Scope

- Source surfaces: `sources/`, `indexes/`, `schemas/`, and
  `extracted/claims/`.
- App export/runtime surfaces are outside this directory, mainly
  `src/data/interactionDatasetV2.json`, `src/exports/interaction_pairs.json`,
  and adapters such as `src/data/uiInteractions.ts`.
- Automation may extract, validate, promote explicitly reviewed claims, and link
  reviewed source references. Humans keep final authority over claim review,
  interpretation, safety posture, and publication-facing changes.

## Folder Layout

- `sources/` stores raw `.md` and `.txt` source notes.
- `indexes/` stores the source manifest, tag index, and citation registry.
- `extracted/claims/pending/` stores machine-generated claim candidates waiting for review.
- `extracted/claims/reviewed/` stores human-reviewed claims ready for dataset linking.
- `extracted/claims/rejected/` stores claims that were reviewed and rejected.
- `schemas/` stores the JSON Schemas used to validate source and claim records.
- Perplexity research syntheses live under `sources/expert-guidelines/` with filenames like `perplexity_<topic_slug>_<year>.md`.

The preferred extraction format is `.md` or `.txt`. PDFs can remain archival
source material, but they are not part of the extraction pipeline yet.

## Workflow

1. Add or edit a source file under `knowledge-base/sources/`.
2. Run `npm run kb:extract` to create machine-generated claim candidates in `extracted/claims/pending/`.
3. Review the pending claims manually.
4. Mark reviewed claims as `human_reviewed`, `rejected`, or `needs_revision`.
5. Run `npm run kb:promote` to move reviewed claims into `reviewed/` or `rejected/`.
6. Run `npm run kb:link` to attach reviewed claim source references into the interaction dataset.
7. Run `npm run kb:validate` to verify manifests, claim files, source files, and dataset references.
8. Run `npm run kb:ingest:perplexity` only when adding Perplexity research
   syntheses as provisional claim candidates and citation leads.

## Adding a Source

Create a new `.md` or `.txt` file under one of the typed subfolders:

- `academic-papers/`
- `clinical-guidelines/`
- `expert-guidelines/`
- `traditional-contexts/`
- `legal-policy/`
- `pharmacology-reference/`

Frontmatter is optional, but recommended. When present, it can define source metadata such as `source_id`, `title`, `source_type`, `authority_level`, `evidence_domain`, `year`, `authors`, `citation`, and `url_or_path`.

## Extraction

`npm run kb:extract`

The extractor scans `.md` and `.txt` files, looks for explicit interaction/risk/mechanism language, and writes candidate claims into `extracted/claims/pending/`.

All machine-generated claims are provisional. Treat them as candidates only, not
validated evidence.

### Perplexity Research Synthesis

`npm run kb:ingest:perplexity`

Perplexity-derived markdown notes are treated as provisional secondary evidence.

- They are extracted into candidate claims with `review_state = needs_verification`.
- Their `evidence_strength` defaults to `theoretical`.
- Any citations that appear in the synthesis are copied into the citation registry as `unverified`.
- They may help close coverage gaps, but they do not upgrade dataset confidence by themselves.

## Review and Promotion

After human review, set the claim `review_state` to one of:

- `human_reviewed`
- `rejected`
- `needs_revision`

Then run:

`npm run kb:promote`

Reviewed claims move to `reviewed/`, rejected claims move to `rejected/`, and unresolved claims stay in `pending/`.

Automation may move claims only when the review state is already explicit in the
claim file. Direct bypasses around review state are defects to fix in code or
scripts, not process exceptions to normalize in documentation.

## Linking

`npm run kb:link`

The linker reads reviewed claims and adds source references to non-SELF interaction records using:

- `supports_pairs`
- entity overlap
- mechanism overlap

It does not modify SELF records, and it does not upgrade weak evidence into strong evidence.

## Validation

`npm run kb:validate`

Validation checks:

- `source_manifest.json` entries against `schemas/source.schema.json`
- claim files against `schemas/claim.schema.json`
- reviewed claims are actually marked `human_reviewed`
- rejected claims are actually marked `rejected`
- reviewed claims reference known source IDs
- manifest entries point to real source files
- dataset source references resolve to known dataset sources
- Perplexity claims stay provisional unless manually verified and corroborated by stronger evidence

## Acceptance Criteria

- Source changes are represented by files under `knowledge-base/sources/` and,
  when applicable, matching manifest/index updates.
- Claim files validate against `knowledge-base/schemas/claim.schema.json`.
- Reviewed and rejected claims have matching review states before promotion.
- Linked app data references known source IDs and does not treat provisional AI
  synthesis as standalone support for stronger classification.
- PR descriptions include what changed, verification commands, and any residual
  uncertainty for reviewers.

## Verification Commands

Run the narrowest checks that cover the change:

```bash
npm run kb:validate
npm run validate:interactions:v2
npm run lint
```

For parser or adapter work, add targeted checks such as:

```bash
npm run updates:test-parser
npm run kb:test
tsx scripts/testUIInteractionsAdapter.ts
```

## Safety Note

Machine-extracted claims are not validated evidence. They are the first pass in a review workflow, not a final citation layer.
Perplexity synthesis is useful for discovery, not authority.



================================================
FILE: knowledge-base/archive/absorbed-updates/README.md
================================================
# Absorbed Updates

This archive records one-off JSON update files that were consolidated into the
tracked app dataset snapshot by `scripts/consolidateJsonUpdates.ts`.

```
| File absorbed | Target app snapshot | Date | Notes |
|---|---|---|---|
| `src/data/15_high_value_pairs.json` | `src/data/interactionDatasetV2.json` | 2026-04-25 | Absorbed by `scripts/consolidateJsonUpdates.ts`; file archived to avoid duplicate update inputs. |
| `src/data/six_populated_unknown_pairs.json` | `src/data/interactionDatasetV2.json` | 2026-04-25 | Absorbed by `scripts/consolidateJsonUpdates.ts`; file archived to avoid duplicate update inputs. |
| `src/data/interactionDatasetV2_populated_unknown_pairs.json` | `src/data/interactionDatasetV2.json` | 2026-04-25 | Absorbed by `scripts/consolidateJsonUpdates.ts`; file archived to avoid duplicate update inputs. |
| `src/data/mdma_cyp_more.json` | `src/data/interactionDatasetV2.json` | 2026-04-25 | Absorbed by `scripts/consolidateJsonUpdates.ts`; file archived to avoid duplicate update inputs. |
| `src/data/mdma_related_upgrade_flags.json` | `src/data/interactionDatasetV2.json` | 2026-04-25 | Absorbed by `scripts/consolidateJsonUpdates.ts`; file archived to avoid duplicate update inputs. |
```


================================================
FILE: knowledge-base/extracted/claims/.gitkeep
================================================
[Empty file]


================================================
FILE: knowledge-base/extracted/claims/pending/alma_ayahuasca_interactions_dataset.claims.json
================================================

```
{
  "source_id": "alma_ayahuasca_interactions_dataset",
  "source_path": "sources/expert-guidelines/alma_ayahuasca_interactions_dataset.md",
  "source_metadata": {
    "source_id": "alma_ayahuasca_interactions_dataset",
    "title": "Alma Healing Center Ayahuasca and Medication Interactions",
    "source_type": "expert_dataset",
    "authority_level": "low",
    "evidence_domain": "aggregated_clinical",
    "year": 2025,
    "authors": [
      "Alma Healing Center"
    ],
    "citation": "Alma Healing Center. Ayahuasca and medication interactions.",
    "url_or_path": "/Users/stephenbeale/Desktop/Alma-Healing-Centre-Ayahuasca-and-medication-interactions.pdf",
    "review_state": "extracted",
    "notes": "Secondary interaction compilation using moclobemide/RIMA as an ayahuasca proxy.",
    "source_pdf_path": "/Users/stephenbeale/Desktop/Alma-Healing-Centre-Ayahuasca-and-medication-interactions.pdf"
  },
  "claims": [
    {
      "claim_id": "alma_ayahuasca_interactions_dataset_1_5a105347c5",
      "source_id": "alma_ayahuasca_interactions_dataset",
      "claim": "Secondary compiled interaction table.",
      "claim_type": "interaction",
      "entities": [
        "alma_ayahuasca_interactions_dataset",
        "alma",
        "healing",
        "center",
        "ayahuasca",
        "and",
        "medication",
        "interactions",
        "secondary",
        "compiled",
        "interaction",
        "table",
        "use",
        "for",
        "coverage",
        "expansion"
      ],
      "evidence_strength": "weak",
      "confidence": "low",
      "clinical_actionability": "none",
      "review_state": "machine_extracted",
      "notes": "Extracted from alma_ayahuasca_interactions_dataset using rule-based keyword matching.",
      "source_specific": {
        "derivation": "alma_dataset_extraction"
      },
      "supports_pairs": [
        [
          "ayahuasca",
          "maoi_pharma"
        ],
        [
          "ayahuasca",
          "ssri"
        ],
        [
          "ayahuasca",
          "snri"
        ],
        [
          "ayahuasca",
          "serotonergic_opioids"
        ]
      ],
      "provenance": {
        "requires_verification": true,
        "cited_sources": [
          {
            "title": "Drug-drug interactions involving classic psychedelics: A systematic review",
            "url": "https://journals.sagepub.com/doi/10.1177/02698811231211219",
            "doi": "10.1177/02698811231211219",
            "authors": "Halman A, Kong G, Sarris J, Perkins D",
            "year": 2024,
            "citation_text": "Halman A, Kong G, Sarris J, Perkins D. Drug-drug interactions involving classic psychedelics: A systematic review. Journal of Psychopharmacology. 2024. doi:10.1177/02698811231211219."
          },
          {
            "title": "The pharmacological interaction of compounds in ayahuasca: a systematic review",
            "url": "https://doi.org/10.1590/1516-4446-2020-0884",
            "doi": "10.1590/1516-4446-2020-0884",
            "authors": "Ruffell S, Netzband N, Bird C, Young AH, Juruena MF",
            "year": 2020,
            "citation_text": "Ruffell S, Netzband N, Bird C, Young AH, Juruena MF. The pharmacological interaction of compounds in ayahuasca: a systematic review. Brazilian Journal of Psychiatry. 2020. doi:10.1590/1516-4446-2020-0884."
          }
        ]
      }
    }
  ]
}
```


================================================
FILE: knowledge-base/extracted/claims/pending/Benjamin-Malcolm-PharmD-MPH-2023-Ayahuasca-and-Drug-Interaction.claims.json
================================================

```
{
  "source_id": "Benjamin-Malcolm-PharmD-MPH-2023-Ayahuasca-and-Drug-Interaction",
  "source_path": "sources/expert-guidelines/Benjamin-Malcolm-PharmD-MPH-2023-Ayahuasca-and-Drug-Interaction.md",
  "source_metadata": {},
  "claims": [
    {
      "claim_id": "Benjamin-Malcolm-PharmD-MPH-2023-Ayahuasca-and-Drug-Interaction_1_8d75d5fc41",
      "source_id": "Benjamin-Malcolm-PharmD-MPH-2023-Ayahuasca-and-Drug-Interaction",
      "claim": "# Ayahuasca and Drug Interaction: The Good, the Bad, and the Soul ## Metadata - source_id: malcolm_ayahuasca_drug_interactions_2023 - source_type: expert_guideline - authority_level: medium - evidence_domain: clinical - year: 2023 - authors: Benjamin Malcolm, PharmD, MPH - citation: Malcolm B.",
      "claim_type": "interaction",
      "entities": [
        "benjamin_malcolm_pharmd_mph_2023_ayahuasca_and_drug_interaction",
        "benjamin",
        "malcolm",
        "pharmd",
        "mph",
        "2023",
        "ayahuasca",
        "and",
        "drug",
        "interaction",
        "the",
        "good",
        "bad"
      ],
      "evidence_strength": "moderate",
      "confidence": "low",
      "clinical_actionability": "none",
      "review_state": "machine_extracted",
      "notes": "Extracted from Benjamin-Malcolm-PharmD-MPH-2023-Ayahuasca-and-Drug-Interaction using rule-based keyword matching.",
      "supports_pairs": [
        [
          "ayahuasca",
          "maoi_pharma"
        ],
        [
          "ayahuasca",
          "ssri"
        ],
        [
          "ayahuasca",
          "snri"
        ],
        [
          "ayahuasca",
          "tricyclic_ad"
        ],
        [
          "ayahuasca",
          "serotonergic_opioids"
        ],
        [
          "antipsychotics",
          "ayahuasca"
        ],
        [
          "ayahuasca",
          "methylphenidate"
        ],
        [
          "ayahuasca",
          "cocaine"
        ],
        [
          "ayahuasca",
          "mdma_2cx_dox_nbome"
        ],
        [
          "ayahuasca",
          "clonidine_guanfacine"
        ],
        [
          "ayahuasca",
          "beta_blockers"
        ],
        [
          "ayahuasca",
          "calcium_channel_blockers"
        ]
      ],
      "provenance": {
        "requires_verification": true,
        "cited_sources": [
          {
            "title": "Drug-drug interactions involving classic psychedelics: A systematic review",
            "url": "https://journals.sagepub.com/doi/10.1177/02698811231211219",
            "doi": "10.1177/02698811231211219",
            "authors": "Halman A, Kong G, Sarris J, Perkins D",
            "year": 2024,
            "citation_text": "Halman A, Kong G, Sarris J, Perkins D. Drug-drug interactions involving classic psychedelics: A systematic review. Journal of Psychopharmacology. 2024. doi:10.1177/02698811231211219."
          },
          {
            "title": "The pharmacological interaction of compounds in ayahuasca: a systematic review",
            "url": "https://doi.org/10.1590/1516-4446-2020-0884",
            "doi": "10.1590/1516-4446-2020-0884",
            "authors": "Ruffell S, Netzband N, Bird C, Young AH, Juruena MF",
            "year": 2020,
            "citation_text": "Ruffell S, Netzband N, Bird C, Young AH, Juruena MF. The pharmacological interaction of compounds in ayahuasca: a systematic review. Brazilian Journal of Psychiatry. 2020. doi:10.1590/1516-4446-2020-0884."
          },
          {
            "title": "Monoamine oxidase inhibitors, opioid analgesics and serotonin toxicity",
            "url": "https://doi.org/10.1093/bja/aei210",
            "doi": "10.1093/bja/aei210",
            "authors": "Gillman PK",
            "year": 2005,
            "citation_text": "Gillman PK. Monoamine oxidase inhibitors, opioid analgesics and serotonin toxicity. British Journal of Anaesthesia. 2005. doi:10.1093/bja/aei210."
          },
          {
            "title": "Ayahuasca and Drug Interaction: The Good, the Bad, and the Soul",
            "url": "https://pharmacy.uconn.edu/wp-content/uploads/sites/2740/2022/01/HO-2-slides-per-page-Ayahuosca-1.pdf",
            "authors": "Benjamin Malcolm",
            "year": 2023,
            "citation_text": "Malcolm B. Ayahuasca and Drug Interaction: The Good, the Bad, and the Soul. 2023."
          }
        ]
      }
    },
    {
      "claim_id": "Benjamin-Malcolm-PharmD-MPH-2023-Ayahuasca-and-Drug-Interaction_3_5c24625e39",
      "source_id": "Benjamin-Malcolm-PharmD-MPH-2023-Ayahuasca-and-Drug-Interaction",
      "claim": "Ayahuasca and Drug Interaction: The Good, the Bad, and the Soul.",
      "claim_type": "interaction",
      "entities": [
        "benjamin_malcolm_pharmd_mph_2023_ayahuasca_and_drug_interaction",
        "benjamin",
        "malcolm",
        "pharmd",
        "mph",
        "2023",
        "ayahuasca",
        "and",
        "drug",
        "interaction",
        "the",
        "good",
        "bad"
      ],
      "evidence_strength": "weak",
      "confidence": "low",
      "clinical_actionability": "none",
      "review_state": "machine_extracted",
      "notes": "Extracted from Benjamin-Malcolm-PharmD-MPH-2023-Ayahuasca-and-Drug-Interaction using rule-based keyword matching.",
      "supports_pairs": [
        [
          "ayahuasca",
          "maoi_pharma"
        ],
        [
          "ayahuasca",
          "ssri"
        ],
        [
          "ayahuasca",
          "snri"
        ],
        [
          "ayahuasca",
          "tricyclic_ad"
        ],
        [
          "ayahuasca",
          "serotonergic_opioids"
        ],
        [
          "antipsychotics",
          "ayahuasca"
        ],
        [
          "ayahuasca",
          "methylphenidate"
        ],
        [
          "ayahuasca",
          "cocaine"
        ],
        [
          "ayahuasca",
          "mdma_2cx_dox_nbome"
        ],
        [
          "ayahuasca",
          "clonidine_guanfacine"
        ],
        [
          "ayahuasca",
          "beta_blockers"
        ],
        [
          "ayahuasca",
          "calcium_channel_blockers"
        ]
      ],
      "provenance": {
        "requires_verification": true,
        "cited_sources": [
          {
            "title": "Drug-drug interactions involving classic psychedelics: A systematic review",
            "url": "https://journals.sagepub.com/doi/10.1177/02698811231211219",
            "doi": "10.1177/02698811231211219",
            "authors": "Halman A, Kong G, Sarris J, Perkins D",
            "year": 2024,
            "citation_text": "Halman A, Kong G, Sarris J, Perkins D. Drug-drug interactions involving classic psychedelics: A systematic review. Journal of Psychopharmacology. 2024. doi:10.1177/02698811231211219."
          },
          {
            "title": "The pharmacological interaction of compounds in ayahuasca: a systematic review",
            "url": "https://doi.org/10.1590/1516-4446-2020-0884",
            "doi": "10.1590/1516-4446-2020-0884",
            "authors": "Ruffell S, Netzband N, Bird C, Young AH, Juruena MF",
            "year": 2020,
            "citation_text": "Ruffell S, Netzband N, Bird C, Young AH, Juruena MF. The pharmacological interaction of compounds in ayahuasca: a systematic review. Brazilian Journal of Psychiatry. 2020. doi:10.1590/1516-4446-2020-0884."
          },
          {
            "title": "Monoamine oxidase inhibitors, opioid analgesics and serotonin toxicity",
            "url": "https://doi.org/10.1093/bja/aei210",
            "doi": "10.1093/bja/aei210",
            "authors": "Gillman PK",
            "year": 2005,
            "citation_text": "Gillman PK. Monoamine oxidase inhibitors, opioid analgesics and serotonin toxicity. British Journal of Anaesthesia. 2005. doi:10.1093/bja/aei210."
          },
          {
            "title": "Ayahuasca and Drug Interaction: The Good, the Bad, and the Soul",
            "url": "https://pharmacy.uconn.edu/wp-content/uploads/sites/2740/2022/01/HO-2-slides-per-page-Ayahuosca-1.pdf",
            "authors": "Benjamin Malcolm",
            "year": 2023,
            "citation_text": "Malcolm B. Ayahuasca and Drug Interaction: The Good, the Bad, and the Soul. 2023."
          }
        ]
      }
    },
    {
      "claim_id": "Benjamin-Malcolm-PharmD-MPH-2023-Ayahuasca-and-Drug-Interaction_4_6d9638f66a",
      "source_id": "Benjamin-Malcolm-PharmD-MPH-2023-Ayahuasca-and-Drug-Interaction",
      "claim": "- url: null - file_origin: pdf_slides - review_state: extracted --- ## Summary This presentation outlines pharmacological mechanisms and clinical risks associated with ayahuasca use, focusing on MAO-A inhibition, serotonergic toxicity, and hypertensive crisis.",
      "claim_type": "mechanism",
      "entities": [
        "benjamin_malcolm_pharmd_mph_2023_ayahuasca_and_drug_interaction",
        "benjamin",
        "malcolm",
        "pharmd",
        "mph",
        "2023",
        "ayahuasca",
        "and",
        "drug",
        "interaction",
        "the",
        "good",
        "bad"
      ],
      "mechanism": "- url: null - file_origin: pdf_slides - review_state: extracted --- ## Summary This presentation outlines pharmacological mechanisms and clinical risks associated with ayahuasca use, focusing on MAO-A inhibition, serotonergic toxicity, and hypertensive crisis.",
      "evidence_strength": "theoretical",
      "confidence": "low",
      "clinical_actionability": "none",
      "review_state": "machine_extracted",
      "notes": "Extracted from Benjamin-Malcolm-PharmD-MPH-2023-Ayahuasca-and-Drug-Interaction using rule-based keyword matching.",
      "supports_pairs": [
        [
          "ayahuasca",
          "maoi_pharma"
        ],
        [
          "ayahuasca",
          "ssri"
        ],
        [
          "ayahuasca",
          "snri"
        ],
        [
          "ayahuasca",
          "tricyclic_ad"
        ],
        [
          "ayahuasca",
          "serotonergic_opioids"
        ],
        [
          "antipsychotics",
          "ayahuasca"
        ],
        [
          "ayahuasca",
          "methylphenidate"
        ],
        [
          "ayahuasca",
          "cocaine"
        ],
        [
          "ayahuasca",
          "mdma_2cx_dox_nbome"
        ],
        [
          "ayahuasca",
          "clonidine_guanfacine"
        ],
        [
          "ayahuasca",
          "beta_blockers"
        ],
        [
          "ayahuasca",
          "calcium_channel_blockers"
        ]
      ],
      "provenance": {
        "requires_verification": true,
        "cited_sources": [
          {
            "title": "Drug-drug interactions involving classic psychedelics: A systematic review",
            "url": "https://journals.sagepub.com/doi/10.1177/02698811231211219",
            "doi": "10.1177/02698811231211219",
            "authors": "Halman A, Kong G, Sarris J, Perkins D",
            "year": 2024,
            "citation_text": "Halman A, Kong G, Sarris J, Perkins D. Drug-drug interactions involving classic psychedelics: A systematic review. Journal of Psychopharmacology. 2024. doi:10.1177/02698811231211219."
          },
          {
            "title": "The pharmacological interaction of compounds in ayahuasca: a systematic review",
            "url": "https://doi.org/10.1590/1516-4446-2020-0884",
            "doi": "10.1590/1516-4446-2020-0884",
            "authors": "Ruffell S, Netzband N, Bird C, Young AH, Juruena MF",
            "year": 2020,
            "citation_text": "Ruffell S, Netzband N, Bird C, Young AH, Juruena MF. The pharmacological interaction of compounds in ayahuasca: a systematic review. Brazilian Journal of Psychiatry. 2020. doi:10.1590/1516-4446-2020-0884."
          },
          {
            "title": "Monoamine oxidase inhibitors, opioid analgesics and serotonin toxicity",
            "url": "https://doi.org/10.1093/bja/aei210",
            "doi": "10.1093/bja/aei210",
            "authors": "Gillman PK",
            "year": 2005,
            "citation_text": "Gillman PK. Monoamine oxidase inhibitors, opioid analgesics and serotonin toxicity. British Journal of Anaesthesia. 2005. doi:10.1093/bja/aei210."
          },
          {
            "title": "Ayahuasca and Drug Interaction: The Good, the Bad, and the Soul",
            "url": "https://pharmacy.uconn.edu/wp-content/uploads/sites/2740/2022/01/HO-2-slides-per-page-Ayahuosca-1.pdf",
            "authors": "Benjamin Malcolm",
            "year": 2023,
            "citation_text": "Malcolm B. Ayahuasca and Drug Interaction: The Good, the Bad, and the Soul. 2023."
          }
        ]
      }
    },
    {
      "claim_id": "Benjamin-Malcolm-PharmD-MPH-2023-Ayahuasca-and-Drug-Interaction_5_a59bb93f27",
      "source_id": "Benjamin-Malcolm-PharmD-MPH-2023-Ayahuasca-and-Drug-Interaction",
      "claim": "It provides practical harm-reduction guidance on drug and dietary interactions.",
      "claim_type": "guidance",
      "entities": [
        "benjamin_malcolm_pharmd_mph_2023_ayahuasca_and_drug_interaction",
        "benjamin",
        "malcolm",
        "pharmd",
        "mph",
        "2023",
        "ayahuasca",
        "and",
        "drug",
        "interaction",
        "the",
        "good",
        "bad"
      ],
      "evidence_strength": "weak",
      "confidence": "low",
      "clinical_actionability": "none",
      "review_state": "machine_extracted",
      "notes": "Extracted from Benjamin-Malcolm-PharmD-MPH-2023-Ayahuasca-and-Drug-Interaction using rule-based keyword matching.",
      "supports_pairs": [
        [
          "ayahuasca",
          "maoi_pharma"
        ],
        [
          "ayahuasca",
          "ssri"
        ],
        [
          "ayahuasca",
          "snri"
        ],
        [
          "ayahuasca",
          "tricyclic_ad"
        ],
        [
          "ayahuasca",
          "serotonergic_opioids"
        ],
        [
          "antipsychotics",
          "ayahuasca"
        ],
        [
          "ayahuasca",
          "methylphenidate"
        ],
        [
          "ayahuasca",
          "cocaine"
        ],
        [
          "ayahuasca",
          "mdma_2cx_dox_nbome"
        ],
        [
          "ayahuasca",
          "clonidine_guanfacine"
        ],
        [
          "ayahuasca",
          "beta_blockers"
        ],
        [
          "ayahuasca",
          "calcium_channel_blockers"
        ]
      ],
      "provenance": {
        "requires_verification": true,
        "cited_sources": [
          {
            "title": "Drug-drug interactions involving classic psychedelics: A systematic review",
            "url": "https://journals.sagepub.com/doi/10.1177/02698811231211219",
            "doi": "10.1177/02698811231211219",
            "authors": "Halman A, Kong G, Sarris J, Perkins D",
            "year": 2024,
            "citation_text": "Halman A, Kong G, Sarris J, Perkins D. Drug-drug interactions involving classic psychedelics: A systematic review. Journal of Psychopharmacology. 2024. doi:10.1177/02698811231211219."
          },
          {
            "title": "The pharmacological interaction of compounds in ayahuasca: a systematic review",
            "url": "https://doi.org/10.1590/1516-4446-2020-0884",
            "doi": "10.1590/1516-4446-2020-0884",
            "authors": "Ruffell S, Netzband N, Bird C, Young AH, Juruena MF",
            "year": 2020,
            "citation_text": "Ruffell S, Netzband N, Bird C, Young AH, Juruena MF. The pharmacological interaction of compounds in ayahuasca: a systematic review. Brazilian Journal of Psychiatry. 2020. doi:10.1590/1516-4446-2020-0884."
          },
          {
            "title": "Monoamine oxidase inhibitors, opioid analgesics and serotonin toxicity",
            "url": "https://doi.org/10.1093/bja/aei210",
            "doi": "10.1093/bja/aei210",
            "authors": "Gillman PK",
            "year": 2005,
            "citation_text": "Gillman PK. Monoamine oxidase inhibitors, opioid analgesics and serotonin toxicity. British Journal of Anaesthesia. 2005. doi:10.1093/bja/aei210."
          },
          {
            "title": "Ayahuasca and Drug Interaction: The Good, the Bad, and the Soul",
            "url": "https://pharmacy.uconn.edu/wp-content/uploads/sites/2740/2022/01/HO-2-slides-per-page-Ayahuosca-1.pdf",
            "authors": "Benjamin Malcolm",
            "year": 2023,
            "citation_text": "Malcolm B. Ayahuasca and Drug Interaction: The Good, the Bad, and the Soul. 2023."
          }
        ]
      }
    },
    {
      "claim_id": "Benjamin-Malcolm-PharmD-MPH-2023-Ayahuasca-and-Drug-Interaction_7_9426e1f67b",
      "source_id": "Benjamin-Malcolm-PharmD-MPH-2023-Ayahuasca-and-Drug-Interaction",
      "claim": "--- ## Key Claims ### Claim 1 - claim: Harmala alkaloids in ayahuasca act as reversible MAO-A inhibitors enabling oral DMT bioavailability - type: mechanism - entities: [DMT, MAOI, harmine, harmaline, tetrahydroharmine] - directionality: increases bioavailability - confidence: high - evidence_strength: moderate ### Claim 2 - claim: Combining MAO-A inhibitors with serotonergic drugs can cause serotonin syndrome - type: contraindication - entities: [MAOI, SSRIs, serotonergic drugs] - confidence: high - evidence_strength: strong ### Claim 3 - claim: Combining MAO-A inhibitors with dietary tyramine can cause hypertensive crisis - type: contraindication - entities: [MAOI, tyramine] - directionality: increases blood pressure - confidence: high - evidence_strength: strong ### Claim 4 - claim: SSRIs, SNRIs, stimulants, and certain opioids are contraindicated with ayahuasca - type: contraindication - entities: [ayahuasca, SSRIs, SNRIs, stimulants, opioids] - confidence: high - evidence_strength: moderate ### Claim 5 - claim: Antipsychotics and SSRIs can attenuate psychedelic effects through receptor-level interactions - type: interaction - entities: [psychedelics, antipsychotics, SSRIs] - directionality: decreases effect - confidence: medium - evidence_strength: moderate ### Claim 6 - claim: Cardiovascular effects of ayahuasca include increases in blood pressure and heart rate but are generally lower than IV DMT - type: risk - entities: [ayahuasca, DMT] - directionality: increases BP/HR - confidence: medium - evidence_strength: moderate ### Claim 7 - claim: Drug washout periods should be based on at least five half-lives prior to ayahuasca ingestion - type: guidance - entities: [ayahuasca, medications] - confidence: high - evidence_strength: moderate --- ## Mechanisms Described - Reversible MAO-A inhibition - Serotonergic toxicity (excess 5-HT signaling) - Tyramine-induced hypertensive response - Sympathomimetic cardiovascular effects - Pharmacokinetic washout (half-life dependent) --- ## Clinical / Practical Guidance - Avoid serotonergic drugs prior to ayahuasca - Avoid tyramine-rich foods when MAO inhibition is present - Use ≥5 half-life rule for medication washout [oai_citation:0‡Benjamin-Malcolm-PharmD-MPH-2023-Ayahuasca and Drug Interaction.pdf](sediment://file_00000000e0d871f4b71d3c3ac377b796) - Screen for psychiatric risk (e.g.",
      "claim_type": "contraindication",
      "entities": [
        "benjamin_malcolm_pharmd_mph_2023_ayahuasca_and_drug_interaction",
        "benjamin",
        "malcolm",
        "pharmd",
        "mph",
        "2023",
        "ayahuasca",
        "and",
        "drug",
        "interaction",
        "the",
        "good",
        "bad"
      ],
      "evidence_strength": "theoretical",
      "confidence": "low",
      "clinical_actionability": "contraindicated",
      "review_state": "machine_extracted",
      "notes": "Extracted from Benjamin-Malcolm-PharmD-MPH-2023-Ayahuasca-and-Drug-Interaction using rule-based keyword matching.",
      "supports_pairs": [
        [
          "ayahuasca",
          "maoi_pharma"
        ],
        [
          "ayahuasca",
          "ssri"
        ],
        [
          "ayahuasca",
          "snri"
        ],
        [
          "ayahuasca",
          "tricyclic_ad"
        ],
        [
          "ayahuasca",
          "serotonergic_opioids"
        ],
        [
          "antipsychotics",
          "ayahuasca"
        ],
        [
          "ayahuasca",
          "methylphenidate"
        ],
        [
          "ayahuasca",
          "cocaine"
        ],
        [
          "ayahuasca",
          "mdma_2cx_dox_nbome"
        ],
        [
          "ayahuasca",
          "clonidine_guanfacine"
        ],
        [
          "ayahuasca",
          "beta_blockers"
        ],
        [
          "ayahuasca",
          "calcium_channel_blockers"
        ]
      ],
      "provenance": {
        "requires_verification": true,
        "cited_sources": [
          {
            "title": "Drug-drug interactions involving classic psychedelics: A systematic review",
            "url": "https://journals.sagepub.com/doi/10.1177/02698811231211219",
            "doi": "10.1177/02698811231211219",
            "authors": "Halman A, Kong G, Sarris J, Perkins D",
            "year": 2024,
            "citation_text": "Halman A, Kong G, Sarris J, Perkins D. Drug-drug interactions involving classic psychedelics: A systematic review. Journal of Psychopharmacology. 2024. doi:10.1177/02698811231211219."
          },
          {
            "title": "The pharmacological interaction of compounds in ayahuasca: a systematic review",
            "url": "https://doi.org/10.1590/1516-4446-2020-0884",
            "doi": "10.1590/1516-4446-2020-0884",
            "authors": "Ruffell S, Netzband N, Bird C, Young AH, Juruena MF",
            "year": 2020,
            "citation_text": "Ruffell S, Netzband N, Bird C, Young AH, Juruena MF. The pharmacological interaction of compounds in ayahuasca: a systematic review. Brazilian Journal of Psychiatry. 2020. doi:10.1590/1516-4446-2020-0884."
          },
          {
            "title": "Monoamine oxidase inhibitors, opioid analgesics and serotonin toxicity",
            "url": "https://doi.org/10.1093/bja/aei210",
            "doi": "10.1093/bja/aei210",
            "authors": "Gillman PK",
            "year": 2005,
            "citation_text": "Gillman PK. Monoamine oxidase inhibitors, opioid analgesics and serotonin toxicity. British Journal of Anaesthesia. 2005. doi:10.1093/bja/aei210."
          },
          {
            "title": "Ayahuasca and Drug Interaction: The Good, the Bad, and the Soul",
            "url": "https://pharmacy.uconn.edu/wp-content/uploads/sites/2740/2022/01/HO-2-slides-per-page-Ayahuosca-1.pdf",
            "authors": "Benjamin Malcolm",
            "year": 2023,
            "citation_text": "Malcolm B. Ayahuasca and Drug Interaction: The Good, the Bad, and the Soul. 2023."
          }
        ]
      }
    },
    {
      "claim_id": "Benjamin-Malcolm-PharmD-MPH-2023-Ayahuasca-and-Drug-Interaction_8_2ff96bd3d8",
      "source_id": 
```