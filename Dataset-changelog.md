Semantic evolution of the **interaction_pairs** exports, Hugging Face bundle,
diagnostics, and evaluation artefacts. Bump `src/datasetVersion.ts` when
releasing a new dataset version.

⸻

# v2.2.0

## Added for v2.2.0

This release introduces major structural, epistemic, and pipeline improvements to the interaction dataset, addressing critical gaps identified in the prior audit.

## 1. Elimination of UNKNOWN Classifications (Tier 1)

* Replaced all non-SELF UNKNOWN interaction classifications with:
    * INFERRED (mechanistic inference)
    * or THEORETICAL (mechanistically plausible, low/absent clinical evidence)
* Introduced rule-based pharmacological inference to populate:
    * mechanism.primary_category
    * mechanism.categories
* Removed misleading risk_score = 0 for unknown interactions:
    * Replaced with null or structured risk_assessment where appropriate

Impact:

* Eliminates epistemically empty records
* Ensures all interactions have at least a mechanistic basis

## 2. Hybrid Classification Model (Deterministic + Heuristic)

* Implemented a two-layer system:
    * Deterministic mapping table for known/high-confidence interactions
    * Heuristic fallback layer for previously unmapped pairs
* Enforced:
    * No silent fallback to UNKNOWN
    * Explicit provenance tagging for all outputs

New provenance fields:

* provenance.source (e.g., deterministic_mapping_table, heuristic_fallback)
* provenance.method
* provenance.confidence_tier

Impact:

* Improves reproducibility and auditability
* Enables scalable coverage without sacrificing clarity

## 3. Decomposition of Aggregated Drug Classes (Tier 2)

Replaced compound nodes with explicit entities:

* clonidine_guanfacine →
    * clonidine
    * guanfacine
* beta_blockers_ccb →
    * beta_blockers
    * calcium_channel_blockers
* Generated new pairwise combinations from decomposed nodes
* Preserved original aggregate records where necessary, with provenance markers

Impact:

* Removes pharmacological ambiguity
* Enables more accurate interaction modeling
* Supports future evidence granularity

## 4. Introduction of THEORETICAL Interaction Classification (Tier 2)

Added new classification:

* classification.code = "THEORETICAL"
* Defined as:
    * Mechanistically plausible
    * Lacking strong direct clinical evidence

Associated properties:

* evidence.tier = "theoretical"
* confidence = low | medium
* Explicit rationale required

Impact:

* Introduces intermediate epistemic state between known and inferred
* Prevents overconfidence while preserving useful signal

## 5. Evidence Model Expansion (Tier 3)

Replaced collapsed evidence states with explicit differentiation:

New evidence.status values:

* not_reviewed
* no_data
* limited_data
* conflicting_evidence
* mechanistic_inference
* supported

Added:

* evidence.review_state
    * (unreviewed, machine_inferred, human_reviewed, requires_review)
* evidence.review_notes

Impact:

* Separates absence of data from absence of curation
* Improves epistemic transparency

## 6. Validation System Normalization (Tier 3)

Replaced flat validation flags with severity-tiered structure:

validation: {
  flags: {
    critical: [],
    warning: [],
    info: []
  }
}

Severity model:

* Critical → breaks validity (e.g., missing mechanism)
* Warning → incomplete but usable (e.g., source_gap)
* Info → informational (e.g., low confidence)

Additional changes:

* Removed inappropriate validation flags from SELF pairs
* Preserved backward compatibility where required

Impact:

* Reduces noise in validation output
* Enables prioritised debugging and QA

## 7. Source-Linking Pipeline (Tier 4)

Implemented hierarchical source resolution:

Matching priority:

1. Direct pair evidence
2. Drug/class-level evidence
3. Mechanism-level evidence
4. Adjacent-domain literature
5. Fallback: source_gap (only if all else fails)

New source metadata:

* match_type (direct_pair, drug_class, mechanism, adjacent_domain)
* evidence_strength (strong → theoretical → none)
* relevance_score
* notes

Rules:

* Every non-SELF interaction now has ≥1 source reference (where possible)
* Weak evidence preferred over empty placeholder
* No fabricated sources allowed

Impact:

* Resolves prior “source_gap everywhere” failure
* Aligns evidence presence with epistemic honesty

## 8. Provenance & Epistemic Transparency Enhancements

All interactions now explicitly encode:

* Origin of classification (deterministic vs heuristic)
* Confidence tier
* Evidence strength and status
* Source-linking method

Impact:

* Full traceability from output → reasoning → evidence
* Supports audit, debugging, and downstream clinical interpretation

## Summary

v2.2.0 transforms the dataset from:

Structurally complete but epistemically empty

into:

Mechanistically populated, epistemically explicit, and pipeline-valid

Key outcomes:

* No non-SELF interaction remains UNKNOWN
* Mechanistic inference is universally applied
* Evidence states are differentiated and transparent
* Validation is prioritised and structured
* Source linkage is enforced across the dataset

Next phase (post-v2.2.0):

* Promote high-confidence interactions to deterministic mappings
* Deepen evidence quality (direct literature integration)
* Introduce clinical actionability layers (risk guidance, contraindications)

## v2.1.0

### Added for v2.1.0

- Canonical row-level provenance fields in exports:
  - `source_refs` (deduplicated source IDs)
  - `source_fingerprint` (deterministic hash over `source_refs`)
- Canonical source registry export at `src/exports/source_registry.json` with
  alias mapping and citation metadata where available
- PostgreSQL migration scaffold under `sql/migrations/` for downstream database
  consumers:
  - `001_core.sql` adds typed enums, canonical pair normalization, updated-at
    automation, export-version referential integrity, and provenance checks
  - `002_eval.sql` adds eval tables, typed status handling, and indexes for
    common read paths
  - `003_views.sql` adds the standard leaderboard view, a materialized
    leaderboard view, refresh helper, and readonly grants
  - `004_apply_notes.sql` adds safe refresh helpers and an eval finalization
    helper for production-style rollout
  - `005_import_upsert.sql` adds manifest and interaction upsert helpers that
    accept any pair order and store canonical ordering
- Static migration verifier at `src/scripts/verifyPgMigrations.ts` with the npm
  script `npm run verify:pg:migrations`
- Migration usage notes in `sql/README.md`, including the order to apply the
  files and the local verification command

### Changed for v2.1.0

- Dataset validation now enforces strict placeholder-source semantics:
  - `source-gap` is only valid on `origin = "unknown"` and
    `interaction_code = "UNK"` rows
  - `n/a` is only valid on `origin = "self"` and
    `interaction_code = "SELF"` rows
- `DATASET_VERSION` advanced to `v2.1.0`
- Repository README updated to point to the new migration verifier and SQL
  migration guide

## v2.0.0

### Added

- `mechanism_category` enum labels on each interaction row
- Provenance-aware `origin` field (`explicit` / `fallback` / `unknown` / `self`)
- Hugging Face–style bundle under `src/hf_dataset/` (JSONL splits +
  `dataset_infos.json`)
- Diagnostics summaries and distribution exports under `src/diagnostics/`
- Pre-cut JSONL slices under `src/slices/` (mechanism, risk, origin)
- Evaluation harness fixtures, adapters, and oracle baseline outputs under
  `src/evals/`
- Canonical `dataset_version` + `schema_version` on export manifest,
  diagnostics summary, and HF metadata (`src/datasetVersion.ts`)
- Published JSON Schema for core row shape: `schemas/interaction_pair.schema.json`
- `npm run validate:schema` for third-party validation without TypeScript

### Changed

- `resolveInteraction()` exposes explicit provenance alongside evidence and
  `pair_key` (consumed by the exporter; rule definitions unchanged in this
  release track)
- Exporter writes `dataset_version`, `generated_at`, and `schema_version` into
  `exports/manifest.json`, `diagnostics/summary.json`, and
  `hf_dataset/dataset_infos.json`, and syncs the **Export bundle** line in
  `hf_dataset/README.md`

### Guidance for future entries

Record any change that affects downstream ML behaviour, including:

- Rule logic updates in `src/data/drugData.ts`
- `mechanism_category` taxonomy or inference changes
- `origin` classification behaviour
- New, removed, or retyped columns in `interaction_pairs` exports
- `SCHEMA_VERSION` or `DATASET_VERSION` bumps in `src/datasetVersion.ts`