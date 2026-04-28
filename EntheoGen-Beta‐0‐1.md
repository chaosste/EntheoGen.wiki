# Release notes

## Summary

This release wires the app to EntheoGen-Dataset-Beta-0-1 using static JSON snapshots built from the dataset CSV exports. 

The UI still loads file-based data at build/runtime; there is no live database dependency for the interaction guide.

## Data

Substances: src/data/substances_snapshot.json — single source for the substance dropdown (replaces the previous inline list).

Interactions: src/exports/interaction_pairs.json — regenerated from beta interactions.csv, same overall shape the adapter expects.

Source of truth for regeneration: sibling or configured path to EntheoGen-Dataset-Beta-0-1/data/ (substances.csv, interactions.csv).

## Classification and mapping

Beta classification_code values are mapped to the app’s short codes (e.g. CAUTION → CAU) in scripts/betaDatasetMapping.ts with fail-fast behavior on unknown codes.

classification_confidence: not_applicable / n/a normalized for downstream use (e.g. confidence display).

LEGEND and InteractionCode were extended where needed (e.g. DETERMINISTIC, THEORETICAL, INFERRED) so matrix resolution and overrides stay consistent. 

## Developer workflow

Regenerate snapshots: 
```
npm run dataset:build-beta
```
Optional: 
```
npx tsx scripts/buildAppDatasetFromBeta.ts /path/to/EntheoGen-Dataset-Beta-0-1/data
```
Checks: 
```
npm run lint, npx tsx scripts/testUIInteractionsAdapter.ts, npm run test:beta-mapping
```
## UI contract

UIInteraction remains the display/filter contract; provenance-heavy fields are not used to drive normal UI behavior beyond what the adapter already exposes on raw.

## Warning

Substance order and IDs follow the beta export; any bookmarks, favorites, or local keys tied to old substance IDs may not line up until migrated or re-saved.

After changing beta CSVs, re-run the build script and commit the updated JSON before release.

## Scope

In scope: snapshot import, mapping, substances + interactions consumption, tests and npm scripts tied to the above.

Out of scope for this pass: auth, provenance UI, or runtime Supabase coupling for the public guide.